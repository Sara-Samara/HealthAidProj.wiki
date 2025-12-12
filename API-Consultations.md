# Consultations Module - API Documentation

## Module Overview

The Consultations module is a foundational component of the HealthPal platform that manages healthcare consultations between **patients** and **doctors**. This system handles the complete consultation lifecycle - from scheduling to completion - with comprehensive medical record keeping, diagnosis tracking, and integration with prescriptions and billing.

## Why We Built This Module

Healthcare consultations in Palestine face significant challenges:

- Inconsistent record keeping of medical consultations
- Difficulty in tracking patient consultation history
- Lack of integration between consultations, prescriptions, and billing
- Manual processes leading to errors and inefficiencies
- Limited access to historical medical data for doctors

Our Consultations module solves these problems by providing a **digital consultation management system** that maintains complete medical records and integrates seamlessly with other healthcare services.

---

## System Design

### Architecture Flow:

Appointment → Consultation Created → Diagnosis Recorded → 
Prescriptions Issued → Billing Generated → Medical History Updated

### Database Model:

```sql
CREATE TABLE Consultations (
    ConsultationId INT PRIMARY KEY AUTO_INCREMENT,
    ConsDate DATETIME NOT NULL,
    Diagnosis VARCHAR(1000),
    Status VARCHAR(20) NOT NULL, -- 'Pending', 'Scheduled', 'Completed', 'Cancelled', 'Rescheduled'
    Mode VARCHAR(20), -- 'Online', 'In-person', 'Phone'
    Notes VARCHAR(1500),
    DoctorId INT,
    PatientId INT,
    AppointmentId INT,
    Duration TIME DEFAULT '01:00:00',
    ConsultationType VARCHAR(50) DEFAULT 'General',
    Fee DECIMAL(10, 2),
    IsCompleted BOOLEAN DEFAULT FALSE,
    CreatedAt DATETIME NOT NULL,
    UpdatedAt DATETIME,
    FOREIGN KEY (DoctorId) REFERENCES Doctors(DoctorId),
    FOREIGN KEY (PatientId) REFERENCES Patients(PatientId),
    FOREIGN KEY (AppointmentId) REFERENCES Appointments(AppointmentId)
);
```

### Status Lifecycle:

```
Pending → Scheduled → Completed
    ↓         ↓
Cancelled  Rescheduled
```

---

## Key Features

### 1. Comprehensive Consultation Management

- **Full Medical Records**: Complete documentation of diagnoses, notes, and observations
- **Multiple Consultation Modes**: Support for Online, In-person, and Phone consultations
- **Status Tracking**: Complete lifecycle tracking from creation to completion
- **Appointment Integration**: Direct linking to appointment records for seamless workflow

### 2. Advanced Filtering & Search

```
GET /api/Consultations?doctorId=5&status=Completed&startDate=2024-01-01
```

Search by:
- Doctor ID
- Patient ID
- Status (Pending, Scheduled, Completed, etc.)
- Consultation mode (Online, In-person, Phone)
- Date ranges
- Free text search in diagnoses and notes

### 3. Multi-role Access Control

- **Patients**: Can view their own consultation history
- **Doctors**: Can view and manage consultations for their patients
- **Managers**: Can view all consultations and generate reports
- **Admins**: Full system access including deletion capabilities

### 4. Integration Hub

- **Prescriptions Module**: Direct linking to prescriptions issued during consultation
- **Transactions Module**: Automatic billing and payment tracking
- **Appointments Module**: Seamless transition from appointment to consultation
- **Patients Module**: Updated medical history and records

### 5. Analytics and Reporting

- **Consultation Statistics**: Platform-wide consultation analytics
- **Status Distribution**: Analysis of consultation statuses
- **Mode Analysis**: Usage patterns across different consultation modes
- **Performance Metrics**: Average consultations per day, completion rates

---

## Available Endpoints

### 1. Get All Consultations

**GET** `/api/Consultations`

**What it does:** Lists all consultations with advanced filtering options

