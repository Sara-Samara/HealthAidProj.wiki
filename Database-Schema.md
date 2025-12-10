# 🗄️ Database Schema

## 📊 Entity Relationship Diagram

```mermaid
erDiagram
    User ||--o{ Patient : "has profile"
    User ||--o{ Doctor : "has profile"
    User ||--o{ Notification : receives
    User ||--o{ Message : participates_in
    
    Patient ||--o{ Appointment : schedules
    Patient ||--o{ Consultation : has
    Patient ||--o{ MedicineRequest : creates
    Patient ||--o{ Sponsorship : "receives funding for"
    Patient ||--|| NGO : "registered with"
    
    Doctor ||--o{ Appointment : accepts
    Doctor ||--o{ Consultation : conducts
    Doctor ||--o{ Prescription : writes
    Doctor ||--o{ MentalSupportSession : facilitates
    
    NGO ||--o{ NgoMission : organizes
    NGO ||--o{ Equipment : manages
    NGO ||--o{ Sponsorship : administers
    
    Appointment ||--|| Consultation : "results in"
    Consultation ||--o{ Prescription : "generates"
    
    Equipment }o--|| NGO : "owned by"
    
    classDef user fill:#e1f5fe
    classDef patient fill:#f3e5f5
    classDef doctor fill:#e8f5e8
    classDef ngo fill:#fff3e0
```

## 🏗️ Core Tables Structure

### 1. **Users** - Central Authentication
```sql
CREATE TABLE Users (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    Email NVARCHAR(256) NOT NULL UNIQUE,
    PasswordHash NVARCHAR(MAX) NOT NULL,
    FullName NVARCHAR(200) NOT NULL,
    PhoneNumber NVARCHAR(20),
    DateOfBirth DATE,
    Gender CHAR(1), -- M/F/O
    Role NVARCHAR(50) NOT NULL, -- Patient, Doctor, NGOAdmin, Donor, SystemAdmin
    IsActive BIT NOT NULL DEFAULT 1,
    IsEmailVerified BIT NOT NULL DEFAULT 0,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    LastLoginAt DATETIME2,
    UpdatedAt DATETIME2 NOT NULL DEFAULT GETDATE()
);
```
**📌 Purpose:** Base table for all user accounts with role-based access control.

### 2. **Patients** - Medical Profiles
```sql
CREATE TABLE Patients (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    UserId UNIQUEIDENTIFIER NOT NULL UNIQUE FOREIGN KEY REFERENCES Users(Id),
    NGOId UNIQUEIDENTIFIER FOREIGN KEY REFERENCES NGOs(Id),
    BloodType NVARCHAR(5), -- A+, B-, O+, AB+
    Allergies NVARCHAR(MAX), -- JSON array: ["Penicillin", "Sulfa"]
    ChronicConditions NVARCHAR(MAX), -- JSON array: ["Diabetes", "Hypertension"]
    CurrentMedications NVARCHAR(MAX), -- JSON array: ["Metformin 500mg", "Lisinopril 10mg"]
    EmergencyContactName NVARCHAR(200),
    EmergencyContactPhone NVARCHAR(20),
    InsuranceProvider NVARCHAR(100),
    InsurancePolicyNumber NVARCHAR(50),
    IsVerified BIT NOT NULL DEFAULT 0,
    VerificationNotes NVARCHAR(500),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    UpdatedAt DATETIME2 NOT NULL DEFAULT GETDATE()
);
```
**📌 Purpose:** Stores comprehensive medical data and verification status for aid eligibility.

### 3. **Doctors** - Healthcare Providers
```sql
CREATE TABLE Doctors (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    UserId UNIQUEIDENTIFIER NOT NULL UNIQUE FOREIGN KEY REFERENCES Users(Id),
    Specialization NVARCHAR(100) NOT NULL,
    LicenseNumber NVARCHAR(50) NOT NULL UNIQUE,
    LicenseIssuingAuthority NVARCHAR(200),
    LicenseExpiryDate DATE,
    YearsOfExperience INT,
    Qualifications NVARCHAR(MAX), -- JSON array of degrees/certifications
    ConsultationFee DECIMAL(10, 2) NOT NULL DEFAULT 0,
    IsAvailable BIT NOT NULL DEFAULT 1,
    AvailableSlots NVARCHAR(MAX), -- JSON array of time slots
    Rating DECIMAL(3, 2) DEFAULT 0,
    TotalRatings INT DEFAULT 0,
    IsVerified BIT NOT NULL DEFAULT 0,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE()
);
```
**📌 Purpose:** Manages professional credentials, availability, and ratings for practitioners.

