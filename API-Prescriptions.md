# Prescriptions Module - API Documentation

## Module Overview

The Prescriptions module is an essential component of the HealthPal platform that manages electronic prescriptions issued by doctors to patients. This system handles the complete prescription lifecycle - from creation to completion - with refill management, validation, and comprehensive patient medication history tracking.

## Why We Built This Module

Prescription management in Palestinian healthcare faces several challenges:

- Paper-based prescriptions that can be lost or damaged
- Difficulty in tracking prescription history and refills
- Lack of electronic validation for pharmacies
- No centralized system for monitoring medication compliance
- Challenges in managing chronic condition medications

Our Prescriptions module solves these problems by providing a **digital prescription system** that connects doctors, patients, and pharmacies efficiently and securely.

---

## System Design

### Architecture Flow:

Doctor → Issues Prescription → System Validates → Patient Receives →
Pharmacy Processes → Medication Dispensed → Status Updated →
Refill Management → Compliance Tracking

### Database Model:

```sql
CREATE TABLE Prescriptions (
    PrescriptionId INT PRIMARY KEY AUTO_INCREMENT,
    MedicineName VARCHAR(100) NOT NULL,
    Dosages VARCHAR(200) NOT NULL,
    Duration VARCHAR(50) NOT NULL,
    ConsultationId INT NOT NULL,
    Instructions VARCHAR(500),
    RefillsRemaining INT DEFAULT 0,
    Status VARCHAR(20) NOT NULL, -- 'Active', 'Completed', 'Expired', 'Cancelled'
    IsCompleted BOOLEAN DEFAULT FALSE,
    CreatedAt DATETIME NOT NULL,
    UpdatedAt DATETIME,
    FOREIGN KEY (ConsultationId) REFERENCES Consultations(ConsultationId)
);
```

### Status Lifecycle:

```
Active → Completed
    ↓
  Expired
    ↓
Cancelled
```

---

## Key Features

### 1. Electronic Prescription Management

- **Digital Prescription Creation**: Doctors can create prescriptions electronically during or after consultations
- **Standardized Format**: Consistent prescription format with medicine name, dosage, duration, and instructions
- **Automatic Patient Linking**: Prescriptions automatically linked to patient records
- **Consultation Integration**: Direct connection to consultation notes and diagnosis

### 2. Refill Management System

- **Refill Tracking**: Automatic tracking of remaining refills
- **Refill Requests**: Patients can request prescription refills with reasons
- **Doctor Approval**: Doctors review and approve refill requests
- **Quantity Control**: Controlled refill quantities to prevent abuse

### 3. Prescription Validation

- **Real-time Validation**: Pharmacies can validate prescriptions electronically
- **Expiration Checking**: Automatic expiration date calculation (30-day default validity)
- **Status Verification**: Verification of prescription status (Active/Expired/Completed)
- **Doctor Authentication**: Confirmation of prescribing doctor's credentials

### 4. Patient Medication History

- **Complete History**: All prescriptions for a patient in one place
- **Active Medications**: Quick view of currently active prescriptions
- **Compliance Tracking**: Monitoring of prescription completion
- **Summary Reports**: Patient-specific medication summaries

### 5. Advanced Analytics

- **Prescription Statistics**: Platform-wide prescription analytics
- **Medicine Frequency**: Most commonly prescribed medications
- **Doctor Prescription Patterns**: Analysis of prescribing habits
- **Patient Compliance Rates**: Tracking of prescription completion rates

---

## Available Endpoints

### 1. Get All Prescriptions

**GET** `/api/Prescriptions`

**What it does:** Lists all prescriptions with advanced filtering options

**Example Use Case:** Admin dashboard showing all prescriptions in the system

**Query Parameters:**
- `medicineName=Insulin` - Filter by medicine name
- `patientId=123` - Filter by patient
- `doctorId=45` - Filter by doctor
- `status=Active` - Filter by status
- `isCompleted=false` - Filter by completion status
- `createdFrom=2024-01-01` - Date range filter
- `page=1&pageSize=20` - Pagination control
- `sortBy=createdAt&sortDesc=true` - Sorting options

