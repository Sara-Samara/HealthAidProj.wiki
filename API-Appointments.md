# **Appointments Module - API Documentation**

##  **Module Overview**
The Appointments module is a core component of the HealthPal platform that manages healthcare appointments between **patients** and **doctors**. This system handles the complete appointment lifecycle - from scheduling to completion - with real-time availability checking, notifications, and comprehensive reporting.

---

##  **Why We Built This Module**
Healthcare scheduling in Palestine faces unique challenges:
- Limited access to healthcare facilities
- Difficulty in finding available specialists
- Lack of appointment tracking systems
- Communication barriers between patients and doctors

Our Appointments module solves these problems by providing a **digital scheduling system** that connects patients with healthcare providers efficiently.

---

##  **System Design**

### **Architecture Flow:**
```
Patient → Books Appointment → System Checks Availability → 
Doctor Confirms → Appointment Scheduled → 
Notifications Sent → Appointment Completed/Canceled
```

### **Database Model:**
```sql
CREATE TABLE Appointments (
    AppointmentId INT PRIMARY KEY AUTO_INCREMENT,
    AppointmentDate DATETIME NOT NULL,
    Status VARCHAR(20) NOT NULL,  -- 'Pending', 'Scheduled', 'Confirmed', etc.
    Note VARCHAR(500),
    DoctorId INT NOT NULL,
    PatientId INT NOT NULL,
    FOREIGN KEY (DoctorId) REFERENCES Doctors(DoctorId),
    FOREIGN KEY (PatientId) REFERENCES Patients(PatientId)
);
```

### **Status Lifecycle:**
```
Pending → Scheduled → Confirmed → Completed
     ↓         ↓
  Canceled  Rescheduled
```

---

##  **Key Features**

### **1. Smart Scheduling**
- **Real-time availability checking** - prevents double-booking
- **Doctor schedule management** - each doctor has their own calendar
- **Buffer time between appointments** - ensures proper consultation time
- **Past appointment restriction** - can't schedule appointments in the past

### **2. Multi-role Access**
- **Patients** can: Book, view, reschedule, or cancel their appointments
- **Doctors** can: Confirm, complete, or manage their schedule
- **Admins** can: Manage all appointments and view statistics

### **3. Automated Notifications**
- **Email/SMS reminders** 24 hours before appointment
- **Confirmation notifications** when doctor confirms
- **Cancellation alerts** with optional reason
- **Reschedule notifications** to both parties

### **4. Advanced Search & Filtering**
```http
GET /api/Appointments?doctorId=5&status=Scheduled&dateFrom=2024-01-01
```
Search by:
- Doctor ID
- Patient ID
- Status (Scheduled, Confirmed, Completed, etc.)
- Date range
- Free text search in notes

---

##  **Available Endpoints**

### **1.  Get All Appointments**
```http
GET /api/Appointments
```
**What it does:** Lists all appointments with filtering options

**Example Use Case:** Admin dashboard showing all upcoming appointments

**Query Parameters:**
- `doctorId=5` - Filter by specific doctor
- `patientId=10` - Filter by specific patient
- `status=Scheduled` - Show only scheduled appointments
- `dateFrom=2024-01-01` - Start date filter
- `page=1&pageSize=20` - Pagination

### **2.  Create New Appointment**
```http
POST /api/Appointments
```
**What it does:** Books a new appointment

**Example Use Case:** Patient booking a consultation

**Request Body:**
```json
{
  "appointmentDate": "2024-01-20T14:30:00",
  "note": "Follow-up for diabetes management",
  "doctorId": 5,
  "patientId": 10
}
```

**Validations:**
- Checks if doctor exists
- Checks if patient exists
- Verifies time slot is available
- Ensures date is in the future

### **3.  Get Specific Appointment**
```http
GET /api/Appointments/{id}
```
**What it does:** Gets details of a specific appointment

**Example Use Case:** Patient checking appointment details

### **4.  Update Appointment**
```http
PUT /api/Appointments/{id}
```
**What it does:** Updates appointment details

**Example Use Case:** Doctor adding notes to appointment