### 4. **Appointments** - Scheduling System
```sql
CREATE TABLE Appointments (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    PatientId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Patients(Id),
    DoctorId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Doctors(Id),
    ScheduledTime DATETIME2 NOT NULL,
    DurationMinutes INT NOT NULL DEFAULT 30,
    Status NVARCHAR(50) NOT NULL DEFAULT 'Pending', -- Pending, Confirmed, Cancelled, Completed, NoShow
    ConsultationMode NVARCHAR(50) NOT NULL, -- Video, Audio, Chat, InPerson
    Reason NVARCHAR(500),
    Notes NVARCHAR(MAX),
    CancellationReason NVARCHAR(500),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    UpdatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    CONSTRAINT CK_Appointments_ScheduledTime_Future CHECK (ScheduledTime > GETDATE()),
    CONSTRAINT CK_Appointments_Duration CHECK (DurationMinutes BETWEEN 15 AND 240)
);
```
**📌 Purpose:** Manages complete appointment lifecycle with audit tracking.

### 5. **Consultations** - Clinical Records
```sql
CREATE TABLE Consultations (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    AppointmentId UNIQUEIDENTIFIER NOT NULL UNIQUE FOREIGN KEY REFERENCES Appointments(Id),
    Diagnosis NVARCHAR(MAX),
    Symptoms NVARCHAR(MAX),
    TreatmentPlan NVARCHAR(MAX),
    Recommendations NVARCHAR(MAX),
    PrescriptionGiven BIT NOT NULL DEFAULT 0,
    FollowUpRequired BIT NOT NULL DEFAULT 0,
    FollowUpDate DATE,
    ConsultationNotes NVARCHAR(MAX),
    DoctorNotes NVARCHAR(MAX),
    PatientFeedback NVARCHAR(MAX),
    Rating INT CHECK (Rating BETWEEN 1 AND 5),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE()
);
```
**📌 Purpose:** Detailed medical consultation records linking to appointments.

### 6. **NGOs** - Aid Organizations
```sql
CREATE TABLE NGOs (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    Name NVARCHAR(200) NOT NULL UNIQUE,
    RegistrationNumber NVARCHAR(100) NOT NULL UNIQUE,
    ContactEmail NVARCHAR(256) NOT NULL,
    ContactPhone NVARCHAR(20) NOT NULL,
    Address NVARCHAR(500) NOT NULL,
    Area NVARCHAR(100) NOT NULL,
    ServicesProvided NVARCHAR(MAX), -- JSON: ["Medical", "Food", "Shelter"]
    OperationalAreas NVARCHAR(MAX), -- JSON: ["Gaza", "West Bank", "Jerusalem"]
    VerificationStatus NVARCHAR(50) NOT NULL DEFAULT 'Pending', -- Pending, Verified, Rejected, Suspended
    VerificationDate DATETIME2,
    TotalPatientsServed INT DEFAULT 0,
    TotalMissions INT DEFAULT 0,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE()
);
```
**📌 Purpose:** Registry of verified aid organizations with service tracking.

### 7. **EmergencyCases** - Emergency Response
```sql
CREATE TABLE EmergencyCases (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    PatientId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Patients(Id),
    EmergencyType NVARCHAR(100) NOT NULL, -- Cardiac, Trauma, Respiratory
    Priority NVARCHAR(20) NOT NULL, -- Critical, High, Medium, Low
    LocationLatitude DECIMAL(9, 6),
    LocationLongitude DECIMAL(9, 6),
    LocationAddress NVARCHAR(500),
    Symptoms NVARCHAR(MAX),
    AssignedResponderId UNIQUEIDENTIFIER FOREIGN KEY REFERENCES EmergencyResponders(Id),
    Status NVARCHAR(50) NOT NULL DEFAULT 'Active', -- Active, Assigned, InProgress, Resolved, Cancelled
    ResponseTimeMinutes INT,
    ResolutionNotes NVARCHAR(MAX),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    CONSTRAINT CK_EmergencyCases_Priority CHECK (Priority IN ('Critical', 'High', 'Medium', 'Low'))
);
```
**📌 Purpose:** Real-time emergency case management with GPS tracking.