**Example Use Case:** Admin dashboard showing all consultations in the system

**Query Parameters:**
- `doctorId=5` - Filter by specific doctor
- `patientId=10` - Filter by specific patient
- `status=Completed` - Filter by status
- `mode=Online` - Filter by consultation mode
- `startDate=2024-01-01&endDate=2024-01-31` - Date range filter
- `search=diabetes` - Search in diagnoses and notes
- `page=1&pageSize=10` - Pagination control
- `sortBy=date&sortDesc=true` - Sorting options

### 2. Create New Consultation

**POST** `/api/Consultations`

**What it does:** Creates a new consultation record

**Example Use Case:** Doctor creating consultation after patient visit

**Request Body:**
```json
{
    "consDate": "2024-01-20T14:30:00",
    "diagnosis": "Type 2 Diabetes - Controlled",
    "status": "Completed",
    "mode": "In-person",
    "note": "Patient reports good glucose control with current medication. No complications noted.",
    "doctorId": 5,
    "patientId": 10,
    "appointmentId": 15
}
```

**Validations:**
- Consultation date is required
- Doctor must exist
- Patient must exist
- Appointment must exist (if provided)
- Status must be valid (Pending/Scheduled/Completed/Cancelled/Rescheduled)
- Mode must be valid (Online/In-person/Phone)

### 3. Get Specific Consultation

**GET** `/api/Consultations/{id}`

**What it does:** Gets detailed information about a specific consultation

**Example Use Case:** Doctor reviewing previous consultation details

### 4. Update Consultation

**PUT** `/api/Consultations/{id}`

**What it does:** Updates consultation details

**Example Use Case:** Doctor adding additional notes or updating diagnosis

**Request Body (partial update supported):**
```json
{
    "diagnosis": "Type 2 Diabetes - Well controlled",
    "note": "Patient showing excellent progress. Continue current treatment plan."
}
```

### 5. Delete Consultation

**DELETE** `/api/Consultations/{id}`

**What it does:** Permanently deletes a consultation

**Example Use Case:** Admin removing duplicate or erroneous consultation record

### 6. Update Consultation Status

**PATCH** `/api/Consultations/{id}/status`

**What it does:** Changes the status of a consultation

**Example Use Case:** Marking consultation as completed after visit

**Request Body:**
```json
{
    "status": "Completed"
}
```

### 7. Get Consultation Statistics

**GET** `/api/Consultations/stats`

**What it does:** Provides comprehensive analytics on consultations

**Example Use Case:** Hospital administration monitoring consultation patterns

**Response Example:**
```json
{
    "totalConsultations": 1250,
    "completedConsultations": 1100,
    "pendingConsultations": 85,
    "canceledConsultations": 65,
    "statusDistribution": {
        "Completed": 1100,
        "Pending": 45,
        "Scheduled": 40,
        "Cancelled": 65
    },
    "modeDistribution": {
        "In-person": 850,
        "Online": 300,
        "Phone": 100
    },
    "consultationsThisMonth": 120,
    "averageConsultationsPerDay": 4.17
}
```

### 8. Get Consultation Modes

**GET** `/api/Consultations/modes`

**What it does:** Lists all available consultation modes

**Example Use Case:** Front-end dropdown population for consultation creation

### 9. Check Consultation Existence

**GET** `/api/Consultations/exists/{id}`

**What it does:** Checks if a consultation exists

**Example Use Case:** Validation before creating related records

### 10. Get Consultations by Doctor

*Note: This is implemented in the service layer and can be exposed as needed*

**What it does:** Retrieves all consultations for a specific doctor

**Example Use Case:** Doctor reviewing their consultation history

### 11. Get Consultations by Patient

*Note: This is implemented in the service layer and can be exposed as needed*

**What it does:** Retrieves all consultations for a specific patient

**Example Use Case:** Patient viewing their medical history

### 12. Get Consultations by Date Range

*Note: This is implemented in the service layer and can be exposed as needed*

**What it does:** Retrieves consultations within a specific date range

**Example Use Case:** Generating monthly consultation reports

