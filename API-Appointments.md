# 📚 **Appointments API Documentation**

## 📌 **Overview**
The Appointments API provides comprehensive management of medical appointments within the HealthAid system. This API allows scheduling, rescheduling, confirming, canceling, and tracking appointments between doctors and patients.

---

## 🔗 **Base URL**
```
https://api.healthaid.com/api/Appointments
```

---

## 🔐 **Authentication**
All endpoints require **JWT Bearer Token** authentication.
```http
Authorization: Bearer {your_jwt_token}
```

---

## 📊 **Models**

### **Appointment Model** (`Models/Appointment.cs`)
```csharp
public class Appointment
{
    public int AppointmentId { get; set; }
    public DateTime AppointmentDate { get; set; }
    public string Status { get; set; } = "Pending";
    public string? Note { get; set; }
    public int DoctorId { get; set; }
    public int PatientId { get; set; }
    public virtual Doctor? Doctor { get; set; }
    public virtual Patient? Patient { get; set; }
    public virtual ICollection<Consultation> Consultations { get; set; }
}
```

**Status Values:**
- `Scheduled` - Appointment is scheduled but not confirmed
- `Confirmed` - Appointment has been confirmed
- `Canceled` - Appointment has been canceled
- `Completed` - Appointment has been completed
- `Pending` - Initial status when created
- `Rescheduled` - Appointment has been rescheduled

---

## 📋 **API Endpoints**

### **1. 📥 Get All Appointments** `GET /api/Appointments`

Retrieves a paginated list of appointments with filtering and sorting capabilities.

#### **Request Parameters (Query String):**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `DoctorId` | int | No | Filter by doctor ID |
| `PatientId` | int | No | Filter by patient ID |
| `Status` | string | No | Filter by status |
| `StartDate` | DateTime | No | Filter by start date |
| `EndDate` | DateTime | No | Filter by end date |
| `Search` | string | No | Search in notes and names |
| `Page` | int | No | Page number (default: 1) |
| `PageSize` | int | No | Items per page (default: 20) |
| `SortBy` | string | No | Sort field: `date`, `doctor`, `patient`, `status` |
| `SortDesc` | bool | No | Sort descending (default: false) |

