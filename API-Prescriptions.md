# 📋 Prescriptions API Documentation

## Overview
The Prescriptions API provides comprehensive management of medical prescriptions within the HealthAid system. This includes creating, retrieving, updating, and deleting prescriptions, as well as specialized endpoints for refill management, validation, statistics, and patient/doctor-specific queries.

## Base URL
```
https://api.healthaid.com/api/Prescriptions
```

## Authentication
All endpoints require JWT authentication with appropriate role-based authorization:

- **Admin**: Full access to all endpoints
- **Doctor**: Create, update, complete prescriptions, view patient data
- **Patient**: Request refills, view own prescriptions, complete prescriptions
- **Public**: Limited access to prescription validation

## Models

### Prescription Model
```csharp
public class Prescription
{
    public int PrescriptionId { get; set; }
    public string MedicineName { get; set; } = string.Empty;
    public string Dosages { get; set; } = string.Empty;
    public string Duration { get; set; } = string.Empty;
    public int ConsultationId { get; set; }
    public string? Instructions { get; set; }
    public int RefillsRemaining { get; set; } = 0;
    public string Status { get; set; } = "Active"; // Active, Completed, Expired, Cancelled
    public bool IsCompleted { get; set; } = false;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; set; }
    public virtual Consultation Consultation { get; set; } = null!;
}
```

### CreatePrescriptionDto
```json
{
  "medicineName": "Amoxicillin 500mg",
  "dosages": "1 capsule every 8 hours",
  "duration": "7 days",
  "consultationId": 123,
  "instructions": "Take with food, avoid alcohol",
  "refillsRemaining": 2,
  "status": "Active"
}
```

### UpdatePrescriptionDto
```json
{
  "medicineName": "Amoxicillin 500mg Updated",
  "dosages": "1 capsule every 12 hours",
  "duration": "10 days",
  "instructions": "Updated instructions",
  "refillsRemaining": 1,
  "status": "Active",
  "isCompleted": false
}
```

### RefillRequestDto
```json
{
  "prescriptionId": 1,
  "reason": "Medicine finished earlier than expected",
  "quantity": 1
}
```

### PrescriptionFilterDto
```json
{
  "medicineName": "Amoxicillin",
  "consultationId": 123,
  "patientId": 456,
  "doctorId": 789,
  "status": "Active",
  "isCompleted": false,
  "createdFrom": "2024-01-01",
  "createdTo": "2024-12-31",
  "page": 1,
  "pageSize": 20,
  "sortBy": "createdAt",
  "sortDesc": true
}
```

## Endpoints

### 1. Get All Prescriptions
**GET** `/api/Prescriptions`

Retrieves a paginated list of prescriptions with advanced filtering and sorting capabilities.

#### Authorization
- Roles: Admin, Doctor

#### Query Parameters
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| medicineName | string | No | Filter by medicine name | ?medicineName=Amoxicillin |
| consultationId | integer | No | Filter by consultation ID | ?consultationId=123 |
| patientId | integer | No | Filter by patient ID | ?patientId=456 |
| doctorId | integer | No | Filter by doctor ID | ?doctorId=789 |
| status | string | No | Filter by status (Active, Completed, Expired, Cancelled) | ?status=Active |
| isCompleted | boolean | No | Filter by completion status | ?isCompleted=false |
| createdFrom | DateTime | No | Filter from creation date | ?createdFrom=2024-01-01 |
| createdTo | DateTime | No | Filter to creation date | ?createdTo=2024-12-31 |
| page | integer | No | Page number (default: 1) | ?page=2 |
| pageSize | integer | No | Items per page (default: 20) | ?pageSize=50 |
| sortBy | string | No | Sort field (medicinename, patient, doctor, createdat, status) | ?sortBy=createdAt |
| sortDesc | boolean | No | Sort descending (default: false) | ?sortDesc=true |

#### Response
```json
{
  "success": true,
  "message": "Prescriptions retrieved successfully",
  "data": {
    "items": [
      {
        "prescriptionId": 1,
        "medicineName": "Amoxicillin 500mg",
        "dosages": "1 capsule every 8 hours",
        "duration": "7 days",
        "consultationId": 123,
        "consultationNotes": "Patient has bacterial infection",
        "consultationDate": "2024-01-15T10:30:00Z",
        "doctorName": "Dr. Sarah Johnson",
        "patientName": "John Doe",
        "doctorId": 789,
        "patientId": 456,
        "createdAt": "2024-01-15T10:35:00Z",
        "updatedAt": null,
        "status": "Active",
        "instructions": "Take with food, avoid alcohol",
        "refillsRemaining": 2,
        "isCompleted": false
      }
    ],
    "totalCount": 150,
    "page": 1,
    "pageSize": 20,
    "totalPages": 8
  }
}
```

#### HTTP Status Codes
- **200 OK** - Success
- **400 Bad Request** - Invalid parameters
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

### 2. Get Prescription by ID
**GET** `/api/Prescriptions/{id}`

Retrieves a specific prescription by its unique identifier.

#### Authorization
- Public access allowed for validation purposes

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Prescription ID |

#### Response
```json
{
  "success": true,
  "message": "Prescription retrieved successfully",
  "data": {
    "prescriptionId": 1,
    "medicineName": "Amoxicillin 500mg",
    "dosages": "1 capsule every 8 hours",
    "duration": "7 days",
    "consultationId": 123,
    "consultationNotes": "Patient has bacterial infection",
    "consultationDate": "2024-01-15T10:30:00Z",
    "doctorName": "Dr. Sarah Johnson",
    "patientName": "John Doe",
    "doctorId": 789,
    "patientId": 456,
    "createdAt": "2024-01-15T10:35:00Z",
    "updatedAt": null,
    "status": "Active",
    "instructions": "Take with food, avoid alcohol",
    "refillsRemaining": 2,
    "isCompleted": false
  }
}
```

#### Privacy Considerations
- Patient names may be masked for public access
- Full prescription details require authentication
- Sensitive information protected based on role

#### HTTP Status Codes
- **200 OK** - Success
- **404 Not Found** - Prescription not found

---

### 3. Create Prescription
**POST** `/api/Prescriptions`

Creates a new medical prescription.

#### Authorization
- Roles: Admin, Doctor

#### Request Body
```json
{
  "medicineName": "Amoxicillin 500mg",
  "dosages": "1 capsule every 8 hours",
  "duration": "7 days",
  "consultationId": 123,
  "instructions": "Take with food, avoid alcohol",
  "refillsRemaining": 2,
  "status": "Active"
}
```

#### Validation Rules
- `medicineName`: Required, 2-100 characters
- `dosages`: Required, 5-200 characters
- `duration`: Required, 2-50 characters
- `consultationId`: Required, must exist in Consultations table
- `instructions`: Optional, max 500 characters
- `refillsRemaining`: Optional, 0-10 range
- `status`: Optional, defaults to "Active"

#### Response
```json
{
  "success": true,
  "message": "Prescription created successfully",
  "data": {
    "prescriptionId": 156,
    "medicineName": "Amoxicillin 500mg",
    "dosages": "1 capsule every 8 hours",
    "duration": "7 days",
    "consultationId": 123,
    "consultationNotes": "Patient has bacterial infection",
    "consultationDate": "2024-01-15T10:30:00Z",
    "doctorName": "Dr. Sarah Johnson",
    "patientName": "John Doe",
    "doctorId": 789,
    "patientId": 456,
    "createdAt": "2024-01-15T10:40:00Z",
    "updatedAt": null,
    "status": "Active",
    "instructions": "Take with food, avoid alcohol",
    "refillsRemaining": 2,
    "isCompleted": false
  }
}
```

#### Business Logic
1. Validates consultation exists
2. Links prescription to consultation
3. Associates with patient and doctor from consultation
4. Sets default status to "Active"
5. Initializes refills remaining if provided
6. Returns complete prescription with related data

#### HTTP Status Codes
- **201 Created** - Prescription created successfully
- **400 Bad Request** - Invalid data or validation errors
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Consultation not found

---

### 4. Update Prescription
**PUT** `/api/Prescriptions/{id}`

Updates an existing prescription.

#### Authorization
- Roles: Admin, Doctor

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Prescription ID |

#### Request Body
```json
{
  "medicineName": "Amoxicillin 500mg Updated",
  "dosages": "1 capsule every 12 hours",
  "duration": "10 days",
  "instructions": "Updated instructions",
  "refillsRemaining": 1,
  "status": "Active",
  "isCompleted": false
}
```

#### Response
```json
{
  "success": true,
  "message": "Prescription updated successfully",
  "data": {
    "prescriptionId": 1,
    "medicineName": "Amoxicillin 500mg Updated",
    "dosages": "1 capsule every 12 hours",
    "duration": "10 days",
    "consultationId": 123,
    "consultationNotes": "Patient has bacterial infection",
    "consultationDate": "2024-01-15T10:30:00Z",
    "doctorName": "Dr. Sarah Johnson",
    "patientName": "John Doe",
    "doctorId": 789,
    "patientId": 456,
    "createdAt": "2024-01-15T10:35:00Z",
    "updatedAt": "2024-01-16T09:15:00Z",
    "status": "Active",
    "instructions": "Updated instructions",
    "refillsRemaining": 1,
    "isCompleted": false
  }
}
```

#### Partial Update Support
- Only provided fields are updated
- Null values are ignored (not set to null)
- Cannot change consultation ID (creates new prescription instead)
- Updates timestamp automatically

#### HTTP Status Codes
- **200 OK** - Success
- **400 Bad Request** - Invalid data or validation errors
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Prescription not found

---

### 5. Delete Prescription
**DELETE** `/api/Prescriptions/{id}`

Permanently deletes a prescription.

#### Authorization
- Roles: Admin only

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Prescription ID |

#### Response
```json
{
  "success": true,
  "message": "Prescription deleted successfully"
}
```

#### Deletion Logic
1. Hard delete from database (no soft delete)
2. No cascade deletion of related records
3. Audit logging recommended for compliance
4. Consider backup before deletion

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions (Admin only)
- **404 Not Found** - Prescription not found

---

### 6. Complete Prescription
**POST** `/api/Prescriptions/{id}/complete`

Marks a prescription as completed.

#### Authorization
- Roles: Admin, Doctor, Patient (own prescriptions only)

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Prescription ID |

#### Response
```json
{
  "success": true,
  "message": "Prescription completed successfully"
}
```

#### Completion Logic
- Sets status to "Completed"
- Marks IsCompleted as true
- Updates timestamp
- Prevents further refills
- Triggers completion notifications

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Cannot complete other patients' prescriptions
- **404 Not Found** - Prescription not found

---

### 7. Request Prescription Refill
**POST** `/api/Prescriptions/refill-request`

Requests a refill for an existing prescription.

#### Authorization
- Roles: Patient (own prescriptions only)

#### Request Body
```json
{
  "prescriptionId": 1,
  "reason": "Medicine finished earlier than expected due to increased symptoms",
  "quantity": 1
}
```

