# API MedicineRequests

**Edit**  
New page  

Sara-Samara edited this page on December 2025 · 1 revision  

Jump to bottom  

---

# Medicine Requests API Documentation

## Overview

The Medicine Requests API provides comprehensive management of medication prescription and fulfillment workflows within the HealthAid system. This API allows healthcare providers to create, track, and manage medicine requests for patients, with support for priority handling, status tracking, and integration with pharmacy systems.

### Base URL

```
https://api.healthaid.com/api/MedicineRequests
```

---

## Authentication & Authorization

Endpoints have varied authentication requirements from patient access to admin-only operations.

### Roles and Permissions:

- **Admin:** Full access to all endpoints
- **Manager:** Most access except sensitive operations
- **Doctor:** Create, update, and manage medicine requests
- **Patient:** Create and view own medicine requests, cancel requests
- **Public:** No direct access to medicine requests (sensitive health data)

```
Authorization: Bearer {your_jwt_token}
```

---

## 📋 Models

### MedicineRequest Model (Models/MedicineRequest.cs)

```csharp
public class MedicineRequest
{
    public MedicineRequest()
    {
        Transactions = new List<Transaction>();
    }

    public int MedicineRequestId { get; set; }
    public string MedicineName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public string Dosage { get; set; } = string.Empty;
    public string Priority { get; set; } = "Medium";
    public string Status { get; set; } = "Pending";
    public string? Notes { get; set; }
    public string? PreferredPharmacy { get; set; }
    public string Urgency { get; set; } = "Normal";
    public DateTime? RequiredByDate { get; set; }
    public DateTime? FulfilledDate { get; set; }
    public int PatientId { get; set; }
    public virtual Patient Patient { get; set; } = null!;
    public virtual ICollection<Transaction> Transactions { get; set; }
    public DateTime RequestDate { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; set; }
    
    // Computed properties
    public bool IsUrgent => Priority == "High" || Priority == "Emergency";
    public int DaysPending => (DateTime.UtcNow - RequestDate).Days;
}
```

### Key Properties:

- **MedicineName:** Name of the prescribed medication (3-100 characters)
- **Quantity:** Number of units requested (1-1000)
- **Dosage:** Prescribed dosage instructions
- **Priority:** Request priority (Low, Medium, High, Emergency)
- **Status:** Current workflow status (Pending, Approved, InProgress, Fulfilled, Cancelled)
- **Urgency:** Clinical urgency classification
- **RequiredByDate:** Deadline for medication fulfillment
- **PatientId:** Associated patient identifier

### Relationships:

- **Many-to-One with Patient:** Multiple medicine requests can belong to one patient
- **One-to-Many with Transactions:** Medicine request can have multiple fulfillment transactions

---

## 🔌 API Endpoints

### 1. Get All Medicine Requests `GET /api/MedicineRequests`

Retrieves a paginated list of medicine requests with comprehensive filtering and sorting capabilities. Requires Admin, Manager, or Doctor role.

#### Request Parameters (Query String):

| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| Search | string | No | Search by medicine name, notes, or patient name | `?Search=Paracetamol` |
| MedicineName | string | No | Filter by specific medicine name | `?MedicineName=Ibuprofen` |
| Status | string | No | Filter by request status | `?Status=Pending` |
| Priority | string | No | Filter by priority level | `?Priority=High` |
| Urgency | string | No | Filter by urgency classification | `?Urgency=Critical` |
| PatientId | int | No | Filter by patient ID | `?PatientId=123` |
| IsUrgent | bool | No | Filter for urgent requests only | `?IsUrgent=true` |
| RequestDateFrom | DateTime | No | Filter requests created after date | `?RequestDateFrom=2025-01-01` |
| RequestDateTo | DateTime | No | Filter requests created before date | `?RequestDateTo=2025-12-31` |
| RequiredByDateFrom | DateTime | No | Filter requests with required-by date after | `?RequiredByDateFrom=2025-06-01` |
| RequiredByDateTo | DateTime | No | Filter requests with required-by date before | `?RequiredByDateTo=2025-06-30` |
| Page | int | No | Page number (default: 1) | `?Page=2` |
| PageSize | int | No | Items per page (default: 20) | `?PageSize=50` |
| SortBy | string | No | Sort field: `priority`, `status`, `requestdate`, `requiredbydate`, `medicine`, `patient` | `?SortBy=priority` |
| SortDesc | bool | No | Sort descending (default: false) | `?SortDesc=true` |

#### Response:

```json
{
  "items": [
    {
      "medicineRequestId": 105,
      "medicineName": "Amoxicillin 500mg",
      "quantity": 30,
      "dosage": "1 tablet every 8 hours",
      "priority": "High",
      "status": "Approved",
      "notes": "Patient allergic to penicillin alternatives",
      "preferredPharmacy": "City Central Pharmacy",
      "urgency": "Critical",
      "requiredByDate": "2025-12-15T23:59:59",
      "fulfilledDate": null,
      "patientId": 42,
      "patientName": "John Smith",
      "requestDate": "2025-12-10T09:30:00",
      "updatedAt": "2025-12-11T14:20:00",
      "isUrgent": true,
      "daysPending": 1,
      "transactionCount": 0
    }
  ],
  "totalCount": 245,
  "page": 1,
  "pageSize": 20,
  "totalPages": 13
}
```

#### HTTP Status Codes:

- **200 OK** - Success
- **400 Bad Request** - Invalid parameters
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **500 Internal Server Error** - Server error

---

### 2. Get Medicine Request by ID `GET /api/MedicineRequests/{id}`

Retrieves a specific medicine request by its ID. Accessible by Admin, Manager, Doctor, or the patient who owns the request.

#### Path Parameters:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | int | Yes | Medicine Request ID |

#### Response:

```json
{
  "medicineRequestId": 105,
  "medicineName": "Amoxicillin 500mg",
  "quantity": 30,
  "dosage": "1 tablet every 8 hours",
  "priority": "High",
  "status": "Approved",
  "notes": "Patient allergic to penicillin alternatives",
  "preferredPharmacy": "City Central Pharmacy",
  "urgency": "Critical",
  "requiredByDate": "2025-12-15T23:59:59",
  "fulfilledDate": null,
  "patientId": 42,
  "patientName": "John Smith",
  "requestDate": "2025-12-10T09:30:00",
  "updatedAt": "2025-12-11T14:20:00",
  "isUrgent": true,
  "daysPending": 1,
  "transactionCount": 0
}
```

#### Privacy Considerations:

- Patients can only view their own medicine requests
- Doctors can view requests for their patients
- Admin/Manager can view all requests
- Sensitive medical information protected by role-based access

#### HTTP Status Codes:

- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Medicine request not found

---

### 3. Create Medicine Request `POST /api/MedicineRequests`

Creates a new medicine request. Accessible by Admin, Manager, Doctor, or Patient.

#### Request Body:

```json
{
  "medicineName": "Amoxicillin 500mg",
  "quantity": 30,
  "dosage": "1 tablet every 8 hours",
  "priority": "High",
  "notes": "Patient allergic to penicillin alternatives",
  "preferredPharmacy": "City Central Pharmacy",
  "urgency": "Critical",
  "requiredByDate": "2025-12-15T23:59:59",
  "patientId": 42
}
```

#### Validation Rules:

- **medicineName:** Required, 3-100 characters
- **quantity:** Required, 1-1000
- **dosage:** Required, max 50 characters
- **priority:** Required, must be "Low", "Medium", "High", or "Emergency"
- **notes:** Optional, max 500 characters
- **preferredPharmacy:** Optional, max 100 characters
- **urgency:** Required, max 20 characters
- **requiredByDate:** Optional, must be future date
- **patientId:** Required, must exist in Patients table

#### Response:

```json
{
  "medicineRequestId": 105,
  "medicineName": "Amoxicillin 500mg",
  "quantity": 30,
  "dosage": "1 tablet every 8 hours",
  "priority": "High",
  "status": "Pending",
  "notes": "Patient allergic to penicillin alternatives",
  "preferredPharmacy": "City Central Pharmacy",
  "urgency": "Critical",
  "requiredByDate": "2025-12-15T23:59:59",
  "fulfilledDate": null,
  "patientId": 42,
  "patientName": "John Smith",
  "requestDate": "2025-12-10T09:30:00",
  "updatedAt": null,
  "isUrgent": true,
  "daysPending": 0,
  "transactionCount": 0
}
```

#### Business Logic:

1. Validates patient exists and is active
2. Sets default status to "Pending"
3. Calculates computed properties (IsUrgent, DaysPending)
4. Logs creation for audit trail
5. Notifies relevant healthcare providers if urgent

#### HTTP Status Codes:

- **201 Created** - Medicine request created successfully
- **400 Bad Request** - Invalid data or validation failed
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Patient not found

