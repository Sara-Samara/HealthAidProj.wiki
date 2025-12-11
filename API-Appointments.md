# API Resource: Appointment Scheduling

**Controller:** `AppointmentsController`
**Base Route:** `/api/Appointments`

This resource is the core service for managing the lifecycle of medical appointments, including scheduling, status transitions, retrieval, and availability checks for doctors and patients.

## 1. Authorization & Access Control

All endpoints within the `AppointmentsController` require an authenticated user (`[Authorize]`). Specific roles are required for administrative and reporting functions.

| Endpoint | Required Roles | Description |
| :--- | :--- | :--- |
| `GET /stats` | `Admin`, `Manager` | Access to aggregated statistics. |
| All other endpoints | `Authorized` (Any authenticated user) | Core CRUD and retrieval operations. |

---

## 2. Data Transfer Objects (DTOs)

### 2.1. `AppointmentDto` (Response Model)

The detailed model returned for appointment information, including flattened user details.

| Property | Type | Description |
| :--- | :--- | :--- |
| `AppointmentId` | `int` | Unique identifier. |
| `AppointmentDate` | `DateTime` | Date and time of the appointment. |
| `Status` | `string` | Current state (`Scheduled`, `Confirmed`, `Canceled`, `Completed`, `Pending`, `Rescheduled`). |
| `Note` | `string?` | Relevant notes or cancellation reason. |
| `DoctorId` | `int` | ID of the physician. |
| `PatientId` | `int` | ID of the patient. |
| `DoctorName` | `string?` | Full name of the doctor. |
| `PatientName` | `string?` | Full name of the patient. |
| `DoctorSpecialization` | `string?` | Doctor's primary specialization. |
| `CreatedAt` | `DateTime` | The date the appointment was created. |

### 2.2. `CreateAppointmentDto` (Request Payload - POST)

Used to initiate a new appointment booking.

| Property | Type | Description | Constraints |
| :--- | :--- | :--- | :--- |
| `AppointmentDate` | `DateTime` | The desired date and time for the appointment. | **Required**. |
| `DoctorId` | `int` | The ID of the physician. | **Required**. |
| `PatientId` | `int` | The ID of the patient. | **Required**. |
| `Note` | `string?` | Initial notes for the appointment. | Optional, Max 500 chars. |

### 2.3. `RescheduleAppointmentDto` (Request Payload - PATCH /reschedule)

Used to change the date and time of an existing appointment.

| Property | Type | Description | Constraints |
| :--- | :--- | :--- | :--- |
| `NewAppointmentDate` | `DateTime` | The new date and time. | **Required**. |
| `Reason` | `string?` | The reason for the rescheduling. | Optional, Max 500 chars. |

### 2.4. `AppointmentFilterDto` (Query Parameters - GET)

Used for comprehensive search, filtering, and pagination of the appointment list.

| Property | Type | Description | Sorting Options |
| :--- | :--- | :--- | :--- |
| `DoctorId` | `int?` | Filter by physician. | `date`, `doctor`, `patient`, `status` |
| `Status` | `string?` | Filter by status (`Scheduled`, `Confirmed`, etc.). | |
| `StartDate` / `EndDate` | `DateTime?` | Date range filtering. | |
| `Search` | `string?` | Full-text search on Notes, Doctor Name, or Patient Name. | |
| **`Page`** / **`PageSize`** | `int` | Pagination controls. | Default: 1 / 20 |

### 2.5. `AppointmentStatsDto` (Statistics Model)

Aggregated metrics for administrative overview.

| Property | Type | Description |
| :--- | :--- | :--- |
| `TotalAppointments` | `int` | Overall count. |
| `ConfirmedAppointments` | `int` | Total confirmed bookings. |
| `CompletedAppointments` | `int` | Total completed visits. |
| `TodayAppointments` | `int` | Count of appointments scheduled for the current day. |
| `StatusDistribution` | `Dictionary<string, int>` | Breakdown of appointments by each status type. |

---

## 3. Endpoints Detail

### 3.1. Core CRUD Operations

| Method | Path | Description | Logic Notes / Status Codes |
| :--- | :--- | :--- | :--- |
| **GET** | `/api/Appointments` | Retrieve filtered/paginated list of all appointments. | **200 OK** (PagedResult<AppointmentDto>). |
| **GET** | `/api/Appointments/{id}` | Retrieve a single appointment by ID. | **200 OK**, **404 Not Found**. |
| **POST** | `/api/Appointments` | Create a new appointment. | **201 Created**. **400 Bad Request** if Doctor/Patient ID invalid or slot is unavailable. |
| **PUT** | `/api/Appointments/{id}` | Full or partial update of appointment details. | **200 OK**, **404 Not Found**, **400 Bad Request** (for unavailability). |
| **DELETE** | `/api/Appointments/{id}` | Permanently delete an appointment record. | **200 OK**, **404 Not Found**. |

### 3.2. Appointment State Transitions (PATCH)

These endpoints simplify key status updates, logging the action, and often triggering notifications (per service layer logic).

| Method | Path | Description | Parameters | Status Codes |
| :--- | :--- | :--- | :--- | :--- |
| **PATCH** | `/{id}/reschedule` | Moves the appointment to a new date/time. | Request body: `RescheduleAppointmentDto`. | **200 OK**, **404 Not Found**, **400 Bad Request** (If new slot is busy). |
| **PATCH** | `/{id}/cancel` | Marks the appointment as `Canceled`. | Query parameter: `reason` (string, optional). | **200 OK**, **404 Not Found**. |
| **PATCH** | `/{id}/confirm` | Marks the appointment as `Confirmed`. | None. | **200 OK**, **404 Not Found**. |
| **PATCH** | `/{id}/complete` | Marks the appointment as `Completed`. | None. | **200 OK**, **404 Not Found**. |

### 3.3. Reporting and Utility Endpoints

| Method | Path | Description | Query Parameters |
| :--- | :--- | :--- | :--- |
| **GET** | `/api/Appointments/stats` | Retrieves aggregated statistics for all appointments. | None. (Requires Admin/Manager roles). |
| **GET** | `/api/Appointments/upcoming` | Retrieves appointments scheduled for the near future. | `days` (int, optional, Default: 7). |
| **GET** | `/api/Appointments/doctor/{doctorId}` | Retrieves all appointments for a specific doctor. | `date` (DateTime, optional) to filter by a specific day. |
| **GET** | `/api/Appointments/patient/{patientId}` | Retrieves all past and future appointments for a specific patient. | None. |
| **GET** | `/api/Appointments/availability` | Checks if a specific time slot is free for a doctor. | **`doctorId`** (int, required), **`dateTime`** (DateTime, required). |