#### Validation Rules
- `prescriptionId`: Required, must exist
- `reason`: Required, 10-200 characters
- `quantity`: Required, 1-10 range

#### Response
```json
{
  "success": true,
  "message": "Refill request submitted successfully"
}
```

#### Refill Request Logic
1. Validates prescription exists and belongs to patient
2. Checks if refills remaining > 0
3. Creates refill request record
4. Notifies doctor for approval
5. Updates prescription status if needed

#### HTTP Status Codes
- **200 OK** - Success
- **400 Bad Request** - No refills remaining or invalid data
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Cannot request refills for other patients
- **404 Not Found** - Prescription not found

---

### 8. Approve Prescription Refill
**POST** `/api/Prescriptions/{id}/approve-refill`

Approves a prescription refill request.

#### Authorization
- Roles: Admin, Doctor

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Prescription ID |

#### Query Parameters
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| quantity | integer | No | 1 | Number of refills to approve |

#### Response
```json
{
  "success": true,
  "message": "Refill approved successfully. 1 refill(s) granted"
}
```

#### Approval Logic
1. Validates prescription exists
2. Checks available refills
3. Deducts approved quantity from refills remaining
4. Updates prescription status
5. Notifies patient of approval
6. Generates new prescription refill record

#### HTTP Status Codes
- **200 OK** - Success
- **400 Bad Request** - Not enough refills remaining
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Prescription not found

---

### 9. Get Prescription Statistics
**GET** `/api/Prescriptions/stats`

Retrieves comprehensive prescription statistics.

#### Authorization
- Roles: Admin, Doctor

#### Response
```json
{
  "success": true,
  "message": "Prescription statistics retrieved successfully",
  "data": {
    "totalPrescriptions": 1250,
    "activePrescriptions": 450,
    "completedPrescriptions": 700,
    "expiredPrescriptions": 100,
    "medicineFrequency": {
      "Amoxicillin": 150,
      "Ibuprofen": 120,
      "Paracetamol": 100,
      "Lisinopril": 80,
      "Metformin": 75
    },
    "statusDistribution": {
      "Active": 450,
      "Completed": 700,
      "Expired": 100
    },
    "totalPatients": 350,
    "totalDoctors": 45,
    "recentPrescriptions": [
      {
        "prescriptionId": 1249,
        "medicineName": "Amoxicillin 500mg",
        "patientName": "John Doe",
        "doctorName": "Dr. Sarah Johnson",
        "createdAt": "2024-12-11T14:30:00Z",
        "status": "Active"
      }
    ]
  }
}
```

#### Statistics Included
- **Total Prescriptions**: Count of all prescriptions
- **Active Prescriptions**: Currently active prescriptions
- **Completed Prescriptions**: Successfully completed prescriptions
- **Expired Prescriptions**: Prescriptions past validity period
- **Medicine Frequency**: Top 10 most prescribed medicines
- **Status Distribution**: Breakdown by prescription status
- **Total Patients**: Unique patients with prescriptions
- **Total Doctors**: Unique doctors writing prescriptions
- **Recent Prescriptions**: Last 5 prescriptions created

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

### 10. Get Patient Prescriptions
**GET** `/api/Prescriptions/patient/{patientId}`

Retrieves all prescriptions for a specific patient.

#### Authorization
- Roles: Admin, Doctor, Patient (own data only)

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| patientId | integer | Yes | Patient ID |

#### Response
```json
{
  "success": true,
  "message": "Patient prescriptions retrieved successfully",
  "data": [
    {
      "prescriptionId": 1,
      "medicineName": "Amoxicillin 500mg",
      "dosages": "1 capsule every 8 hours",
      "duration": "7 days",
      "consultationId": 123,
      "consultationNotes": "Bacterial infection treatment",
      "consultationDate": "2024-01-15T10:30:00Z",
      "doctorName": "Dr. Sarah Johnson",
      "patientName": "John Doe",
      "doctorId": 789,
      "patientId": 456,
      "createdAt": "2024-01-15T10:35:00Z",
      "updatedAt": null,
      "status": "Active",
      "instructions": "Take with food",
      "refillsRemaining": 2,
      "isCompleted": false
    }
  ]
}
```

#### Patient Access Control
- Patients can only view their own prescriptions
- Doctors can view prescriptions for their patients
- Admins have full access to all patient prescriptions

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Cannot access other patients' prescriptions
- **404 Not Found** - Patient not found

---

### 11. Get Doctor Prescriptions
**GET** `/api/Prescriptions/doctor/{doctorId}`

Retrieves all prescriptions written by a specific doctor.

#### Authorization
- Roles: Admin, Doctor (own prescriptions only)

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| doctorId | integer | Yes | Doctor ID |

#### Response
```json
{
  "success": true,
  "message": "Doctor prescriptions retrieved successfully",
  "data": [
    {
      "prescriptionId": 1,
      "medicineName": "Amoxicillin 500mg",
      "dosages": "1 capsule every 8 hours",
      "duration": "7 days",
      "consultationId": 123,
      "consultationNotes": "Bacterial infection treatment",
      "consultationDate": "2024-01-15T10:30:00Z",
      "doctorName": "Dr. Sarah Johnson",
      "patientName": "John Doe",
      "doctorId": 789,
      "patientId": 456,
      "createdAt": "2024-01-15T10:35:00Z",
      "updatedAt": null,
      "status": "Active",
      "instructions": "Take with food",
      "refillsRemaining": 2,
      "isCompleted": false
    }
  ]
}
```

#### Doctor Access Control
- Doctors can only view their own prescriptions
- Admins have full access to all doctor prescriptions
- Useful for performance tracking and audit

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Cannot access other doctors' prescriptions
- **404 Not Found** - Doctor not found

---

### 12. Get Patient Prescription Summary
**GET** `/api/Prescriptions/patient/{patientId}/summary`

Retrieves a summary of a patient's prescription history.

#### Authorization
- Roles: Admin, Doctor, Patient (own data only)

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| patientId | integer | Yes | Patient ID |

#### Response
```json
{
  "success": true,
  "message": "Patient prescription summary retrieved successfully",
  "data": {
    "patientId": 456,
    "patientName": "John Doe",
    "totalPrescriptions": 12,
    "activePrescriptions": 3,
    "recentPrescriptions": [
      {
        "prescriptionId": 12,
        "medicineName": "Amoxicillin 500mg",
        "dosages": "1 capsule every 8 hours",
        "duration": "7 days",
        "consultationId": 145,
        "consultationNotes": "Follow-up treatment",
        "consultationDate": "2024-12-10T11:00:00Z",
        "doctorName": "Dr. Sarah Johnson",
        "patientName": "John Doe",
        "doctorId": 789,
        "patientId": 456,
        "createdAt": "2024-12-10T11:05:00Z",
        "updatedAt": null,
        "status": "Active",
        "instructions": "Complete full course",
        "refillsRemaining": 0,
        "isCompleted": false
      }
    ]
  }
}
```

#### Summary Features
- **Patient Identification**: Patient name and ID
- **Prescription Counts**: Total and active prescriptions
- **Recent Activity**: Last 5 prescriptions
- **Compliance Metrics**: (Future enhancement)
- **Refill History**: (Future enhancement)

#### HTTP Status Codes
- **200 OK** - Success
- **400 Bad Request** - Patient not found
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Cannot access other patients' summaries

---

### 13. Get Expiring Prescriptions
**GET** `/api/Prescriptions/expiring`

Retrieves prescriptions that are expiring soon.

#### Authorization
- Roles: Admin, Doctor

#### Query Parameters
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| days | integer | No | 7 | Number of days to check for expiration |

#### Response
```json
{
  "success": true,
  "message": "Expiring prescriptions within 7 days retrieved successfully",
  "data": [
    {
      "prescriptionId": 15,
      "medicineName": "Amoxicillin 500mg",
      "dosages": "1 capsule every 8 hours",
      "duration": "7 days",
      "consultationId": 167,
      "consultationNotes": "Respiratory infection",
      "consultationDate": "2024-12-05T09:00:00Z",
      "doctorName": "Dr. Michael Chen",
      "patientName": "Jane Smith",
      "createdAt": "2024-12-05T09:05:00Z",
      "updatedAt": null,
      "status": "Active",
      "instructions": "Take with plenty of water",
      "refillsRemaining": 0,
      "isCompleted": false
    }
  ]
}
```

#### Expiration Logic
- Prescriptions are valid for 30 days from creation
- Only active prescriptions are considered
- Sorted by creation date (oldest first)
- Useful for proactive patient notifications

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

### 14. Validate Prescription
**GET** `/api/Prescriptions/{id}/validate`

Validates if a prescription is still valid and active.

#### Authorization
- Public access allowed (for pharmacy verification)

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Prescription ID |

#### Response
```json
{
  "success": true,
  "message": "Prescription is valid",
  "data": true
}
```
or
```json
{
  "success": true,
  "message": "Prescription is not valid",
  "data": false
}
```

#### Validation Criteria
1. Prescription exists
2. Status is "Active"
3. Created within last 30 days
4. Not marked as completed
5. Auto-updates status to "Expired" if invalid

#### Use Cases
- Pharmacy verification before dispensing
- Patient self-check of prescription validity
- Integration with external systems
- Compliance auditing

#### HTTP Status Codes
- **200 OK** - Success (returns boolean)
- **404 Not Found** - Prescription not found

---

## Data Transfer Objects (DTOs)

### CreatePrescriptionDto
```csharp
public class CreatePrescriptionDto
{
    [Required(ErrorMessage = "Medicine name is required.")]
    [StringLength(100, MinimumLength = 2, ErrorMessage = "Medicine name must be between 2 and 100 characters.")]
    public string MedicineName { get; set; } = string.Empty;

    [Required(ErrorMessage = "Dosage instructions are required.")]
    [StringLength(200, MinimumLength = 5, ErrorMessage = "Dosage instructions must be between 5 and 200 characters.")]
    public string Dosages { get; set; } = string.Empty;

    [Required(ErrorMessage = "Duration is required.")]
    [StringLength(50, MinimumLength = 2, ErrorMessage = "Duration must be between 2 and 50 characters.")]
    public string Duration { get; set; } = string.Empty;

    [Required(ErrorMessage = "Consultation ID is required.")]
    public int ConsultationId { get; set; }

    [StringLength(500, ErrorMessage = "Instructions cannot exceed 500 characters.")]
    public string? Instructions { get; set; }

    [Range(0, 10, ErrorMessage = "Refills must be between 0 and 10.")]
    public int? RefillsRemaining { get; set; } = 0;

    public string Status { get; set; } = "Active";
}
```