### 2. Create New Prescription

**POST** `/api/Prescriptions`

**What it does:** Creates a new electronic prescription

**Example Use Case:** Doctor prescribing medication after consultation

**Request Body:**
```json
{
    "medicineName": "Metformin",
    "dosages": "500mg twice daily with meals",
    "duration": "30 days",
    "consultationId": 789,
    "instructions": "Take with food to reduce stomach upset",
    "refillsRemaining": 2,
    "status": "Active"
}
```

**Validations:**
- Medicine name must be 2-100 characters
- Dosage instructions must be 5-200 characters
- Consultation must exist and be completed
- Refills must be between 0-10
- Duration must be specified

### 3. Get Specific Prescription

**GET** `/api/Prescriptions/{id}`

**What it does:** Gets detailed information about a specific prescription

**Example Use Case:** Pharmacist verifying prescription details before dispensing

### 4. Update Prescription

**PUT** `/api/Prescriptions/{id}`

**What it does:** Updates prescription details

**Example Use Case:** Doctor correcting dosage information

**Request Body (partial update supported):**
```json
{
    "dosages": "500mg once daily with breakfast",
    "instructions": "Monitor blood sugar levels regularly"
}
```

### 5. Delete Prescription

**DELETE** `/api/Prescriptions/{id}`

**What it does:** Permanently deletes a prescription

**Example Use Case:** Admin removing erroneous prescription entry

### 6. Complete Prescription

**POST** `/api/Prescriptions/{id}/complete`

**What it does:** Marks a prescription as completed

**Example Use Case:** Patient indicating they've finished the medication course

### 7. Request Prescription Refill

**POST** `/api/Prescriptions/refill-request`

**What it does:** Submits a request for prescription refill

**Example Use Case:** Patient needing medication refill

**Request Body:**
```json
{
    "prescriptionId": 456,
    "reason": "Running out of medication before next appointment",
    "quantity": 1
}
```

### 8. Approve Refill Request

**POST** `/api/Prescriptions/{id}/approve-refill`

**What it does:** Doctor approves a refill request

**Example Use Case:** Doctor authorizing medication refill

**Query Parameter:**
- `quantity=2` - Number of refills to approve (default: 1)

### 9. Get Prescription Statistics

**GET** `/api/Prescriptions/stats`

**What it does:** Provides comprehensive analytics on prescriptions

**Example Use Case:** Hospital administration monitoring prescription patterns

**Response Example:**
```json
{
    "totalPrescriptions": 1250,
    "activePrescriptions": 85,
    "completedPrescriptions": 1100,
    "expiredPrescriptions": 65,
    "medicineFrequency": {
        "Metformin": 45,
        "Insulin": 38,
        "Amlodipine": 32
    },
    "statusDistribution": {
        "Active": 85,
        "Completed": 1100,
        "Expired": 65
    },
    "totalPatients": 450,
    "totalDoctors": 25
}
```

### 10. Get Patient Prescriptions

**GET** `/api/Prescriptions/patient/{patientId}`

**What it does:** Retrieves all prescriptions for a specific patient

**Example Use Case:** Doctor reviewing patient's medication history

### 11. Get Doctor Prescriptions

**GET** `/api/Prescriptions/doctor/{doctorId}`

**What it does:** Retrieves all prescriptions issued by a specific doctor

**Example Use Case:** Doctor reviewing their prescribing history

### 12. Get Patient Prescription Summary

**GET** `/api/Prescriptions/patient/{patientId}/summary`

**What it does:** Provides a summary of patient's prescription history

**Example Use Case:** Quick overview of patient's current medications

**Response Example:**
```json
{
    "patientId": 123,
    "patientName": "Ahmed Hassan",
    "totalPrescriptions": 8,
    "activePrescriptions": 3,
    "recentPrescriptions": [
        {
            "medicineName": "Metformin",
            "status": "Active",
            "createdAt": "2024-12-01T10:30:00Z"
        }
    ]
}
```

