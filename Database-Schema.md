# 🗄️ Database Schema

## Entity Relationship Overview

The HealthAid Pro database follows a **normalized relational design** with clear separation of concerns between different domain entities. Based on the model structure observed, here are the core tables and their relationships:

### Core Entity Relationships
```
User (1:1) → Patient
User (1:1) → Doctor
Patient (1:N) → Appointments
Doctor (1:N) → Appointments  
Appointment (1:1) → Consultation
Consultation (1:N) → Prescriptions
Patient (1:N) → MedicineRequests
NGO (1:N) → Patients
NGO (1:N) → Equipment
NGO (1:N) → Sponsorships
Patient (1:N) → Sponsorships
```

## Core Table Structures

### 1. Users Table
*Central authentication and user management*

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
    UpdatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    -- Indexes for performance
    INDEX IX_Users_Email (Email),
    INDEX IX_Users_Role (Role),
    INDEX IX_Users_CreatedAt (CreatedAt DESC),
    INDEX IX_Users_IsActive (IsActive)
);
```

**Purpose:** Central identity store for all platform users. Every user (patient, doctor, admin) starts here.

### 2. Patients Table  
*Medical profiles and patient-specific data*

```sql
CREATE TABLE Patients (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    UserId UNIQUEIDENTIFIER NOT NULL UNIQUE FOREIGN KEY REFERENCES Users(Id),
    NGOId UNIQUEIDENTIFIER FOREIGN KEY REFERENCES NGOs(Id),
    BloodType NVARCHAR(5), -- A+, B-, O+, AB+, etc.
    Allergies NVARCHAR(MAX),
    ChronicConditions NVARCHAR(MAX),
    CurrentMedications NVARCHAR(MAX),
    EmergencyContactName NVARCHAR(200),
    EmergencyContactPhone NVARCHAR(20),
    InsuranceProvider NVARCHAR(100),
    InsurancePolicyNumber NVARCHAR(50),
    Height DECIMAL(5,2), -- in cm
    Weight DECIMAL(5,2), -- in kg
    IsVerified BIT NOT NULL DEFAULT 0,
    VerificationNotes NVARCHAR(500),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    UpdatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    -- Indexes
    INDEX IX_Patients_UserId (UserId),
    INDEX IX_Patients_NGOId (NGOId),
    INDEX IX_Patients_BloodType (BloodType),
    INDEX IX_Patients_IsVerified (IsVerified),
    INDEX IX_Patients_CreatedAt (CreatedAt DESC)
);
```

**Purpose:** Stores comprehensive medical and demographic information for healthcare recipients.

### 3. Doctors Table
*Healthcare provider professional information*

```sql
CREATE TABLE Doctors (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    UserId UNIQUEIDENTIFIER NOT NULL UNIQUE FOREIGN KEY REFERENCES Users(Id),
    Specialization NVARCHAR(100) NOT NULL,
    LicenseNumber NVARCHAR(50) NOT NULL UNIQUE,
    LicenseIssuingAuthority NVARCHAR(200),
    LicenseExpiryDate DATE,
    YearsOfExperience INT,
    Qualifications NVARCHAR(MAX),
    ConsultationFee DECIMAL(10, 2) NOT NULL DEFAULT 0,
    IsAvailable BIT NOT NULL DEFAULT 1,
    AvailableSlots NVARCHAR(MAX), -- JSON array of available time slots
    Rating DECIMAL(3, 2) DEFAULT 0,
    TotalRatings INT DEFAULT 0,
    IsVerified BIT NOT NULL DEFAULT 0,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    UpdatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    -- Indexes
    INDEX IX_Doctors_UserId (UserId),
    INDEX IX_Doctors_Specialization (Specialization),
    INDEX IX_Doctors_IsAvailable (IsAvailable),
    INDEX IX_Doctors_LicenseNumber (LicenseNumber),
    INDEX IX_Doctors_Rating (Rating DESC),
    INDEX IX_Doctors_IsVerified (IsVerified)
);
```

**Purpose:** Manages professional credentials, availability, and ratings for medical practitioners.

### 4. Appointments Table
*Medical appointment scheduling system*

```sql
CREATE TABLE Appointments (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    PatientId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Patients(Id),
    DoctorId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Doctors(Id),
    ScheduledTime DATETIME2 NOT NULL,
    DurationMinutes INT NOT NULL DEFAULT 30,
    Status NVARCHAR(50) NOT NULL DEFAULT 'Pending', 
        -- Pending, Confirmed, InProgress, Completed, Cancelled, NoShow
    ConsultationMode NVARCHAR(50) NOT NULL, -- Video, Audio, Chat, InPerson
    Reason NVARCHAR(500),
    Notes NVARCHAR(MAX),
    CancellationReason NVARCHAR(500),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    UpdatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    -- Indexes
    INDEX IX_Appointments_PatientId (PatientId),
    INDEX IX_Appointments_DoctorId (DoctorId),
    INDEX IX_Appointments_ScheduledTime (ScheduledTime),
    INDEX IX_Appointments_Status (Status),
    INDEX IX_Appointments_CreatedAt (CreatedAt DESC),
    
    -- Constraints
    CONSTRAINT CK_Appointments_ScheduledTime_Future 
        CHECK (ScheduledTime > GETDATE()),
    CONSTRAINT CK_Appointments_Duration 
        CHECK (DurationMinutes BETWEEN 15 AND 240),
    CONSTRAINT FK_Appointments_Patients 
        FOREIGN KEY (PatientId) REFERENCES Patients(Id) ON DELETE CASCADE,
    CONSTRAINT FK_Appointments_Doctors 
        FOREIGN KEY (DoctorId) REFERENCES Doctors(Id) ON DELETE CASCADE
);
```

**Purpose:** Manages the complete lifecycle of medical appointments with full audit tracking.

### 5. Consultations Table
*Clinical consultation records*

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
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    UpdatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    -- Indexes
    INDEX IX_Consultations_AppointmentId (AppointmentId),
    INDEX IX_Consultations_FollowUpRequired (FollowUpRequired),
    INDEX IX_Consultations_CreatedAt (CreatedAt DESC),
    INDEX IX_Consultations_FollowUpDate (FollowUpDate),
    
    -- Constraints
    CONSTRAINT FK_Consultations_Appointments 
        FOREIGN KEY (AppointmentId) REFERENCES Appointments(Id) ON DELETE CASCADE
);
```

**Purpose:** Detailed medical consultation records linking appointments to clinical outcomes.

### 6. NGOs Table
*Aid organization management*

```sql
CREATE TABLE NGOs (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    Name NVARCHAR(200) NOT NULL UNIQUE,
    RegistrationNumber NVARCHAR(100) NOT NULL UNIQUE,
    ContactEmail NVARCHAR(256) NOT NULL,
    ContactPhone NVARCHAR(20) NOT NULL,
    Address NVARCHAR(500) NOT NULL,
    Area NVARCHAR(100) NOT NULL,
    ServicesProvided NVARCHAR(MAX), -- JSON array of services
    OperationalAreas NVARCHAR(MAX), -- JSON array of areas
    VerificationStatus NVARCHAR(50) NOT NULL DEFAULT 'Pending', 
        -- Pending, Verified, Rejected, Suspended
    VerificationDate DATETIME2,
    TotalPatientsServed INT DEFAULT 0,
    TotalMissions INT DEFAULT 0,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    UpdatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    -- Indexes
    INDEX IX_NGOs_Name (Name),
    INDEX IX_NGOs_VerificationStatus (VerificationStatus),
    INDEX IX_NGOs_Area (Area),
    INDEX IX_NGOs_CreatedAt (CreatedAt DESC),
    INDEX IX_NGOs_RegistrationNumber (RegistrationNumber)
);
```

**Purpose:** Registry of verified aid organizations with service tracking capabilities.

### 7. Emergency Cases Table
*Emergency response coordination*