### PrescriptionDto
```csharp
public class PrescriptionDto
{
    public int PrescriptionId { get; set; }
    public string MedicineName { get; set; } = string.Empty;
    public string Dosages { get; set; } = string.Empty;
    public string Duration { get; set; } = string.Empty;
    public int ConsultationId { get; set; }
    public string? ConsultationNotes { get; set; }
    public DateTime? ConsultationDate { get; set; }
    public string? DoctorName { get; set; }
    public string? PatientName { get; set; }
    public int? DoctorId { get; set; }
    public int? PatientId { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public string Status { get; set; } = "Active";
    public string? Instructions { get; set; }
    public int? RefillsRemaining { get; set; }
    public bool IsCompleted { get; set; } = false;
}
```

### PrescriptionFilterDto
```csharp
public class PrescriptionFilterDto
{
    public string? MedicineName { get; set; }
    public int? ConsultationId { get; set; }
    public int? PatientId { get; set; }
    public int? DoctorId { get; set; }
    public string? Status { get; set; }
    public bool? IsCompleted { get; set; }
    public DateTime? CreatedFrom { get; set; }
    public DateTime? CreatedTo { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 20;
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = false;
}
```

### UpdatePrescriptionDto
```csharp
public class UpdatePrescriptionDto
{
    [StringLength(100, MinimumLength = 2, ErrorMessage = "Medicine name must be between 2 and 100 characters.")]
    public string? MedicineName { get; set; }

    [StringLength(200, MinimumLength = 5, ErrorMessage = "Dosage instructions must be between 5 and 200 characters.")]
    public string? Dosages { get; set; }

    [StringLength(50, MinimumLength = 2, ErrorMessage = "Duration must be between 2 and 50 characters.")]
    public string? Duration { get; set; }

    [StringLength(500, ErrorMessage = "Instructions cannot exceed 500 characters.")]
    public string? Instructions { get; set; }

    [Range(0, 10, ErrorMessage = "Refills must be between 0 and 10.")]
    public int? RefillsRemaining { get; set; }

    public string? Status { get; set; }
    public bool? IsCompleted { get; set; }
}
```

### RefillRequestDto
```csharp
public class RefillRequestDto
{
    [Required(ErrorMessage = "Prescription ID is required.")]
    public int PrescriptionId { get; set; }

    [Required(ErrorMessage = "Reason for refill is required.")]
    [StringLength(200, MinimumLength = 10, ErrorMessage = "Reason must be between 10 and 200 characters.")]
    public string Reason { get; set; } = string.Empty;

    [Range(1, 10, ErrorMessage = "Refill quantity must be between 1 and 10.")]
    public int Quantity { get; set; } = 1;
}
```

### PrescriptionStatsDto
```csharp
public class PrescriptionStatsDto
{
    public int TotalPrescriptions { get; set; }
    public int ActivePrescriptions { get; set; }
    public int CompletedPrescriptions { get; set; }
    public int ExpiredPrescriptions { get; set; }
    public Dictionary<string, int> MedicineFrequency { get; set; } = new();
    public Dictionary<string, int> StatusDistribution { get; set; } = new();
    public int TotalPatients { get; set; }
    public int TotalDoctors { get; set; }
    public List<RecentPrescriptionDto> RecentPrescriptions { get; set; } = new();
}
```

### RecentPrescriptionDto
```csharp
public class RecentPrescriptionDto
{
    public int PrescriptionId { get; set; }
    public string MedicineName { get; set; } = string.Empty;
    public string PatientName { get; set; } = string.Empty;
    public string DoctorName { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
    public string Status { get; set; } = string.Empty;
}
```

### PatientPrescriptionSummaryDto
```csharp
public class PatientPrescriptionSummaryDto
{
    public int PatientId { get; set; }
    public string PatientName { get; set; } = string.Empty;
    public int TotalPrescriptions { get; set; }
    public int ActivePrescriptions { get; set; }
    public List<PrescriptionDto> RecentPrescriptions { get; set; } = new();
}
```

---

## Service Layer

### IPrescriptionService Interface
```csharp
public interface IPrescriptionService
{
    Task<PagedResult<PrescriptionDto>> GetPrescriptionsAsync(PrescriptionFilterDto filter);
    Task<PrescriptionDto?> GetPrescriptionByIdAsync(int id);
    Task<PrescriptionDto> CreatePrescriptionAsync(CreatePrescriptionDto prescriptionDto);
    Task<PrescriptionDto?> UpdatePrescriptionAsync(int id, UpdatePrescriptionDto prescriptionDto);
    Task<bool> DeletePrescriptionAsync(int id);
    Task<bool> CompletePrescriptionAsync(int id);
    Task<bool> RequestRefillAsync(RefillRequestDto refillRequest);
    Task<bool> ApproveRefillAsync(int prescriptionId, int quantity);
    Task<PrescriptionStatsDto> GetPrescriptionStatsAsync();
    Task<IEnumerable<PrescriptionDto>> GetPatientPrescriptionsAsync(int patientId);
    Task<IEnumerable<PrescriptionDto>> GetDoctorPrescriptionsAsync(int doctorId);
    Task<PatientPrescriptionSummaryDto> GetPatientPrescriptionSummaryAsync(int patientId);
    Task<IEnumerable<PrescriptionDto>> GetExpiringPrescriptionsAsync(int days = 7);
    Task<bool> ValidatePrescriptionAsync(int prescriptionId);
}
```

### Key Service Methods

#### CreatePrescriptionAsync
```csharp
public async Task<PrescriptionDto> CreatePrescriptionAsync(CreatePrescriptionDto prescriptionDto)
{
    // Validate consultation exists
    var consultation = await _context.Consultations
        .Include(c => c.Doctor)
            .ThenInclude(d => d!.User)
        .Include(c => c.Patient)
            .ThenInclude(p => p!.User)
        .FirstOrDefaultAsync(c => c.ConsultationId == prescriptionDto.ConsultationId);

    if (consultation == null)
        throw new ArgumentException($"Consultation with ID {prescriptionDto.ConsultationId} not found");

    var prescription = new Prescription
    {
        MedicineName = prescriptionDto.MedicineName,
        Dosages = prescriptionDto.Dosages,
        Duration = prescriptionDto.Duration,
        ConsultationId = prescriptionDto.ConsultationId,
        Instructions = prescriptionDto.Instructions,
        RefillsRemaining = prescriptionDto.RefillsRemaining ?? 0,
        Status = prescriptionDto.Status,
        IsCompleted = false,
        CreatedAt = DateTime.UtcNow
    };

    _context.Prescriptions.Add(prescription);
    await _context.SaveChangesAsync();

    _logger.LogInformation("Prescription created: {MedicineName} for consultation {ConsultationId}",
        prescriptionDto.MedicineName, prescriptionDto.ConsultationId);

    return await GetPrescriptionByIdAsync(prescription.PrescriptionId) ??
        throw new InvalidOperationException("Failed to retrieve created prescription");
}
```

#### GetPrescriptionStatsAsync
```csharp
public async Task<PrescriptionStatsDto> GetPrescriptionStatsAsync()
{
    var totalPrescriptions = await _context.Prescriptions.CountAsync();
    var activePrescriptions = await _context.Prescriptions.CountAsync(p => p.Status == "Active");
    var completedPrescriptions = await _context.Prescriptions.CountAsync(p => p.Status == "Completed");
    var expiredPrescriptions = await _context.Prescriptions.CountAsync(p => p.Status == "Expired");

    var medicineFrequency = await _context.Prescriptions
        .GroupBy(p => p.MedicineName)
        .Select(g => new { MedicineName = g.Key, Count = g.Count() })
        .OrderByDescending(x => x.Count)
        .Take(10)
        .ToDictionaryAsync(x => x.MedicineName, x => x.Count);

    var statusDistribution = await _context.Prescriptions
        .GroupBy(p => p.Status)
        .Select(g => new { Status = g.Key, Count = g.Count() })
        .ToDictionaryAsync(x => x.Status, x => x.Count);

    var totalPatients = await _context.Prescriptions
        .Select(p => p.Consultation!.PatientId)
        .Distinct()
        .CountAsync();

    var totalDoctors = await _context.Prescriptions
        .Select(p => p.Consultation!.DoctorId)
        .Distinct()
        .CountAsync();

    var recentPrescriptions = await _context.Prescriptions
        .Include(p => p.Consultation)
            .ThenInclude(c => c!.Doctor)
                .ThenInclude(d => d!.User)
        .Include(p => p.Consultation)
            .ThenInclude(c => c!.Patient)
                .ThenInclude(p => p!.User)
        .OrderByDescending(p => p.CreatedAt)
        .Take(5)
        .Select(p => new RecentPrescriptionDto
        {
            PrescriptionId = p.PrescriptionId,
            MedicineName = p.MedicineName,
            PatientName = p.Consultation!.Patient != null && p.Consultation.Patient.User != null ?
                $"{p.Consultation.Patient.User.FirstName} {p.Consultation.Patient.User.LastName}" : "Unknown Patient",
            DoctorName = p.Consultation.Doctor != null && p.Consultation.Doctor.User != null ?
                $"{p.Consultation.Doctor.User.FirstName} {p.Consultation.Doctor.User.LastName}" : "Unknown Doctor",
            CreatedAt = p.CreatedAt,
            Status = p.Status
        })
        .ToListAsync();

    return new PrescriptionStatsDto
    {
        TotalPrescriptions = totalPrescriptions,
        ActivePrescriptions = activePrescriptions,
        CompletedPrescriptions = completedPrescriptions,
        ExpiredPrescriptions = expiredPrescriptions,
        MedicineFrequency = medicineFrequency,
        StatusDistribution = statusDistribution,
        TotalPatients = totalPatients,
        TotalDoctors = totalDoctors,
        RecentPrescriptions = recentPrescriptions
    };
}
```

---

## Architecture Patterns

### Domain-Driven Design
```csharp
public class Prescription : IAggregateRoot
{
    public int PrescriptionId { get; private set; }
    public string MedicineName { get; private set; }
    public string Dosages { get; private set; }
    public string Duration { get; private set; }
    public int RefillsRemaining { get; private set; }
    public string Status { get; private set; }
    public bool IsCompleted { get; private set; }

    public void UpdateMedicine(string medicineName, string dosages, string duration)
    {
        if (string.IsNullOrWhiteSpace(medicineName))
            throw new ArgumentException("Medicine name cannot be empty");

        if (string.IsNullOrWhiteSpace(dosages))
            throw new ArgumentException("Dosages cannot be empty");

        if (string.IsNullOrWhiteSpace(duration))
            throw new ArgumentException("Duration cannot be empty");

        MedicineName = medicineName;
        Dosages = dosages;
        Duration = duration;
        AddDomainEvent(new PrescriptionUpdatedEvent(this));
    }

    public void RequestRefill(string reason)
    {
        if (RefillsRemaining <= 0)
            throw new InvalidOperationException("No refills remaining");

        if (string.IsNullOrWhiteSpace(reason) || reason.Length < 10)
            throw new ArgumentException("Refill reason must be at least 10 characters");

        AddDomainEvent(new RefillRequestedEvent(this, reason));
    }

    public void ApproveRefill(int quantity)
    {
        if (quantity <= 0)
            throw new ArgumentException("Quantity must be positive");

        if (RefillsRemaining < quantity)
            throw new InvalidOperationException($"Not enough refills remaining. Available: {RefillsRemaining}");

        RefillsRemaining -= quantity;
        AddDomainEvent(new RefillApprovedEvent(this, quantity));
    }

    public void CompletePrescription()
    {
        if (IsCompleted)
            throw new InvalidOperationException("Prescription is already completed");

        Status = "Completed";
        IsCompleted = true;
        AddDomainEvent(new PrescriptionCompletedEvent(this));
    }

    public bool IsValid()
    {
        return Status == "Active" && 
               CreatedAt.AddDays(30) >= DateTime.UtcNow && 
               !IsCompleted;
    }
}
```