### 8. **Prescriptions** - Electronic Prescriptions
```sql
CREATE TABLE Prescriptions (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    ConsultationId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Consultations(Id),
    PatientId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Patients(Id),
    DoctorId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Doctors(Id),
    Medications NVARCHAR(MAX) NOT NULL, -- JSON array of medication objects
    Instructions NVARCHAR(MAX),
    IssueDate DATE NOT NULL DEFAULT CAST(GETDATE() AS DATE),
    ExpiryDate DATE NOT NULL,
    Status NVARCHAR(50) NOT NULL DEFAULT 'Active', -- Active, Dispensed, Expired, Cancelled
    RefillRequests INT DEFAULT 0,
    LastRefillDate DATE,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    CONSTRAINT CK_Prescriptions_ExpiryDate CHECK (ExpiryDate > IssueDate)
);
```
**📌 Purpose:** Secure electronic prescription system with refill tracking.

### 9. **Equipment** - Medical Equipment
```sql
CREATE TABLE Equipment (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    NGOId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES NGOs(Id),
    EquipmentType NVARCHAR(100) NOT NULL, -- Ventilator, OxygenTank, Wheelchair
    SerialNumber NVARCHAR(100) UNIQUE,
    Model NVARCHAR(100),
    Manufacturer NVARCHAR(100),
    PurchaseDate DATE,
    LastMaintenanceDate DATE,
    NextMaintenanceDate DATE,
    Status NVARCHAR(50) NOT NULL DEFAULT 'Available', -- Available, InUse, Maintenance, Retired
    CurrentLocation NVARCHAR(200),
    IsCritical BIT NOT NULL DEFAULT 0,
    Notes NVARCHAR(MAX),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE()
);
```
**📌 Purpose:** Medical equipment lifecycle management with maintenance scheduling.

### 10. **Sponsorships** - Treatment Funding
```sql
CREATE TABLE Sponsorships (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    PatientId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Patients(Id),
    NGOId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES NGOs(Id),
    Title NVARCHAR(200) NOT NULL,
    Description NVARCHAR(MAX) NOT NULL,
    TreatmentType NVARCHAR(100) NOT NULL, -- Surgery, Medication, Therapy
    TargetAmount DECIMAL(15, 2) NOT NULL,
    AmountRaised DECIMAL(15, 2) NOT NULL DEFAULT 0,
    CurrencyCode CHAR(3) NOT NULL DEFAULT 'USD',
    Status NVARCHAR(50) NOT NULL DEFAULT 'Draft', -- Draft, Active, Paused, Funded, Closed, Cancelled
    IsUrgent BIT NOT NULL DEFAULT 0,
    IsFeatured BIT NOT NULL DEFAULT 0,
    StartDate DATE NOT NULL,
    EndDate DATE,
    MedicalDocumentsUrl NVARCHAR(500),
    Updates NVARCHAR(MAX), -- JSON array of campaign updates
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    CONSTRAINT CK_Sponsorships_TargetAmount CHECK (TargetAmount > 0),
    CONSTRAINT CK_Sponsorships_EndDate CHECK (EndDate IS NULL OR EndDate > StartDate)
);
```
**📌 Purpose:** Transparent medical fundraising with progress tracking.

## 🔗 Relationships Summary

| Relationship | Type | Description |
|-------------|------|-------------|
| **User → Patient** | One-to-One | Each user can have one patient profile |
| **User → Doctor** | One-to-One | Each user can have one doctor profile |
| **Patient → Appointment** | One-to-Many | Patient can have multiple appointments |
| **Doctor → Appointment** | One-to-Many | Doctor can have multiple appointments |
| **Appointment → Consultation** | One-to-One | Each appointment results in one consultation |
| **Consultation → Prescription** | One-to-Many | Consultation can generate multiple prescriptions |
| **NGO → Patient** | One-to-Many | NGO can serve multiple patients |
| **NGO → Equipment** | One-to-Many | NGO can own multiple equipment items |
| **Patient → Sponsorship** | One-to-Many | Patient can have multiple sponsorship campaigns |