```sql
CREATE TABLE EmergencyCases (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    PatientId UNIQUEIDENTIFIER NOT NULL FOREIGN KEY REFERENCES Patients(Id),
    EmergencyType NVARCHAR(100) NOT NULL, -- Cardiac, Trauma, Respiratory, etc.
    Priority NVARCHAR(20) NOT NULL, -- Critical, High, Medium, Low
    LocationLatitude DECIMAL(9, 6),
    LocationLongitude DECIMAL(9, 6),
    LocationAddress NVARCHAR(500),
    Symptoms NVARCHAR(MAX),
    AssignedResponderId UNIQUEIDENTIFIER FOREIGN KEY REFERENCES EmergencyResponders(Id),
    Status NVARCHAR(50) NOT NULL DEFAULT 'Active', 
        -- Active, Assigned, InProgress, Resolved, Cancelled
    ResponseTimeMinutes INT,
    ResolutionNotes NVARCHAR(MAX),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    UpdatedAt DATETIME2 NOT NULL DEFAULT GETDATE(),
    
    -- Indexes
    INDEX IX_EmergencyCases_PatientId (PatientId),
    INDEX IX_EmergencyCases_Priority (Priority),
    INDEX IX_EmergencyCases_Status (Status),
    INDEX IX_EmergencyCases_CreatedAt (CreatedAt DESC),
    
    -- Constraints
    CONSTRAINT CK_EmergencyCases_Priority 
        CHECK (Priority IN ('Critical', 'High', 'Medium', 'Low')),
    CONSTRAINT FK_EmergencyCases_Patients 
        FOREIGN KEY (PatientId) REFERENCES Patients(Id) ON DELETE CASCADE
);
```

**Purpose:** Real-time emergency case management with GPS location tracking and response coordination.

## Entity Framework Core Models

Based on the file structure, here are the key C# model classes:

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

### Consultation Model
```csharp
public class Consultation
{
    public Guid Id { get; set; }
    public Guid AppointmentId { get; set; }
    public string? Diagnosis { get; set; }
    public string? Symptoms { get; set; }
    public string? TreatmentPlan { get; set; }
    public string? Recommendations { get; set; }
    public bool PrescriptionGiven { get; set; }
    public bool FollowUpRequired { get; set; }
    public DateTime? FollowUpDate { get; set; }
    public string? ConsultationNotes { get; set; }
    public string? DoctorNotes { get; set; }
    public string? PatientFeedback { get; set; }
    public int? Rating { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
    
    // Navigation properties
    public virtual Appointment Appointment { get; set; }
    public virtual ICollection<Prescription> Prescriptions { get; set; }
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
    public string? Allergies { get; set; }
    public string? ChronicConditions { get; set; }
    public string? CurrentMedications { get; set; }
    public string? EmergencyContactName { get; set; }
    public string? EmergencyContactPhone { get; set; }
    public string? InsuranceProvider { get; set; }
    public string? InsurancePolicyNumber { get; set; }
    public bool IsVerified { get; set; }
    public string? VerificationNotes { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
    
    // Navigation properties
    public virtual User User { get; set; }
    public virtual NGO? NGO { get; set; }
    public virtual ICollection<Appointment> Appointments { get; set; }
    public virtual ICollection<MedicineRequest> MedicineRequests { get; set; }
    public virtual ICollection<Sponsorship> Sponsorships { get; set; }
}
```

## Database Context Configuration

### ApplicationDbContext
```csharp
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
    
    // DbSets for all entities
    public DbSet<User> Users { get; set; }
    public DbSet<Patient> Patients { get; set; }
    public DbSet<Doctor> Doctors { get; set; }
    public DbSet<Appointment> Appointments { get; set; }
    public DbSet<Consultation> Consultations { get; set; }
    public DbSet<Prescription> Prescriptions { get; set; }
    public DbSet<EmergencyCase> EmergencyCases { get; set; }
    public DbSet<NGO> NGOs { get; set; }
    public DbSet<Equipment> Equipment { get; set; }
    public DbSet<MedicineRequest> MedicineRequests { get; set; }
    public DbSet<Sponsorship> Sponsorships { get; set; }
    public DbSet<MentalSupportSession> MentalSupportSessions { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        
        // Configure relationships
        modelBuilder.Entity<Appointment>()
            .HasOne(a => a.Consultation)
            .WithOne(c => c.Appointment)
            .HasForeignKey<Consultation>(c => c.AppointmentId)
            .OnDelete(DeleteBehavior.Cascade);
            
        modelBuilder.Entity<Patient>()
            .HasOne(p => p.User)
            .WithOne()
            .HasForeignKey<Patient>(p => p.UserId)
            .OnDelete(DeleteBehavior.Cascade);
            
        modelBuilder.Entity<Doctor>()
            .HasOne(d => d.User)
            .WithOne()
            .HasForeignKey<Doctor>(d => d.UserId)
            .OnDelete(DeleteBehavior.Cascade);
            
        // Configure indexes
        modelBuilder.Entity<Appointment>()
            .HasIndex(a => new { a.DoctorId, a.Status, a.ScheduledTime });
            
        modelBuilder.Entity<Patient>()
            .HasIndex(p => p.NGOId);
            
        modelBuilder.Entity<Doctor>()
            .HasIndex(d => d.IsAvailable);
            
        // Configure value conversions for JSON columns
        modelBuilder.Entity<NGO>()
            .Property(n => n.ServicesProvided)
            .HasConversion(
                v => JsonSerializer.Serialize(v, JsonSerializerOptions.Default),
                v => JsonSerializer.Deserialize<List<string>>(v, JsonSerializerOptions.Default));
    }
}
```

## Migration Management

### Creating Migrations
```bash
# Create initial migration
dotnet ef migrations add InitialCreate -o Data/Migrations

# Add migration for new feature
dotnet ef migrations add AddEmergencyFeatures -o Data/Migrations

# Update database
dotnet ef database update

# Generate SQL script
dotnet ef migrations script --idempotent --output migrations.sql
```

### Migration File Example
```csharp
public partial class AddEmergencyFeatures : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(
            name: "EmergencyCases",
            columns: table => new
            {
                Id = table.Column<Guid>(type: "uniqueidentifier", nullable: false),
                PatientId = table.Column<Guid>(type: "uniqueidentifier", nullable: false),
                EmergencyType = table.Column<string>(type: "nvarchar(100)", maxLength: 100, nullable: false),
                Priority = table.Column<string>(type: "nvarchar(20)", maxLength: 20, nullable: false),
                LocationLatitude = table.Column<decimal>(type: "decimal(9,6)", nullable: true),
                LocationLongitude = table.Column<decimal>(type: "decimal(9,6)", nullable: true),
                LocationAddress = table.Column<string>(type: "nvarchar(500)", maxLength: 500, nullable: true),
                Symptoms = table.Column<string>(type: "nvarchar(max)", nullable: true),
                AssignedResponderId = table.Column<Guid>(type: "uniqueidentifier", nullable: true),
                Status = table.Column<string>(type: "nvarchar(50)", maxLength: 50, nullable: false, defaultValue: "Active"),
                ResponseTimeMinutes = table.Column<int>(type: "int", nullable: true),
                ResolutionNotes = table.Column<string>(type: "nvarchar(max)", nullable: true),
                CreatedAt = table.Column<DateTime>(type: "datetime2", nullable: false, defaultValueSql: "GETDATE()"),
                UpdatedAt = table.Column<DateTime>(type: "datetime2", nullable: false, defaultValueSql: "GETDATE()")
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_EmergencyCases", x => x.Id);
                table.ForeignKey(
                    name: "FK_EmergencyCases_Patients_PatientId",
                    column: x => x.PatientId,
                    principalTable: "Patients",
                    principalColumn: "Id",
                    onDelete: ReferentialAction.Cascade);
                table.CheckConstraint("CK_EmergencyCases_Priority", 
                    "[Priority] IN ('Critical', 'High', 'Medium', 'Low')");
            });
            
        migrationBuilder.CreateIndex(
            name: "IX_EmergencyCases_PatientId",
            table: "EmergencyCases",
            column: "PatientId");
            
        migrationBuilder.CreateIndex(
            name: "IX_EmergencyCases_Priority",
            table: "EmergencyCases",
            column: "Priority");
            
        migrationBuilder.CreateIndex(
            name: "IX_EmergencyCases_Status",
            table: "EmergencyCases",
            column: "Status");
    }
    
    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(name: "EmergencyCases");
    }
}
```