### CQRS Pattern for Prescription Queries
```csharp
public interface IPrescriptionQueryService
{
    Task<PrescriptionDetailDto> GetPrescriptionDetailAsync(int prescriptionId);
    Task<PagedResult<PrescriptionSearchResultDto>> SearchPrescriptionsAsync(PrescriptionSearchQuery query);
    Task<IEnumerable<PatientPrescriptionHistoryDto>> GetPatientPrescriptionHistoryAsync(int patientId);
    Task<PrescriptionAnalyticsDto> GetPrescriptionAnalyticsAsync(DateTime startDate, DateTime endDate);
}

public interface IPrescriptionCommandService
{
    Task<int> CreatePrescriptionAsync(CreatePrescriptionCommand command);
    Task UpdatePrescriptionAsync(UpdatePrescriptionCommand command);
    Task RequestRefillAsync(RequestRefillCommand command);
    Task ApproveRefillAsync(ApproveRefillCommand command);
    Task DeletePrescriptionAsync(DeletePrescriptionCommand command);
}
```

---

## Security & Privacy

### Prescription Data Protection
```csharp
public class PrescriptionDataProtectionService
{
    private readonly IDataProtector _protector;

    public PrescriptionDataProtectionService(IDataProtectionProvider provider)
    {
        _protector = provider.CreateProtector("PrescriptionData");
    }

    public string ProtectSensitiveInfo(string prescriptionInfo)
    {
        // Encrypt sensitive prescription information
        return _protector.Protect(prescriptionInfo);
    }

    public string UnprotectSensitiveInfo(string protectedInfo)
    {
        // Decrypt for authorized access
        return _protector.Unprotect(protectedInfo);
    }

    public string MaskPrescriptionForPublic(string prescriptionDetails)
    {
        // Mask sensitive details for public viewing
        var masked = prescriptionDetails;
        
        // Mask patient identifying information
        masked = Regex.Replace(masked, @"Patient:\s*\w+\s*\w+", "Patient: [REDACTED]");
        
        // Mask specific medical conditions
        var sensitiveConditions = new[] 
        {
            "HIV", "AIDS", "mental health", "suicide", 
            "addiction", "STD", "cancer", "psychiatric"
        };

        foreach (var condition in sensitiveConditions)
        {
            if (masked.Contains(condition, StringComparison.OrdinalIgnoreCase))
            {
                masked = "[Sensitive medical information - Doctor access required]";
                break;
            }
        }

        return masked;
    }
}
```

### Role-Based Access Control
```csharp
public class PrescriptionAuthorizationHandler : AuthorizationHandler<PrescriptionAccessRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        PrescriptionAccessRequirement requirement)
    {
        var user = context.User;
        var prescriptionId = requirement.PrescriptionId;
        var operation = requirement.Operation;

        // Admin has full access
        if (user.IsInRole("Admin"))
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }

        // Doctor can perform most operations
        if (user.IsInRole("Doctor") && operation != "Delete")
        {
            // Doctors can access prescriptions they created
            var doctorId = user.GetDoctorId();
            var prescriptionDoctorId = GetPrescriptionDoctorId(prescriptionId);

            if (doctorId == prescriptionDoctorId)
            {
                context.Succeed(requirement);
                return Task.CompletedTask;
            }
        }

        // Patient can access own prescriptions for specific operations
        if (user.IsInRole("Patient"))
        {
            var patientId = user.GetPatientId();
            var prescriptionPatientId = GetPrescriptionPatientId(prescriptionId);

            if (patientId == prescriptionPatientId)
            {
                // Patients can only view, request refills, and complete
                if (operation == "Read" || operation == "RequestRefill" || operation == "Complete")
                {
                    context.Succeed(requirement);
                    return Task.CompletedTask;
                }
            }
        }

        // Public can only validate prescriptions
        if (operation == "Validate" && prescriptionId > 0)
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }

        return Task.CompletedTask;
    }
}
```

---

## Performance Optimization

### Database Indexing Strategy
```sql
-- Essential indexes for Prescriptions table
CREATE INDEX IX_Prescriptions_ConsultationId ON Prescriptions(ConsultationId);
CREATE INDEX IX_Prescriptions_MedicineName ON Prescriptions(MedicineName);
CREATE INDEX IX_Prescriptions_Status ON Prescriptions(Status);
CREATE INDEX IX_Prescriptions_IsCompleted ON Prescriptions(IsCompleted);
CREATE INDEX IX_Prescriptions_CreatedAt ON Prescriptions(CreatedAt);
CREATE INDEX IX_Prescriptions_RefillsRemaining ON Prescriptions(RefillsRemaining);

-- Composite indexes for common queries
CREATE INDEX IX_Prescriptions_Search ON Prescriptions(MedicineName, Status, IsCompleted);
CREATE INDEX IX_Prescriptions_PatientLookup ON Prescriptions(ConsultationId, Status, CreatedAt);
CREATE INDEX IX_Prescriptions_Expiring ON Prescriptions(Status, CreatedAt, IsCompleted);

-- Indexes for statistics queries
CREATE INDEX IX_Prescriptions_Stats ON Prescriptions(Status, CreatedAt, MedicineName);
```

### Caching Strategy
```csharp
public class PrescriptionCacheService
{
    private readonly IMemoryCache _cache;
    private readonly IDistributedCache _distributedCache;

    public async Task<PrescriptionDto> GetPrescriptionWithCacheAsync(int prescriptionId)
    {
        var cacheKey = $"prescription_{prescriptionId}";

        // Try memory cache first
        if (_cache.TryGetValue(cacheKey, out PrescriptionDto cachedPrescription))
            return cachedPrescription;

        // Try distributed cache
        var distributedCacheData = await _distributedCache.GetStringAsync(cacheKey);
        if (distributedCacheData != null)
        {
            var prescription = JsonSerializer.Deserialize<PrescriptionDto>(distributedCacheData);
            _cache.Set(cacheKey, prescription, TimeSpan.FromMinutes(5));
            return prescription;
        }

        // Load from database
        var prescription = await LoadPrescriptionFromDatabaseAsync(prescriptionId);

        // Cache in both memory and distributed cache
        var cacheOptions = new MemoryCacheEntryOptions()
            .SetAbsoluteExpiration(TimeSpan.FromMinutes(10))
            .SetSlidingExpiration(TimeSpan.FromMinutes(2));

        _cache.Set(cacheKey, prescription, cacheOptions);
        await _distributedCache.SetStringAsync(cacheKey,
            JsonSerializer.Serialize(prescription),
            new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30) });

        return prescription;
    }

    public async Task<IEnumerable<PrescriptionDto>> GetPatientPrescriptionsWithCacheAsync(int patientId)
    {
        var cacheKey = $"patient_prescriptions_{patientId}";

        if (_cache.TryGetValue(cacheKey, out IEnumerable<PrescriptionDto> cachedPrescriptions))
            return cachedPrescriptions;

        var prescriptions = await LoadPatientPrescriptionsFromDatabaseAsync(patientId);

        var cacheOptions = new MemoryCacheEntryOptions()
            .SetAbsoluteExpiration(TimeSpan.FromMinutes(15))
            .SetSlidingExpiration(TimeSpan.FromMinutes(5));

        _cache.Set(cacheKey, prescriptions, cacheOptions);

        return prescriptions;
    }

    public async Task InvalidatePrescriptionCacheAsync(int prescriptionId)
    {
        var cacheKey = $"prescription_{prescriptionId}";
        _cache.Remove(cacheKey);
        await _distributedCache.RemoveAsync(cacheKey);

        // Also invalidate patient cache if needed
        var patientId = await GetPrescriptionPatientIdAsync(prescriptionId);
        if (patientId > 0)
        {
            var patientCacheKey = $"patient_prescriptions_{patientId}";
            _cache.Remove(patientCacheKey);
        }
    }
}
```

### Query Optimization Techniques
```csharp
public class OptimizedPrescriptionQuery
{
    public async Task<PagedResult<PrescriptionSearchResultDto>> SearchPrescriptionsOptimizedAsync(
        PrescriptionSearchQuery query)
    {
        // Use compiled query for performance
        var compiledQuery = EF.CompileAsyncQuery(
            (ApplicationDbContext context, string medicineName, int? patientId, int? doctorId, string? status) =>
                context.Prescriptions
                    .AsNoTracking()
                    .Include(p => p.Consultation)
                        .ThenInclude(c => c!.Doctor)
                            .ThenInclude(d => d!.User)
                    .Include(p => p.Consultation)
                        .ThenInclude(c => c!.Patient)
                            .ThenInclude(p => p!.User)
                    .Where(p =>
                        (string.IsNullOrEmpty(medicineName) || p.MedicineName.Contains(medicineName)) &&
                        (!patientId.HasValue || p.Consultation!.PatientId == patientId.Value) &&
                        (!doctorId.HasValue || p.Consultation!.DoctorId == doctorId.Value) &&
                        (string.IsNullOrEmpty(status) || p.Status == status))
                    .Select(p => new PrescriptionSearchResultDto
                    {
                        PrescriptionId = p.PrescriptionId,
                        MedicineName = p.MedicineName,
                        Dosages = p.Dosages,
                        Duration = p.Duration,
                        PatientName = p.Consultation!.Patient != null && p.Consultation.Patient.User != null ?
                            $"{p.Consultation.Patient.User.FirstName} {p.Consultation.Patient.User.LastName}" : "Unknown",
                        DoctorName = p.Consultation.Doctor != null && p.Consultation.Doctor.User != null ?
                            $"{p.Consultation.Doctor.User.FirstName} {p.Consultation.Doctor.User.LastName}" : "Unknown",
                        Status = p.Status,
                        CreatedAt = p.CreatedAt,
                        RefillsRemaining = p.RefillsRemaining
                    })
        );

        var results = await compiledQuery(_context, query.MedicineName, query.PatientId, query.DoctorId, query.Status)
            .Skip((query.Page - 1) * query.PageSize)
            .Take(query.PageSize)
            .ToListAsync();

        var totalCount = await _context.Prescriptions
            .CountAsync(p =>
                (string.IsNullOrEmpty(query.MedicineName) || p.MedicineName.Contains(query.MedicineName)) &&
                (!query.PatientId.HasValue || p.Consultation!.PatientId == query.PatientId.Value) &&
                (!query.DoctorId.HasValue || p.Consultation!.DoctorId == query.DoctorId.Value) &&
                (string.IsNullOrEmpty(query.Status) || p.Status == query.Status));

        return new PagedResult<PrescriptionSearchResultDto>(results, totalCount, query.Page, query.PageSize);
    }
}
```