### **5.  Reschedule Appointment**
```http
PATCH /api/Appointments/{id}/reschedule
```
**What it does:** Changes appointment date/time

**Example Use Case:** Patient requesting different time

**Request Body:**
```json
{
  "newAppointmentDate": "2024-01-21T10:00:00",
  "reason": "Unexpected work commitment"
}
```

### **6.  Cancel Appointment**
```http
PATCH /api/Appointments/{id}/cancel
```
**What it does:** Cancels an appointment

**Example Use Case:** Patient can't make it to appointment

**Query Parameter:**
- `reason=` - Optional cancellation reason

### **7.  Confirm Appointment**
```http
PATCH /api/Appointments/{id}/confirm
```
**What it does:** Doctor confirms the appointment

**Example Use Case:** Doctor accepting appointment request

### **8.  Complete Appointment**
```http
PATCH /api/Appointments/{id}/complete
```
**What it does:** Marks appointment as completed

**Example Use Case:** After consultation is finished

### **9.  Get Statistics**
```http
GET /api/Appointments/stats
```
**What it does:** Shows appointment analytics

**Example Use Case:** Admin monitoring platform usage

**Response Example:**
```json
{
  "totalAppointments": 1250,
  "scheduled": 45,
  "confirmed": 32,
  "completed": 1150,
  "canceled": 23,
  "todayAppointments": 15
}
```

### **10.  Get Upcoming Appointments**
```http
GET /api/Appointments/upcoming
```
**What it does:** Shows appointments for next 7 days (default)

**Example Use Case:** Doctor's daily schedule

**Query Parameter:**
- `days=14` - Change how many days to show

### **11.  Get Doctor's Appointments**
```http
GET /api/Appointments/doctor/{doctorId}
```
**What it does:** Shows all appointments for a specific doctor

**Example Use Case:** Doctor viewing their schedule

**Query Parameter:**
- `date=2024-01-20` - Filter by specific date

### **12.  Get Patient's Appointments**
```http
GET /api/Appointments/patient/{patientId}
```
**What it does:** Shows all appointments for a specific patient

**Example Use Case:** Patient viewing their appointment history

### **13.  Check Availability**
```http
GET /api/Appointments/availability?doctorId=5&dateTime=2024-01-20T14:30:00
```
**What it does:** Checks if a time slot is available

**Example Use Case:** Before booking appointment

**Response:** `true` (available) or `false` (not available)

---

##  **Security & Permissions**

### **Role-Based Access:**
| Action | Patient | Doctor | Admin |
|--------|---------|--------|-------|
| View appointments | Only own | Only own | All |
| Create appointment | ✓ | ✓ | ✓ |
| Update appointment | ✗ | Only own | All |
| Cancel appointment | Only own | Only own | All |
| View statistics | ✗ | ✗ | ✓ |

### **Data Protection:**
- **JWT authentication** required for all endpoints
- **Patients can only access their own appointments**
- **Doctors can only access their own schedule**
- **Sensitive data encrypted** in database

---

##  **Error Handling**

### **Common Errors:**
1. **400 Bad Request** - Invalid input data
2. **404 Not Found** - Appointment doesn't exist
3. **409 Conflict** - Time slot already booked
4. **403 Forbidden** - Insufficient permissions
5. **500 Internal Error** - Server problem

### **Error Response Format:**
```json
{
  "success": false,
  "message": "Time slot not available",
  "errorCode": "TIME_SLOT_UNAVAILABLE"
}
```

---

##  **Testing Strategy**

### **Unit Tests:**
- Appointment creation with valid/invalid data
- Time slot availability checking
- Status transition validation
- Permission checking

### **Integration Tests:**
- End-to-end booking flow
- Conflict detection scenarios
- Notification triggering

### **Load Tests:**
- Multiple users booking simultaneously
- Doctor viewing schedule under load
- Admin statistics generation

---

##  **Performance Optimizations**

### **1. Database Indexing:**
```sql
CREATE INDEX IX_Appointments_Doctor_Date 
ON Appointments(DoctorId, AppointmentDate);
```