## Data Integrity & Constraints

### Check Constraints
```sql
-- Ensure valid blood types
ALTER TABLE Patients ADD CONSTRAINT CK_Patients_BloodType
CHECK (BloodType IN ('A+', 'A-', 'B+', 'B-', 'O+', 'O-', 'AB+', 'AB-', NULL));

-- Validate appointment dates are in future
ALTER TABLE Appointments ADD CONSTRAINT CK_Appointments_FutureDate
CHECK (ScheduledTime > GETDATE());

-- Ensure consultation rating is between 1-5
ALTER TABLE Consultations ADD CONSTRAINT CK_Consultations_Rating
CHECK (Rating IS NULL OR (Rating BETWEEN 1 AND 5));

-- Validate email format
ALTER TABLE Users ADD CONSTRAINT CK_Users_Email
CHECK (Email LIKE '%_@__%.__%');
```

### Default Constraints
```sql
-- Auto-set timestamps
ALTER TABLE Users ADD CONSTRAINT DF_Users_CreatedAt 
DEFAULT GETDATE() FOR CreatedAt;

ALTER TABLE Users ADD CONSTRAINT DF_Users_UpdatedAt 
DEFAULT GETDATE() FOR UpdatedAt;

-- Default status values
ALTER TABLE Appointments ADD CONSTRAINT DF_Appointments_Status 
DEFAULT 'Pending' FOR Status;

ALTER TABLE EmergencyCases ADD CONSTRAINT DF_EmergencyCases_Status 
DEFAULT 'Active' FOR Status;

-- Default boolean values
ALTER TABLE Doctors ADD CONSTRAINT DF_Doctors_IsAvailable 
DEFAULT 1 FOR IsAvailable;

ALTER TABLE Patients ADD CONSTRAINT DF_Patients_IsVerified 
DEFAULT 0 FOR IsVerified;
```

## Performance Optimization

### Indexing Strategy
```sql
-- Composite index for common appointment queries
CREATE INDEX IX_Appointments_Doctor_Status_Date 
ON Appointments(DoctorId, Status, ScheduledTime DESC);

-- Index for patient appointment lookups
CREATE INDEX IX_Appointments_Patient_Date 
ON Appointments(PatientId, ScheduledTime DESC);

-- Full-text index for medical search
CREATE FULLTEXT CATALOG MedicalSearchCatalog;
CREATE FULLTEXT INDEX ON Consultations(Diagnosis, Symptoms, TreatmentPlan)
KEY INDEX PK_Consultations
ON MedicalSearchCatalog;

-- Spatial index for location-based emergency queries
CREATE SPATIAL INDEX IX_EmergencyCases_Location 
ON EmergencyCases(LocationGeography)
WITH (BOUNDING_BOX = (31, 34, 33, 36)); -- Palestine bounding box
```

### Query Optimization Examples
```sql
-- Optimized appointment lookup
SELECT a.*, p.FullName AS PatientName, d.FullName AS DoctorName
FROM Appointments a
INNER JOIN Patients p ON a.PatientId = p.Id
INNER JOIN Doctors d ON a.DoctorId = d.Id
WHERE a.DoctorId = @DoctorId
  AND a.Status = 'Confirmed'
  AND a.ScheduledTime >= GETDATE()
ORDER BY a.ScheduledTime
OFFSET @PageSize * (@PageNumber - 1) ROWS
FETCH NEXT @PageSize ROWS ONLY;

-- Emergency cases within radius
DECLARE @CurrentLat DECIMAL(9,6) = 31.9474;
DECLARE @CurrentLon DECIMAL(9,6) = 35.2272;
DECLARE @RadiusKm INT = 10;

SELECT ec.*, p.FullName, p.EmergencyContactPhone
FROM EmergencyCases ec
INNER JOIN Patients p ON ec.PatientId = p.Id
WHERE ec.Status = 'Active'
  AND ec.Priority IN ('Critical', 'High')
  AND (6371 * ACOS(
    COS(RADIANS(@CurrentLat)) * COS(RADIANS(LocationLatitude)) * 
    COS(RADIANS(LocationLongitude) - RADIANS(@CurrentLon)) + 
    SIN(RADIANS(@CurrentLat)) * SIN(RADIANS(LocationLatitude))
  )) <= @RadiusKm
ORDER BY ec.Priority DESC, ec.CreatedAt DESC;
```

## Backup & Recovery

### Automated Backup Strategy
```sql
-- Full backup daily at 2 AM
EXEC sp_add_schedule
    @schedule_name = N'DailyFullBackup',
    @freq_type = 4, -- Daily
    @freq_interval = 1,
    @active_start_time = 20000; -- 2:00 AM
    
EXEC sp_add_jobstep
    @job_name = N'DatabaseBackup',
    @step_name = N'FullBackup',
    @subsystem = N'TSQL',
    @command = N'BACKUP DATABASE HealthAidDB 
                 TO DISK = ''D:\Backups\HealthAidDB_Full_$(ESCAPE_NONE(DATE)).bak''
                 WITH COMPRESSION, CHECKSUM, STATS = 10';

-- Transaction log backup every 30 minutes
EXEC sp_add_schedule
    @schedule_name = N'LogBackup30Min',
    @freq_type = 4,
    @freq_interval = 1,
    @freq_subday_type = 4, -- Minutes
    @freq_subday_interval = 30,
    @active_start_time = 0,
    @active_end_time = 235959;
```

### Point-in-Time Recovery
```sql
-- Restore to specific point in time
RESTORE DATABASE HealthAidDB
FROM DISK = 'D:\Backups\HealthAidDB_Full_20251210.bak'
WITH NORECOVERY, REPLACE;

RESTORE LOG HealthAidDB
FROM DISK = 'D:\Backups\HealthAidDB_Log_20251210_1430.trn'
WITH RECOVERY, STOPAT = '2025-12-10 14:45:00';
```

## Data Security

### Column Encryption
```sql
-- Create master key
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'StrongMasterKeyPassword123!';

-- Create certificate
CREATE CERTIFICATE HealthAidCert
WITH SUBJECT = 'HealthAid Data Encryption Certificate';

-- Create symmetric key
CREATE SYMMETRIC KEY HealthAidSymmetricKey
WITH ALGORITHM = AES_256
ENCRYPTION BY CERTIFICATE HealthAidCert;

-- Encrypt sensitive columns
ALTER TABLE Patients
ADD EncryptedMedicalHistory VARBINARY(MAX);

-- Encrypt data
OPEN SYMMETRIC KEY HealthAidSymmetricKey
DECRYPTION BY CERTIFICATE HealthAidCert;

UPDATE Patients
SET EncryptedMedicalHistory = ENCRYPTBYKEY(KEY_GUID('HealthAidSymmetricKey'), MedicalHistory);

CLOSE SYMMETRIC KEY HealthAidSymmetricKey;
```

### Row-Level Security
```sql
-- Security predicate function
CREATE FUNCTION dbo.fn_patientSecurityPredicate(@UserId UNIQUEIDENTIFIER)
RETURNS TABLE
WITH SCHEMABINDING
AS
RETURN SELECT 1 AS accessResult
WHERE @UserId = CAST(SESSION_CONTEXT(N'UserId') AS UNIQUEIDENTIFIER)
   OR IS_MEMBER('db_owner') = 1
   OR IS_MEMBER('SystemAdmin') = 1;

-- Security policy
CREATE SECURITY POLICY PatientSecurityPolicy
ADD FILTER PREDICATE dbo.fn_patientSecurityPredicate(UserId)
ON dbo.Patients
WITH (STATE = ON);
```

---
# ⚙️ Setup & Development Guide

## Prerequisites

