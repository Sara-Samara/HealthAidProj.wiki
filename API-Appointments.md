# HealthAidAPI - Appointments Module Documentation

## Table of Contents
1. [Overview](#overview)
2. [Entity Model](#entity-model)
3. [API Endpoints](#api-endpoints)
4. [Business Logic](#business-logic)
5. [Authentication & Authorization](#authentication--authorization)
6. [Error Handling](#error-handling)
7. [Data Transfer Objects](#data-transfer-objects)
8. [Usage Examples](#usage-examples)
9. [Testing Guide](#testing-guide)

---

## Overview

### Purpose
Appointment management system for hospitals or medical centers, enabling scheduling and management of patient appointments with doctors.

### Key Features
- Complete appointment lifecycle management (CRUD operations)
- Doctor availability validation
- Automated notification system
- Detailed statistics and reporting
- Advanced filtering and sorting
- Multi-doctor and patient support

### Technologies Used
- ASP.NET Core Web API
- Entity Framework Core
- AutoMapper
- Authentication and Authorization
- RESTful architecture

## Entity Model

### Appointment Model

```csharp
public class Appointment
{
    public int AppointmentId { get; set; }                      // Unique identifier
    public DateTime AppointmentDate { get; set; }               // Appointment date and time
    public string Status { get; set; } = "Pending";            // Appointment status
    public string? Note { get; set; }                          // Additional notes
    public int DoctorId { get; set; }                          // Doctor reference
    public int PatientId { get; set; }                         // Patient reference
    
    // Navigation properties
    public virtual Doctor? Doctor { get; set; }
    public virtual Patient? Patient { get; set; }
    public virtual ICollection<Consultation> Consultations { get; set; }
}
```

### Appointment Statuses
| Status | Description |
|--------|-------------|
| `Pending` | Awaiting confirmation (default) |
| `Scheduled` | Successfully scheduled |
| `Confirmed` | Confirmed by patient/doctor |
| `Canceled` | Cancelled |
| `Completed` | Successfully completed |
| `Rescheduled` | Date/time changed |

---

## API Endpoints

### 1. Get All Appointments

**GET** `/api/appointments`

**Description**: Retrieve list of appointments with filtering, sorting, and pagination

**Parameters**:
```http
GET /api/appointments?
    doctorId=1&
    patientId=5&
    status=Confirmed&
    startDate=2024-01-01&
    endDate=2024-12-31&
    search=John&
    page=1&
    pageSize=20&
    sortBy=date&
    sortDesc=false
```

**Successful Response**:
```json
{
    "success": true,
    "message": "Appointments retrieved successfully",
    "data": {
        "items": [
            {
                "appointmentId": 1,
                "appointmentDate": "2024-01-15T10:00:00",
                "status": "Confirmed",
                "note": "Regular checkup",
                "doctorId": 1,
                "patientId": 5,
                "doctorName": "Dr. Ahmed Ali",
                "patientName": "John Doe",
                "doctorSpecialization": "Cardiology",
                "createdAt": "2024-01-15T10:00:00"
            }
        ],
        "totalCount": 1,
        "page": 1,
        "pageSize": 20,
        "totalPages": 1
    }
}
```

### 2. Get Specific Appointment

**GET** `/api/appointments/{id}`

**Description**: Retrieve details of a specific appointment

**Successful Response**:
```json
{
    "success": true,
    "message": "Appointment retrieved successfully",
    "data": {
        "appointmentId": 1,
        "appointmentDate": "2024-01-15T10:00:00",
        "status": "Confirmed",
        "note": "Regular checkup",
        "doctorId": 1,
        "patientId": 5,
        "doctorName": "Dr. Ahmed Ali",
        "patientName": "John Doe",
        "doctorSpecialization": "Cardiology",
        "createdAt": "2024-01-15T10:00:00"
    }
}
```

### 3. Create New Appointment

**POST** `/api/appointments`

**Description**: Create a new appointment with availability validation

**Request Body**:
```json
{
    "appointmentDate": "2024-01-20T14:30:00",
    "note": "First consultation",
    "doctorId": 2,
    "patientId": 8
}
```

**Successful Response**:
```json
{
    "success": true,
    "message": "Appointment created successfully",
    "data": {
        "appointmentId": 10,
        "appointmentDate": "2024-01-20T14:30:00",
        "status": "Scheduled",
        "note": "First consultation",
        "doctorId": 2,
        "patientId": 8,
        "doctorName": "Dr. Sarah Smith",
        "patientName": "Jane Doe",
        "doctorSpecialization": "Pediatrics",
        "createdAt": "2024-01-20T14:30:00"
    }
}
```

### 4. Update Appointment

**PUT** `/api/appointments/{id}`

**Description**: Update information of a specific appointment

**Request Body**:
```json
{
    "appointmentDate": "2024-01-20T15:00:00",
    "status": "Confirmed",
    "note": "Updated note"
}
```

### 5. Reschedule Appointment

**PATCH** `/api/appointments/{id}/reschedule`

**Description**: Change appointment time while keeping old record

**Request Body**:
```json
{
    "newAppointmentDate": "2024-01-21T11:00:00",
    "reason": "Patient request"
}
```

### 6. Cancel Appointment

**PATCH** `/api/appointments/{id}/cancel`

**Description**: Cancel an appointment with optional reason

**Request**:
```http
PATCH /api/appointments/1/cancel?reason=Patient%20unavailable
```

### 7. Confirm Appointment

**PATCH** `/api/appointments/{id}/confirm`

**Description**: Change appointment status to "Confirmed"

### 8. Complete Appointment

**PATCH** `/api/appointments/{id}/complete`

**Description**: Change appointment status to "Completed"

### 9. Delete Appointment

**DELETE** `/api/appointments/{id}`

**Description**: Permanently delete appointment from system

### 10. Get Appointment Statistics

**GET** `/api/appointments/stats`

**Description**: Retrieve appointment statistics (protected for admins and managers)

**Response**:
```json
{
    "success": true,
    "message": "Appointment statistics retrieved successfully",
    "data": {
        "totalAppointments": 150,
        "scheduledAppointments": 45,
        "confirmedAppointments": 30,
        "completedAppointments": 60,
        "canceledAppointments": 15,
        "todayAppointments": 10,
        "statusDistribution": {
            "Scheduled": 45,
            "Confirmed": 30,
            "Completed": 60,
            "Canceled": 15
        }
    }
}
```

### 11. Upcoming Appointments

**GET** `/api/appointments/upcoming?days=7`

**Description**: Get upcoming appointments within specified days

### 12. Doctor's Appointments

**GET** `/api/appointments/doctor/{doctorId}?date=2024-01-15`

**Description**: Get all appointments for a specific doctor (or for specific date)

### 13. Patient's Appointments

**GET** `/api/appointments/patient/{patientId}`

**Description**: Get all appointments for a specific patient

### 14. Check Time Slot Availability

**GET** `/api/appointments/availability?doctorId=1&dateTime=2024-01-20T14:30:00`

**Description**: Check if doctor is available at specific time

---

## Business Logic

### AppointmentService

#### Main Responsibilities:
1. **Appointment Management**: Full CRUD operations with validation
2. **Availability Validation**: Prevent appointment conflicts
3. **Notifications**: Send automated notifications to patients and doctors
4. **Reporting**: Generate statistics and reports
5. **Filtering**: Support advanced appointment filtering

#### Key Algorithms:

##### Time Slot Availability Check
```csharp
private async Task<bool> IsTimeSlotAvailableAsync(int doctorId, DateTime dateTime, int? excludeAppointmentId)
{
    var query = _context.Appointments
        .Where(a => a.DoctorId == doctorId &&
                   a.AppointmentDate == dateTime &&
                   a.Status != "Canceled");

    if (excludeAppointmentId.HasValue)
        query = query.Where(a => a.AppointmentId != excludeAppointmentId.Value);

    return await query.FirstOrDefaultAsync() == null;
}
```

##### Create Appointment with Notifications
```csharp
public async Task<AppointmentDto> CreateAppointmentAsync(CreateAppointmentDto dto)
{
    // Validate doctor and patient existence
    // Check time slot availability
    // Create appointment entity
    // Save to database
    // Send notifications
    // Log activity
}
```

##### Filtering and Sorting
```csharp
public async Task<PagedResult<AppointmentDto>> GetAppointmentsAsync(AppointmentFilterDto filter)
{
    // Apply filters
    // Apply search
    // Apply sorting
    // Apply pagination
    // Return results
}
```

---

## Authentication & Authorization

### Input Validation
```csharp
public class CreateAppointmentDto
{
    [Required(ErrorMessage = "Appointment date is required")]
    [DataType(DataType.DateTime)]
    public DateTime AppointmentDate { get; set; }

    [StringLength(500, ErrorMessage = "Note cannot exceed 500 characters")]
    public string? Note { get; set; }

    [Required(ErrorMessage = "Doctor ID is required")]
    public int DoctorId { get; set; }

    [Required(ErrorMessage = "Patient ID is required")]
    public int PatientId { get; set; }
}
```

### Authorization
```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize]  // All requests require authentication
[Produces("application/json")]
public class AppointmentsController : ControllerBase
{
    // Some endpoints require specific roles
    [Authorize(Roles = "Admin,Manager")]
    public async Task<ActionResult<AppointmentStatsDto>> GetAppointmentStats()
}
```

---

## Error Handling

### Standard Error Response Structure
```json
{
    "success": false,
    "message": "An error occurred while creating the appointment",
    "data": null,
    "errors": [
        {
            "field": "appointmentDate",
            "message": "The selected time slot is not available"
        }
    ]
}
```

### Common Error Types
1. **400 Bad Request**: Invalid data
2. **404 Not Found**: Appointment not found
3. **409 Conflict**: Time slot not available
4. **401 Unauthorized**: Not authenticated
5. **403 Forbidden**: Insufficient permissions

---

## Data Transfer Objects

### AppointmentFilterDto
```csharp
public class AppointmentFilterDto
{
    public int? DoctorId { get; set; }
    public int? PatientId { get; set; }
    public string? Status { get; set; }
    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public string? Search { get; set; }
    
    // Pagination
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 20;
    
    // Sorting
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = false;
}
```

### AppointmentStatsDto
```csharp
public class AppointmentStatsDto
{
    public int TotalAppointments { get; set; }
    public int ScheduledAppointments { get; set; }
    public int ConfirmedAppointments { get; set; }
    public int CompletedAppointments { get; set; }
    public int CanceledAppointments { get; set; }
    public int TodayAppointments { get; set; }
    public Dictionary<string, int> StatusDistribution { get; set; } = new();
}
```

### RescheduleAppointmentDto
```csharp
public class RescheduleAppointmentDto
{
    [Required(ErrorMessage = "New appointment date is required")]
    [DataType(DataType.DateTime)]
    public DateTime NewAppointmentDate { get; set; }

    [StringLength(500, ErrorMessage = "Reason cannot exceed 500 characters")]
    public string? Reason { get; set; }
}
```

---

## Usage Examples

### Complete Scenario: Create and Manage Appointment

#### Step 1: Check Availability
```http
GET /api/appointments/availability?doctorId=5&dateTime=2024-01-25T09:00:00
```

#### Step 2: Create Appointment
```http
POST /api/appointments
Content-Type: application/json

{
    "appointmentDate": "2024-01-25T09:00:00",
    "doctorId": 5,
    "patientId": 12,
    "note": "Annual physical examination"
}
```

#### Step 3: Confirm Appointment
```http
PATCH /api/appointments/25/confirm
```

#### Step 4: Reschedule (if needed)
```http
PATCH /api/appointments/25/reschedule
Content-Type: application/json

{
    "newAppointmentDate": "2024-01-26T10:00:00",
    "reason": "Doctor emergency"
}
```

#### Step 5: Complete Appointment
```http
PATCH /api/appointments/25/complete
```

### Advanced Filtering Usage

#### Example 1: Doctor's Appointments in Specific Period
```http
GET /api/appointments?
    doctorId=3&
    startDate=2024-01-01&
    endDate=2024-01-31&
    sortBy=date&
    sortDesc=false
```

#### Example 2: Search in Notes
```http
GET /api/appointments?
    search=emergency&
    status=Completed&
    page=1&
    pageSize=10
```

---

## Testing Guide

### Recommended Test Cases

#### Validation Tests
1. **Availability Test**: Verify appointments don't conflict
2. **Status Transitions Test**: Verify valid status changes
3. **Authorization Test**: Verify proper access control

#### Integration Tests
1. **Create Appointment**: Create appointment with notifications
2. **Reschedule**: Change time with record updates
3. **Statistics**: Generate accurate reports

#### Performance Tests
1. **Filtering**: Query performance with multiple filters
2. **Pagination**: Loading large data pages
3. **Notifications**: Notification system performance under load

### Testing Tips
```csharp
// Example unit test
[Fact]
public async Task CreateAppointment_ValidData_ReturnsAppointmentDto()
{
    // Arrange
    var dto = new CreateAppointmentDto
    {
        AppointmentDate = DateTime.Now.AddDays(1),
        DoctorId = 1,
        PatientId = 1,
        Note = "Test appointment"
    };

    // Act
    var result = await _service.CreateAppointmentAsync(dto);

    // Assert
    Assert.NotNull(result);
    Assert.Equal("Scheduled", result.Status);
    Assert.Equal(dto.DoctorId, result.DoctorId);
}
```

---

## Developer Usage Guide

### Required Configuration
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=HealthAidDB;Trusted_Connection=True;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AppSettings": {
    "DefaultAppointmentDuration": 30, // minutes
    "NotificationEnabled": true,
    "MaxRescheduleAttempts": 2
  }
}
```

### Upgrade Procedures
1. Add new fields to model
2. Update relevant DTOs
3. Update business service
4. Update controller
5. Update database (migration)
6. Update documentation

### Best Practices
1. **Pre-validation**: Check time availability before creating appointment
2. **Notifications**: Send notifications for important changes
3. **Logging**: Log all important activities
4. **Rollback**: Provide rollback for critical operations
5. **Security**: Always validate user permissions

### Special Case Handling
1. **Recurring Appointments**: Can be extended to support them
2. **Reminders**: Add reminder system before appointments
3. **Reviews**: Link appointments with patient reviews
4. **Attachments**: Support adding files to appointments

---

## Conclusion

This appointment management system provides a comprehensive solution for managing patient appointments in healthcare institutions. It's designed to be flexible, scalable, and maintainable, with a focus on user experience and ease of use.

### Strengths:
- **Clean, organized code** with clear separation of concerns
- **Comprehensive error handling** with helpful responses
- **Strong security** with authentication and authorization
- **Excellent performance** with efficient filtering and pagination
- **Complete documentation** with practical examples

### Future Development Areas:
1. Support for recurring appointments
2. SMS/Email reminder system
3. Visual calendar interface
4. Payment system integration
5. Mobile applications