#### **Response:**
```json
{
  "success": true,
  "message": "Appointments retrieved successfully",
  "data": {
    "items": [
      {
        "appointmentId": 1,
        "appointmentDate": "2024-01-15T10:30:00",
        "status": "Confirmed",
        "note": "Routine checkup",
        "doctorId": 5,
        "patientId": 12,
        "doctorName": "Dr. Sarah Johnson",
        "patientName": "John Doe",
        "doctorSpecialization": "Cardiology",
        "createdAt": "2024-01-10T14:20:00"
      }
    ],
    "totalCount": 150,
    "page": 1,
    "pageSize": 20,
    "totalPages": 8
  }
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success
- `400 Bad Request` - Invalid parameters
- `401 Unauthorized` - Missing or invalid token

---

### **2. 📄 Get Appointment by ID** `GET /api/Appointments/{id}`

Retrieves a specific appointment by its ID.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Appointment ID |

#### **Response:**
```json
{
  "success": true,
  "message": "Appointment retrieved successfully",
  "data": {
    "appointmentId": 1,
    "appointmentDate": "2024-01-15T10:30:00",
    "status": "Confirmed",
    "note": "Follow-up appointment",
    "doctorId": 5,
    "patientId": 12,
    "doctorName": "Dr. Sarah Johnson",
    "patientName": "John Doe",
    "doctorSpecialization": "Cardiology",
    "createdAt": "2024-01-10T14:20:00"
  }
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success
- `404 Not Found` - Appointment not found
- `400 Bad Request` - Invalid request

---

### **3. ➕ Create Appointment** `POST /api/Appointments`

Creates a new appointment.

#### **Request Body:**
```json
{
  "appointmentDate": "2024-01-20T14:30:00",
  "note": "Annual physical examination",
  "doctorId": 5,
  "patientId": 12
}
```

#### **Validation Rules:**
- `appointmentDate`: Required, must be future date
- `doctorId`: Required, must exist in system
- `patientId`: Required, must exist in system
- `note`: Optional, max 500 characters

#### **Response:**
```json
{
  "success": true,
  "message": "Appointment created successfully",
  "data": {
    "appointmentId": 156,
    "appointmentDate": "2024-01-20T14:30:00",
    "status": "Scheduled",
    "note": "Annual physical examination",
    "doctorId": 5,
    "patientId": 12,
    "doctorName": "Dr. Sarah Johnson",
    "patientName": "John Doe",
    "doctorSpecialization": "Cardiology",
    "createdAt": "2024-01-15T09:45:00"
  }
}
```

**Note:** Automatically sends notifications to both doctor and patient.

#### **HTTP Status Codes:**
- `201 Created` - Appointment created successfully
- `400 Bad Request` - Invalid data or time slot unavailable
- `404 Not Found` - Doctor or patient not found

---

### **4. ✏️ Update Appointment** `PUT /api/Appointments/{id}`

Updates an existing appointment.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Appointment ID |

#### **Request Body:**
```json
{
  "appointmentDate": "2024-01-25T15:00:00",
  "status": "Confirmed",
  "note": "Updated note",
  "doctorId": 6,
  "patientId": 12
}
```

#### **Response:**
```json
{
  "success": true,
  "message": "Appointment updated successfully",
  "data": {
    "appointmentId": 1,
    "appointmentDate": "2024-01-25T15:00:00",
    "status": "Confirmed",
    "note": "Updated note",
    "doctorId": 6,
    "patientId": 12,
    "doctorName": "Dr. Michael Chen",
    "patientName": "John Doe",
    "doctorSpecialization": "Neurology",
    "createdAt": "2024-01-10T14:20:00"
  }
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success
- `400 Bad Request` - Invalid data or time slot unavailable
- `404 Not Found` - Appointment not found

---

### **5. 🔄 Reschedule Appointment** `PATCH /api/Appointments/{id}/reschedule`

Reschedules an appointment to a new date/time.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Appointment ID |

#### **Request Body:**
```json
{
  "newAppointmentDate": "2024-01-22T11:00:00",
  "reason": "Doctor emergency"
}
```

#### **Response:**
```json
{
  "success": true,
  "message": "Appointment rescheduled successfully",
  "data": {
    "appointmentId": 1,
    "appointmentDate": "2024-01-22T11:00:00",
    "status": "Rescheduled",
    "note": "Rescheduled from 2024-01-15 10:30:00. Reason: Doctor emergency",
    "doctorId": 5,
    "patientId": 12,
    "doctorName": "Dr. Sarah Johnson",
    "patientName": "John Doe",
    "doctorSpecialization": "Cardiology",
    "createdAt": "2024-01-10T14:20:00"
  }
}
```

**Note:** Automatically sends notification to patient about rescheduling.

#### **HTTP Status Codes:**
- `200 OK` - Success
- `400 Bad Request` - Time slot unavailable
- `404 Not Found` - Appointment not found

---

### **6. ❌ Cancel Appointment** `PATCH /api/Appointments/{id}/cancel`

Cancels an appointment.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Appointment ID |

#### **Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `reason` | string | No | Cancellation reason |

#### **Response:**
```json
{
  "success": true,
  "message": "Appointment canceled successfully"
}
```

**Note:** Automatically sends cancellation notification to patient.

#### **HTTP Status Codes:**
- `200 OK` - Success
- `404 Not Found` - Appointment not found

---

### **7. ✅ Confirm Appointment** `PATCH /api/Appointments/{id}/confirm`

Confirms a scheduled appointment.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Appointment ID |

#### **Response:**
```json
{
  "success": true,
  "message": "Appointment confirmed successfully"
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success
- `404 Not Found` - Appointment not found

---

### **8. 🏁 Complete Appointment** `PATCH /api/Appointments/{id}/complete`

Marks an appointment as completed.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Appointment ID |

#### **Response:**
```json
{
  "success": true,
  "message": "Appointment completed successfully"
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success
- `404 Not Found` - Appointment not found

---

### **9. 🗑️ Delete Appointment** `DELETE /api/Appointments/{id}`

Permanently deletes an appointment.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Appointment ID |

#### **Response:**
```json
{
  "success": true,
  "message": "Appointment deleted successfully"
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success
- `404 Not Found` - Appointment not found

---

### **10. 📊 Get Appointment Statistics** `GET /api/Appointments/stats`

Retrieves appointment statistics. **Requires Admin or Manager role.**

#### **Headers:**
```http
Authorization: Bearer {admin_token}
```

#### **Response:**
```json
{
  "success": true,
  "message": "Appointment statistics retrieved successfully",
  "data": {
    "totalAppointments": 1245,
    "scheduledAppointments": 45,
    "confirmedAppointments": 30,
    "completedAppointments": 1150,
    "canceledAppointments": 20,
    "todayAppointments": 15,
    "statusDistribution": {
      "Scheduled": 45,
      "Confirmed": 30,
      "Completed": 1150,
      "Canceled": 20
    }
  }
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Invalid or missing token
- `403 Forbidden` - Insufficient permissions

---

### **11. 🔮 Get Upcoming Appointments** `GET /api/Appointments/upcoming`

Retrieves upcoming appointments for the next specified days.

#### **Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `days` | int | No | Number of days ahead (default: 7) |

#### **Response:**
```json
{
  "success": true,
  "message": "Upcoming appointments for the next 7 days retrieved successfully",
  "data": [
    {
      "appointmentId": 1,
      "appointmentDate": "2024-01-16T09:00:00",
      "status": "Confirmed",
      "note": "Follow-up",
      "doctorId": 5,
      "patientId": 12,
      "doctorName": "Dr. Sarah Johnson",
      "patientName": "John Doe",
      "doctorSpecialization": "Cardiology",
      "createdAt": "2024-01-10T14:20:00"
    }
  ]
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success

---

### **12. 👨‍⚕️ Get Doctor's Appointments** `GET /api/Appointments/doctor/{doctorId}`

Retrieves appointments for a specific doctor.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `doctorId` | int | Yes | Doctor ID |

#### **Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `date` | DateTime | No | Filter by specific date |

#### **Response:**
```json
{
  "success": true,
  "message": "Doctor appointments for 2024-01-15 retrieved successfully",
  "data": [
    {
      "appointmentId": 1,
      "appointmentDate": "2024-01-15T09:00:00",
      "status": "Confirmed",
      "note": "Annual checkup",
      "doctorId": 5,
      "patientId": 12,
      "doctorName": "Dr. Sarah Johnson",
      "patientName": "John Doe",
      "doctorSpecialization": "Cardiology",
      "createdAt": "2024-01-10T14:20:00"
    }
  ]
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success

---

### **13. 👤 Get Patient's Appointments** `GET /api/Appointments/patient/{patientId}`

Retrieves appointments for a specific patient.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `patientId` | int | Yes | Patient ID |

#### **Response:**
```json
{
  "success": true,
  "message": "Patient appointments retrieved successfully",
  "data": [
    {
      "appointmentId": 1,
      "appointmentDate": "2024-01-15T09:00:00",
      "status": "Confirmed",
      "note": "Annual checkup",
      "doctorId": 5,
      "patientId": 12,
      "doctorName": "Dr. Sarah Johnson",
      "patientName": "John Doe",
      "doctorSpecialization": "Cardiology",
      "createdAt": "2024-01-10T14:20:00"
    }
  ]
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success

---

### **14. ⏰ Check Time Slot Availability** `GET /api/Appointments/availability`

Checks if a specific time slot is available for a doctor.

#### **Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `doctorId` | int | Yes | Doctor ID |
| `dateTime` | DateTime | Yes | Date and time to check |

#### **Response:**
```json
{
  "success": true,
  "message": "Time slot availability checked successfully",
  "data": true
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success

---

## 📝 **Data Transfer Objects (DTOs)**

### **AppointmentDto**
```csharp
public class AppointmentDto
{
    public int AppointmentId { get; set; }
    public DateTime AppointmentDate { get; set; }
    public string Status { get; set; }
    public string? Note { get; set; }
    public int DoctorId { get; set; }
    public int PatientId { get; set; }
    public string? DoctorName { get; set; }
    public string? PatientName { get; set; }
    public string? DoctorSpecialization { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

### **AppointmentFilterDto**
```csharp
public class AppointmentFilterDto
{
    public int? DoctorId { get; set; }
    public int? PatientId { get; set; }
    public string? Status { get; set; }
    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public string? Search { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 20;
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = false;
}
```

### **CreateAppointmentDto**
```csharp
public class CreateAppointmentDto
{
    [Required] public DateTime AppointmentDate { get; set; }
    [MaxLength(500)] public string? Note { get; set; }
    [Required] public int DoctorId { get; set; }
    [Required] public int PatientId { get; set; }
}
```

### **UpdateAppointmentDto**
```csharp
public class UpdateAppointmentDto
{
    public DateTime? AppointmentDate { get; set; }
    public string? Status { get; set; }
    [MaxLength(500)] public string? Note { get; set; }
    public int? DoctorId { get; set; }
    public int? PatientId { get; set; }
}
```

### **RescheduleAppointmentDto**
```csharp
public class RescheduleAppointmentDto
{
    [Required] public DateTime NewAppointmentDate { get; set; }
    [MaxLength(500)] public string? Reason { get; set; }
}
```

### **AppointmentStatsDto**
```csharp
public class AppointmentStatsDto
{
    public int TotalAppointments { get; set; }
    public int ScheduledAppointments { get; set; }
    public int ConfirmedAppointments { get; set; }
    public int CompletedAppointments { get; set; }
    public int CanceledAppointments { get; set; }
    public int TodayAppointments { get; set; }
    public Dictionary<string, int> StatusDistribution { get; set; }
}
```

---

## 🔧 **Service Layer**

### **IAppointmentService Interface**
```csharp
public interface IAppointmentService
{
    Task<PagedResult<AppointmentDto>> GetAppointmentsAsync(AppointmentFilterDto filter);
    Task<AppointmentDto?> GetAppointmentByIdAsync(int id);
    Task<AppointmentDto> CreateAppointmentAsync(CreateAppointmentDto dto);
    Task<AppointmentDto?> UpdateAppointmentAsync(int id, UpdateAppointmentDto dto);
    Task<AppointmentDto?> RescheduleAppointmentAsync(int id, RescheduleAppointmentDto dto);
    Task<bool> CancelAppointmentAsync(int id, string? reason = null);
    Task<bool> ConfirmAppointmentAsync(int id);
    Task<bool> CompleteAppointmentAsync(int id);
    Task<bool> DeleteAppointmentAsync(int id);
    Task<AppointmentStatsDto> GetAppointmentStatsAsync();
    Task<IEnumerable<AppointmentDto>> GetUpcomingAppointmentsAsync(int days = 7);
    Task<IEnumerable<AppointmentDto>> GetDoctorAppointmentsAsync(int doctorId, DateTime? date = null);
    Task<IEnumerable<AppointmentDto>> GetPatientAppointmentsAsync(int patientId);
    Task<bool> IsTimeSlotAvailableAsync(int doctorId, DateTime dateTime);
}
```

---

## ⚠️ **Error Handling**

All endpoints return standardized error responses:

### **Error Response Format:**
```json
{
  "success": false,
  "message": "Error description",
  "errors": [
    "Validation error 1",
    "Validation error 2"
  ]
}
```

### **Common Error Scenarios:**
1. **Time Slot Unavailable**: When trying to book an already occupied time slot
2. **Invalid Status Transition**: When trying to update status in invalid sequence
3. **Non-existent Entities**: When referencing non-existent doctors or patients
4. **Permission Denied**: When accessing admin-only endpoints without proper role

---

## 🔔 **Notifications**

The appointment system automatically sends notifications for:
1. ✅ **Appointment Created** - To both doctor and patient
2. 🔄 **Appointment Rescheduled** - To patient
3. ❌ **Appointment Canceled** - To patient

---

## 🎯 **Best Practices**

### **For Consumers:**
1. Always check time slot availability before creating appointments
2. Use appropriate status transitions
3. Handle pagination for large datasets
4. Implement retry logic for failed requests

### **For Developers:**
1. Always validate doctor and patient existence
2. Check time slot availability before updates
3. Implement proper transaction handling
4. Log all critical operations
5. Send notifications for important state changes

---

## 📈 **Performance Considerations**

1. **Pagination**: Always use pagination for listing endpoints
2. **Caching**: Consider caching statistics and frequently accessed data
3. **Indexing**: Ensure proper database indexing on `AppointmentDate`, `DoctorId`, `PatientId`, and `Status`
4. **Async Operations**: All operations are async for better scalability

---

## 🔒 **Security Considerations**

1. **Authentication**: All endpoints require valid JWT tokens
2. **Authorization**: Some endpoints require specific roles (Admin/Manager)
3. **Data Validation**: All input is validated at multiple levels
4. **SQL Injection Protection**: Uses Entity Framework with parameterized queries
5. **Logging**: All operations are logged for audit trail

---

## 🚀 **Rate Limiting**

Consider implementing rate limiting:
- 100 requests per minute per user for read operations
- 20 requests per minute per user for write operations
- 5 requests per minute for admin operations

---

## 📚 **Additional Resources**

1. **API Versioning**: `/api/v1/Appointments`
2. **Health Check**: `/health/appointments`
3. **Swagger Documentation**: `/swagger`
4. **Postman Collection**: Available in repository

---

## ❓ **Common Questions**

### **Q: How do I handle time zones?**
**A:** All dates are stored and returned in UTC. Convert to local time on the client side.

### **Q: Can I book appointments in the past?**
**A:** No, the system validates that appointment dates are in the future.

### **Q: How are cancellations handled?**
**A:** Cancelled appointments remain in the system with status "Canceled" for reporting purposes.

### **Q: Is there a waiting list feature?**
**A:** Not currently implemented, but can be added as an enhancement.

---

## 📞 **Support**

For API support:
- 📧 Email: api-support@healthaid.com
- 📖 Documentation: https://docs.healthaid.com/api/appointments
- 🐛 Issues: https://github.com/healthaid/api/issues

---

**Last Updated:** January 15, 2024  
**API Version:** v1.3.0  
**Maintainer:** HealthAid API Team