### Required Software
1. **.NET SDK 8.0** - [Download](https://dotnet.microsoft.com/download/dotnet/8.0)
2. **SQL Server 2022** - [Download Developer Edition](https://www.microsoft.com/sql-server/sql-server-downloads)
3. **Git** - [Download](https://git-scm.com/downloads)
4. **IDE/Editor** (choose one):
   - Visual Studio 2022+ (recommended)
   - Visual Studio Code with C# extension
   - JetBrains Rider

### Optional Tools
1. **SQL Server Management Studio (SSMS)** - For database management
2. **Postman** or **Insomnia** - For API testing
3. **Docker** - For containerized development

## Installation Steps

### 1. Clone the Repository
```bash
git clone https://github.com/Sara-Samara/HealthAidProj.git
cd HealthAidProj
```

### 2. Configure Database Connection

#### Option A: Local SQL Server
1. Open SQL Server Management Studio
2. Create a new database:
```sql
CREATE DATABASE HealthAidDB;
GO

ALTER DATABASE HealthAidDB 
SET RECOVERY SIMPLE;
GO
```

3. Update `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=HealthAidDB;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

#### Option B: Docker SQL Server
```bash
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=YourStrong@Passw0rd" \
   -p 1433:1433 --name healthaid-sql \
   -d mcr.microsoft.com/mssql/server:2022-latest
```

### 3. Restore Dependencies
```bash
dotnet restore
```

### 4. Apply Database Migrations
```bash
# Create initial migration (if not exists)
dotnet ef migrations add InitialCreate -o Data/Migrations

# Apply migrations to database
dotnet ef database update

# Verify migration
dotnet ef migrations list
```

### 5. Run the Application
```bash
# Development mode
dotnet run

# Or specify environment
ASPNETCORE_ENVIRONMENT=Development dotnet run
```

### 6. Verify Installation
1. Open browser to: `https://localhost:7239`
2. Access Swagger UI: `https://localhost:7239/swagger`
3. Test health endpoint: `https://localhost:7239/health`

## Project Structure

```
HealthAidProj/
├── Controllers/          # API endpoints (16 controllers)
│   ├── AppointmentsController.cs
│   ├── ConsultationsController.cs
│   ├── DoctorsController.cs
│   ├── PatientsController.cs
│   ├── EmergencyController.cs
│   ├── NGOsController.cs
│   ├── MedicineRequestsController.cs
│   ├── SponsorshipsController.cs
│   ├── PrescriptionsController.cs
│   ├── MentalSupportSessionsController.cs
│   ├── AnalyticsController.cs
│   ├── UsersController.cs
│   ├── AuthController.cs
│   ├── NotificationsController.cs
│   ├── EquipmentController.cs
│   └── NgoMissionsController.cs
│
├── DTOs/                # Data Transfer Objects
│   ├── Appointments/    # Appointment-related DTOs
│   ├── Patients/        # Patient-related DTOs
│   ├── Doctors/         # Doctor-related DTOs
│   ├── Consultations/   # Consultation-related DTOs
│   ├── Emergency/       # Emergency-related DTOs
│   ├── NGOs/           # NGO-related DTOs
│   ├── MedicineRequests/# Medicine request DTOs
│   ├── Sponsorships/   # Sponsorship DTOs
│   ├── Prescriptions/  # Prescription DTOs
│   ├── MentalSupportSessions/ # Mental health DTOs
│   ├── Analytics/      # Analytics DTOs
│   ├── Auth/          # Authentication DTOs
│   ├── Users/         # User DTOs
│   ├── Notifications/ # Notification DTOs
│   ├── Equipment/     # Equipment DTOs
│   ├── NgoMissions/   # Mission DTOs
│   └── Helpers/       # Shared DTOs and helpers
│
├── Models/             # Entity models (22 models)
│   ├── Appointment.cs
│   ├── Consultation.cs
│   ├── Doctor.cs
│   ├── Patient.cs
│   ├── Emergency/
│   │   ├── EmergencyCase.cs
│   │   └── EmergencyResponder.cs
│   ├── NGO.cs
│   ├── Equipment.cs
│   ├── MedicineRequest.cs
│   ├── MentalSupportSession.cs
│   ├── Sponsorship.cs
│   ├── Prescription.cs
│   ├── User.cs
│   ├── Notification.cs
│   ├── NgoMission.cs
│   └── Analytics/
│       └── UserActivity.cs
│
├── Services/           # Business logic layer
│   ├── Interfaces/     # Service contracts
│   │   ├── IAppointmentService.cs
│   │   ├── IConsultationService.cs
│   │   ├── IDoctorService.cs
│   │   ├── IPatientService.cs
│   │   ├── IEmergencyService.cs
│   │   ├── INGOService.cs
│   │   ├── IMedicineRequestService.cs
│   │   ├── ISponsorshipService.cs
│   │   ├── IPrescriptionService.cs
│   │   ├── IMentalSupportService.cs
│   │   ├── IAnalyticsService.cs
│   │   ├── IUserService.cs
│   │   ├── IAuthService.cs
│   │   ├── INotificationService.cs
│   │   ├── IEquipmentService.cs
│   │   └── INgoMissionService.cs
│   │
│   └── Implementations/ # Service implementations
│       ├── AppointmentService.cs
│       ├── ConsultationService.cs
│       ├── DoctorService.cs
│       ├── PatientService.cs
│       ├── EmergencyService.cs
│       ├── NGOService.cs
│       ├── MedicineRequestService.cs
│       ├── SponsorshipService.cs
│       ├── PrescriptionService.cs
│       ├── MentalSupportService.cs
│       ├── AnalyticsService.cs
│       ├── UserService.cs
│       ├── AuthService.cs
│       ├── NotificationService.cs
│       ├── EquipmentService.cs
│       └── NgoMissionService.cs
│
├── Data/               # Data access layer
│   ├── Repositories/   # Repository implementations
│   ├── Migrations/     # Entity Framework migrations
│   └── ApplicationDbContext.cs
│
├── Helpers/            # Utilities and helpers
│   ├── ApiResponse.cs
│   ├── PagedResult.cs
│   ├── JwtHelper.cs
│   ├── PasswordHasher.cs
│   └── ValidationHelper.cs
│
├── Properties/         # Project properties
│   └── launchSettings.json
│
├── Program.cs          # Application entry point
├── appsettings.json    # Configuration
├── HealthAidAPI.csproj # Project file
└── README.md           # Project readme
```

## Configuration Files

### appsettings.json
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Warning"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=HealthAidDB;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Key": "YourSuperSecretKeyHere-Minimum32CharactersLong",
    "Issuer": "HealthAidAPI",
    "Audience": "HealthAidUsers",
    "ExpiryInMinutes": 60,
    "RefreshTokenExpiryInDays": 7
  },
  "Cors": {
    "AllowedOrigins": ["http://localhost:3000", "https://healthaid.pro"]
  },
  "Email": {
    "SmtpServer": "smtp.gmail.com",
    "SmtpPort": 587,
    "SenderEmail": "noreply@healthaid.pro",
    "SenderName": "HealthAid Pro"
  },
  "ExternalApis": {
    "DrugSearch": {
      "BaseUrl": "https://api.fda.gov/drug",
      "ApiKey": "your-api-key-here"
    }
  }
}
```

### appsettings.Development.json
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.AspNetCore": "Information",
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=HealthAidDB_Dev;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Key": "DevelopmentKey-ChangeThisInProduction-32Chars",
    "Issuer": "HealthAidAPI-Dev",
    "Audience": "HealthAidUsers-Dev",
    "ExpiryInMinutes": 120,
    "RefreshTokenExpiryInDays": 30
  },
  "SeedData": {
    "SeedAdminUser": true,
    "SeedTestDoctors": 5,
    "SeedTestPatients": 20,
    "SeedTestNGOs": 3
  }
}
```

## Development Workflow

### 1. Creating a New Feature
```bash
# Create feature branch
git checkout -b feature/new-medicine-feature

# Make changes and commit
git add .
git commit -m "Add new medicine search functionality"

# Push to remote
git push origin feature/new-medicine-feature

# Create pull request when ready
```

### 2. Adding a New API Endpoint
1. **Create DTOs** in `DTOs/` folder
2. **Add service method** in appropriate service interface and implementation
3. **Create controller action** in relevant controller
4. **Update Swagger documentation** (auto-generated from XML comments)
5. **Write tests** in `Tests/` folder

### 3. Database Changes
```bash
# After modifying entity models
dotnet ef migrations add AddNewMedicineProperties -o Data/Migrations

# Review generated migration
dotnet ef migrations script --idempotent

# Apply to database
dotnet ef database update

# Rollback if needed
dotnet ef database update PreviousMigrationName
```

## Running Tests

### Unit Tests
```bash
# Run all unit tests
dotnet test

# Run specific test project
dotnet test HealthAidAPI.Tests.Unit

# Run with coverage
dotnet test --collect:"XPlat Code Coverage"

# Run specific test class
dotnet test --filter "FullyQualifiedName~HealthAidAPI.Tests.Unit.Services.AppointmentServiceTests"
```

### Integration Tests
```bash
# Requires test database
dotnet test HealthAidAPI.Tests.Integration

# With specific environment
ASPNETCORE_ENVIRONMENT=Test dotnet test
```

### API Tests (Postman)
1. Import Postman collection from `docs/postman/`
2. Set environment variables:
   - `baseUrl`: `https://localhost:7239`
   - `token`: (JWT token from login)
3. Run collection tests

## Debugging

### Common Issues & Solutions

#### 1. Database Connection Issues
```bash
# Check SQL Server is running
sqlcmd -S localhost -U sa -P YourPassword -Q "SELECT @@VERSION"

# Test connection string
sqlcmd -S localhost -d HealthAidDB -U sa -P YourPassword -Q "SELECT 1"

# Reset migrations if corrupted
dotnet ef database drop --force
dotnet ef migrations remove
dotnet ef migrations add InitialCreate
dotnet ef database update
```

#### 2. JWT Authentication Issues
```csharp
// Verify JWT configuration
var key = Encoding.UTF8.GetBytes(configuration["Jwt:Key"]);
// Key must be at least 256 bits (32 characters)
```

#### 3. CORS Issues
```csharp
// In Program.cs
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowSpecificOrigins",
        policy =>
        {
            policy.WithOrigins("http://localhost:3000", "https://healthaid.pro")
                  .AllowAnyHeader()
                  .AllowAnyMethod()
                  .AllowCredentials();
        });
});
```

### Logging Configuration
```csharp
// Configure Serilog for structured logging
builder.Host.UseSerilog((context, configuration) => 
    configuration.ReadFrom.Configuration(context.Configuration)
        .Enrich.FromLogContext()
        .WriteTo.Console()
        .WriteTo.File("logs/healthaid-.txt", 
            rollingInterval: RollingInterval.Day,
            retainedFileCountLimit: 30)
        .WriteTo.Seq("http://localhost:5341"));
```

## Database Seeding

### Initial Data Seed
```csharp
public static class DataSeeder
{
    public static void Seed(IApplicationBuilder app)
    {
        using var scope = app.ApplicationServices.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
        
        // Seed roles
        if (!context.Roles.Any())
        {
            context.Roles.AddRange(
                new Role { Name = "Patient", Description = "Healthcare recipient" },
                new Role { Name = "Doctor", Description = "Healthcare provider" },
                new Role { Name = "NGOAdmin", Description = "NGO administrator" },
                new Role { Name = "Donor", Description = "Treatment sponsor" },
                new Role { Name = "SystemAdmin", Description = "Platform administrator" }
            );
            context.SaveChanges();
        }
        
        // Seed admin user
        if (!context.Users.Any(u => u.Email == "admin@healthaid.pro"))
        {
            var adminUser = new User
            {
                Email = "admin@healthaid.pro",
                PasswordHash = PasswordHasher.HashPassword("Admin@123"),
                FullName = "System Administrator",
                Role = "SystemAdmin",
                IsActive = true,
                IsEmailVerified = true
            };
            context.Users.Add(adminUser);
            context.SaveChanges();
        }
        
        // Seed test data in development
        if (Environment.IsDevelopment())
        {
            SeedTestData(context);
        }
    }
    
    private static void SeedTestData(ApplicationDbContext context)
    {
        // Add test doctors, patients, NGOs, etc.
    }
}
```

## Environment Configuration

### Development
```bash
# Set environment variables
export ASPNETCORE_ENVIRONMENT=Development
export DB_CONNECTION_STRING="Server=localhost;Database=HealthAidDB_Dev;Trusted_Connection=True;"
export JWT_KEY="DevelopmentKeyHere"

# Run with development settings
dotnet run --environment Development
```

### Production
```bash
# Use production appsettings
ASPNETCORE_ENVIRONMENT=Production dotnet run

# Or publish and run
dotnet publish -c Release -o ./publish
cd ./publish
./HealthAidAPI
```

## Monitoring & Diagnostics

### Health Checks
```csharp
// Configure health checks
builder.Services.AddHealthChecks()
    .AddSqlServer(connectionString, name: "Database")
    .AddDbContextCheck<ApplicationDbContext>(name: "DbContext")
    .AddUrlGroup(new Uri("https://api.fda.gov/drug"), name: "DrugAPI");

// Map health endpoints
app.MapHealthChecks("/health");
app.MapHealthChecks("/health/details", new HealthCheckOptions
{
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});
```

### Application Insights
```csharp
// Add telemetry
builder.Services.AddApplicationInsightsTelemetry(options =>
{
    options.ConnectionString = builder.Configuration["APPLICATIONINSIGHTS_CONNECTION_STRING"];
    options.EnableAdaptiveSampling = false;
});

// Custom telemetry
var telemetryClient = new TelemetryClient();
telemetryClient.TrackEvent("AppointmentCreated", new Dictionary<string, string>
{
    {"patientId", appointment.PatientId.ToString()},
    {"doctorId", appointment.DoctorId.ToString()}
});
```

## Docker Development

### Docker Compose Setup
```yaml
version: '3.8'
services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      ACCEPT_EULA: "Y"
      SA_PASSWORD: "YourStrong@Passw0rd"
    ports:
      - "1433:1433"
    volumes:
      - sqlserver-data:/var/opt/mssql
      
  api:
    build: .
    environment:
      ConnectionStrings__DefaultConnection: "Server=sqlserver;Database=HealthAidDB;User=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;"
      ASPNETCORE_ENVIRONMENT: "Development"
    ports:
      - "8080:80"
    depends_on:
      - sqlserver
      
  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
      
volumes:
  sqlserver-data:
```

### Dockerfile
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["HealthAidAPI.csproj", "."]
RUN dotnet restore "HealthAidAPI.csproj"
COPY . .
RUN dotnet build "HealthAidAPI.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "HealthAidAPI.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "HealthAidAPI.dll"]
```

## Useful Commands Cheatsheet

```bash
# Development
dotnet run                            # Run application
dotnet watch run                      # Run with hot reload
dotnet restore                        # Restore packages