## 📈 Indexing Strategy

### Essential Indexes
```sql
-- Users table
CREATE INDEX IX_Users_Email ON Users(Email);
CREATE INDEX IX_Users_Role ON Users(Role);
CREATE INDEX IX_Users_CreatedAt ON Users(CreatedAt DESC);

-- Appointments (most queried)
CREATE INDEX IX_Appointments_Doctor_Status_Date 
ON Appointments(DoctorId, Status, ScheduledTime DESC);

CREATE INDEX IX_Appointments_Patient_Date 
ON Appointments(PatientId, ScheduledTime DESC);

CREATE INDEX IX_Appointments_Status_Created 
ON Appointments(Status, CreatedAt DESC);

-- Patients
CREATE INDEX IX_Patients_NGOId ON Patients(NGOId);
CREATE INDEX IX_Patients_IsVerified ON Patients(IsVerified);
CREATE INDEX IX_Patients_BloodType ON Patients(BloodType);

-- Emergency Cases (time-sensitive)
CREATE INDEX IX_EmergencyCases_Priority_Status 
ON EmergencyCases(Priority DESC, Status, CreatedAt DESC);

CREATE SPATIAL INDEX IX_EmergencyCases_Location 
ON EmergencyCases(LocationLatitude, LocationLongitude);

-- Full-text search for medical data
CREATE FULLTEXT CATALOG MedicalSearchCatalog;
CREATE FULLTEXT INDEX ON Consultations(Diagnosis, Symptoms, TreatmentPlan)
KEY INDEX PK_Consultations ON MedicalSearchCatalog;
```

## 🛡️ Data Integrity Constraints

### Validation Constraints
```sql
-- Blood type validation
ALTER TABLE Patients ADD CONSTRAINT CK_Patients_BloodType
CHECK (BloodType IN ('A+', 'A-', 'B+', 'B-', 'O+', 'O-', 'AB+', 'AB-', NULL));

-- Email format validation
ALTER TABLE Users ADD CONSTRAINT CK_Users_Email
CHECK (Email LIKE '%_@__%.__%');

-- Rating range validation
ALTER TABLE Consultations ADD CONSTRAINT CK_Consultations_Rating
CHECK (Rating IS NULL OR (Rating BETWEEN 1 AND 5));

-- Future date validation for appointments
ALTER TABLE Appointments ADD CONSTRAINT CK_Appointments_FutureDate
CHECK (ScheduledTime > GETDATE());

-- Positive amount validation
ALTER TABLE Sponsorships ADD CONSTRAINT CK_Sponsorships_Amounts
CHECK (TargetAmount > 0 AND AmountRaised >= 0);
```

### Foreign Key Constraints
```sql
-- Cascade delete for user relationships
ALTER TABLE Patients ADD CONSTRAINT FK_Patients_Users
FOREIGN KEY (UserId) REFERENCES Users(Id) ON DELETE CASCADE;

ALTER TABLE Doctors ADD CONSTRAINT FK_Doctors_Users
FOREIGN KEY (UserId) REFERENCES Users(Id) ON DELETE CASCADE;

-- Appointment relationships
ALTER TABLE Appointments 
ADD CONSTRAINT FK_Appointments_Patients
FOREIGN KEY (PatientId) REFERENCES Patients(Id) ON DELETE CASCADE,
ADD CONSTRAINT FK_Appointments_Doctors  
FOREIGN KEY (DoctorId) REFERENCES Doctors(Id) ON DELETE CASCADE;

-- Consultation to Appointment (1:1)
ALTER TABLE Consultations
ADD CONSTRAINT FK_Consultations_Appointments
FOREIGN KEY (AppointmentId) REFERENCES Appointments(Id) ON DELETE CASCADE;

-- NGO relationships
ALTER TABLE Patients ADD CONSTRAINT FK_Patients_NGOs
FOREIGN KEY (NGOId) REFERENCES NGOs(Id) ON DELETE SET NULL;

ALTER TABLE Equipment ADD CONSTRAINT FK_Equipment_NGOs
FOREIGN KEY (NGOId) REFERENCES NGOs(Id) ON DELETE CASCADE;
```