---

### 4. Update Medicine Request `PUT /api/MedicineRequests/{id}`

Updates an existing medicine request. Admin, Manager, or Doctor role required.

#### Path Parameters:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | int | Yes | Medicine Request ID |

#### Request Body:

```json
{
  "medicineName": "Amoxicillin 500mg Capsules",
  "quantity": 40,
  "dosage": "1 capsule every 8 hours",
  "priority": "Emergency",
  "status": "InProgress",
  "notes": "Updated dosage based on weight adjustment",
  "preferredPharmacy": "Hospital Main Pharmacy",
  "urgency": "Life-Threatening",
  "requiredByDate": "2025-12-14T23:59:59"
}
```

#### Response:

```json
{
  "medicineRequestId": 105,
  "medicineName": "Amoxicillin 500mg Capsules",
  "quantity": 40,
  "dosage": "1 capsule every 8 hours",
  "priority": "Emergency",
  "status": "InProgress",
  "notes": "Updated dosage based on weight adjustment",
  "preferredPharmacy": "Hospital Main Pharmacy",
  "urgency": "Life-Threatening",
  "requiredByDate": "2025-12-14T23:59:59",
  "fulfilledDate": null,
  "patientId": 42,
  "patientName": "John Smith",
  "requestDate": "2025-12-10T09:30:00",
  "updatedAt": "2025-12-11T16:45:00",
  "isUrgent": true,
  "daysPending": 1,
  "transactionCount": 0
}
```

#### Partial Update Support:

- Only provided fields are updated
- Null values are ignored (not set to null)
- Status transitions validated based on workflow rules
- UpdatedAt timestamp automatically set

#### HTTP Status Codes:

- **200 OK** - Success
- **400 Bad Request** - Invalid data
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Medicine request not found

---

### 5. Delete Medicine Request `DELETE /api/MedicineRequests/{id}`

Permanently deletes a medicine request. Admin role only.

#### Path Parameters:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | int | Yes | Medicine Request ID |

#### Response:

```
204 No Content
```

#### Deletion Logic:

1. Validates request exists
2. Checks if request has associated transactions (may block deletion)
3. Removes medicine request from database
4. Maintains audit log for compliance
5. Notifies relevant parties if request was active

#### HTTP Status Codes:

- **204 No Content** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions (Admin only)
- **404 Not Found** - Medicine request not found
- **409 Conflict** - Cannot delete (has transactions or active status)

---

### 6. Update Medicine Request Status `PATCH /api/MedicineRequests/{id}/status`

Updates the status of a medicine request. Admin, Manager, or Doctor role required.

#### Path Parameters:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | int | Yes | Medicine Request ID |

#### Request Body:

```json
{
  "status": "Fulfilled",
  "notes": "Medication delivered to patient at home address"
}
```

#### Response:

```json
{
  "medicineRequestId": 105,
  "medicineName": "Amoxicillin 500mg Capsules",
  "quantity": 40,
  "dosage": "1 capsule every 8 hours",
  "priority": "Emergency",
  "status": "Fulfilled",
  "notes": "Medication delivered to patient at home address",
  "preferredPharmacy": "Hospital Main Pharmacy",
  "urgency": "Life-Threatening",
  "requiredByDate": "2025-12-14T23:59:59",
  "fulfilledDate": "2025-12-11T16:45:00",
  "patientId": 42,
  "patientName": "John Smith",
  "requestDate": "2025-12-10T09:30:00",
  "updatedAt": "2025-12-11T16:45:00",
  "isUrgent": true,
  "daysPending": 1,
  "transactionCount": 1
}
```

#### Status Workflow:

- **Pending** → **Approved** → **InProgress** → **Fulfilled**
- Any status → **Cancelled** (with appropriate authorization)
- **Fulfilled** status automatically sets FulfilledDate
- Status changes logged for audit trail

#### HTTP Status Codes:

- **200 OK** - Success
- **400 Bad Request** - Invalid status transition
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Medicine request not found

---

### 7. Get Medicine Request Statistics `GET /api/MedicineRequests/stats`

Retrieves comprehensive medicine request statistics. Admin, Manager, or Doctor role required.

#### Response:

```json
{
  "totalRequests": 245,
  "pendingRequests": 45,
  "approvedRequests": 60,
  "inProgressRequests": 35,
  "fulfilledRequests": 95,
  "cancelledRequests": 10,
  "urgentRequests": 25,
  "emergencyRequests": 8,
  "statusCount": {
    "Pending": 45,
    "Approved": 60,
    "InProgress": 35,
    "Fulfilled": 95,
    "Cancelled": 10
  },
  "priorityCount": {
    "Low": 120,
    "Medium": 85,
    "High": 32,
    "Emergency": 8
  },
  "averageDaysPending": 2,
  "overdueRequests": 12
}
```

#### Statistics Included:

- **Total Requests:** Count of all medicine requests
- **Status Distribution:** Breakdown by workflow status
- **Priority Distribution:** Breakdown by priority level
- **Urgent/Emergency Count:** High-priority request counts
- **Average Days Pending:** Mean processing time
- **Overdue Requests:** Requests past RequiredByDate

#### HTTP Status Codes:

- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

### 8. Get Urgent Medicine Requests `GET /api/MedicineRequests/urgent`

Retrieves all urgent medicine requests (High or Emergency priority) that are not fulfilled or cancelled. Admin, Manager, or Doctor role required.

#### Response:

```json
[
  {
    "medicineRequestId": 105,
    "medicineName": "Amoxicillin 500mg Capsules",
    "quantity": 40,
    "dosage": "1 capsule every 8 hours",
    "priority": "Emergency",
    "status": "InProgress",
    "urgency": "Life-Threatening",
    "requiredByDate": "2025-12-14T23:59:59",
    "patientId": 42,
    "patientName": "John Smith",
    "requestDate": "2025-12-10T09:30:00",
    "isUrgent": true,
    "daysPending": 1,
    "transactionCount": 0
  }
]
```

#### Urgency Criteria:

- Priority = "High" or "Emergency"
- Status ≠ "Fulfilled" and ≠ "Cancelled"
- Sorted by priority (Emergency first) then RequiredByDate
- Real-time updates for critical care

#### HTTP Status Codes:

- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

### 9. Get Overdue Medicine Requests `GET /api/MedicineRequests/overdue`

Retrieves all medicine requests past their RequiredByDate that are not fulfilled or cancelled. Admin, Manager, or Doctor role required.

#### Response:

```json
[
  {
    "medicineRequestId": 89,
    "medicineName": "Insulin Glargine",
    "quantity": 1,
    "dosage": "10 units daily",
    "priority": "High",
    "status": "Approved",
    "urgency": "Critical",
    "requiredByDate": "2025-12-09T23:59:59",
    "patientId": 23,
    "patientName": "Maria Garcia",
    "requestDate": "2025-12-05T14:20:00",
    "isUrgent": true,
    "daysPending": 6,
    "transactionCount": 0
  }
]
```

#### Overdue Criteria:

- RequiredByDate < Current DateTime
- Status ≠ "Fulfilled" and ≠ "Cancelled"
- Sorted by RequiredByDate (most overdue first)
- Includes escalation notifications

#### HTTP Status Codes:

- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

### 10. Get Medicine Requests by Patient `GET /api/MedicineRequests/patient/{patientId}`

Retrieves all medicine requests for a specific patient. Accessible by Admin, Manager, Doctor, or the patient themselves.

#### Path Parameters:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| patientId | int | Yes | Patient ID |

#### Response:

```json
[
  {
    "medicineRequestId": 105,
    "medicineName": "Amoxicillin 500mg Capsules",
    "quantity": 40,
    "dosage": "1 capsule every 8 hours",
    "priority": "Emergency",
    "status": "Fulfilled",
    "urgency": "Life-Threatening",
    "requiredByDate": "2025-12-14T23:59:59",
    "fulfilledDate": "2025-12-11T16:45:00",
    "patientId": 42,
    "patientName": "John Smith",
    "requestDate": "2025-12-10T09:30:00",
    "isUrgent": true,
    "daysPending": 1,
    "transactionCount": 1
  }
]
```

#### Access Control:

- Patients can only view their own requests
- Doctors can view requests for their patients
- Admin/Manager can view requests for any patient
- Sensitive medical history protected

#### HTTP Status Codes:

- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Patient not found or no requests

---

### 11. Fulfill Medicine Request `POST /api/MedicineRequests/{id}/fulfill`

Marks a medicine request as fulfilled. Admin, Manager, or Doctor role required.

#### Path Parameters:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | int | Yes | Medicine Request ID |

#### Response:

```json
{
  "success": true,
  "message": "Medicine request fulfilled successfully"
}
```