# Database
dotnet ef migrations add <name>       # Create migration
dotnet ef database update             # Apply migrations
dotnet ef migrations remove           # Remove last migration
dotnet ef migrations list             # List migrations

# Testing
dotnet test                          # Run all tests
dotnet test --filter "Category=Unit" # Run unit tests only
dotnet test --logger "trx"           # Generate test results file

# Publishing
dotnet publish -c Release -o ./dist  # Publish for production
dotnet clean                         # Clean build artifacts

# Debugging
dotnet run --environment Development # Run with dev settings
dotnet user-secrets list             # List user secrets
dotnet ef database drop --force      # Force drop database
```

---
# 🧪 Testing Strategy

## Testing Overview

HealthAid Pro employs a **comprehensive testing strategy** to ensure reliability, security, and correctness of the healthcare platform. The testing pyramid includes unit tests, integration tests, and API tests.

## Test Architecture

```
Tests/
├── UnitTests/           # Fast, isolated tests
│   ├── Services/       # Business logic tests
│   ├── Helpers/        # Utility tests
│   └── Validators/     # Validation logic tests
│
├── IntegrationTests/    # Database and external integration tests
│   ├── Repositories/   # Data access tests
│   ├── Controllers/    # API endpoint tests
│   └── ExternalApis/   # External API integration tests
│
└── APITests/           # End-to-end API tests
    ├── Postman/        # Postman collections
    └── LoadTests/      # Performance and load tests