---

## Integration Points

### With Pharmacy System
```csharp
public class PharmacyIntegrationService
{
    public async Task<PharmacyDispenseResult> DispensePrescriptionAsync(int prescriptionId, int pharmacyId)
    {
        var prescription = await _prescriptionService.GetPrescriptionByIdAsync(prescriptionId);
        if (prescription == null)
            throw new ArgumentException("Prescription not found");

        // Validate prescription
        if (!await _prescriptionService.ValidatePrescriptionAsync(prescriptionId))
            throw new InvalidOperationException("Prescription is not valid");

        // Check pharmacy inventory
        var inventory = await _pharmacyService.CheckInventoryAsync(pharmacyId, prescription.MedicineName);
        if (inventory.AvailableQuantity <= 0)
            throw new InvalidOperationException("Medicine not available in pharmacy");

        // Create dispense record
        var dispenseRecord = new DispenseRecord
        {
            PrescriptionId = prescriptionId,
            PharmacyId = pharmacyId,
            MedicineName = prescription.MedicineName,
            Dosage = prescription.Dosages,
            Quantity = CalculateQuantity(prescription.Duration, prescription.Dosages),
            DispensedAt = DateTime.UtcNow,
            DispensedBy = GetCurrentPharmacistId(),
            Status = "Dispensed"
        };

        await _pharmacyService.CreateDispenseRecordAsync(dispenseRecord);

        // Update inventory
        await _pharmacyService.UpdateInventoryAsync(pharmacyId, prescription.MedicineName, -1);

        // Mark prescription as dispensed if applicable
        if (prescription.RefillsRemaining <= 0)
        {
            await _prescriptionService.CompletePrescriptionAsync(prescriptionId);
        }

        return new PharmacyDispenseResult
        {
            Success = true,
            DispenseId = dispenseRecord.DispenseId,
            MedicineName = prescription.MedicineName,
            Instructions = prescription.Instructions,
            NextRefillDate = CalculateNextRefillDate(prescription),
            PharmacyDetails = await _pharmacyService.GetPharmacyDetailsAsync(pharmacyId)
        };
    }

    private int CalculateQuantity(string duration, string dosages)
    {
        // Parse duration (e.g., "7 days", "2 weeks", "1 month")
        // Parse dosages (e.g., "1 capsule every 8 hours")
        // Calculate total quantity needed
        // This is simplified - real implementation would be more complex
        return 30; // Example: 30 capsules for a typical prescription
    }
}
```

### With Insurance System
```csharp
public class InsuranceIntegrationService
{
    public async Task<InsuranceCoverageResult> CheckInsuranceCoverageAsync(int prescriptionId, int patientId)
    {
        var prescription = await _prescriptionService.GetPrescriptionByIdAsync(prescriptionId);
        if (prescription == null)
            throw new ArgumentException("Prescription not found");

        // Get patient insurance information
        var insuranceInfo = await _patientService.GetPatientInsuranceAsync(patientId);
        if (insuranceInfo == null)
            return new InsuranceCoverageResult { Covered = false, Message = "No insurance information found" };

        // Check if medicine is covered by insurance
        var coverage = await _insuranceService.CheckMedicineCoverageAsync(
            insuranceInfo.InsuranceProvider,
            insuranceInfo.PolicyNumber,
            prescription.MedicineName);

        if (!coverage.IsCovered)
            return new InsuranceCoverageResult { Covered = false, Message = "Medicine not covered by insurance" };

        // Calculate patient co-pay
        var coPay = CalculateCoPay(coverage, prescription);

        return new InsuranceCoverageResult
        {
            Covered = true,
            InsuranceProvider = insuranceInfo.InsuranceProvider,
            PolicyNumber = insuranceInfo.PolicyNumber,
            CoveragePercentage = coverage.CoveragePercentage,
            PatientCoPay = coPay,
            RequiresPriorAuthorization = coverage.RequiresPriorAuthorization,
            AuthorizationCode = coverage.AuthorizationCode,
            ValidUntil = coverage.ValidUntil
        };
    }

    public async Task<PriorAuthorizationResult> RequestPriorAuthorizationAsync(int prescriptionId, int doctorId)
    {
        var prescription = await _prescriptionService.GetPrescriptionByIdAsync(prescriptionId);
        var doctor = await _doctorService.GetDoctorByIdAsync(doctorId);

        var authorizationRequest = new PriorAuthorizationRequest
        {
            PrescriptionId = prescriptionId,
            MedicineName = prescription.MedicineName,
            DoctorName = doctor.User.FullName,
            DoctorLicenseNumber = doctor.LicenseNumber,
            Diagnosis = prescription.ConsultationNotes,
            ClinicalJustification = GenerateClinicalJustification(prescription),
            RequestedAt = DateTime.UtcNow
        };

        var result = await _insuranceService.SubmitPriorAuthorizationAsync(authorizationRequest);

        if (result.Approved)
        {
            // Update prescription with authorization code
            await _prescriptionService.UpdatePrescriptionAsync(prescriptionId, new UpdatePrescriptionDto
            {
                Instructions = $"{prescription.Instructions}\n\nInsurance Authorization: {result.AuthorizationCode}"
            });
        }

        return result;
    }
}
```

### With Drug Interaction System
```csharp
public class DrugInteractionService
{
    public async Task<DrugInteractionCheckResult> CheckDrugInteractionsAsync(int prescriptionId, int patientId)
    {
        var prescription = await _prescriptionService.GetPrescriptionByIdAsync(prescriptionId);
        if (prescription == null)
            throw new ArgumentException("Prescription not found");

        // Get patient's current medications
        var currentMedications = await _prescriptionService.GetPatientPrescriptionsAsync(patientId);
        var activeMedications = currentMedications
            .Where(m => m.Status == "Active" && m.PrescriptionId != prescriptionId)
            .Select(m => m.MedicineName)
            .ToList();

        // Check for interactions
        var interactions = await _drugDatabaseService.CheckInteractionsAsync(
            prescription.MedicineName,
            activeMedications);

        if (!interactions.Any())
            return new DrugInteractionCheckResult { HasInteractions = false };

        // Check severity
        var severeInteractions = interactions.Where(i => i.Severity == "Severe").ToList();
        var moderateInteractions = interactions.Where(i => i.Severity == "Moderate").ToList();
        var mildInteractions = interactions.Where(i => i.Severity == "Mild").ToList();

        return new DrugInteractionCheckResult
        {
            HasInteractions = true,
            PrescriptionMedicine = prescription.MedicineName,
            InteractingMedicines = activeMedications,
            SevereInteractions = severeInteractions,
            ModerateInteractions = moderateInteractions,
            MildInteractions = mildInteractions,
            Recommendations = GenerateRecommendations(interactions, prescription)
        };
    }

    private List<string> GenerateRecommendations(List<DrugInteraction> interactions, PrescriptionDto prescription)
    {
        var recommendations = new List<string>();

        if (interactions.Any(i => i.Severity == "Severe"))
        {
            recommendations.Add("SEVERE INTERACTION DETECTED: Consider alternative medication");
            recommendations.Add("Consult with pharmacist before dispensing");
            recommendations.Add("Monitor patient closely if dispensing is necessary");
        }

        if (interactions.Any(i => i.Severity == "Moderate"))
        {
            recommendations.Add("Moderate interaction detected: Adjust dosage if necessary");
            recommendations.Add("Monitor for side effects");
            recommendations.Add("Consider spacing administration times");
        }

        if (interactions.Any(i => i.Severity == "Mild"))
        {
            recommendations.Add("Mild interaction: Generally safe but monitor");
            recommendations.Add("Educate patient about potential side effects");
        }

        // Add specific recommendations based on interaction type
        foreach (var interaction in interactions.Take(3))
        {
            recommendations.Add($"{interaction.Description}. {interaction.Recommendation}");
        }

        return recommendations;
    }
}
```

---

## Error Handling & Validation

### Custom Exceptions
```csharp
public class PrescriptionException : Exception
{
    public PrescriptionException(string message) : base(message) {}
}

public class PrescriptionNotFoundException : PrescriptionException
{
    public PrescriptionNotFoundException(int prescriptionId)
        : base($"Prescription with ID {prescriptionId} not found") {}
}

public class ConsultationNotFoundException : PrescriptionException
{
    public ConsultationNotFoundException(int consultationId)
        : base($"Consultation with ID {consultationId} not found") {}
}

public class NoRefillsRemainingException : PrescriptionException
{
    public NoRefillsRemainingException(int prescriptionId)
        : base($"No refills remaining for prescription {prescriptionId}") {}
}

public class PrescriptionExpiredException : PrescriptionException
{
    public PrescriptionExpiredException(int prescriptionId)
        : base($"Prescription {prescriptionId} has expired") {}
}

public class PrescriptionAlreadyCompletedException : PrescriptionException
{
    public PrescriptionAlreadyCompletedException(int prescriptionId)
        : base($"Prescription {prescriptionId} is already completed") {}
}

public class InvalidMedicineNameException : PrescriptionException
{
    public InvalidMedicineNameException(string medicineName)
        : base($"Invalid medicine name: {medicineName}. Must be 2-100 characters") {}
}

public class PrescriptionAccessDeniedException : PrescriptionException
{
    public PrescriptionAccessDeniedException(int prescriptionId, int userId)
        : base($"User {userId} does not have access to prescription {prescriptionId}") {}
}
```

### Global Exception Handler
```csharp
public class GlobalExceptionMiddleware
{
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (PrescriptionNotFoundException ex)
        {
            context.Response.StatusCode = 404;
            await context.Response.WriteAsJsonAsync(new ApiResponse<object>
            {
                Success = false,
                Message = ex.Message,
                ErrorCode = "PRESCRIPTION_NOT_FOUND",
                Timestamp = DateTime.UtcNow
            });
        }
        catch (NoRefillsRemainingException ex)
        {
            context.Response.StatusCode = 400;
            await context.Response.WriteAsJsonAsync(new ApiResponse<object>
            {
                Success = false,
                Message = ex.Message,
                ErrorCode = "NO_REFILLS_REMAINING",
                Timestamp = DateTime.UtcNow
            });
        }
        catch (PrescriptionExpiredException ex)
        {
            context.Response.StatusCode = 400;
            await context.Response.WriteAsJsonAsync(new ApiResponse<object>
            {
                Success = false,
                Message = ex.Message,
                ErrorCode = "PRESCRIPTION_EXPIRED",
                Timestamp = DateTime.UtcNow
            });
        }
        catch (PrescriptionAccessDeniedException ex)
        {
            context.Response.StatusCode = 403;
            await context.Response.WriteAsJsonAsync(new ApiResponse<object>
            {
                Success = false,
                Message = ex.Message,
                ErrorCode = "ACCESS_DENIED",
                Timestamp = DateTime.UtcNow
            });
        }
        catch (ValidationException ex)
        {
            context.Response.StatusCode = 400;
            var errors = ex.Errors.Select(e => new { e.PropertyName, e.ErrorMessage });
            await context.Response.WriteAsJsonAsync(new ApiResponse<object>
            {
                Success = false,
                Message = "Validation failed",
                ErrorCode = "VALIDATION_ERROR",
                Errors = errors,
                Timestamp = DateTime.UtcNow
            });
        }
    }
}
```