#### Fulfillment Logic:

1. Validates request exists and is in fulfillable state
2. Updates status to "Fulfilled"
3. Sets FulfilledDate to current timestamp
4. Creates transaction record for audit trail
5. Notifies patient and healthcare provider
6. Updates inventory if integrated with pharmacy system

#### HTTP Status Codes:

- **200 OK** - Success
- **400 Bad Request** - Already fulfilled or invalid state
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Medicine request not found

---

### 12. Cancel Medicine Request `POST /api/MedicineRequests/{id}/cancel`

Cancels a medicine request. Accessible by Admin, Manager, Doctor, or the patient who owns the request.

#### Path Parameters:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | int | Yes | Medicine Request ID |

#### Response:

```json
{
  "success": true,
  "message": "Medicine request cancelled successfully"
}
```

#### Cancellation Logic:

1. Validates request exists and is cancellable
2. Updates status to "Cancelled"
3. Sets UpdatedAt timestamp
4. Adds cancellation reason to notes if provided
5. Notifies all involved parties
6. May trigger restocking if inventory was allocated

#### HTTP Status Codes:

- **200 OK** - Success
- **400 Bad Request** - Already fulfilled or cannot be cancelled
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Medicine request not found

---

## 📦 Data Transfer Objects (DTOs)

### CreateMedicineRequestDto

```csharp
public class CreateMedicineRequestDto
{
    [Required(ErrorMessage = "Medicine name is required")]
    [StringLength(100, MinimumLength = 3, 
     ErrorMessage = "Medicine name must be between 3 and 100 characters")]
    public string MedicineName { get; set; } = string.Empty;

    [Required(ErrorMessage = "Quantity is required")]
    [Range(1, 1000, ErrorMessage = "Quantity must be between 1 and 1000")]
    public int Quantity { get; set; }

    [Required(ErrorMessage = "Dosage is required")]
    [StringLength(50, ErrorMessage = "Dosage cannot exceed 50 characters")]
    public string Dosage { get; set; } = string.Empty;

    [Required(ErrorMessage = "Priority is required")]
    [RegularExpression("^(Low|Medium|High|Emergency)$", 
     ErrorMessage = "Priority must be Low, Medium, High, or Emergency")]
    public string Priority { get; set; } = "Medium";

    [StringLength(500, ErrorMessage = "Notes cannot exceed 500 characters")]
    public string? Notes { get; set; }

    [StringLength(100, ErrorMessage = "Preferred pharmacy cannot exceed 100 characters")]
    public string? PreferredPharmacy { get; set; }

    [Required(ErrorMessage = "Urgency is required")]
    [StringLength(20, ErrorMessage = "Urgency cannot exceed 20 characters")]
    public string Urgency { get; set; } = "Normal";

    public DateTime? RequiredByDate { get; set; }

    [Required(ErrorMessage = "Patient ID is required")]
    public int PatientId { get; set; }
}
```

### MedicineRequestDto

```csharp
public class MedicineRequestDto
{
    public int MedicineRequestId { get; set; }
    public string MedicineName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public string Dosage { get; set; } = string.Empty;
    public string Priority { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public string? Notes { get; set; }
    public string? PreferredPharmacy { get; set; }
    public string Urgency { get; set; } = string.Empty;
    public DateTime? RequiredByDate { get; set; }
    public DateTime? FulfilledDate { get; set; }
    public int PatientId { get; set; }
    public string PatientName { get; set; } = string.Empty;
    public DateTime RequestDate { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public bool IsUrgent { get; set; }
    public int DaysPending { get; set; }
    public int TransactionCount { get; set; }
}
```

### MedicineRequestFilterDto

```csharp
public class MedicineRequestFilterDto
{
    public string? Search { get; set; }
    public string? MedicineName { get; set; }
    public string? Status { get; set; }
    public string? Priority { get; set; }
    public string? Urgency { get; set; }
    public int? PatientId { get; set; }
    public bool? IsUrgent { get; set; }
    public DateTime? RequestDateFrom { get; set; }
    public DateTime? RequestDateTo { get; set; }
    public DateTime? RequiredByDateFrom { get; set; }
    public DateTime? RequiredByDateTo { get; set; }

    // Pagination
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 20;

    // Sorting
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = false;
}
```

### UpdateMedicineRequestDto

```csharp
public class UpdateMedicineRequestDto
{
    [StringLength(100, MinimumLength = 3, 
     ErrorMessage = "Medicine name must be between 3 and 100 characters")]
    public string? MedicineName { get; set; }

    [Range(1, 1000, ErrorMessage = "Quantity must be between 1 and 1000")]
    public int? Quantity { get; set; }

    [StringLength(50, ErrorMessage = "Dosage cannot exceed 50 characters")]
    public string? Dosage { get; set; }

    [RegularExpression("^(Low|Medium|High|Emergency)$", 
     ErrorMessage = "Priority must be Low, Medium, High, or Emergency")]
    public string? Priority { get; set; }

    [RegularExpression("^(Pending|Approved|InProgress|Fulfilled|Cancelled)$", 
     ErrorMessage = "Invalid status")]
    public string? Status { get; set; }

    [StringLength(500, ErrorMessage = "Notes cannot exceed 500 characters")]
    public string? Notes { get; set; }

    [StringLength(100, ErrorMessage = "Preferred pharmacy cannot exceed 100 characters")]
    public string? PreferredPharmacy { get; set; }

    [StringLength(20, ErrorMessage = "Urgency cannot exceed 20 characters")]
    public string? Urgency { get; set; }

    public DateTime? RequiredByDate { get; set; }
    public DateTime? FulfilledDate { get; set; }
}
```

### UpdateMedicineRequestStatusDto

```csharp
public class UpdateMedicineRequestStatusDto
{
    [Required(ErrorMessage = "Status is required")]
    [RegularExpression("^(Pending|Approved|InProgress|Fulfilled|Cancelled)$", 
     ErrorMessage = "Invalid status")]
    public string Status { get; set; } = string.Empty;

    [StringLength(500, ErrorMessage = "Notes cannot exceed 500 characters")]
    public string? Notes { get; set; }
}
```

### MedicineRequestStatsDto

```csharp
public class MedicineRequestStatsDto
{
    public int TotalRequests { get; set; }
    public int PendingRequests { get; set; }
    public int ApprovedRequests { get; set; }
    public int InProgressRequests { get; set; }
    public int FulfilledRequests { get; set; }
    public int CancelledRequests { get; set; }
    public int UrgentRequests { get; set; }
    public int EmergencyRequests { get; set; }
    public Dictionary<string, int> StatusCount { get; set; } = new();
    public Dictionary<string, int> PriorityCount { get; set; } = new();
    public int AverageDaysPending { get; set; }
    public int OverdueRequests { get; set; }
}
```

---

## 🔧 Service Layer

### IMedicineRequestService Interface

```csharp
public interface IMedicineRequestService
{
    Task<PagedResult<MedicineRequestDto>> GetMedicineRequestsAsync(
        MedicineRequestFilterDto filter);
    
    Task<MedicineRequestDto?> GetMedicineRequestByIdAsync(int id);
    
    Task<MedicineRequestDto> CreateMedicineRequestAsync(
        CreateMedicineRequestDto createMedicineRequestDto);
    
    Task<MedicineRequestDto?> UpdateMedicineRequestAsync(
        int id, UpdateMedicineRequestDto updateMedicineRequestDto);
    
    Task<bool> DeleteMedicineRequestAsync(int id);
    
    Task<MedicineRequestDto?> UpdateStatusAsync(
        int id, UpdateMedicineRequestStatusDto updateStatusDto);
    
    Task<MedicineRequestStatsDto> GetMedicineRequestStatsAsync();
    
    Task<IEnumerable<MedicineRequestDto>> GetUrgentMedicineRequestsAsync();
    
    Task<IEnumerable<MedicineRequestDto>> GetOverdueMedicineRequestsAsync();
    
    Task<IEnumerable<MedicineRequestDto>> GetMedicineRequestsByPatientAsync(int patientId);
    
    Task<bool> FulfillMedicineRequestAsync(int id);
    
    Task<bool> CancelMedicineRequestAsync(int id);
}
```

### Key Service Methods

#### CreateMedicineRequestAsync