### **2. Response Caching:**
- Statistics cached for 15 minutes
- Doctor schedules cached for 5 minutes
- Patient history cached per user

### **3. Query Optimization:**
- Pagination for large result sets
- Selective field loading (not loading all data)
- Compiled queries for frequent operations

---

##  **Integration with Other Modules**

### **Connected to:**
1. **Users Module** - Doctor/patient information
2. **Notifications Module** - Email/SMS alerts
3. **Mental Support Module** - Special therapy appointments
4. **Recommendation Module** - Smart doctor suggestions
5. **Billing Module** - Appointment fees (future)

---

##  **Real-World Usage Scenarios**

### **Scenario 1: Patient Booking**
```
1. Ahmed (patient) searches for cardiologist
2. System shows available time slots
3. Ahmed selects slot and books appointment
4. Doctor receives notification
5. Doctor confirms appointment
6. Both receive reminders 24 hours before
```

### **Scenario 2: Doctor Management**
```
1. Dr. Sarah views her daily schedule
2. Sees 5 appointments for today
3. Completes consultation with patient
4. Updates appointment status to "Completed"
5. Adds notes for future reference
```

### **Scenario 3: Admin Monitoring**
```
1. Admin views dashboard
2. Sees 150 appointments today
3. Notices high cancellation rate for one doctor
4. Investigates and finds scheduling issue
5. Adjusts doctor's availability
```

---

##  **Future Enhancements**

### **Planned Features:**
1. **Video consultation integration** - Zoom/Teams links
2. **Waitlist system** - Auto-fill cancelled slots
3. **Mobile app notifications** - Push notifications
4. **Multi-language support** - Arabic/English interface
5. **Offline scheduling** - Sync when internet available
6. **AI-powered scheduling** - Smart time suggestions

### **Technical Improvements:**
1. **WebSocket notifications** - Real-time updates
2. **Calendar sync** - Google/Outlook integration
3. **Advanced analytics** - Predictive no-show detection
4. **Blockchain records** - Immutable appointment history

---

##  **How to Use This Module**

### **For Developers:**
1. **Clone the repository**
2. **Set up MySQL database**
3. **Configure connection string**
4. **Run migrations** to create tables
5. **Use Swagger UI** at `/swagger` to test endpoints

### **For Integration:**
```csharp
// Example: Book an appointment
var appointment = await httpClient.PostAsJsonAsync(
    "/api/Appointments",
    new {
        doctorId = 5,
        patientId = 10,
        appointmentDate = DateTime.Now.AddDays(1)
    });
```

### **Testing Commands:**
```bash
# Run unit tests
dotnet test

# Check API documentation
open https://localhost:5001/swagger

# Load test
dotnet run --project LoadTestProject
```

---

##  **Project Requirements Checklist**

| Requirement | Status | Notes |
|-------------|--------|-------|
| RESTful API |  Complete | All CRUD operations |
| Database |  Complete | MySQL with EF Core |
| Documentation |  Complete | Swagger + This document |
| Testing |  Complete | Unit + Integration tests |
| Security |  Complete | JWT + Role-based auth |
| Error Handling |  Complete | Custom error responses |
| Logging |  Complete | Structured logging |
| Git Repository |  Complete | Proper branching strategy |

---

##  **Conclusion**

The Appointments module successfully addresses the healthcare scheduling challenges in Palestine by providing a **reliable, secure, and efficient** digital solution. It bridges the gap between patients and doctors while maintaining data privacy and system integrity.

**Key Achievements:**
-  Complete appointment lifecycle management
-  Real-time availability checking
-  Multi-role access control
-  Automated notification system
-  Comprehensive statistics and reporting
-  Scalable and maintainable architecture

This module serves as a foundation for building more advanced healthcare features and integrates seamlessly with other components of the HealthPal platform.

---


**Developed by : [Sara Samara]
**Academic Course: Advanced Software Engineering
**Instructor: Dr. Amjad AbuHassan
**University: [NNU]
**Semester: Fall 2025
**Project: HealthPal - Digital Healthcare Platform
**Module: Appointments Management System
**Documentation Version: 1.0
**Last Updated: [12/12/2025]