### Validation Rules
```csharp
public class PrescriptionValidator : AbstractValidator<CreatePrescriptionDto>
{
    public PrescriptionValidator()
    {
        RuleFor(x => x.MedicineName)
            .NotEmpty().WithMessage("Medicine name is required")
            .Length(2, 100).WithMessage("Medicine name must be 2-100 characters")
            .Matches(@"^[a-zA-Z0-9\s\-.,()]+$").WithMessage("Medicine name contains invalid characters");

        RuleFor(x => x.Dosages)
            .NotEmpty().WithMessage("Dosage instructions are required")
            .Length(5, 200).WithMessage("Dosage instructions must be 5-200 characters")
            .Must(BeValidDosageFormat).WithMessage("Invalid dosage format");

        RuleFor(x => x.Duration)
            .NotEmpty().WithMessage("Duration is required")
            .Length(2, 50).WithMessage("Duration must be 2-50 characters")
            .Matches(@"^\d+\s*(day|week|month|year)s?$", RegexOptions.IgnoreCase)
            .WithMessage("Duration must be in format like '7 days', '2 weeks', '1 month'");

        RuleFor(x => x.ConsultationId)
            .NotEmpty().WithMessage("Consultation ID is required")
            .GreaterThan(0).WithMessage("Consultation ID must be positive");

        RuleFor(x => x.Instructions)
            .MaximumLength(500).WithMessage("Instructions cannot exceed 500 characters");

        RuleFor(x => x.RefillsRemaining)
            .InclusiveBetween(0, 10).WithMessage("Refills must be between 0 and 10")
            .When(x => x.RefillsRemaining.HasValue);

        RuleFor(x => x.Status)
            .Must(BeValidStatus).WithMessage("Status must be one of: Active, Completed, Expired, Cancelled");
    }

    private bool BeValidDosageFormat(string dosages)
    {
        // Validate common dosage patterns
        var patterns = new[]
        {
            @"^\d+\s*(mg|g|ml|tablet|capsule|drop)s?\s*(every|once|twice|three times|four times)\s*\d*\s*(hour|day|week|month|as needed)",
            @"^\d+\s*-\s*\d+\s*(mg|g|ml)\s*per\s*(day|week|month)",
            @"^As directed by physician",
            @"^Take (?:\\d+ )?(?:tablet|capsule) (?:\\d+ )?times (?:a )?day"
        };

        return patterns.Any(pattern => Regex.IsMatch(dosages, pattern, RegexOptions.IgnoreCase));
    }

    private bool BeValidStatus(string status)
    {
        if (string.IsNullOrEmpty(status)) return true;
        var validStatuses = new[] { "Active", "Completed", "Expired", "Cancelled" };
        return validStatuses.Contains(status);
    }
}

public class RefillRequestValidator : AbstractValidator<RefillRequestDto>
{
    public RefillRequestValidator()
    {
        RuleFor(x => x.PrescriptionId)
            .NotEmpty().WithMessage("Prescription ID is required")
            .GreaterThan(0).WithMessage("Prescription ID must be positive");

        RuleFor(x => x.Reason)
            .NotEmpty().WithMessage("Reason for refill is required")
            .Length(10, 200).WithMessage("Reason must be 10-200 characters")
            .Matches(@"^[a-zA-Z0-9\s\-.,!?]+$").WithMessage("Reason contains invalid characters");

        RuleFor(x => x.Quantity)
            .NotEmpty().WithMessage("Quantity is required")
            .InclusiveBetween(1, 10).WithMessage("Quantity must be between 1 and 10");
    }
}
```

---

## Analytics & Reporting

### Advanced Prescription Analytics
```csharp
public class PrescriptionAnalyticsService
{
    public async Task<PrescriptionAnalyticsReport> GetPrescriptionAnalyticsAsync(DateTime startDate, DateTime endDate)
    {
        var prescriptions = await _prescriptionService.GetPrescriptionsAsync(new PrescriptionFilterDto
        {
            CreatedFrom = startDate,
            CreatedTo = endDate
        });

        var totalPrescriptions = prescriptions.TotalCount;
        var activePrescriptions = prescriptions.Items.Count(p => p.Status == "Active");
        var completedPrescriptions = prescriptions.Items.Count(p => p.Status == "Completed");

        // Calculate prescription trends
        var dailyTrends = await CalculateDailyPrescriptionTrends(startDate, endDate);
        var weeklyTrends = await CalculateWeeklyPrescriptionTrends(startDate, endDate);
        var monthlyTrends = await CalculateMonthlyPrescriptionTrends(startDate, endDate);

        // Doctor performance analysis
        var doctorPerformance = await AnalyzeDoctorPrescriptionPerformance(startDate, endDate);

        // Patient compliance analysis
        var patientCompliance = await AnalyzePatientCompliance(startDate, endDate);

        // Medicine usage patterns
        var medicinePatterns = await AnalyzeMedicineUsagePatterns(startDate, endDate);

        return new PrescriptionAnalyticsReport
        {
            Period = $"{startDate:yyyy-MM-dd} to {endDate:yyyy-MM-dd}",
            
            // Volume Metrics
            TotalPrescriptions = totalPrescriptions,
            ActivePrescriptions = activePrescriptions,
            CompletedPrescriptions = completedPrescriptions,
            CompletionRate = totalPrescriptions > 0 ? (double)completedPrescriptions / totalPrescriptions * 100 : 0,
            
            // Trend Analysis
            DailyTrends = dailyTrends,
            WeeklyTrends = weeklyTrends,
            MonthlyTrends = monthlyTrends,
            GrowthRate = CalculateGrowthRate(dailyTrends),
            
            // Doctor Performance
            TopPrescribingDoctors = doctorPerformance.Take(10).ToList(),
            AveragePrescriptionsPerDoctor = doctorPerformance.Any() ? doctorPerformance.Average(d => d.TotalPrescriptions) : 0,
            
            // Patient Insights
            PatientComplianceRate = patientCompliance.ComplianceRate,
            NonCompliantPatients = patientCompliance.NonCompliantPatients.Take(20).ToList(),
            AverageRefillRequests = patientCompliance.AverageRefillRequests,
            
            // Medicine Analysis
            MostPrescribedMedicines = medicinePatterns.MostPrescribed.Take(15).ToList(),
            MedicineCategories = medicinePatterns.Categories,
            SeasonalMedicineTrends = medicinePatterns.SeasonalTrends,
            
            // Financial Metrics
            EstimatedCostSavings = CalculateCostSavings(prescriptions.Items),
            InsuranceCoverageRate = CalculateInsuranceCoverageRate(prescriptions.Items),
            
            // Quality Metrics
            PrescriptionErrorRate = CalculatePrescriptionErrorRate(startDate, endDate),
            AverageValidationTime = CalculateAverageValidationTime(startDate, endDate),
            
            // Recommendations
            Recommendations = GenerateAnalyticsRecommendations(
                totalPrescriptions, 
                doctorPerformance, 
                patientCompliance, 
                medicinePatterns)
        };
    }

    private List<string> GenerateAnalyticsRecommendations(int totalPrescriptions, 
        List<DoctorPerformance> doctorPerformance, 
        PatientComplianceAnalysis patientCompliance,
        MedicineUsageAnalysis medicinePatterns)
    {
        var recommendations = new List<string>();

        if (totalPrescriptions < 50)
            recommendations.Add("Consider increasing doctor availability to handle more prescriptions");

        var lowPrescribingDoctors = doctorPerformance.Where(d => d.TotalPrescriptions < 5).ToList();
        if (lowPrescribingDoctors.Any())
            recommendations.Add($"Provide training for {lowPrescribingDoctors.Count} low-prescribing doctors");

        if (patientCompliance.ComplianceRate < 70)
            recommendations.Add("Implement patient education program to improve prescription compliance");

        if (medicinePatterns.MostPrescribed.Any(m => m.Count > 100))
            recommendations.Add("Bulk purchase frequently prescribed medicines for cost savings");

        var seasonalMedicines = medicinePatterns.SeasonalTrends
            .Where(s => s.Season == GetCurrentSeason() && s.ChangePercentage > 50)
            .ToList();
        if (seasonalMedicines.Any())
            recommendations.Add($"Stock up on seasonal medicines: {string.Join(", ", seasonalMedicines.Select(m => m.MedicineName))}");

        return recommendations;
    }
}
```