## 📋 Sample Entity Models (C#)

### Appointment Model
```csharp
public class Appointment
{
    public Guid Id { get; set; }
    public Guid PatientId { get; set; }
    public Guid DoctorId { get; set; }
    public DateTime ScheduledTime { get; set; }
    public int DurationMinutes { get; set; } = 30;
    public string Status { get; set; } = "Pending";
    public string ConsultationMode { get; set; }
    public string? Reason { get; set; }
    public string? Notes { get; set; }
    public string? CancellationReason { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
    
    // Navigation properties
    public virtual Patient Patient { get; set; }
    public virtual Doctor Doctor { get; set; }
    public virtual Consultation Consultation { get; set; }
}
```

### Patient Model
```csharp
public class Patient
{
    public Guid Id { get; set; }
    public Guid UserId { get; set; }
    public Guid? NGOId { get; set; }
    public string? BloodType { get; set; }
    public List<string> Allergies { get; set; } = new();
    public List<string> ChronicConditions { get; set; } = new();
    public List<string> CurrentMedications { get; set; } = new();
    public string? EmergencyContactName { get; set; }
    public string? EmergencyContactPhone { get; set; }
    public bool IsVerified { get; set; }
    public DateTime CreatedAt { get; set; }
    
    // Navigation properties
    public virtual User User { get; set; }
    public virtual NGO? NGO { get; set; }
    public virtual ICollection<Appointment> Appointments { get; set; }
    public virtual ICollection<Sponsorship> Sponsorships { get; set; }
}
```

## 🔄 Migration Script Example

```sql
-- Example migration: Add emergency features
BEGIN TRANSACTION;

-- Create EmergencyResponders table
CREATE TABLE EmergencyResponders (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    UserId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Users(Id),
    CertificationLevel NVARCHAR(50) NOT NULL,
    IsAvailable BIT NOT NULL DEFAULT 1,
    CurrentLocationLatitude DECIMAL(9, 6),
    CurrentLocationLongitude DECIMAL(9, 6),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE()
);

-- Add responder reference to emergency cases
ALTER TABLE EmergencyCases
ADD AssignedResponderId UNIQUEIDENTIFIER NULL,
ADD CONSTRAINT FK_EmergencyCases_Responders 
FOREIGN KEY (AssignedResponderId) REFERENCES EmergencyResponders(Id);

-- Create indexes for emergency queries
CREATE INDEX IX_EmergencyResponders_IsAvailable 
ON EmergencyResponders(IsAvailable);

CREATE SPATIAL INDEX IX_EmergencyResponders_Location 
ON EmergencyResponders(CurrentLocationLatitude, CurrentLocationLongitude);

COMMIT TRANSACTION;
```

## 📊 Data Volume Estimates

| Table | Estimated Records (Year 1) | Growth Rate | Storage Estimate |
|-------|----------------------------|-------------|------------------|
| **Users** | 10,000 | 15% monthly | 50 MB |
| **Patients** | 8,000 | 12% monthly | 80 MB |
| **Doctors** | 500 | 5% monthly | 10 MB |
| **Appointments** | 50,000 | 20% monthly | 200 MB |
| **Consultations** | 45,000 | 20% monthly | 500 MB |
| **Prescriptions** | 30,000 | 15% monthly | 150 MB |
| **EmergencyCases** | 5,000 | 10% monthly | 100 MB |
| **NGOs** | 100 | 2% monthly | 5 MB |
| **Sponsorships** | 2,000 | 25% monthly | 50 MB |

**Total Year 1 Storage:** ~1.1 GB  
**Projected Year 2 Storage:** ~3.5 GB

## 🔐 Security Considerations