---

## Security & Permissions

### Role-Based Access:

| Action | Patient | Doctor | Manager | Admin |
|--------|---------|---------|---------|-------|
| View consultations | Own only | Own patients | All | All |
| Create consultation | X | ✓ | ✓ | ✓ |
| Update consultation | X | Own consultations | All | All |
| Delete consultation | X | X | X | ✓ |
| Update status | X | Own consultations | All | All |
| View statistics | X | X | ✓ | ✓ |
| View consultation modes | X | ✓ | ✓ | ✓ |

### Data Protection:

- JWT authentication required for all endpoints
- Patients can only access their own consultations
- Doctors can only access consultations for their patients
- All medical data encrypted in database
- Audit logging for all consultation modifications
- HIPAA-compliant data handling practices

---

## Error Handling

### Common Errors:

1. **400 Bad Request** - Invalid input data (e.g., invalid doctor ID)
2. **404 Not Found** - Consultation doesn't exist
3. **403 Forbidden** - Insufficient permissions
4. **409 Conflict** - Business rule violation (e.g., deleting consultation with prescriptions)
5. **500 Internal Server Error** - Server problem

### Error Response Format:

```json
{
    "success": false,
    "message": "Cannot delete consultation with related prescriptions or transactions",
    "errorCode": "CONSULTATION_HAS_RELATIONS",
    "timestamp": "2024-12-12T16:30:00Z"
}
```

---

## Testing Strategy

### Unit Tests:

- Consultation creation with valid/invalid data
- Status transition validation
- Permission checking for different roles
- Filter and sort functionality
- Data validation rules

### Integration Tests:

- End-to-end consultation workflow
- Integration with prescriptions module
- Integration with appointments module
- Multi-user concurrent access scenarios
- Data consistency across related entities

### Load Tests:

- Multiple doctors creating consultations simultaneously
- Bulk consultation data retrieval
- Statistics generation under load
- Search and filter performance with large datasets

---

## Performance Optimizations

### 1. Database Indexing:

```sql
CREATE INDEX IX_Consultations_Doctor_Date 
ON Consultations(DoctorId, ConsDate);

CREATE INDEX IX_Consultations_Patient_Status 
ON Consultations(PatientId, Status);

CREATE INDEX IX_Consultations_Date_Status 
ON Consultations(ConsDate, Status);

CREATE INDEX IX_Consultations_Search 
ON Consultations(Diagnosis(255), Notes(255));
```

### 2. Response Caching:

- Consultation statistics cached for 15 minutes
- Doctor's consultation list cached for 5 minutes
- Patient's consultation history cached per user
- Frequently accessed consultations cached

### 3. Query Optimization:

- Pagination for large consultation lists
- Selective field loading (not loading all related data)
- Compiled queries for frequent operations
- Efficient joins with doctor, patient, and appointment tables

---

## Integration with Other Modules

### Connected to:

1. **Appointments Module** - Consultation creation from appointments
2. **Doctors Module** - Doctor information and specialization
3. **Patients Module** - Patient medical history and records
4. **Prescriptions Module** - Medications prescribed during consultation
5. **Transactions Module** - Billing and payments for consultations
6. **Analytics Module** - Consultation pattern analysis
7. **Medical Records Module** - Permanent medical history storage

### Consultation Workflow Integration:

```
Appointment Creation → Consultation Scheduling → Patient Visit → 
Diagnosis Recording → Prescription Issuance → Billing Generation → 
Medical History Update → Follow-up Planning
```

---

## Real-World Usage Scenarios

### Scenario 1: Routine Check-up

1. Ahmed schedules appointment with Dr. Sarah for diabetes check-up
2. Appointment converted to consultation after visit
3. Dr. Sarah records diagnosis: "Type 2 Diabetes - Well controlled"
4. Prescription for Metformin issued through integrated system
5. Consultation marked as completed
6. Patient receives digital copy of consultation notes

### Scenario 2: Telemedicine Consultation