```csharp
public async Task<MedicineRequestDto> CreateMedicineRequestAsync(
    CreateMedicineRequestDto createMedicineRequestDto)
{
    // Patient validation
    var patient = await _context.Patients
        .Include(p => p.User)
        .FirstOrDefaultAsync(p => p.PatientId == createMedicineRequestDto.PatientId);
    
    if (patient == null)
        throw new ArgumentException(
            $"Patient with ID {createMedicineRequestDto.PatientId} not found");
    
    // Create medicine request
    var medicineRequest = new MedicineRequest
    {
        MedicineName = createMedicineRequestDto.MedicineName,
        Quantity = createMedicineRequestDto.Quantity,
        Dosage = createMedicineRequestDto.Dosage,
        Priority = createMedicineRequestDto.Priority,
        Status = "Pending",
        Notes = createMedicineRequestDto.Notes,
        PreferredPharmacy = createMedicineRequestDto.PreferredPharmacy,
        Urgency = createMedicineRequestDto.Urgency,
        RequiredByDate = createMedicineRequestDto.RequiredByDate,
        PatientId = createMedicineRequestDto.PatientId,
        RequestDate = DateTime.UtcNow
    };
    
    _context.MedicineRequests.Add(medicineRequest);
    await _context.SaveChangesAsync();
    
    // Log and notify
    _logger.LogInformation(
        "Medicine request created for patient {PatientName}: {MedicineName}",
        $"{patient.User.FirstName} {patient.User.LastName}", 
        medicineRequest.MedicineName);
    
    // Return DTO
    return new MedicineRequestDto
    {
        MedicineRequestId = medicineRequest.MedicineRequestId,
        MedicineName = medicineRequest.MedicineName,
        Quantity = medicineRequest.Quantity,
        Dosage = medicineRequest.Dosage,
        Priority = medicineRequest.Priority,
        Status = medicineRequest.Status,
        Notes = medicineRequest.Notes,
        PreferredPharmacy = medicineRequest.PreferredPharmacy,
        Urgency = medicineRequest.Urgency,
        RequiredByDate = medicineRequest.RequiredByDate,
        PatientId = medicineRequest.PatientId,
        PatientName = $"{patient.User.FirstName} {patient.User.LastName}",
        RequestDate = medicineRequest.RequestDate,
        IsUrgent = medicineRequest.IsUrgent,
        DaysPending = medicineRequest.DaysPending,
        TransactionCount = 0
    };
}
```

#### GetMedicineRequestStatsAsync

```csharp
public async Task<MedicineRequestStatsDto> GetMedicineRequestStatsAsync()
{
    var medicineRequests = await _context.MedicineRequests.ToListAsync();
    
    var statusCount = await _context.MedicineRequests
        .GroupBy(mr => mr.Status)
        .Select(g => new { Status = g.Key, Count = g.Count() })
        .ToDictionaryAsync(x => x.Status, x => x.Count);
    
    var priorityCount = await _context.MedicineRequests
        .GroupBy(mr => mr.Priority)
        .Select(g => new { Priority = g.Key, Count = g.Count() })
        .ToDictionaryAsync(x => x.Priority, x => x.Count);
    
    var averageDaysPending = medicineRequests.Any() ?
        (int)medicineRequests.Average(mr => mr.DaysPending) : 0;
    
    var overdueRequests = medicineRequests.Count(mr =>
        mr.RequiredByDate.HasValue &&
        mr.RequiredByDate.Value < DateTime.UtcNow &&
        mr.Status != "Fulfilled" &&
        mr.Status != "Cancelled");
    
    return new MedicineRequestStatsDto
    {
        TotalRequests = medicineRequests.Count,
        PendingRequests = medicineRequests.Count(mr => mr.Status == "Pending"),
        ApprovedRequests = medicineRequests.Count(mr => mr.Status == "Approved"),
        InProgressRequests = medicineRequests.Count(mr => mr.Status == "InProgress"),
        FulfilledRequests = medicineRequests.Count(mr => mr.Status == "Fulfilled"),
        CancelledRequests = medicineRequests.Count(mr => mr.Status == "Cancelled"),
        UrgentRequests = medicineRequests.Count(mr => mr.Priority == "High"),
        EmergencyRequests = medicineRequests.Count(mr => mr.Priority == "Emergency"),
        StatusCount = statusCount,
        PriorityCount = priorityCount,
        AverageDaysPending = averageDaysPending,
        OverdueRequests = overdueRequests
    };
}
```

---

## 🏗️ Architecture Patterns

### Domain-Driven Design

```csharp
public class MedicineRequest : IAggregateRoot
{
    public int MedicineRequestId { get; private set; }
    public string MedicineName { get; private set; }
    public string Priority { get; private set; }
    public string Status { get; private set; }
    public bool IsUrgent { get; private set; }
    public DateTime? RequiredByDate { get; private set; }
    
    public void UpdatePriority(string priority)
    {
        if (!IsValidPriority(priority))
            throw new ArgumentException("Invalid priority level");
        
        Priority = priority;
        IsUrgent = priority == "High" || priority == "Emergency";
        AddDomainEvent(new MedicineRequestPriorityUpdatedEvent(this));
    }
    
    public void UpdateStatus(string status, string notes = null)
    {
        if (!IsValidStatusTransition(Status, status))
            throw new InvalidOperationException("Invalid status transition");
        
        Status = status;
        
        if (status == "Fulfilled")
            FulfilledDate = DateTime.UtcNow;
        
        AddDomainEvent(new MedicineRequestStatusUpdatedEvent(this, notes));
    }
    
    public void MarkAsUrgent(string reason)
    {
        if (Priority != "High" && Priority != "Emergency")
        {
            Priority = "Emergency";
            IsUrgent = true;
            AddDomainEvent(new MedicineRequestEscalatedEvent(this, reason));
        }
    }
    
    private bool IsValidPriority(string priority)
    {
        var validPriorities = new[] { "Low", "Medium", "High", "Emergency" };
        return validPriorities.Contains(priority);
    }
    
    private bool IsValidStatusTransition(string currentStatus, string newStatus)
    {
        var validTransitions = new Dictionary<string, string[]>
        {
            ["Pending"] = new[] { "Approved", "Cancelled" },
            ["Approved"] = new[] { "InProgress", "Cancelled" },
            ["InProgress"] = new[] { "Fulfilled", "Cancelled" },
            ["Fulfilled"] = new string[0],
            ["Cancelled"] = new string[0]
        };
        
        return validTransitions[currentStatus].Contains(newStatus);
    }
}
```

### CQRS Pattern for Medicine Requests

```csharp
public interface IMedicineRequestQueryService
{
    Task<MedicineRequestDetailDto> GetMedicineRequestDetailsAsync(int requestId);
    Task<PagedResult<MedicineRequestSearchResultDto>> SearchMedicineRequestsAsync(
        MedicineRequestSearchQuery query);
    Task<IEnumerable<MedicineRequestTimelineDto>> GetMedicineRequestTimelineAsync(
        int requestId);
    Task<MedicineRequestAnalyticsDto> GetMedicineRequestAnalyticsAsync(
        AnalyticsQuery query);
}

public interface IMedicineRequestCommandService
{
    Task<int> CreateMedicineRequestAsync(CreateMedicineRequestCommand command);
    Task UpdateMedicineRequestAsync(UpdateMedicineRequestCommand command);
    Task UpdateMedicineRequestStatusAsync(UpdateStatusCommand command);
    Task FulfillMedicineRequestAsync(FulfillMedicineRequestCommand command);
    Task CancelMedicineRequestAsync(CancelMedicineRequestCommand command);
}
```

---

## 🔒 Security & Privacy

### Medical Data Protection

```csharp
public class MedicineRequestProtectionService
{
    private readonly IDataProtector _protector;
    
    public MedicineRequestProtectionService(IDataProtectionProvider provider)
    {
        _protector = provider.CreateProtector("MedicineRequests");
    }
    
    public string ProtectSensitiveNotes(string notes)
    {
        // Encrypt sensitive medical notes
        return _protector.Protect(notes);
    }
    
    public string UnprotectSensitiveNotes(string protectedNotes)
    {
        // Decrypt for authorized access
        return _protector.Unprotect(protectedNotes);
    }
    
    public string MaskPatientInfo(string patientInfo)
    {
        // Display masked version for privacy
        if (string.IsNullOrEmpty(patientInfo) || patientInfo.Length < 3)
            return "***";
        
        var visiblePart = patientInfo.Substring(0, Math.Min(2, patientInfo.Length));
        var maskedPart = new string('*', Math.Max(patientInfo.Length - 2, 0));
        return $"{visiblePart}{maskedPart}";
    }
}
```

### Role-Based Access Control