### Sensitive Data Handling
```sql
-- Encrypt sensitive patient data
CREATE CERTIFICATE PatientDataCert
WITH SUBJECT = 'Patient Medical Data Encryption';

CREATE SYMMETRIC KEY PatientDataKey
WITH ALGORITHM = AES_256
ENCRYPTION BY CERTIFICATE PatientDataCert;

-- Add encrypted column
ALTER TABLE Patients
ADD EncryptedMedicalHistory VARBINARY(MAX);

-- Row-Level Security for patient data
CREATE FUNCTION Security.fn_patientSecurity(@UserId UNIQUEIDENTIFIER)
RETURNS TABLE WITH SCHEMABINDING
AS RETURN
    SELECT 1 AS result
    WHERE @UserId = CAST(SESSION_CONTEXT(N'UserId') AS UNIQUEIDENTIFIER)
       OR IS_MEMBER('db_owner') = 1
       OR IS_MEMBER('SystemAdmin') = 1;

CREATE SECURITY POLICY PatientDataPolicy
ADD FILTER PREDICATE Security.fn_patientSecurity(UserId)
ON dbo.Patients
WITH (STATE = ON, SCHEMABINDING = ON);
```

### Audit Trail Table
```sql
CREATE TABLE AuditLogs (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    TableName NVARCHAR(100) NOT NULL,
    RecordId UNIQUEIDENTIFIER NOT NULL,
    Operation NVARCHAR(50) NOT NULL, -- INSERT, UPDATE, DELETE
    OldValues NVARCHAR(MAX),
    NewValues NVARCHAR(MAX),
    ChangedBy UNIQUEIDENTIFIER FOREIGN KEY REFERENCES Users(Id),
    ChangedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    INDEX IX_AuditLogs_Table_Record (TableName, RecordId),
    INDEX IX_AuditLogs_ChangedAt (ChangedAt DESC),
    INDEX IX_AuditLogs_ChangedBy (ChangedBy)
);
```

## 📈 Performance Optimization Tips

### 1. **Query Optimization**
```sql
-- Use covering indexes
CREATE INDEX IX_Appointments_Covering 
ON Appointments(DoctorId, Status)
INCLUDE (PatientId, ScheduledTime, ConsultationMode);

-- Partition large tables by date
CREATE PARTITION FUNCTION PF_Appointments_Date (DATETIME2)
AS RANGE RIGHT FOR VALUES (
    '2025-01-01', '2025-07-01', '2026-01-01'
);

CREATE PARTITION SCHEME PS_Appointments_Date
AS PARTITION PF_Appointments_Date
ALL TO ([PRIMARY]);
```

### 2. **Archive Strategy**
```sql
-- Create archive table for old consultations
CREATE TABLE Consultations_Archive (
    -- Same structure as Consultations
    ArchiveDate DATETIME2 NOT NULL DEFAULT GETDATE()
) ON ArchiveFileGroup;

-- Monthly archiving job
CREATE PROCEDURE ArchiveOldConsultations
AS
BEGIN
    INSERT INTO Consultations_Archive
    SELECT *, GETDATE()
    FROM Consultations 
    WHERE CreatedAt < DATEADD(MONTH, -24, GETDATE());
    
    DELETE FROM Consultations 
    WHERE CreatedAt < DATEADD(MONTH, -24, GETDATE());
END;
```

## 🚨 Backup Strategy

```sql
-- Full backup daily at 2 AM
BACKUP DATABASE HealthAidDB
TO DISK = 'F:\Backups\HealthAidDB_Full_$(ESCAPE_SQUOTE(CONVERT(DATE, GETDATE()))).bak'
WITH COMPRESSION, CHECKSUM, STATS = 5;

-- Differential backup every 6 hours
BACKUP DATABASE HealthAidDB
TO DISK = 'F:\Backups\HealthAidDB_Diff_$(ESCAPE_SQUOTE(CONVERT(DATETIME, GETDATE(), 120))).bak'
WITH DIFFERENTIAL, COMPRESSION, STATS = 5;

-- Transaction log backup every 30 minutes
BACKUP LOG HealthAidDB
TO DISK = 'F:\Backups\HealthAidDB_Log_$(ESCAPE_SQUOTE(CONVERT(DATETIME, GETDATE(), 120))).trn'
WITH COMPRESSION;
```

---

**🔧 Database Tools Recommended:**
- **SQL Server Management Studio (SSMS)** - Primary management
- **Azure Data Studio** - Cross-platform queries
- **SQL Prompt** - Productivity enhancement
- **Redgate SQL Toolbelt** - Change management

**📚 References:**
- See `Data/Migrations/` folder for complete migration history
- Review `ApplicationDbContext.cs` for Entity Framework configuration
- Check `appsettings.json` for connection string configuration