```

## Unit Testing

### Test Setup
```csharp
// Example: AppointmentServiceTests.cs
public class AppointmentServiceTests
{
    private readonly Mock<IAppointmentRepository> _mockRepository;
    private readonly Mock<INotificationService> _mockNotificationService;
    private readonly Mock<ILogger<AppointmentService>> _mockLogger;
    private readonly AppointmentService _service;

    public AppointmentServiceTests()
    {
        _mockRepository = new Mock<IAppointmentRepository>();
        _mockNotificationService = new Mock<INotificationService>();
        _mockLogger = new Mock<ILogger<AppointmentService>>();
        
        _service = new AppointmentService(
            _mockRepository.Object,
            _mockNotificationService.Object,
            _mockLogger.Object);
    }
}
```

### Business Logic Tests
```csharp
[Fact]
public async Task CreateAppointment_ValidData_ReturnsAppointment()
{
    // Arrange
    var dto = new CreateAppointmentDto
    {
        PatientId = Guid.NewGuid(),
        DoctorId = Guid.NewGuid(),
        ScheduledTime = DateTime.UtcNow.AddDays(1),
        Reason = "Regular checkup",
        ConsultationMode = "Video"
    };
    
    var expectedAppointment = new Appointment
    {
        Id = Guid.NewGuid(),
        PatientId = dto.PatientId,
        DoctorId = dto.DoctorId,
        ScheduledTime = dto.ScheduledTime,
        Status = "Pending"
    };
    
    _mockRepository.Setup(r => r.AddAsync(It.IsAny<Appointment>()))
                   .ReturnsAsync(expectedAppointment);
    
    // Act
    var result = await _service.CreateAppointmentAsync(dto);
    
    // Assert
    Assert.NotNull(result);
    Assert.Equal(dto.PatientId, result.PatientId);
    Assert.Equal(dto.DoctorId, result.DoctorId);
    Assert.Equal("Pending", result.Status);
    _mockNotificationService.Verify(
        n => n.SendAppointmentConfirmationAsync(It.IsAny<Guid>()), 
        Times.Once);
}

[Fact]
public async Task CreateAppointment_PastDate_ThrowsException()
{
    // Arrange
    var dto = new CreateAppointmentDto
    {
        PatientId = Guid.NewGuid(),
        DoctorId = Guid.NewGuid(),
        ScheduledTime = DateTime.UtcNow.AddDays(-1), // Past date
        Reason = "Regular checkup",
        ConsultationMode = "Video"
    };
    
    // Act & Assert
    await Assert.ThrowsAsync<ValidationException>(
        () => _service.CreateAppointmentAsync(dto));
}
```

### Validation Tests
```csharp
[Theory]
[InlineData("", false)] // Empty email
[InlineData("invalid-email", false)] // Invalid format
[InlineData("user@example", false)] // Missing domain
[InlineData("user@example.com", true)] // Valid
[InlineData("user.name@subdomain.example.co.uk", true)] // Complex valid
public void EmailValidator_ValidatesCorrectly(string email, bool expectedIsValid)
{
    // Arrange
    var validator = new EmailValidator();
    
    // Act
    var result = validator.IsValid(email);
    
    // Assert
    Assert.Equal(expectedIsValid, result);
}
```

## Integration Testing

### Test Database Setup
```csharp
public class DatabaseFixture : IDisposable
{
    public ApplicationDbContext Context { get; private set; }
    
    public DatabaseFixture()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseSqlServer("Server=(localdb)\\mssqllocaldb;Database=HealthAidTestDB;Trusted_Connection=True;TrustServerCertificate=True;")
            .Options;
            
        Context = new ApplicationDbContext(options);
        Context.Database.EnsureCreated();
        SeedTestData();
    }
    
    private void SeedTestData()
    {
        // Add test users, patients, doctors, etc.
        if (!Context.Users.Any())
        {
            Context.Users.Add(new User
            {
                Id = Guid.NewGuid(),
                Email = "test@example.com",
                PasswordHash = "hashed_password",
                FullName = "Test User",
                Role = "Patient",
                IsActive = true
            });
            Context.SaveChanges();
        }
    }
    
    public void Dispose()
    {
        Context.Database.EnsureDeleted();
        Context.Dispose();
    }
}

[CollectionDefinition("DatabaseCollection")]
public class DatabaseCollection : ICollectionFixture<DatabaseFixture>
{
    // This class has no code, used only for collection definition
}
```

### Repository Tests
```csharp
[Collection("DatabaseCollection")]
public class AppointmentRepositoryTests
{
    private readonly ApplicationDbContext _context;
    
    public AppointmentRepositoryTests(DatabaseFixture fixture)
    {
        _context = fixture.Context;
    }
    
    [Fact]
    public async Task GetAppointmentsByDoctor_ReturnsCorrectAppointments()
    {
        // Arrange
        var doctorId = Guid.NewGuid();
        var patientId = Guid.NewGuid();
        
        // Add test data
        _context.Appointments.AddRange(
            new Appointment { Id = Guid.NewGuid(), DoctorId = doctorId, PatientId = patientId, ScheduledTime = DateTime.UtcNow.AddDays(1) },
            new Appointment { Id = Guid.NewGuid(), DoctorId = doctorId, PatientId = patientId, ScheduledTime = DateTime.UtcNow.AddDays(2) },
            new Appointment { Id = Guid.NewGuid(), DoctorId = Guid.NewGuid(), PatientId = patientId, ScheduledTime = DateTime.UtcNow.AddDays(1) } // Different doctor
        );
        await _context.SaveChangesAsync();
        
        var repository = new AppointmentRepository(_context);
        
        // Act
        var appointments = await repository.GetByDoctorAsync(doctorId);
        
        // Assert
        Assert.Equal(2, appointments.Count());
        Assert.All(appointments, a => Assert.Equal(doctorId, a.DoctorId));
    }
}
```

### Controller Integration Tests
```csharp
public class AppointmentsControllerTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;
    
    public AppointmentsControllerTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureTestServices(services =>
            {
                // Replace services with test versions
                services.AddScoped<IAppointmentService, TestAppointmentService>();
            });
        });
        
        _client = _factory.CreateClient();
    }
    
    [Fact]
    public async Task GetAppointments_ReturnsSuccess()
    {
        // Arrange
        var token = await GetTestToken();
        _client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token);
        
        // Act
        var response = await _client.GetAsync("/api/appointments");
        
        // Assert
        response.EnsureSuccessStatusCode();
        var appointments = await response.Content.ReadFromJsonAsync<PagedResult<AppointmentDto>>();
        Assert.NotNull(appointments);
        Assert.True(appointments.Items.Any());
    }
    
    private async Task<string> GetTestToken()
    {
        // Helper to get JWT token for authenticated tests
        var loginDto = new { email = "test@example.com", password = "Test@123" };
        var response = await _client.PostAsJsonAsync("/api/auth/login", loginDto);
        var authResult = await response.Content.ReadFromJsonAsync<AuthResponseDto>();
        return authResult.Token;
    }
}
```

## API Testing

### Postman Collection Structure
```
HealthAid API Tests/
├── Authentication/
│   ├── Login - Success.postman_test
│   ├── Login - Invalid Credentials.postman_test
│   └── Refresh Token.postman_test
│
├── Appointments/
│   ├── Create Appointment.postman_test
│   ├── Get Appointments.postman_test
│   ├── Update Appointment.postman_test
│   └── Cancel Appointment.postman_test
│
├── Patients/
│   ├── Create Patient.postman_test
│   ├── Get Patient Profile.postman_test
│   └── Update Medical History.postman_test
│
├── Emergency/
│   ├── Create Emergency Alert.postman_test
│   ├── Assign Responder.postman_test
│   └── Resolve Emergency.postman_test
│
└── Test Suites/
    ├── Smoke Tests.postman_test
    ├── Regression Tests.postman_test
    └── Performance Tests.postman_test
```

### Example Postman Test
```javascript
// Tests for POST /api/appointments
pm.test("Status code is 201 Created", function () {
    pm.response.to.have.status(201);
});