```csharp
public class MedicineRequestAuthorizationHandler 
    : AuthorizationHandler<MedicineRequestAccessRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MedicineRequestAccessRequirement requirement)
    {
        var user = context.User;
        var requestId = requirement.RequestId;
        
        // Admin has full access
        if (user.IsInRole("Admin"))
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }
        
        // Manager can access most operations
        if (user.IsInRole("Manager") && requirement.Operation != "Delete")
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }
        
        // Doctor can access their patients' requests
        if (user.IsInRole("Doctor"))
        {
            var doctorId = user.GetDoctorId();
            var patientDoctorId = GetPatientDoctorId(requestId);
            
            if (doctorId == patientDoctorId)
            {
                context.Succeed(requirement);
                return Task.CompletedTask;
            }
        }
        
        // Patient can access their own requests
        if (user.IsInRole("Patient"))
        {
            var patientId = user.GetPatientId();
            var requestPatientId = GetRequestPatientId(requestId);
            
            if (patientId == requestPatientId && 
                requirement.Operation != "Delete")
            {
                context.Succeed(requirement);
                return Task.CompletedTask;
            }
        }
        
        return Task.CompletedTask;
    }
}
```

---

## ⚡ Performance Optimization

### Database Indexing Strategy

```sql
-- Essential indexes for MedicineRequests table
CREATE INDEX IX_MedicineRequests_PatientId ON MedicineRequests(PatientId);
CREATE INDEX IX_MedicineRequests_Status ON MedicineRequests(Status);
CREATE INDEX IX_MedicineRequests_Priority ON MedicineRequests(Priority);
CREATE INDEX IX_MedicineRequests_RequiredByDate ON MedicineRequests(RequiredByDate);
CREATE INDEX IX_MedicineRequests_RequestDate ON MedicineRequests(RequestDate);
CREATE INDEX IX_MedicineRequests_FulfilledDate ON MedicineRequests(FulfilledDate);
CREATE INDEX IX_MedicineRequests_IsUrgent ON MedicineRequests(
    CASE WHEN Priority IN ('High', 'Emergency') THEN 1 ELSE 0 END
);

-- Composite indexes for common queries
CREATE INDEX IX_MedicineRequests_Search ON MedicineRequests(
    Status, Priority, RequestDate, PatientId
);
CREATE INDEX IX_MedicineRequests_UrgentOverdue ON MedicineRequests(
    Priority, RequiredByDate, Status
) WHERE Status NOT IN ('Fulfilled', 'Cancelled');
```

### Caching Strategy

```csharp
public class MedicineRequestCacheService
{
    private readonly IMemoryCache _memoryCache;
    private readonly IDistributedCache _distributedCache;
    
    public async Task<MedicineRequestDto> GetMedicineRequestWithCacheAsync(int requestId)
    {
        var cacheKey = $"medicinerequest_{requestId}";
        
        // Try memory cache first
        if (_memoryCache.TryGetValue(cacheKey, out MedicineRequestDto cachedRequest))
            return cachedRequest;
        
        // Try distributed cache
        var distributedCacheData = await _distributedCache.GetStringAsync(cacheKey);
        if (distributedCacheData != null)
        {
            var request = JsonSerializer.Deserialize<MedicineRequestDto>(distributedCacheData);
            _memoryCache.Set(cacheKey, request, TimeSpan.FromMinutes(5));
            return request;
        }
        
        // Load from database
        var request = await LoadMedicineRequestFromDatabaseAsync(requestId);
        
        // Cache in both memory and distributed cache
        var cacheOptions = new MemoryCacheEntryOptions()
            .SetAbsoluteExpiration(TimeSpan.FromMinutes(15))
            .SetSlidingExpiration(TimeSpan.FromMinutes(5));
        
        _memoryCache.Set(cacheKey, request, cacheOptions);
        
        await _distributedCache.SetStringAsync(
            cacheKey,
            JsonSerializer.Serialize(request),
            new DistributedCacheEntryOptions 
            { 
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30) 
            });
        
        return request;
    }
    
    public async Task InvalidateMedicineRequestCacheAsync(int requestId)
    {
        var cacheKey = $"medicinerequest_{requestId}";
        _memoryCache.Remove(cacheKey);
        await _distributedCache.RemoveAsync(cacheKey);
    }
}
```

### Query Optimization Techniques

```csharp
public class OptimizedMedicineRequestQuery
{
    public async Task<PagedResult<MedicineRequestSearchResultDto>> 
        SearchMedicineRequestsOptimizedAsync(MedicineRequestSearchQuery query)
    {
        // Use compiled query for performance
        var compiledQuery = EF.CompileAsyncQuery(
            (ApplicationDbContext context, string medicineName, string status, 
             string priority, int? patientId) =>
            context.MedicineRequests
                .AsNoTracking()
                .Where(mr =>
                    (string.IsNullOrEmpty(medicineName) || 
                     mr.MedicineName.Contains(medicineName)) &&
                    (string.IsNullOrEmpty(status) || mr.Status == status) &&
                    (string.IsNullOrEmpty(priority) || mr.Priority == priority) &&
                    (!patientId.HasValue || mr.PatientId == patientId.Value))
                .Select(mr => new MedicineRequestSearchResultDto
                {
                    MedicineRequestId = mr.MedicineRequestId,
                    MedicineName = mr.MedicineName,
                    Quantity = mr.Quantity,
                    Priority = mr.Priority,
                    Status = mr.Status,
                    RequiredByDate = mr.RequiredByDate,
                    PatientId = mr.PatientId,
                    RequestDate = mr.RequestDate,
                    IsUrgent = mr.IsUrgent
                })
        );
        
        var results = await compiledQuery(
            _context, query.MedicineName, query.Status, 
            query.Priority, query.PatientId)
            .Skip((query.Page - 1) * query.PageSize)
            .Take(query.PageSize)
            .ToListAsync();
        
        var totalCount = await _context.MedicineRequests
            .CountAsync(mr =>
                (string.IsNullOrEmpty(query.MedicineName) || 
                 mr.MedicineName.Contains(query.MedicineName)) &&
                (string.IsNullOrEmpty(query.Status) || mr.Status == query.Status) &&
                (string.IsNullOrEmpty(query.Priority) || mr.Priority == query.Priority) &&
                (!query.PatientId.HasValue || mr.PatientId == query.PatientId.Value));
        
        return new PagedResult<MedicineRequestSearchResultDto>(
            results, totalCount, query.Page, query.PageSize);
    }
}
```

---

## 🔗 Integration Points

### With Pharmacy Inventory System

```csharp
public class PharmacyIntegrationService
{
    public async Task<InventoryCheckResult> CheckMedicineAvailabilityAsync(
        string medicineName, int quantity, string pharmacyId = null)
    {
        var medicineRequest = new MedicineAvailabilityRequest
        {
            MedicineName = medicineName,
            Quantity = quantity,
            Priority = "Normal",
            RequestDate = DateTime.UtcNow
        };
        
        if (!string.IsNullOrEmpty(pharmacyId))
            medicineRequest.PreferredPharmacyId = pharmacyId;
        
        // Call pharmacy inventory API
        var response = await _pharmacyClient.CheckAvailabilityAsync(medicineRequest);
        
        return new InventoryCheckResult
        {
            IsAvailable = response.IsAvailable,
            AvailableQuantity = response.AvailableQuantity,
            EstimatedDeliveryTime = response.EstimatedDeliveryTime,
            AlternativePharmacies = response.AlternativePharmacies,
            AlternativeMedicines = response.AlternativeMedicines
        };
    }
    
    public async Task<FulfillmentResult> FulfillMedicineRequestAsync(
        int medicineRequestId, string pharmacyId)
    {
        var medicineRequest = await _medicineRequestService
            .GetMedicineRequestByIdAsync(medicineRequestId);
        
        if (medicineRequest == null)
            throw new ArgumentException("Medicine request not found");
        
        var fulfillmentRequest = new PharmacyFulfillmentRequest
        {
            MedicineRequestId = medicineRequestId,
            MedicineName = medicineRequest.MedicineName,
            Quantity = medicineRequest.Quantity,
            Dosage = medicineRequest.Dosage,
            PatientId = medicineRequest.PatientId,
            PatientName = medicineRequest.PatientName,
            DeliveryAddress = await GetPatientDeliveryAddressAsync(
                medicineRequest.PatientId),
            Urgency = medicineRequest.Urgency,
            RequiredByDate = medicineRequest.RequiredByDate
        };
        
        // Submit to pharmacy system
        var fulfillmentResponse = await _pharmacyClient
            .SubmitFulfillmentRequestAsync(fulfillmentRequest);
        
        // Update medicine request status
        await _medicineRequestService.UpdateStatusAsync(
            medicineRequestId, 
            new UpdateMedicineRequestStatusDto 
            { 
                Status = "InProgress",
                Notes = $"Submitted to pharmacy: {pharmacyId}. " +
                       $"Tracking: {fulfillmentResponse.TrackingNumber}"
            });
        
        return fulfillmentResponse;
    }
}
```

### With Prescription Management System