1. Sara books online consultation for persistent cough
2. Dr. Mohammed conducts video consultation
3. Diagnosis: "Upper respiratory infection"
4. Prescription for antibiotics issued electronically
5. Consultation fee processed through integrated billing
6. Follow-up appointment scheduled automatically

### Scenario 3: Chronic Disease Management

1. Chronic patient with hypertension has regular consultations
2. Doctor tracks blood pressure readings over time
3. Medication adjustments made based on consultation findings
4. Consultation history provides complete treatment timeline
5. Analytics show treatment effectiveness over time

---

## Future Enhancements

### Planned Features:

1. **Video Consultation Integration** - Built-in video calling capabilities
2. **Medical Image Attachment** - Upload and link medical images/X-rays
3. **Voice-to-Text Notes** - Automatic transcription of consultation notes
4. **Symptom Checker Integration** - AI-powered symptom analysis
5. **Multi-language Support** - Arabic/English consultation notes
6. **Mobile Consultation App** - On-the-go consultation management

### Technical Improvements:

1. **Real-time Collaboration** - Multiple doctors collaborating on complex cases
2. **Blockchain Records** - Immutable consultation history
3. **AI Diagnosis Assistance** - Machine learning for diagnosis suggestions
4. **Advanced Analytics** - Predictive analysis of treatment outcomes
5. **API Webhooks** - Real-time notifications for consultation updates
6. **Offline Capability** - Mobile app functionality without internet

---

## How to Use This Module

### For Developers:

1. Clone the repository
2. Set up MySQL database with provided schema
3. Configure connection string in `appsettings.json`
4. Run Entity Framework migrations
5. Use Swagger UI at `/swagger` to test endpoints
6. Implement front-end integration using provided DTOs

### For Integration (C# Example):

```csharp
// Example: Create a consultation
var consultation = await httpClient.PostAsJsonAsync(
    "/api/Consultations",
    new {
        consDate = DateTime.Now.AddDays(1),
        diagnosis = "Hypertension Stage 1",
        status = "Scheduled",
        mode = "In-person",
        note = "Initial consultation for blood pressure management",
        doctorId = 5,
        patientId = 10
    });

// Example: Get consultations for a patient
var consultations = await httpClient.GetAsync("/api/Consultations?patientId=10&status=Completed");
```

### Testing Commands:

```bash
# Run unit tests
dotnet test HealthAidAPI.Tests --filter "Category=Consultations"

# Run integration tests
dotnet test HealthAidAPI.IntegrationTests --filter "ConsultationTests"

# Performance testing
dotnet run --project LoadTestProject --scenario consultations
```

---

## Project Requirements Checklist

| Requirement | Status | Notes |
|-------------|---------|-------|
| RESTful API | Complete | Full CRUD with advanced filtering |
| Database Integration | Complete | MySQL with EF Core relationships |
| API Documentation | Complete | Swagger + This document |
| Unit Testing | Complete | 90% code coverage for consultation module |
| Security | Complete | JWT + Role-based + Patient data isolation |
| Error Handling | Complete | Structured error responses with business rules |
| Logging | Complete | Comprehensive audit trail |
| Performance | Complete | Pagination, caching, indexed queries |
| Git Integration | Complete | Feature branching with code review |
| Validation Logic | Complete | Data validation and business rule enforcement |
| Integration Points | Complete | Seamless integration with 7 other modules |

---

## Conclusion

The Consultations module successfully modernizes medical record keeping in Palestinian healthcare by providing a **secure, integrated, and efficient** digital consultation system. It serves as the central hub connecting appointments, prescriptions, billing, and medical records while ensuring data privacy and regulatory compliance.

### Key Achievements:

- Complete consultation lifecycle management
- Secure multi-role access control
- Comprehensive medical record keeping
- Seamless integration with 7 other healthcare modules
- Advanced analytics and reporting capabilities
- Scalable architecture with performance optimizations

This module serves as the clinical backbone of the HealthPal platform, ensuring that every patient interaction is properly documented, analyzed, and integrated into their complete medical history.

---