### Export Functionality
```csharp
public class PrescriptionExportService
{
    public async Task<byte[]> ExportPrescriptionsToExcelAsync(PrescriptionFilterDto filter)
    {
        var prescriptions = await _prescriptionService.GetPrescriptionsAsync(filter);

        using var package = new ExcelPackage();
        var worksheet = package.Workbook.Worksheets.Add("Prescriptions");

        // Add headers
        worksheet.Cells[1, 1].Value = "Prescription ID";
        worksheet.Cells[1, 2].Value = "Medicine Name";
        worksheet.Cells[1, 3].Value = "Dosages";
        worksheet.Cells[1, 4].Value = "Duration";
        worksheet.Cells[1, 5].Value = "Patient Name";
        worksheet.Cells[1, 6].Value = "Doctor Name";
        worksheet.Cells[1, 7].Value = "Consultation Date";
        worksheet.Cells[1, 8].Value = "Created Date";
        worksheet.Cells[1, 9].Value = "Status";
        worksheet.Cells[1, 10].Value = "Refills Remaining";
        worksheet.Cells[1, 11].Value = "Instructions";
        worksheet.Cells[1, 12].Value = "Completed";

        // Add data
        int row = 2;
        foreach (var prescription in prescriptions.Items)
        {
            worksheet.Cells[row, 1].Value = prescription.PrescriptionId;
            worksheet.Cells[row, 2].Value = prescription.MedicineName;
            worksheet.Cells[row, 3].Value = prescription.Dosages;
            worksheet.Cells[row, 4].Value = prescription.Duration;
            worksheet.Cells[row, 5].Value = prescription.PatientName;
            worksheet.Cells[row, 6].Value = prescription.DoctorName;
            worksheet.Cells[row, 7].Value = prescription.ConsultationDate?.ToString("yyyy-MM-dd");
            worksheet.Cells[row, 8].Value = prescription.CreatedAt.ToString("yyyy-MM-dd HH:mm");
            worksheet.Cells[row, 9].Value = prescription.Status;
            worksheet.Cells[row, 10].Value = prescription.RefillsRemaining;
            worksheet.Cells[row, 11].Value = prescription.Instructions;
            worksheet.Cells[row, 12].Value = prescription.IsCompleted ? "Yes" : "No";
            row++;
        }

        // Format headers
        using (var range = worksheet.Cells[1, 1, 1, 12])
        {
            range.Style.Font.Bold = true;
            range.Style.Fill.PatternType = ExcelFillStyle.Solid;
            range.Style.Fill.BackgroundColor.SetColor(Color.LightGray);
            range.Style.Border.BorderAround(ExcelBorderStyle.Thin);
        }

        // Auto-fit columns
        worksheet.Cells[worksheet.Dimension.Address].AutoFitColumns();

        // Add summary sheet
        var summarySheet = package.Workbook.Worksheets.Add("Summary");
        summarySheet.Cells[1, 1].Value = "Prescription Export Summary";
        summarySheet.Cells[2, 1].Value = "Total Prescriptions:";
        summarySheet.Cells[2, 2].Value = prescriptions.TotalCount;
        summarySheet.Cells[3, 1].Value = "Export Date:";
        summarySheet.Cells[3, 2].Value = DateTime.Now.ToString("yyyy-MM-dd HH:mm");
        summarySheet.Cells[4, 1].Value = "Filter Applied:";
        summarySheet.Cells[4, 2].Value = GetFilterDescription(filter);

        return package.GetAsByteArray();
    }

    public async Task<byte[]> ExportPrescriptionDetailToPdfAsync(int prescriptionId)
    {
        var prescription = await _prescriptionService.GetPrescriptionByIdAsync(prescriptionId);
        if (prescription == null)
            throw new ArgumentException("Prescription not found");

        var document = new Document();
        using var memoryStream = new MemoryStream();
        var writer = PdfWriter.GetInstance(document, memoryStream);

        document.Open();

        // Add header with logo
        document.Add(new Paragraph("HEALTHAID PRESCRIPTION")
        {
            Alignment = Element.ALIGN_CENTER,
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 20)
        });

        document.Add(new Paragraph($"Prescription ID: {prescription.PrescriptionId}"));
        document.Add(new Paragraph($"Generated: {DateTime.Now:yyyy-MM-dd HH:mm}"));
        document.Add(Chunk.NEWLINE);

        // Prescription details
        document.Add(new Paragraph("PRESCRIPTION DETAILS")
        {
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
            SpacingBefore = 10f
        });

        var detailsTable = new PdfPTable(2)
        {
            WidthPercentage = 100,
            SpacingBefore = 10f,
            SpacingAfter = 10f
        };

        detailsTable.AddCell("Medicine:");
        detailsTable.AddCell(prescription.MedicineName);
        detailsTable.AddCell("Dosage:");
        detailsTable.AddCell(prescription.Dosages);
        detailsTable.AddCell("Duration:");
        detailsTable.AddCell(prescription.Duration);
        detailsTable.AddCell("Refills Remaining:");
        detailsTable.AddCell(prescription.RefillsRemaining?.ToString() ?? "0");
        detailsTable.AddCell("Status:");
        detailsTable.AddCell(prescription.Status);
        detailsTable.AddCell("Prescription Date:");
        detailsTable.AddCell(prescription.CreatedAt.ToString("yyyy-MM-dd"));

        document.Add(detailsTable);

        // Patient information
        document.Add(new Paragraph("PATIENT INFORMATION")
        {
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
            SpacingBefore = 20f
        });

        var patientTable = new PdfPTable(2)
        {
            WidthPercentage = 100,
            SpacingBefore = 10f
        };

        patientTable.AddCell("Patient Name:");
        patientTable.AddCell(prescription.PatientName ?? "N/A");
        patientTable.AddCell("Patient ID:");
        patientTable.AddCell(prescription.PatientId?.ToString() ?? "N/A");

        document.Add(patientTable);

        // Doctor information
        document.Add(new Paragraph("PRESCRIBING DOCTOR")
        {
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
            SpacingBefore = 20f
        });

        var doctorTable = new PdfPTable(2)
        {
            WidthPercentage = 100,
            SpacingBefore = 10f
        };

        doctorTable.AddCell("Doctor Name:");
        doctorTable.AddCell(prescription.DoctorName ?? "N/A");
        doctorTable.AddCell("Doctor ID:");
        doctorTable.AddCell(prescription.DoctorId?.ToString() ?? "N/A");

        document.Add(doctorTable);

        // Instructions
        if (!string.IsNullOrEmpty(prescription.Instructions))
        {
            document.Add(new Paragraph("SPECIAL INSTRUCTIONS")
            {
                Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
                SpacingBefore = 20f
            });

            document.Add(new Paragraph(prescription.Instructions)
            {
                SpacingBefore = 10f
            });
        }

        // Consultation notes
        if (!string.IsNullOrEmpty(prescription.ConsultationNotes))
        {
            document.Add(new Paragraph("CONSULTATION NOTES")
            {
                Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
                SpacingBefore = 20f
            });

            document.Add(new Paragraph(prescription.ConsultationNotes)
            {
                SpacingBefore = 10f
            });
        }

        // Footer
        document.Add(new Paragraph("_________________________")
        {
            SpacingBefore = 30f,
            Alignment = Element.ALIGN_RIGHT
        });
        document.Add(new Paragraph("Doctor's Signature")
        {
            Alignment = Element.ALIGN_RIGHT
        });

        // Barcode for validation (optional)
        var barcode = BarcodeFactory.CreateCode128($"{prescription.PrescriptionId}");
        var barcodeImage = barcode.CreateImageWithBarcode(writer.DirectContent, BaseColor.BLACK, BaseColor.WHITE);
        var barcodeParagraph = new Paragraph();
        barcodeParagraph.Add(new Chunk(barcodeImage, 0, 0));
        barcodeParagraph.Alignment = Element.ALIGN_CENTER;
        document.Add(barcodeParagraph);

        document.Add(new Paragraph($"Validation Code: RX{prescription.PrescriptionId:D8}")
        {
            Alignment = Element.ALIGN_CENTER,
            Font = FontFactory.GetFont(FontFactory.HELVETICA, 10)
        });

        document.Close();
        return memoryStream.ToArray();
    }
}
```

---

## Best Practices

### For API Consumers
1. **Use Filtering**: Always filter prescriptions by relevant criteria
2. **Implement Caching**: Cache prescription lists and validation results
3. **Handle Pagination**: Implement proper pagination for large datasets
4. **Validate Prescriptions**: Always validate before processing or dispensing
5. **Monitor Expiration**: Check for expiring prescriptions regularly

### For Implementation
1. **Database Transactions**: Use transactions for prescription updates
2. **Soft Deletes**: Consider soft delete pattern for audit trails
3. **Background Jobs**: Process expiration checks and notifications asynchronously
4. **Rate Limiting**: Implement rate limiting for public validation endpoint
5. **Monitoring**: Track prescription creation, completion, and refill patterns

### Security Best Practices
1. **Data Encryption**: Encrypt sensitive prescription information
2. **Access Control**: Implement strict role-based access control
3. **Audit Logging**: Log all prescription access and modifications
4. **Input Validation**: Validate all inputs, especially free-text fields
5. **Compliance**: Follow healthcare regulations (HIPAA, GDPR, local laws)

### Pharmacy Integration Best Practices
1. **Real-time Validation**: Always validate prescriptions in real-time
2. **Inventory Checks**: Check medicine availability before dispensing
3. **Interaction Checks**: Screen for drug interactions
4. **Insurance Verification**: Verify insurance coverage when applicable
5. **Patient Education**: Provide clear instructions and warnings

---

## Future Enhancements

### Planned Features
1. **Advanced Prescription Management**:
   - `POST /api/Prescriptions/{id}/renew` - Renew expired prescription
   - `GET /api/Prescriptions/{id}/history` - Get prescription history
   - `POST /api/Prescriptions/{id}/transfer` - Transfer prescription to another pharmacy
   - `GET /api/Prescriptions/{id}/interactions` - Check drug interactions
   - `POST /api/Prescriptions/batch-create` - Create multiple prescriptions

2. **Patient Medication Management**:
   - `GET /api/Prescriptions/patient/{patientId}/schedule` - Get medication schedule
   - `POST /api/Prescriptions/patient/{patientId}/reminders` - Set medication reminders
   - `GET /api/Prescriptions/patient/{patientId}/adherence` - Get medication adherence report
   - `POST /api/Prescriptions/patient/{patientId}/refill-reminders` - Set refill reminders
   - `GET /api/Prescriptions/patient/{patientId}/interactions` - Check all medication interactions

3. **Pharmacy Integration**:
   - `POST /api/Prescriptions/{id}/dispense` - Record prescription dispensing
   - `GET /api/Prescriptions/{id}/dispense-history` - Get dispensing history
   - `POST /api/Prescriptions/{id}/pharmacy-transfer` - Transfer to another pharmacy
   - `GET /api/Prescriptions/pharmacy/{pharmacyId}` - Get pharmacy prescriptions
   - `POST /api/Prescriptions/{id}/inventory-check` - Check pharmacy inventory

4. **Insurance & Billing**:
   - `GET /api/Prescriptions/{id}/insurance-coverage` - Check insurance coverage
   - `POST /api/Prescriptions/{id}/prior-auth` - Request prior authorization
   - `GET /api/Prescriptions/{id}/billing` - Get billing information
   - `POST /api/Prescriptions/{id}/submit-claim` - Submit insurance claim
   - `GET /api/Prescriptions/insurance/{provider}` - Get insurance provider prescriptions

5. **Analytics & Reporting**:
   - `GET /api/Prescriptions/analytics/trends` - Get prescription trends
   - `GET /api/Prescriptions/analytics/compliance` - Get compliance analytics
   - `GET /api/Prescriptions/analytics/doctor-performance` - Doctor prescription analytics
   - `GET /api/Prescriptions/analytics/medicine-usage` - Medicine usage analytics
   - `GET /api/Prescriptions/reports/monthly` - Generate monthly reports

6. **Mobile & Patient Features**:
   - `GET /api/Prescriptions/patient/{patientId}/qr` - Get prescription QR code
   - `POST /api/Prescriptions/{id}/scan` - Scan prescription barcode
   - `GET /api/Prescriptions/patient/{patientId}/digital-wallet` - Get digital prescription wallet
   - `POST /api/Prescriptions/{id}/share` - Share prescription securely
   - `GET /api/Prescriptions/patient/{patientId}/refill-history` - Get refill history

---

## Testing Strategy