```csharp
public class PrescriptionIntegrationService
{
    public async Task<PrescriptionValidationResult> ValidateMedicineRequestAsync(
        CreateMedicineRequestDto requestDto)
    {
        // Check for drug interactions
        var interactions = await _drugInteractionService
            .CheckInteractionsAsync(requestDto.MedicineName, requestDto.PatientId);
        
        // Validate dosage against patient data
        var dosageValidation = await _dosageValidator
            .ValidateDosageAsync(requestDto.Dosage, requestDto.PatientId);
        
        // Check for patient allergies
        var allergyCheck = await _allergyService
            .CheckMedicineAllergiesAsync(requestDto.MedicineName, requestDto.PatientId);
        
        return new PrescriptionValidationResult
        {
            IsValid = interactions.IsSafe && 
                     dosageValidation.IsValid && 
                     allergyCheck.IsSafe,
            DrugInteractions = interactions,
            DosageValidation = dosageValidation,
            AllergyCheck = allergyCheck,
            Recommendations = GenerateRecommendations(
                interactions, dosageValidation, allergyCheck)
        };
    }
    
    public async Task<string> GeneratePrescriptionPdfAsync(int medicineRequestId)
    {
        var medicineRequest = await _medicineRequestService
            .GetMedicineRequestByIdAsync(medicineRequestId);
        
        var patient = await _patientService
            .GetPatientByIdAsync(medicineRequest.PatientId);
        
        var doctor = await _doctorService
            .GetDoctorByPatientIdAsync(medicineRequest.PatientId);
        
        var prescription = new PrescriptionDocument
        {
            PrescriptionId = $"RX-{medicineRequestId:000000}",
            IssueDate = DateTime.UtcNow,
            Patient = patient,
            Doctor = doctor,
            MedicineRequests = new List<MedicineRequestDto> { medicineRequest },
            Instructions = GeneratePrescriptionInstructions(medicineRequest),
            RefillsAllowed = CalculateRefills(medicineRequest),
            ExpiryDate = DateTime.UtcNow.AddDays(30)
        };
        
        // Generate PDF document
        var pdfBytes = await _pdfGenerator
            .GeneratePrescriptionPdfAsync(prescription);
        
        // Store in document repository
        var documentId = await _documentRepository
            .StorePrescriptionAsync(pdfBytes, medicineRequestId);
        
        return documentId;
    }
}
```

---

## 🚨 Error Handling & Validation

### Custom Exceptions

```csharp
public class MedicineRequestException : Exception
{
    public MedicineRequestException(string message) : base(message) { }
}

public class MedicineRequestNotFoundException : MedicineRequestException
{
    public MedicineRequestNotFoundException(int requestId)
        : base($"Medicine request with ID {requestId} not found") { }
}

public class InvalidMedicineRequestStatusException : MedicineRequestException
{
    public InvalidMedicineRequestStatusException(string currentStatus, string newStatus)
        : base($"Cannot transition from {currentStatus} to {newStatus}") { }
}

public class MedicineRequestAccessDeniedException : MedicineRequestException
{
    public MedicineRequestAccessDeniedException(int requestId, int userId)
        : base($"User {userId} does not have access to medicine request {requestId}") { }
}

public class PatientNotFoundException : MedicineRequestException
{
    public PatientNotFoundException(int patientId)
        : base($"Patient with ID {patientId} not found") { }
}

public class PharmacyIntegrationException : MedicineRequestException
{
    public PharmacyIntegrationException(string message) : base(message) { }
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
        catch (MedicineRequestNotFoundException ex)
        {
            context.Response.StatusCode = 404;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "MedicineRequestNotFound",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
        catch (InvalidMedicineRequestStatusException ex)
        {
            context.Response.StatusCode = 400;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "InvalidStatusTransition",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
        catch (MedicineRequestAccessDeniedException ex)
        {
            context.Response.StatusCode = 403;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "AccessDenied",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
        catch (PatientNotFoundException ex)
        {
            context.Response.StatusCode = 404;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "PatientNotFound",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
    }
}
```

### Validation Rules

```csharp
public class MedicineRequestValidator : AbstractValidator<CreateMedicineRequestDto>
{
    public MedicineRequestValidator()
    {
        RuleFor(x => x.MedicineName)
            .NotEmpty().WithMessage("Medicine name is required")
            .Length(3, 100).WithMessage("Medicine name must be 3-100 characters")
            .Must(BeValidMedicineName).WithMessage("Invalid medicine name format");
        
        RuleFor(x => x.Quantity)
            .NotEmpty().WithMessage("Quantity is required")
            .InclusiveBetween(1, 1000).WithMessage("Quantity must be 1-1000");
        
        RuleFor(x => x.Dosage)
            .NotEmpty().WithMessage("Dosage is required")
            .MaximumLength(50).WithMessage("Dosage cannot exceed 50 characters")
            .Must(BeValidDosageFormat).WithMessage("Invalid dosage format");
        
        RuleFor(x => x.Priority)
            .NotEmpty().WithMessage("Priority is required")
            .Must(BeValidPriority).WithMessage(
                "Priority must be Low, Medium, High, or Emergency");
        
        RuleFor(x => x.PatientId)
            .NotEmpty().WithMessage("Patient ID is required")
            .GreaterThan(0).WithMessage("Patient ID must be positive");
        
        RuleFor(x => x.RequiredByDate)
            .GreaterThan(DateTime.UtcNow).When(x => x.RequiredByDate.HasValue)
            .WithMessage("Required by date must be in the future");
        
        RuleFor(x => x.Urgency)
            .MaximumLength(20).WithMessage("Urgency cannot exceed 20 characters");
        
        RuleFor(x => x.Notes)
            .MaximumLength(500).WithMessage("Notes cannot exceed 500 characters");
        
        RuleFor(x => x.PreferredPharmacy)
            .MaximumLength(100).WithMessage(
                "Preferred pharmacy cannot exceed 100 characters");
    }
    
    private bool BeValidMedicineName(string medicineName)
    {
        // Validate medicine name format
        return !string.IsNullOrWhiteSpace(medicineName) &&
               medicineName.All(c => char.IsLetterOrDigit(c) || 
                                     c == ' ' || c == '-' || c == '/');
    }
    
    private bool BeValidDosageFormat(string dosage)
    {
        // Validate dosage format (e.g., "10mg daily", "1 tablet every 8 hours")
        return !string.IsNullOrWhiteSpace(dosage) &&
               dosage.Length <= 50;
    }
    
    private bool BeValidPriority(string priority)
    {
        var validPriorities = new[] { "Low", "Medium", "High", "Emergency" };
        return validPriorities.Contains(priority);
    }
}
```

---

## 📊 Analytics & Reporting

### Advanced Medicine Request Analytics

```csharp
public class MedicineRequestAnalyticsService
{
    public async Task<MedicineRequestPerformanceReport> 
        GetMedicineRequestPerformanceAsync(DateTime startDate, DateTime endDate)
    {
        var medicineRequests = await _context.MedicineRequests
            .Where(mr => mr.RequestDate >= startDate && mr.RequestDate <= endDate)
            .ToListAsync();
        
        var patients = await _context.Patients
            .Include(p => p.User)
            .ToListAsync();
        
        // Calculate metrics
        var totalRequests = medicineRequests.Count;
        var fulfilledRequests = medicineRequests.Count(mr => mr.Status == "Fulfilled");
        var avgFulfillmentTime = medicineRequests
            .Where(mr => mr.FulfilledDate.HasValue)
            .Average(mr => (mr.FulfilledDate.Value - mr.RequestDate).TotalHours);
        
        var priorityDistribution = medicineRequests
            .GroupBy(mr => mr.Priority)
            .ToDictionary(g => g.Key, g => g.Count());
        
        var statusDistribution = medicineRequests
            .GroupBy(mr => mr.Status)
            .ToDictionary(g => g.Key, g => g.Count());
        
        var topMedicines = medicineRequests
            .GroupBy(mr => mr.MedicineName)
            .Select(g => new { Medicine = g.Key, Count = g.Count() })
            .OrderByDescending(x => x.Count)
            .Take(10)
            .ToDictionary(x => x.Medicine, x => x.Count);
        
        var overdueRate = medicineRequests.Any() ?
            (double)medicineRequests.Count(mr => 
                mr.RequiredByDate.HasValue &&
                mr.RequiredByDate.Value < DateTime.UtcNow &&
                mr.Status != "Fulfilled" && mr.Status != "Cancelled") 
            / medicineRequests.Count * 100 : 0;
        
        return new MedicineRequestPerformanceReport
        {
            Period = $"{startDate:yyyy-MM-dd} to {endDate:yyyy-MM-dd}",
            TotalRequests = totalRequests,
            FulfilledRequests = fulfilledRequests,
            FulfillmentRate = totalRequests > 0 ? 
                (double)fulfilledRequests / totalRequests * 100 : 0,
            AverageFulfillmentTimeHours = Math.Round(avgFulfillmentTime, 1),
            PriorityDistribution = priorityDistribution,
            StatusDistribution = statusDistribution,
            TopMedicines = topMedicines,
            OverdueRate = Math.Round(overdueRate, 2),
            
            // Performance metrics
            UrgentResponseTime = CalculateUrgentResponseTime(medicineRequests),
            PharmacyPerformance = await CalculatePharmacyPerformanceAsync(
                startDate, endDate),
            PatientSatisfaction = await CalculatePatientSatisfactionAsync(
                startDate, endDate),
            
            // Recommendations
            Recommendations = GenerateRecommendations(
                totalRequests, fulfilledRequests, overdueRate, avgFulfillmentTime)
        };
    }
    
    private List<string> GenerateRecommendations(
        int totalRequests, int fulfilledRequests, 
        double overdueRate, double avgFulfillmentTime)
    {
        var recommendations = new List<string>();
        
        if (totalRequests > 100 && fulfilledRequests < totalRequests * 0.8)
            recommendations.Add(
                "Improve fulfillment processes to increase completion rate");
        
        if (overdueRate > 10)
            recommendations.Add(
                "Implement better tracking for time-sensitive medication requests");
        
        if (avgFulfillmentTime > 48)
            recommendations.Add(
                "Optimize pharmacy integration to reduce average fulfillment time");
        
        return recommendations;
    }
}
```