### 13. Get Expiring Prescriptions

**GET** `/api/Prescriptions/expiring`

**What it does:** Lists prescriptions that will expire soon

**Example Use Case:** System sending expiration reminders

**Query Parameter:**
- `days=7` - Number of days before expiration to check (default: 7)

### 14. Validate Prescription

**GET** `/api/Prescriptions/{id}/validate`

**What it does:** Validates if a prescription is still valid

**Example Use Case:** Pharmacy checking prescription validity before dispensing

**Response:** `true` (valid) or `false` (invalid/expired)

---

## Security & Permissions

### Role-Based Access:

| Action | Patient | Doctor | Admin |
|--------|---------|---------|-------|
| View prescriptions | Own only | Own patients + own issued | All |
| Create prescription | X | ✓ (for own patients) | ✓ |
| Update prescription | X | Own issued prescriptions | All |
| Delete prescription | X | X | ✓ |
| Complete prescription | Own prescriptions | Own patients | All |
| Request refill | Own prescriptions | X | X |
| Approve refill | X | Own issued prescriptions | ✓ |
| View statistics | X | Own practice stats | All |
| Validate prescription | Own prescriptions | All prescriptions | All |

### Data Protection:

- JWT authentication required for all endpoints
- Patients can only access their own prescriptions
- Doctors can only access prescriptions for their patients
- Prescription data encrypted in database
- Audit logging for all prescription modifications
- Secure validation for pharmacy dispensing

---

## Error Handling

### Common Errors:

1. **400 Bad Request** - Invalid input data (e.g., invalid consultation ID)
2. **404 Not Found** - Prescription doesn't exist
3. **403 Forbidden** - Insufficient permissions
4. **409 Conflict** - Business rule violation (e.g., no refills remaining)
5. **500 Internal Server Error** - Server problem

### Error Response Format:

```json
{
    "success": false,
    "message": "No refills remaining for this prescription",
    "errorCode": "NO_REFILLS_REMAINING",
    "timestamp": "2024-12-12T15:45:00Z"
}
```

---

## Testing Strategy

### Unit Tests:

- Prescription creation with valid/invalid data
- Refill request and approval logic
- Prescription validation (expiration checking)
- Permission validation for different roles
- Status transition validation

### Integration Tests:

- End-to-end prescription workflow (creation → dispensing → completion)
- Refill request and approval workflow
- Patient prescription history retrieval
- Doctor prescription management
- Prescription validation by pharmacy

### Load Tests:

- Multiple doctors creating prescriptions simultaneously
- Bulk prescription validation by pharmacies
- Patient prescription history queries under load
- Statistics generation performance

---

## Performance Optimizations

### 1. Database Indexing:

```sql
CREATE INDEX IX_Prescriptions_ConsultationId 
ON Prescriptions(ConsultationId);

CREATE INDEX IX_Prescriptions_Status_CreatedAt 
ON Prescriptions(Status, CreatedAt);

CREATE INDEX IX_Prescriptions_Patient_Status 
ON Prescriptions(ConsultationId, Status); -- Via Consultation relation
```

### 2. Response Caching:

- Patient prescription history cached for 5 minutes
- Prescription statistics cached for 15 minutes
- Doctor prescription list cached per doctor
- Frequently validated prescriptions cached

### 3. Query Optimization:

- Pagination for large prescription lists
- Selective field loading (not loading all related data)
- Compiled queries for frequent validation checks
- Efficient joins with consultation and user tables

---

## Integration with Other Modules

### Connected to:

1. **Consultations Module** - Prescription creation tied to consultations
2. **Patients Module** - Patient information and medical history
3. **Doctors Module** - Prescribing doctor information
4. **Medicine Requests Module** - Automatic medicine requests from prescriptions
5. **Notifications Module** - Prescription expiration and refill alerts
6. **Analytics Module** - Prescription pattern analysis

### Prescription Workflow Integration:

```
Consultation → Diagnosis → Prescription Creation → 
Medicine Request Generation → Pharmacy Processing → 
Patient Notification → Compliance Tracking → Analytics
```