pm.test("Response has appointment data", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.data).to.have.property('id');
    pm.expect(jsonData.data).to.have.property('scheduledTime');
    pm.expect(jsonData.data.status).to.equal('Pending');
});

pm.test("Response has success message", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.isSuccess).to.be.true;
    pm.expect(jsonData.message).to.include('created');
});

// Set variable for use in other tests
var appointmentId = pm.response.json().data.id;
pm.environment.set("appointmentId", appointmentId);
```

### Newman CLI Tests
```bash
# Run Postman collection via Newman
newman run HealthAidAPI.postman_collection.json \
  --environment HealthAid-Local.postman_environment.json \
  --reporters cli,json,html \
  --reporter-json-export newman-report.json \
  --reporter-html-export newman-report.html

# Run with data file for multiple test cases
newman run Tests.postman_collection.json \
  --iteration-data test-data.csv \
  --environment $ENVIRONMENT
```

## Security Testing

### Authentication Tests
```csharp
[Fact]
public async Task AccessProtectedEndpoint_WithoutToken_ReturnsUnauthorized()
{
    // Arrange
    var client = _factory.CreateClient();
    
    // Act - No Authorization header
    var response = await client.GetAsync("/api/appointments");
    
    // Assert
    Assert.Equal(HttpStatusCode.Unauthorized, response.StatusCode);
}

[Fact]
public async Task AccessAdminEndpoint_AsPatient_ReturnsForbidden()
{
    // Arrange
    var token = await GetPatientToken(); // Patient role token
    var client = _factory.CreateClient();
    client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token);
    
    // Act - Try to access admin-only endpoint
    var response = await client.GetAsync("/api/analytics/dashboard");
    
    // Assert
    Assert.Equal(HttpStatusCode.Forbidden, response.StatusCode);
}
```

### Input Validation Tests
```csharp
[Theory]
[InlineData("")] // Empty
[InlineData("short")] // Too short
[InlineData("nouppercase123!")] // No uppercase
[InlineData("NOLOWERCASE123!")] // No lowercase
[InlineData("NoNumber!")] // No number
[InlineData("NoSpecial123")] // No special character
[InlineData("Valid@Pass123")] // Valid
public void PasswordValidator_ValidatesCorrectly(string password)
{
    // Arrange
    var validator = new PasswordValidator();
    
    // Act
    var result = validator.Validate(password);
    
    // Assert
    var expectedValid = password == "Valid@Pass123";
    Assert.Equal(expectedValid, result.IsValid);
    
    if (!expectedValid)
    {
        Assert.NotEmpty(result.Errors);
    }
}
```

## Performance Testing

### Load Tests with k6
```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate } from 'k6/metrics';

const errorRate = new Rate('errors');

export const options = {
  stages: [
    { duration: '2m', target: 100 },  // Ramp up to 100 users
    { duration: '5m', target: 100 },  // Stay at 100 users
    { duration: '2m', target: 300 },  // Ramp up to 300 users
    { duration: '5m', target: 300 },  // Stay at 300 users
    { duration: '2m', target: 0 },    // Ramp down to 0
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests under 500ms
    errors: ['rate<0.01'], // Less than 1% errors
  },
};

const BASE_URL = 'https://localhost:7239';
let authToken = '';

export function setup() {
  // Login once to get token
  const loginRes = http.post(`${BASE_URL}/api/auth/login`, {
    email: 'loadtest@example.com',
    password: 'LoadTest@123',
  });
  
  authToken = loginRes.json('data.token');
  return { token: authToken };
}

export default function (data) {
  const params = {
    headers: {
      'Authorization': `Bearer ${data.token}`,
      'Content-Type': 'application/json',
    },
  };
  
  // Test appointment creation
  const appointmentPayload = JSON.stringify({
    patientId: 'test-patient-id',
    doctorId: 'test-doctor-id',
    scheduledTime: new Date(Date.now() + 86400000).toISOString(),
    reason: 'Load test appointment',
    consultationMode: 'Video',
  });
  
  const createRes = http.post(`${BASE_URL}/api/appointments`, appointmentPayload, params);
  
  // Test getting appointments
  const getRes = http.get(`${BASE_URL}/api/appointments`, params);
  
  // Verify responses
  const checks = check(null, {
    'create appointment status 201': (r) => createRes.status === 201,
    'get appointments status 200': (r) => getRes.status === 200,
    'response time < 500ms': (r) => createRes.timings.duration < 500,
  });
  
  errorRate.add(!checks);
  
  sleep(1); // Think time between requests
}
```

### Running Load Tests
```bash
# Install k6
brew install k6  # macOS
choco install k6 # Windows

# Run load test
k6 run load-test.js

# Run with more verbose output
k6 run --out json=test_results.json load-test.js

# Run cloud test
k6 cloud load-test.js
```

## Test Coverage

### Coverage Configuration
```xml
<!-- Directory.Build.props -->
<Project>
  <PropertyGroup>
    <CollectCoverage>true</CollectCoverage>
    <CoverletOutputFormat>cobertura,json</CoverletOutputFormat>
    <CoverletOutput>./TestResults/coverage/</CoverletOutput>
    <ExcludeByFile>**/Migrations/*.cs,**/Program.cs</ExcludeByFile>
    <Exclude>[*.Tests]*,[xunit.*]*</Exclude>
    <Include>[HealthAidAPI]*</Include>
  </PropertyGroup>
</Project>
```

### Running with Coverage
```bash
# Run tests with coverage
dotnet test --collect:"XPlat Code Coverage"

# Generate HTML report
reportgenerator -reports:./TestResults/**/coverage.cobertura.xml \
                -targetdir:./TestResults/CoverageReport \
                -reporttypes:Html

# Open report (macOS)
open ./TestResults/CoverageReport/index.html

# Open report (Windows)
start ./TestResults/CoverageReport/index.html
```

## Continuous Integration

### GitHub Actions Workflow
```yaml
name: Test and Build
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      mssql:
        image: mcr.microsoft.com/mssql/server:2022-latest
        env:
          ACCEPT_EULA: Y
          SA_PASSWORD: YourStrong@Passw0rd
        options: >-
          --health-cmd "/opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P YourStrong@Passw0rd -Q 'SELECT 1'"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 1433:1433
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: 8.0.x
    
    - name: Restore dependencies
      run: dotnet restore
    
    - name: Run unit tests
      run: dotnet test --filter "Category=Unit" --logger trx --results-directory TestResults/Unit
    
    - name: Run integration tests
      run: |
        export DB_CONNECTION_STRING="Server=localhost;Database=HealthAidTestDB;User=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;"
        dotnet test --filter "Category=Integration" --logger trx --results-directory TestResults/Integration
    
    - name: Upload test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: test-results
        path: TestResults/
    
    - name: Generate coverage report
      run: |
        dotnet test --collect:"XPlat Code Coverage"
        reportgenerator -reports:**/coverage.cobertura.xml -targetdir:./CoverageReport
    
    - name: Upload coverage report
      uses: actions/upload-artifact@v3
      with:
        name: coverage-report
        path: CoverageReport/