### Export Functionality

```csharp
public class MedicineRequestExportService
{
    public async Task<byte[]> ExportMedicineRequestsToExcelAsync(
        MedicineRequestFilterDto filter)
    {
        var medicineRequests = await _medicineRequestService
            .GetMedicineRequestsAsync(filter);
        
        using var package = new ExcelPackage();
        var worksheet = package.Workbook.Worksheets.Add("Medicine Requests");
        
        // Add headers
        worksheet.Cells[1, 1].Value = "Request ID";
        worksheet.Cells[1, 2].Value = "Medicine Name";
        worksheet.Cells[1, 3].Value = "Quantity";
        worksheet.Cells[1, 4].Value = "Dosage";
        worksheet.Cells[1, 5].Value = "Priority";
        worksheet.Cells[1, 6].Value = "Status";
        worksheet.Cells[1, 7].Value = "Patient Name";
        worksheet.Cells[1, 8].Value = "Patient ID";
        worksheet.Cells[1, 9].Value = "Request Date";
        worksheet.Cells[1, 10].Value = "Required By Date";
        worksheet.Cells[1, 11].Value = "Fulfilled Date";
        worksheet.Cells[1, 12].Value = "Urgent";
        worksheet.Cells[1, 13].Value = "Days Pending";
        worksheet.Cells[1, 14].Value = "Preferred Pharmacy";
        worksheet.Cells[1, 15].Value = "Notes";
        
        // Add data
        int row = 2;
        foreach (var request in medicineRequests.Items)
        {
            worksheet.Cells[row, 1].Value = request.MedicineRequestId;
            worksheet.Cells[row, 2].Value = request.MedicineName;
            worksheet.Cells[row, 3].Value = request.Quantity;
            worksheet.Cells[row, 4].Value = request.Dosage;
            worksheet.Cells[row, 5].Value = request.Priority;
            worksheet.Cells[row, 6].Value = request.Status;
            worksheet.Cells[row, 7].Value = request.PatientName;
            worksheet.Cells[row, 8].Value = request.PatientId;
            worksheet.Cells[row, 9].Value = request.RequestDate.ToString("yyyy-MM-dd HH:mm");
            worksheet.Cells[row, 10].Value = request.RequiredByDate?.ToString("yyyy-MM-dd");
            worksheet.Cells[row, 11].Value = request.FulfilledDate?.ToString("yyyy-MM-dd HH:mm");
            worksheet.Cells[row, 12].Value = request.IsUrgent ? "Yes" : "No";
            worksheet.Cells[row, 13].Value = request.DaysPending;
            worksheet.Cells[row, 14].Value = request.PreferredPharmacy;
            worksheet.Cells[row, 15].Value = request.Notes;
            row++;
        }
        
        // Format headers
        using (var range = worksheet.Cells[1, 1, 1, 15])
        {
            range.Style.Font.Bold = true;
            range.Style.Fill.PatternType = ExcelFillStyle.Solid;
            range.Style.Fill.BackgroundColor.SetColor(Color.LightGray);
        }
        
        // Auto-fit columns
        worksheet.Cells[worksheet.Dimension.Address].AutoFitColumns();
        
        return package.GetAsByteArray();
    }
    
    public async Task<byte[]> ExportMedicineRequestDetailsToPdfAsync(int requestId)
    {
        var medicineRequest = await _medicineRequestService
            .GetMedicineRequestByIdAsync(requestId);
        
        if (medicineRequest == null)
            throw new ArgumentException("Medicine request not found");
        
        var document = new Document();
        using var memoryStream = new MemoryStream();
        var writer = PdfWriter.GetInstance(document, memoryStream);
        
        document.Open();
        
        // Add header
        document.Add(new Paragraph("MEDICINE REQUEST DETAILS")
        {
            Alignment = Element.ALIGN_CENTER,
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 18)
        });
        
        document.Add(new Paragraph($"Generated: {DateTime.Now:yyyy-MM-dd HH:mm}"));
        document.Add(Chunk.NEWLINE);
        
        // Add request information
        document.Add(new Paragraph("Request Information")
        {
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14)
        });
        
        var infoTable = new PdfPTable(2)
        {
            WidthPercentage = 100,
            SpacingBefore = 10f,
            SpacingAfter = 10f
        };
        
        infoTable.AddCell("Request ID:");
        infoTable.AddCell(medicineRequest.MedicineRequestId.ToString());
        infoTable.AddCell("Medicine Name:");
        infoTable.AddCell(medicineRequest.MedicineName);
        infoTable.AddCell("Quantity:");
        infoTable.AddCell(medicineRequest.Quantity.ToString());
        infoTable.AddCell("Dosage:");
        infoTable.AddCell(medicineRequest.Dosage);
        infoTable.AddCell("Priority:");
        infoTable.AddCell(medicineRequest.Priority);
        infoTable.AddCell("Status:");
        infoTable.AddCell(medicineRequest.Status);
        infoTable.AddCell("Urgency:");
        infoTable.AddCell(medicineRequest.Urgency);
        
        document.Add(infoTable);
        
        // Add patient information
        document.Add(new Paragraph("Patient Information")
        {
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
            SpacingBefore = 20f
        });
        
        var patientTable = new PdfPTable(2)
        {
            WidthPercentage = 100,
            SpacingBefore = 10f
        };
        
        patientTable.AddCell("Patient ID:");
        patientTable.AddCell(medicineRequest.PatientId.ToString());
        patientTable.AddCell("Patient Name:");
        patientTable.AddCell(medicineRequest.PatientName);
        
        document.Add(patientTable);
        
        // Add dates
        document.Add(new Paragraph("Timeline")
        {
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
            SpacingBefore = 20f
        });
        
        var dateTable = new PdfPTable(2)
        {
            WidthPercentage = 100,
            SpacingBefore = 10f
        };
        
        dateTable.AddCell("Request Date:");
        dateTable.AddCell(medicineRequest.RequestDate.ToString("yyyy-MM-dd HH:mm"));
        dateTable.AddCell("Required By Date:");
        dateTable.AddCell(medicineRequest.RequiredByDate?.ToString("yyyy-MM-dd") ?? "N/A");
        dateTable.AddCell("Fulfilled Date:");
        dateTable.AddCell(medicineRequest.FulfilledDate?.ToString("yyyy-MM-dd HH:mm") ?? "N/A");
        dateTable.AddCell("Days Pending:");
        dateTable.AddCell(medicineRequest.DaysPending.ToString());
        
        document.Add(dateTable);
        
        // Add notes if available
        if (!string.IsNullOrEmpty(medicineRequest.Notes))
        {
            document.Add(new Paragraph("Notes")
            {
                Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
                SpacingBefore = 20f
            });
            
            document.Add(new Paragraph(medicineRequest.Notes)
            {
                SpacingBefore = 10f
            });
        }
        
        document.Close();
        return memoryStream.ToArray();
    }
}
```

---

## ✅ Best Practices

### For API Consumers:

1. **Use Filtering:** Always filter medicine requests by status, priority, or patient when possible
2. **Implement Caching:** Cache frequently accessed medicine request data
3. **Handle Pagination:** Implement proper pagination for large request datasets
4. **Validate Early:** Check patient and medicine validity before submission
5. **Monitor Status:** Track request status changes for timely fulfillment

### For Implementation:

1. **Database Transactions:** Use transactions for request updates and fulfillment
2. **Soft Deletes:** Consider soft delete pattern for audit trails and compliance
3. **Background Jobs:** Process statistics, reports, and notifications asynchronously
4. **Rate Limiting:** Implement rate limiting for high-frequency endpoints
5. **Monitoring:** Track API performance and request fulfillment metrics

### Security Best Practices:

1. **Data Protection:** Encrypt sensitive medical information
2. **Access Control:** Implement strict role-based access control
3. **Input Validation:** Validate all inputs, especially medicine names and dosages
4. **Audit Logging:** Log all medicine request modifications and status changes
5. **Compliance:** Follow HIPAA and medical data retention regulations

---

## 🔮 Future Enhancements

### Planned Features:

#### 1. Advanced Fulfillment Tracking:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/MedicineRequests/{id}/track` | Track fulfillment progress |
| GET | `/api/MedicineRequests/{id}/tracking` | Get tracking information |
| POST | `/api/MedicineRequests/{id}/delivery-update` | Update delivery status |
| GET | `/api/MedicineRequests/{id}/delivery-history` | Get delivery history |
| POST | `/api/MedicineRequests/{id}/confirm-delivery` | Confirm delivery receipt |

#### 2. Prescription Management:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/MedicineRequests/{id}/prescription` | Get prescription details |
| POST | `/api/MedicineRequests/{id}/prescription` | Generate prescription |
| GET | `/api/MedicineRequests/prescriptions/expiring` | Get expiring prescriptions |
| POST | `/api/MedicineRequests/{id}/refill` | Request prescription refill |
| GET | `/api/MedicineRequests/{id}/refill-history` | Get refill history |

#### 3. Integration Endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/MedicineRequests/import` | Bulk import medicine requests |
| GET | `/api/MedicineRequests/export` | Export medicine requests data |
| POST | `/api/MedicineRequests/{id}/verify-pharmacy` | Verify pharmacy availability |
| GET | `/api/MedicineRequests/{id}/alternatives` | Get medicine alternatives |
| POST | `/api/MedicineRequests/{id}/switch-pharmacy` | Switch to different pharmacy |

#### 4. Analytics Features:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/MedicineRequests/analytics/performance` | Get performance analytics |
| GET | `/api/MedicineRequests/analytics/trends` | Get usage trends |
| GET | `/api/MedicineRequests/analytics/forecast` | Get demand forecast |
| GET | `/api/MedicineRequests/analytics/compliance` | Get compliance analytics |
| GET | `/api/MedicineRequests/analytics/cost-analysis` | Get cost analysis |

---

## 🧪 Testing Strategy

### Unit Tests:

```csharp
[TestClass]
public class MedicineRequestServiceTests
{
    [TestMethod]
    public async Task CreateMedicineRequestAsync_ValidData_CreatesRequest()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        var mockMapper = new Mock<IMapper>();
        var mockLogger = new Mock<ILogger<MedicineRequestService>>();
        
        var service = new MedicineRequestService(
            mockContext.Object, mockMapper.Object, mockLogger.Object);
        
        var dto = new CreateMedicineRequestDto
        {
            MedicineName = "Test Medicine",
            Quantity = 10,
            Dosage = "1 daily",
            Priority = "Medium",
            PatientId = 1
        };
        
        // Act
        var result = await service.CreateMedicineRequestAsync(dto);
        
        // Assert
        Assert.IsNotNull(result);
        Assert.AreEqual("Test Medicine", result.MedicineName);
        Assert.AreEqual(10, result.Quantity);
        Assert.AreEqual("Pending", result.Status);
    }
    
    [TestMethod]
    [ExpectedException(typeof(ArgumentException))]
    public async Task CreateMedicineRequestAsync_InvalidPatient_ThrowsException()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        mockContext.Setup(c => c.Patients.FindAsync(It.IsAny<int>()))
                  .ReturnsAsync((Patient)null);
        
        var service = new MedicineRequestService(
            mockContext.Object, mockMapper.Object, mockLogger.Object);
        
        var dto = new CreateMedicineRequestDto
        {
            MedicineName = "Test Medicine",
            Quantity = 10,
            Dosage = "1 daily",
            Priority = "Medium",
            PatientId = 999 // Non-existent patient
        };
        
        // Act & Assert
        await service.CreateMedicineRequestAsync(dto);
    }
}
```

### Integration Tests:

```csharp
[TestClass]
public class MedicineRequestsControllerIntegrationTests : IntegrationTestBase
{
    [TestMethod]
    public async Task GetMedicineRequests_AdminUser_ReturnsRequests()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Admin);
        
        // Act
        var response = await client.GetAsync("/api/MedicineRequests");
        
        // Assert
        response.EnsureSuccessStatusCode();
        var requests = await response.Content.ReadFromJsonAsync<PagedResult<MedicineRequestDto>>();
        Assert.IsNotNull(requests);
        Assert.IsTrue(requests.Items.Count > 0);
    }
    
    [TestMethod]
    public async Task CreateMedicineRequest_DoctorUser_CreatesRequest()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Doctor);
        
        var createDto = new CreateMedicineRequestDto
        {
            MedicineName = "Integration Test Medicine",
            Quantity = 5,
            Dosage = "2 daily",
            Priority = "Low",
            PatientId = 1 // Existing test patient
        };
        
        // Act
        var response = await client.PostAsJsonAsync("/api/MedicineRequests", createDto);
        
        // Assert
        response.EnsureSuccessStatusCode();
        var request = await response.Content.ReadFromJsonAsync<MedicineRequestDto>();
        Assert.IsNotNull(request);
        Assert.AreEqual("Integration Test Medicine", request.MedicineName);
        Assert.AreEqual(5, request.Quantity);
    }
}
```

### Performance Tests:

```csharp
[TestClass]
public class MedicineRequestPerformanceTests
{
    [TestMethod]
    public async Task GetMedicineRequests_WithFilters_PerformanceTest()
    {
        // Arrange
        var stopwatch = new Stopwatch();
        var service = new MedicineRequestService(/* dependencies */);
        
        var filter = new MedicineRequestFilterDto
        {
            Status = "Pending",
            PageSize = 100
        };
        
        // Act
        stopwatch.Start();
        var result = await service.GetMedicineRequestsAsync(filter);
        stopwatch.Stop();
        
        // Assert
        Assert.IsTrue(stopwatch.ElapsedMilliseconds < 1000,
            $"Query took {stopwatch.ElapsedMilliseconds}ms, expected < 1000ms");
        Assert.AreEqual(100, result.Items.Count);
    }
}
```

---

## 📞 Support & Documentation

### Getting Help:

- **API Support:** `medicinerequests-api@healthaid.com`
- **Technical Issues:** `dev-support@healthaid.com`
- **Pharmacy Integration:** `pharmacy-integration@healthaid.com`
- **Documentation:** `https://docs.healthaid.com/api/medicine-requests`
- **Developer Portal:** `https://developer.healthaid.com`

### Service Level Agreement (SLA):

- **Availability:** 99.9% uptime for critical endpoints
- **Response Time:** < 500ms for 95% of requests
- **Support Hours:** 24/7 for urgent medicine requests
- **Data Freshness:** Real-time status updates for active requests

### Emergency Contact:

- **Critical Medicine Requests:** `+1-800-MED-EMERGENCY (24/7)`
- **Pharmacy Coordination:** `pharmacy-emergency@healthaid.com`
- **System Outages:** `system-status@healthaid.com`

---

## 🔗 Related APIs

- **Patients API:** Patient information and medical history
- **Doctors API:** Healthcare provider management
- **Pharmacy API:** Medication inventory and fulfillment
- **Appointments API:** Doctor-patient scheduling
- **Prescriptions API:** Electronic prescription management
- **Inventory API:** Medical supply and medication inventory

---

## 📝 Changelog

### v1.3.0 (Current)

- Added comprehensive filtering and search capabilities
- Enhanced statistics and analytics endpoints
- Added urgent and overdue request tracking
- Improved validation and error handling
- Added fulfillment and cancellation endpoints

### v1.2.0

- Added patient-specific request endpoints
- Enhanced role-based access control
- Added status management with workflow validation
- Improved performance with optimized queries
- Added export functionality

### v1.1.0

- Added medicine request statistics
- Added urgent request prioritization
- Enhanced security and privacy controls
- Added integration with pharmacy systems
- Improved documentation and examples

### v1.0.0

- Initial release with basic CRUD operations
- Role-based access control implemented
- Integration with patient management
- Basic filtering and pagination
- Audit logging and compliance features

### Planned for v1.4.0:

- Advanced prescription management
- Real-time fulfillment tracking
- Enhanced pharmacy integration
- Bulk import/export functionality
- Advanced analytics and reporting
- Mobile notification system


*Note: This API handles sensitive medical information. All endpoints comply with HIPAA regulations and require proper authentication and authorization.*