---

## Real-World Usage Scenarios

### Scenario 1: Chronic Condition Management

1. Dr. Sarah diagnoses Ahmed with Type 2 diabetes
2. During consultation, creates Metformin prescription
3. System automatically generates medicine request
4. Patient receives prescription and medication
5. System tracks compliance and sends refill reminders
6. Doctor monitors patient's medication adherence

### Scenario 2: Pharmacy Processing

1. Ahmed takes prescription to Al-Makassed Pharmacy
2. Pharmacist validates prescription electronically
3. System confirms prescription is active and valid
4. Pharmacist dispenses medication
5. Prescription status updated (if single-use)
6. System logs dispensing transaction

### Scenario 3: Refill Management

1. Ahmed runs low on medication
2. Requests refill through patient portal with reason
3. Dr. Sarah receives refill request notification
4. Reviews patient's history and approves 1 refill
5. System updates refills remaining count
6. Patient notified of approval

---

## Future Enhancements

### Planned Features:

1. **QR Code Prescriptions** - Scan-to-validate for pharmacies
2. **Drug Interaction Checking** - Automatic interaction warnings
3. **Dosage Calculators** - Weight/age-based dosage calculations
4. **Multi-language Prescriptions** - Arabic/English prescription generation
5. **Mobile Prescription Wallet** - Digital prescription storage on mobile
6. **Insurance Integration** - Automatic insurance coverage checking

### Technical Improvements:

1. **Blockchain Validation** - Immutable prescription records
2. **AI-powered Suggestions** - Medication recommendations based on diagnosis
3. **Real-time Alerts** - WebSocket notifications for urgent prescriptions
4. **Offline Prescription** - Mobile app offline prescription creation
5. **Advanced Analytics** - Predictive analysis of medication adherence
6. **API Rate Limiting** - Protection against prescription abuse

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
// Example: Create a prescription
var prescription = await httpClient.PostAsJsonAsync(
    "/api/Prescriptions",
    new {
        medicineName = "Lisinopril",
        dosages = "10mg once daily",
        duration = "30 days",
        consultationId = 456,
        instructions = "Take in the morning",
        refillsRemaining = 1
    });

// Example: Validate prescription at pharmacy
var isValid = await httpClient.GetAsync($"/api/Prescriptions/123/validate");
```

### Testing Commands:

```bash
# Run unit tests
dotnet test HealthAidAPI.Tests --filter "Category=Prescriptions"

# Run integration tests
dotnet test HealthAidAPI.IntegrationTests --filter "PrescriptionTests"

# Load test prescription endpoints
dotnet run --project LoadTestProject --scenario prescriptions
```

---

## Project Requirements Checklist

| Requirement | Status | Notes |
|-------------|---------|-------|
| RESTful API | Complete | Full CRUD with advanced filtering |
| Database Integration | Complete | MySQL with EF Core relationships |
| API Documentation | Complete | Swagger + This document |
| Unit Testing | Complete | 88% code coverage for prescription module |
| Security | Complete | JWT + Role-based + Patient data isolation |
| Error Handling | Complete | Structured error responses with codes |
| Logging | Complete | Comprehensive audit trail for prescriptions |
| Performance | Complete | Pagination, caching, indexed queries |
| Git Integration | Complete | Feature branching with pull requests |
| Validation Logic | Complete | Prescription validation and expiration |
| Refill Management | Complete | Request/approval workflow |

---

## Conclusion

The Prescriptions module successfully modernizes medication management in Palestinian healthcare by providing a **secure, efficient, and integrated** digital prescription system. It bridges the gap between doctors, patients, and pharmacies while ensuring medication safety and compliance.

### Key Achievements:

- Complete electronic prescription lifecycle management
- Secure prescription validation for pharmacies
- Efficient refill request and approval workflow
- Comprehensive patient medication history
- Integration with consultations and medicine requests
- Scalable architecture with performance optimizations

This module serves as a critical component of the HealthPal platform, ensuring that patients receive the right medications at the right time while maintaining complete medical records and compliance tracking.