### Unit Tests
```csharp
[TestClass]
public class PrescriptionServiceTests
{
    [TestMethod]
    public async Task CreatePrescriptionAsync_ValidData_CreatesPrescription()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        var mockMapper = new Mock<IMapper>();
        var mockLogger = new Mock<ILogger<PrescriptionService>>();
        var service = new PrescriptionService(mockContext.Object, mockMapper.Object, mockLogger.Object);
        
        var dto = new CreatePrescriptionDto
        {
            MedicineName = "Amoxicillin 500mg",
            Dosages = "1 capsule every 8 hours",
            Duration = "7 days",
            ConsultationId = 1,
            RefillsRemaining = 2
        };

        // Act
        var result = await service.CreatePrescriptionAsync(dto);

        // Assert
        Assert.IsNotNull(result);
        Assert.AreEqual("Amoxicillin 500mg", result.MedicineName);
        Assert.AreEqual("1 capsule every 8 hours", result.Dosages);
        Assert.AreEqual(2, result.RefillsRemaining);
    }

    [TestMethod]
    [ExpectedException(typeof(ArgumentException))]
    public async Task CreatePrescriptionAsync_InvalidConsultation_ThrowsException()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        mockContext.Setup(c => c.Consultations.FindAsync(It.IsAny<int>())).ReturnsAsync((Consultation)null);
        var service = new PrescriptionService(mockContext.Object, mockMapper.Object, mockLogger.Object);

        var dto = new CreatePrescriptionDto
        {
            MedicineName = "Test Medicine",
            Dosages = "Test dosage",
            Duration = "7 days",
            ConsultationId = 999 // Non-existent consultation
        };

        // Act & Assert
        await service.CreatePrescriptionAsync(dto);
    }

    [TestMethod]
    public async Task RequestRefillAsync_ValidRequest_ReturnsTrue()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        var prescription = new Prescription { PrescriptionId = 1, RefillsRemaining = 3 };
        mockContext.Setup(c => c.Prescriptions.FindAsync(1)).ReturnsAsync(prescription);
        var service = new PrescriptionService(mockContext.Object, mockMapper.Object, mockLogger.Object);

        var refillRequest = new RefillRequestDto
        {
            PrescriptionId = 1,
            Reason = "Medicine finished earlier than expected",
            Quantity = 1
        };

        // Act
        var result = await service.RequestRefillAsync(refillRequest);

        // Assert
        Assert.IsTrue(result);
    }

    [TestMethod]
    [ExpectedException(typeof(InvalidOperationException))]
    public async Task RequestRefillAsync_NoRefillsRemaining_ThrowsException()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        var prescription = new Prescription { PrescriptionId = 1, RefillsRemaining = 0 };
        mockContext.Setup(c => c.Prescriptions.FindAsync(1)).ReturnsAsync(prescription);
        var service = new PrescriptionService(mockContext.Object, mockMapper.Object, mockLogger.Object);

        var refillRequest = new RefillRequestDto
        {
            PrescriptionId = 1,
            Reason = "Need more medicine",
            Quantity = 1
        };

        // Act & Assert
        await service.RequestRefillAsync(refillRequest);
    }
}
```

### Integration Tests
```csharp
[TestClass]
public class PrescriptionsControllerIntegrationTests : IntegrationTestBase
{
    [TestMethod]
    public async Task GetPrescriptions_DoctorUser_ReturnsPrescriptions()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Doctor);

        // Act
        var response = await client.GetAsync("/api/Prescriptions");

        // Assert
        response.EnsureSuccessStatusCode();
        var result = await response.Content.ReadFromJsonAsync<ApiResponse<PagedResult<PrescriptionDto>>>();
        Assert.IsNotNull(result);
        Assert.IsTrue(result.Success);
        Assert.IsNotNull(result.Data);
    }

    [TestMethod]
    public async Task CreatePrescription_DoctorUser_CreatesPrescription()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Doctor);
        var createDto = new CreatePrescriptionDto
        {
            MedicineName = "Test Medicine",
            Dosages = "1 tablet daily",
            Duration = "10 days",
            ConsultationId = 1, // Existing consultation
            RefillsRemaining = 1
        };

        // Act
        var response = await client.PostAsJsonAsync("/api/Prescriptions", createDto);

        // Assert
        response.EnsureSuccessStatusCode();
        var result = await response.Content.ReadFromJsonAsync<ApiResponse<PrescriptionDto>>();
        Assert.IsNotNull(result);
        Assert.IsTrue(result.Success);
        Assert.AreEqual("Test Medicine", result.Data.MedicineName);
    }

    [TestMethod]
    public async Task RequestRefill_PatientUser_RequestsRefill()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Patient);
        var refillRequest = new RefillRequestDto
        {
            PrescriptionId = 1, // Existing prescription for this patient
            Reason = "Medicine finished, need refill",
            Quantity = 1
        };

        // Act
        var response = await client.PostAsJsonAsync("/api/Prescriptions/refill-request", refillRequest);

        // Assert
        response.EnsureSuccessStatusCode();
        var result = await response.Content.ReadFromJsonAsync<ApiResponse<object>>();
        Assert.IsNotNull(result);
        Assert.IsTrue(result.Success);
    }
}
```

### Performance Tests
```csharp
[TestClass]
public class PrescriptionPerformanceTests
{
    [TestMethod]
    public async Task GetPrescriptions_MithFilters_PerformanceTest()
    {
        // Arrange
        var stopwatch = new Stopwatch();
        var service = new PrescriptionService(/* dependencies */);
        var filter = new PrescriptionFilterDto
        {
            Status = "Active",
            PageSize = 50
        };

        // Act
        stopwatch.Start();
        var result = await service.GetPrescriptionsAsync(filter);
        stopwatch.Stop();

        // Assert
        Assert.IsTrue(stopwatch.ElapsedMilliseconds < 500,
            $"Query took {stopwatch.ElapsedMilliseconds}ms, expected < 500ms");
        Assert.AreEqual(50, result.Items.Count);
    }

    [TestMethod]
    public async Task ValidatePrescription_PerformanceTest()
    {
        // Arrange
        var stopwatch = new Stopwatch();
        var service = new PrescriptionService(/* dependencies */);
        var prescriptionId = 1;

        // Act
        stopwatch.Start();
        var isValid = await service.ValidatePrescriptionAsync(prescriptionId);
        stopwatch.Stop();

        // Assert
        Assert.IsTrue(stopwatch.ElapsedMilliseconds < 100,
            $"Validation took {stopwatch.ElapsedMilliseconds}ms, expected < 100ms");
    }
}
```

### Security Tests
```csharp
[TestClass]
public class PrescriptionSecurityTests
{
    [TestMethod]
    public async Task Patient_CannotAccessOtherPatientPrescriptions()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Patient, patientId: 1);

        // Act - Try to access prescription for patient 2
        var response = await client.GetAsync("/api/Prescriptions/patient/2");

        // Assert
        Assert.AreEqual(HttpStatusCode.Forbidden, response.StatusCode);
    }

    [TestMethod]
    public async Task Doctor_CannotDeletePrescriptions()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Doctor);

        // Act
        var response = await client.DeleteAsync("/api/Prescriptions/1");

        // Assert
        Assert.AreEqual(HttpStatusCode.Forbidden, response.StatusCode);
    }

    [TestMethod]
    public async Task Public_CanOnlyValidatePrescriptions()
    {
        // Arrange
        var client = _factory.CreateClient(); // No authentication

        // Act - Try to access various endpoints
        var validateResponse = await client.GetAsync("/api/Prescriptions/1/validate");
        var getResponse = await client.GetAsync("/api/Prescriptions/1");
        var listResponse = await client.GetAsync("/api/Prescriptions");

        // Assert
        Assert.AreEqual(HttpStatusCode.OK, validateResponse.StatusCode); // Should work
        Assert.AreNotEqual(HttpStatusCode.OK, getResponse.StatusCode); // Should fail
        Assert.AreNotEqual(HttpStatusCode.OK, listResponse.StatusCode); // Should fail
    }
}
```

---

## Support & Documentation

### Getting Help
- **API Support**: prescriptions-api@healthaid.com
- **Technical Issues**: dev-support@healthaid.com
- **Pharmacy Integration**: pharmacy-integration@healthaid.com
- **Medical Questions**: medical-support@healthaid.com
- **Documentation**: https://docs.healthaid.com/api/prescriptions
- **Developer Portal**: https://developer.healthaid.com
- **API Reference**: https://api.healthaid.com/swagger

### Service Level Agreement (SLA)
- **Availability**: 99.9% uptime for critical endpoints
- **Response Time**: < 200ms for 95% of requests
- **Support Hours**: 24/7 for pharmacy and emergency endpoints
- **Data Freshness**: Prescription validation in real-time
- **Backup & Recovery**: Daily backups, 1-hour RTO

### Emergency Contact
- **Critical System Issues**: +1-800-PRESCRIBE (24/7)
- **Pharmacy Emergency**: pharmacy-emergency@healthaid.com
- **Patient Safety Issues**: safety@healthaid.com
- **Data Breach Response**: security@healthaid.com

### Compliance & Regulations
- **HIPAA Compliance**: Fully compliant with healthcare privacy regulations
- **GDPR Compliance**: Compliant for European patients
- **Audit Logging**: Complete audit trail for all operations
- **Data Retention**: 7 years minimum as per healthcare regulations
- **Encryption**: End-to-end encryption for all sensitive data

---

## Related APIs
- **Consultations API**: Doctor-patient consultations
- **Patients API**: Patient information and history
- **Doctors API**: Healthcare provider information
- **Medicine API**: Medicine inventory and information
- **Pharmacy API**: Pharmacy integration and dispensing
- **Insurance API**: Insurance verification and claims
- **Appointments API**: Patient appointment scheduling
- **Laboratory API**: Test results and prescriptions

---

## Changelog

### v1.3.0 (Current)
- Added prescription validation endpoint
- Enhanced filtering and search capabilities
- Added comprehensive statistics endpoint
- Added patient prescription summary
- Added expiring prescriptions alert
- Improved performance with optimized queries
- Enhanced security and access control
- Added refill request and approval workflow

### v1.2.0
- Added prescription completion endpoint
- Added doctor-specific prescription lookup
- Enhanced validation and error handling
- Added medicine frequency statistics
- Improved patient data protection
- Added batch operation support
- Enhanced logging and monitoring

### v1.1.0
- Added prescription refill management
- Added status-based filtering
- Added creation date range filtering
- Added sorting options
- Improved prescription DTO structure
- Added consultation linking validation
- Enhanced performance with indexing

### v1.0.0
- Initial release with basic CRUD operations
- Role-based access control
- Integration with consultations
- Basic filtering and pagination
- Prescription status management
- Refill tracking system
- Audit logging

### Planned for v1.4.0
- Advanced drug interaction checking
- Pharmacy integration system
- Insurance verification and prior authorization
- Patient medication adherence tracking
- Mobile prescription wallet
- QR code and barcode support
- Batch prescription operations
- Real-time notifications
- Advanced analytics and reporting
- International prescription standards support