```

## Test Data Management

### Test Data Factory
```csharp
public static class TestDataFactory
{
    public static CreateAppointmentDto CreateValidAppointmentDto()
    {
        return new CreateAppointmentDto
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.NewGuid(),
            ScheduledTime = DateTime.UtcNow.AddDays(1).AddHours(2),
            Reason = "Test consultation",
            ConsultationMode = "Video"
        };
    }
    
    public static CreatePatientDto CreateValidPatientDto()
    {
        return new CreatePatientDto
        {
            UserId = Guid.NewGuid(),
            FullName = "Test Patient",
            DateOfBirth = new DateTime(1990, 1, 1),
            Gender = "Male",
            BloodType = "O+",
            Allergies = new List<string> { "Penicillin" },
            ChronicConditions = new List<string> { "Hypertension" }
        };
    }
    
    public static EmergencyAlertDto CreateEmergencyAlertDto()
    {
        return new EmergencyAlertDto
        {
            PatientId = Guid.NewGuid(),
            EmergencyType = "Cardiac",
            Priority = "High",
            Location = new LocationDto
            {
                Latitude = 31.9474,
                Longitude = 35.2272,
                Address = "Test Location"
            },
            Symptoms = "Chest pain, dizziness"
        };
    }
}
```

## Mocking External Services

### External API Mock
```csharp
public class MockDrugSearchService : IDrugSearchService
{
    private readonly Dictionary<string, DrugInfoDto> _mockData = new()
    {
        ["aspirin"] = new DrugInfoDto
        {
            Name = "Aspirin",
            GenericName = "Acetylsalicylic Acid",
            Uses = new[] { "Pain relief", "Fever reduction", "Anti-inflammatory" },
            SideEffects = new[] { "Stomach irritation", "Bleeding risk" },
            Precautions = "Not for children under 16"
        },
        ["insulin"] = new DrugInfoDto
        {
            Name = "Insulin",
            GenericName = "Human Insulin",
            Uses = new[] { "Diabetes management" },
            SideEffects = new[] { "Hypoglycemia", "Weight gain" },
            Precautions = "Monitor blood sugar regularly"
        }
    };
    
    public async Task<DrugInfoDto> SearchDrugAsync(string drugName)
    {
        await Task.Delay(100); // Simulate API delay
        
        if (_mockData.TryGetValue(drugName.ToLower(), out var drugInfo))
        {
            return drugInfo;
        }
        
        throw new NotFoundException($"Drug '{drugName}' not found");
    }
}
```

## Test Reporting

### Test Results Dashboard
```csharp
// Custom test reporter
public class HealthAidTestReporter : ITestReporter
{
    public void GenerateReport(TestExecutionResult results)
    {
        Console.WriteLine("=== HealthAid Pro Test Report ===");
        Console.WriteLine($"Total Tests: {results.TotalTests}");
        Console.WriteLine($"Passed: {results.PassedTests}");
        Console.WriteLine($"Failed: {results.FailedTests}");
        Console.WriteLine($"Skipped: {results.SkippedTests}");
        Console.WriteLine($"Duration: {results.Duration.TotalSeconds}s");
        Console.WriteLine($"Success Rate: {results.SuccessRate:P}");
        
        if (results.FailedTests > 0)
        {
            Console.WriteLine("\n=== Failed Tests ===");
            foreach (var failure in results.Failures)
            {
                Console.WriteLine($"- {failure.TestName}");
                Console.WriteLine($"  Error: {failure.ErrorMessage}");
                if (!string.IsNullOrEmpty(failure.StackTrace))
                {
                    Console.WriteLine($"  Stack: {failure.StackTrace.Split('\n')[0]}");
                }
            }
        }
        
        // Generate HTML report
        GenerateHtmlReport(results);
    }
    
    private void GenerateHtmlReport(TestExecutionResult results)
    {
        var html = $@"
        <!DOCTYPE html>
        <html>
        <head>
            <title>HealthAid Pro Test Report</title>
            <style>
                body {{ font-family: Arial, sans-serif; margin: 40px; }}
                .summary {{ background: #f5f5f5; padding: 20px; border-radius: 5px; }}
                .passed {{ color: green; }}
                .failed {{ color: red; }}
                .skipped {{ color: orange; }}
                table {{ border-collapse: collapse; width: 100%; margin-top: 20px; }}
                th, td {{ border: 1px solid #ddd; padding: 8px; text-align: left; }}
                th {{ background-color: #4CAF50; color: white; }}
                tr:nth-child(even) {{ background-color: #f2f2f2; }}
            </style>
        </head>
        <body>
            <h1>HealthAid Pro Test Report</h1>
            <div class='summary'>
                <h2>Summary</h2>
                <p>Total Tests: <strong>{results.TotalTests}</strong></p>
                <p class='passed'>Passed: <strong>{results.PassedTests}</strong></p>
                <p class='failed'>Failed: <strong>{results.FailedTests}</strong></p>
                <p class='skipped'>Skipped: <strong>{results.SkippedTests}</strong></p>
                <p>Success Rate: <strong>{results.SuccessRate:P}</strong></p>
                <p>Duration: <strong>{results.Duration.TotalSeconds}s</strong></p>
            </div>
        </body>
        </html>";
        
        File.WriteAllText("TestResults/report.html", html);
    }
}
```

## Testing Best Practices

### 1. **AAA Pattern** (Arrange, Act, Assert)
Always structure tests clearly:
```csharp
[Fact]
public void Test_AAA_Pattern_Example()
{
    // Arrange - Setup test data and dependencies
    var input = 5;
    var expected = 10;
    
    // Act - Execute the code being tested
    var result = input * 2;
    
    // Assert - Verify the results
    Assert.Equal(expected, result);
}
```

### 2. **Test Naming Convention**
Use descriptive names:
```csharp
// Good
public async Task CreateAppointment_WithPastDate_ThrowsValidationException()

// Better
public async Task AppointmentService_CreateAppointment_WhenScheduledTimeIsInPast_ThrowsValidationException()
```

### 3. **One Assert Per Test** (when possible)
```csharp
// Instead of multiple asserts in one test
[Fact]
public void TestMultipleThings_Bad()
{
    var result = service.DoSomething();
    Assert.NotNull(result);
    Assert.Equal("Expected", result.Property1);
    Assert.True(result.Property2);
    Assert.False(result.Property3);
}

// Create separate tests
[Fact] public void DoSomething_ReturnsNotNull() { ... }
[Fact] public void DoSomething_SetsProperty1() { ... }
[Fact] public void DoSomething_SetsProperty2() { ... }
```

### 4. **Use Theory for Multiple Test Cases**
```csharp
[Theory]
[InlineData("patient@example.com", true)]
[InlineData("doctor@hospital.com", true)]
[InlineData("invalid-email", false)]
[InlineData("", false)]
[InlineData(null, false)]
public void EmailValidator_ValidatesVariousInputs(string email, bool expectedValid)
{
    var isValid = validator.IsValid(email);
    Assert.Equal(expectedValid, isValid);
}
```

### 5. **Clean Up Test Data**
```csharp
public class DatabaseTests : IDisposable
{
    private readonly ApplicationDbContext _context;
    
    public DatabaseTests()
    {
        // Setup
        _context = CreateTestContext();
    }
    
    public void Dispose()
    {
        // Cleanup
        _context.Database.EnsureDeleted();
        _context.Dispose();
    }
    
    [Fact]
    public void TestSomething()
    {
        // Test code
    }
}
```

---
# 🚀 Deployment Guide

## Deployment Overview

HealthAid Pro supports multiple deployment strategies suitable for different environments. This guide covers deployment to Azure, Docker containers, and traditional IIS hosting.

## Prerequisites

### Common Requirements
1. **Production Database**: SQL Server 2019+ (Azure SQL Database recommended)
2. **.NET Runtime**: 8.0 ASP.NET Core Runtime
3. **SSL Certificate**: For HTTPS endpoints
4. **Domain Name**: For production access (e.g., api.healthaid.pro)
5. **Monitoring**: Application Insights or similar

### Environment Variables
```bash
# Required Environment Variables
ASPNETCORE_ENVIRONMENT=Production
ConnectionStrings__DefaultConnection=<sql-connection-string>
Jwt__Key=<32-character-secret-key>
Jwt__Issuer=HealthAidAPI
Jwt__Audience=HealthAidUsers
Cors__AllowedOrigins=https://healthaid.pro,https://admin.healthaid.pro

# Optional
APPLICATIONINSIGHTS_CONNECTION_STRING=<app-insights-connection>
Email__SmtpServer=smtp.sendgrid.net
Email__SmtpPort=587
Email__SenderEmail=noreply@healthaid.pro
Email__ApiKey=<sendgrid-api-key>
```

## Deployment Options

### Option 1: Azure App Service (Recommended)

#### 1.1 Create Azure Resources
```bash
# Create Resource Group
az group create --name healthaid-rg --location eastus

# Create App Service Plan
az appservice plan create \
  --name healthaid-plan \
  --resource-group healthaid