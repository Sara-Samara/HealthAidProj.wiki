# 🏗️ System Architecture

## Technical Overview

HealthAid Pro is built on a **modern, layered architecture** using **ASP.NET Core 8.0** that follows industry best practices for scalability, maintainability, and security.

## Technology Stack

| Component | Technology | Justification |
|-----------|------------|---------------|
| **Framework** | ASP.NET Core 8.0 | High-performance, cross-platform, built-in dependency injection, excellent for REST APIs |
| **Language** | C# 12.0 | Strong typing, modern features, robust ecosystem for enterprise applications |
| **Database** | SQL Server | ACID compliance, transactional integrity, advanced security for healthcare data |
| **ORM** | Entity Framework Core | Productivity, LINQ support, code-first migrations, change tracking |
| **API Documentation** | Swagger/OpenAPI 3.0 | Automatic documentation, interactive testing, industry standard |
| **Authentication** | JWT Bearer Tokens | Stateless, scalable, secure token-based authentication |
| **Version Control** | Git with GitHub | Collaboration, branching, project tracking requirements |

## Architecture Layers

### 1. **Presentation Layer** (`Controllers/`)
Handles HTTP requests and responses, input validation, and route mapping.

**Structure:**
```
Controllers/
├── AppointmentsController.cs
├── ConsultationsController.cs
├── DoctorsController.cs
├── PatientsController.cs
├── EmergencyController.cs
└── ... (16 total controllers)
```

**Example Controller Pattern:**
```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize]
public class AppointmentsController : ControllerBase
{
    private readonly IAppointmentService _appointmentService;
    
    public AppointmentsController(IAppointmentService appointmentService)
    {
        _appointmentService = appointmentService;
    }
    
    [HttpGet]
    public async Task<IActionResult> GetAppointments([FromQuery] AppointmentFilterDto filter)
    {
        var appointments = await _appointmentService.GetAppointmentsAsync(filter);
        return Ok(appointments);
    }
}
```

### 2. **Business Logic Layer** (`Services/`)
Contains core application logic, business rules, and workflow coordination.

**Structure:**
```
Services/
├── Interfaces/
│   ├── IAppointmentService.cs
│   ├── IConsultationService.cs
│   └── ...
└── Implementations/
    ├── AppointmentService.cs
    ├── ConsultationService.cs
    └── ...
```

**Service Responsibilities:**
- Validate business rules
- Coordinate between multiple entities
- Handle transaction logic
- Implement domain-specific workflows

### 3. **Data Access Layer** (`Data/`, `Repositories/`)
Manages data persistence, database operations, and entity mapping.

**Key Components:**
- `ApplicationDbContext`: Entity Framework Core DbContext
- Repository pattern for data abstraction
- Unit of Work for transaction management

### 4. **Domain Models** (`Models/`)
Represents core business entities and their relationships.

**Based on the file structure:**
```
Models/
├── Appointment.cs
├── Consultation.cs
├── Doctor.cs
├── Patient.cs
├── Emergency/
│   ├── EmergencyCase.cs
│   └── EmergencyResponder.cs
├── NGO.cs
├── Equipment.cs
└── ... (22 total model classes)
```

## Design Patterns Implemented

### Repository Pattern
```csharp
public interface IRepository<T> where T : class
{
    Task<T> GetByIdAsync(Guid id);
    Task<IEnumerable<T>> GetAllAsync();
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(T entity);
}
```

### Service Layer Pattern
```csharp
public class AppointmentService : IAppointmentService
{
    private readonly IAppointmentRepository _repository;
    private readonly INotificationService _notificationService;
    
    public async Task<Appointment> CreateAppointmentAsync(CreateAppointmentDto dto)
    {
        // Business logic: Check doctor availability
        // Business logic: Validate patient eligibility
        // Business logic: Send confirmation notifications
    }
}
```

### DTO Pattern (Data Transfer Objects)
Separates internal models from API contracts for security and flexibility.

**Example Structure:**
```
DTOs/
├── Appointments/
│   ├── AppointmentDto.cs
│   ├── CreateAppointmentDto.cs
│   ├── UpdateAppointmentDto.cs
│   └── AppointmentStatsDto.cs
├── Patients/
│   ├── PatientDto.cs
│   ├── CreatePatientDto.cs
│   └── PatientStatsDto.cs
└── ... (40+ DTO classes)
```

## API Design Principles

### RESTful Conventions
- **Resource-based URLs**: `/api/{resource}/{id}`
- **Proper HTTP Methods**: GET, POST, PUT, DELETE, PATCH
- **Stateless operations**: Each request contains all necessary information
- **HATEOAS**: Planned for future implementation

### Endpoint Naming Strategy
```csharp
// Collection endpoints
GET    /api/appointments          // Get all appointments
POST   /api/appointments          // Create new appointment

// Resource endpoints
GET    /api/appointments/{id}     // Get specific appointment
PUT    /api/appointments/{id}     // Update entire appointment
PATCH  /api/appointments/{id}     // Partial update
DELETE /api/appointments/{id}     // Delete appointment

// Action endpoints
PATCH  /api/appointments/{id}/reschedule
PATCH  /api/appointments/{id}/cancel
PATCH  /api/appointments/{id}/confirm

// Relationship endpoints
GET    /api/appointments/doctor/{doctorId}
GET    /api/appointments/patient/{patientId}
```

### Response Standardization
All API responses follow a consistent format:

```json
{
  "data": { /* response data */ },
  "message": "Operation successful",
  "isSuccess": true,
  "errors": null
}
```

## Authentication & Authorization

### JWT Implementation
```csharp
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = Configuration["Jwt:Issuer"],
            ValidAudience = Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(Configuration["Jwt:Key"]))
        };
    });
```

### Role-Based Access Control
Five distinct user roles with granular permissions:

1. **Patient**: Access to personal data, appointments, requests
2. **Doctor**: Manage appointments, consultations, prescriptions
3. **NGO Admin**: Manage NGO resources, patients, missions
4. **Donor**: Browse and contribute to sponsorships
5. **System Admin**: Full platform access and management

## Error Handling Strategy

### Global Exception Middleware
```csharp
app.UseExceptionHandler(exceptionHandlerApp =>
{
    exceptionHandlerApp.Run(async context =>
    {
        context.Response.StatusCode = StatusCodes.Status500InternalServerError;
        context.Response.ContentType = "application/json";
        
        var error = new
        {
            StatusCode = context.Response.StatusCode,
            Message = "An internal server error occurred.",
            Detailed = isDevelopment ? exception.ToString() : null
        };
        
        await context.Response.WriteAsJsonAsync(error);
    });
});
```

### Validation Error Responses
```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "Bad Request",
  "status": 400,
  "detail": "One or more validation errors occurred.",
  "errors": {
    "Email": ["The Email field is required."],
    "Password": ["Password must be at least 8 characters long."]
  }
}
```

## Database Design Strategy

### Entity Relationships
- **One-to-One**: User ↔ Patient, User ↔ Doctor, Appointment ↔ Consultation
- **One-to-Many**: Doctor → Appointments, Patient → MedicineRequests
- **Many-to-Many**: Doctors ↔ Specializations (via junction table)

### Migration Management
```bash
# Create new migration
dotnet ef migrations add AddEmergencyFeatures

# Apply to database
dotnet ef database update

# Generate SQL script
dotnet ef migrations script --output migrations.sql
```

## Performance Considerations

### Caching Strategy
- **Redis** for session storage and frequent queries
- **Response caching** for static data (doctor specializations, blood types)
- **Database query optimization** with proper indexing

### Indexing Strategy
```sql
-- Composite indexes for common queries
CREATE INDEX IX_Appointments_Doctor_Status_Date 
ON Appointments(DoctorId, Status, ScheduledTime);

-- Full-text search for medical data
CREATE FULLTEXT INDEX ON Consultations(Diagnosis, Symptoms)
KEY INDEX PK_Consultations;
```

## Security Measures

### Data Protection
- **HTTPS enforcement** for all endpoints
- **SQL injection prevention** via parameterized queries
- **XSS protection** with input sanitization
- **CORS policy** configuration for controlled access

### Audit Logging
```csharp
public class AuditLog
{
    public Guid Id { get; set; }
    public string TableName { get; set; }
    public Guid RecordId { get; set; }
    public string Operation { get; set; }
    public string OldValues { get; set; }
    public string NewValues { get; set; }
    public Guid ChangedBy { get; set; }
    public DateTime ChangedAt { get; set; }
}
```

## External Integrations

### Current Integrations
1. **Drug Information API**: `/api/medialinfo/drug-search`
2. **Location Services**: GPS coordinates for emergency response

### Planned Integrations
1. **Payment Gateway**: For donation processing
2. **SMS Gateway**: Appointment reminders and alerts
3. **Email Service**: Notifications and verification
4. **Video Conferencing**: Third-party SDK for consultations

## Monitoring & Logging

### Structured Logging
```csharp
public class Program
{
    public static void Main(string[] args)
    {
        CreateHostBuilder(args).Build().Run();
    }

    public static IHostBuilder CreateHostBuilder(string[] args) =>
        Host.CreateDefaultBuilder(args)
            .ConfigureLogging(logging =>
            {
                logging.ClearProviders();
                logging.AddConsole();
                logging.AddDebug();
                logging.AddEventLog();
            })
            .ConfigureWebHostDefaults(webBuilder =>
            {
                webBuilder.UseStartup<Startup>();
            });
}
```

### Health Checks
```csharp
services.AddHealthChecks()
    .AddSqlServer(Configuration.GetConnectionString("DefaultConnection"))
    .AddDbContextCheck<ApplicationDbContext>();
```

---
# 🔧 API Reference

## API Fundamentals

### Base URL & Environment
```
Development: https://localhost:7239/api
Production: https://api.healthaid.pro/api
```

### Authentication
All protected endpoints require a JWT Bearer token:

```http
GET /api/appointments
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
```

**Token Acquisition:**
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

### Common HTTP Status Codes

| Code | Description | Typical Usage |
|------|-------------|---------------|
| `200 OK` | Request succeeded | GET, PUT, PATCH operations |
| `201 Created` | Resource created | POST operations |
| `204 No Content` | Success, no response body | DELETE operations |
| `400 Bad Request` | Invalid request parameters | Validation errors |
| `401 Unauthorized` | Authentication required | Missing/invalid token |
| `403 Forbidden` | Insufficient permissions | Role-based restrictions |
| `404 Not Found` | Resource doesn't exist | Invalid resource IDs |
| `500 Internal Server Error` | Server-side error | Unhandled exceptions |

### Response Format
All API responses follow a standardized structure:

**Success Response:**
```json
{
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Example Resource",
    "createdAt": "2025-12-10T10:30:00Z"
  },
  "message": "Operation completed successfully",
  "isSuccess": true,
  "errors": null
}
```

**Error Response:**
```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "Bad Request",
  "status": 400,
  "detail": "The request contains invalid parameters",
  "errors": {
    "fieldName": ["Error message for this field"]
  }
}
```

## Core Modules Documentation

### Module 1: Appointments 🗓️
*Medical appointment scheduling and management*

**Base Path:** `/api/appointments`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET` | `/` | Get paginated appointments list | ✅ |
| `POST` | `/` | Create new appointment | ✅ |
| `GET` | `/{id}` | Get appointment by ID | ✅ |
| `PUT` | `/{id}` | Update entire appointment | ✅ |
| `DELETE` | `/{id}` | Delete appointment | ✅ |
| `PATCH` | `/{id}/reschedule` | Reschedule appointment | ✅ |
| `PATCH` | `/{id}/cancel` | Cancel appointment | ✅ |
| `PATCH` | `/{id}/confirm` | Confirm appointment | ✅ |
| `PATCH` | `/{id}/complete` | Mark as completed | ✅ |
| `GET` | `/stats` | Get appointment statistics | ✅ (Admin/NGO) |
| `GET` | `/upcoming` | Get upcoming appointments | ✅ |
| `GET` | `/doctor/{doctorId}` | Get doctor's appointments | ✅ |
| `GET` | `/patient/{patientId}` | Get patient's appointments | ✅ |
| `GET` | `/availability` | Check doctor availability | ✅ |

**Permissions:**
- **Patients**: Can create/view own appointments
- **Doctors**: Can view/update their appointments
- **NGO Admins**: Can view appointments for their patients
- **System Admins**: Full access

**Example Request - Create Appointment:**
```http
POST /api/appointments HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json

{
  "patientId": "123e4567-e89b-12d3-a456-426614174000",
  "doctorId": "456f7890-f12c-34d5-b678-527725285111",
  "scheduledTime": "2025-01-20T14:30:00Z",
  "reason": "Follow-up consultation for diabetes management",
  "consultationMode": "Video"
}
```

**Example Response:**
```json
{
  "data": {
    "id": "789a0123-b45c-67d8-e901-f23456789012",
    "patientId": "123e4567-e89b-12d3-a456-426614174000",
    "doctorId": "456f7890-f12c-34d5-b678-527725285111",
    "scheduledTime": "2025-01-20T14:30:00Z",
    "status": "Pending",
    "consultationMode": "Video",
    "reason": "Follow-up consultation for diabetes management",
    "createdAt": "2025-12-10T10:30:00Z",
    "updatedAt": "2025-12-10T10:30:00Z"
  },
  "message": "Appointment created successfully",
  "isSuccess": true
}
```

### Module 2: Consultations 🩺
*Virtual healthcare consultation management*

**Base Path:** `/api/consultations`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET` | `/` | Get paginated consultations | ✅ |
| `POST` | `/` | Create consultation record | ✅ |
| `GET` | `/{id}` | Get consultation by ID | ✅ |
| `PUT` | `/{id}` | Update consultation | ✅ |
| `DELETE` | `/{id}` | Delete consultation | ✅ |
| `PATCH` | `/{id}/status` | Update consultation status | ✅ |
| `GET` | `/stats` | Get consultation statistics | ✅ (Admin/NGO) |
| `GET` | `/modes` | Get available consultation modes | ✅ |
| `GET` | `/exists/{id}` | Check if consultation exists | ✅ |

**Consultation Status Flow:**
```
Scheduled → InProgress → Completed/Cancelled
```

**Consultation Modes:**
- `Video` - Video call consultation
- `Audio` - Audio-only consultation  
- `Chat` - Text-based consultation
- `InPerson` - Physical appointment (record keeping)

**Example Request - Update Consultation Status:**
```http
PATCH /api/consultations/789a0123-b45c-67d8-e901-f23456789012/status HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json

{
  "status": "Completed",
  "notes": "Patient responding well to treatment",
  "recommendations": "Follow up in 2 weeks, continue medication"
}
```

### Module 3: Doctors 👨‍⚕️
*Healthcare provider management*

**Base Path:** `/api/doctors`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET` | `/` | Get paginated doctors list | ✅ |
| `POST` | `/` | Register new doctor | ✅ (Admin) |
| `GET` | `/{id}` | Get doctor by ID | ✅ |
| `PUT` | `/{id}` | Update doctor profile | ✅ |
| `DELETE` | `/{id}` | Deactivate doctor | ✅ (Admin) |
| `GET` | `/user/{userId}` | Get doctor by user ID | ✅ |
| `POST` | `/{id}/toggle-availability` | Toggle availability | ✅ (Doctor/Admin) |
| `GET` | `/specializations` | Get all specializations | ✅ |
| `GET` | `/stats` | Get doctor statistics | ✅ (Admin) |
| `GET` | `/available` | Get available doctors | ✅ |
| `GET` | `/specialization/{specialization}` | Filter by specialization | ✅ |
| `GET` | `/check-license/{licenseNumber}` | Verify license | ✅ (Admin) |

**Doctor DTO Structure:**
```json
{
  "id": "456f7890-f12c-34d5-b678-527725285111",
  "userId": "789b0123-c56d-78e9-f012-345678901234",
  "fullName": "Dr. Sarah Johnson",
  "email": "sarah.johnson@hospital.com",
  "specialization": "Cardiology",
  "licenseNumber": "MED-2023-45678",
  "yearsOfExperience": 12,
  "qualifications": "MD, Cardiology Board Certified",
  "consultationFee": 75.00,
  "isAvailable": true,
  "rating": 4.8,
  "totalConsultations": 342,
  "createdAt": "2025-01-15T09:00:00Z"
}
```

### Module 4: Patients 🏥
*Patient profile and medical data management*

**Base Path:** `/api/patients`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET` | `/` | Get paginated patients list | ✅ (Admin/NGO) |
| `POST` | `/` | Register new patient | ✅ (Admin/NGO) |
| `GET` | `/{id}` | Get patient by ID | ✅ |
| `PUT` | `/{id}` | Update patient profile | ✅ |
| `DELETE` | `/{id}` | Deactivate patient | ✅ (Admin) |
| `GET` | `/user/{userId}` | Get patient by user ID | ✅ |
| `POST` | `/{id}/toggle-status` | Toggle patient status | ✅ (Admin/NGO) |
| `GET` | `/blood-types` | Get blood type options | ✅ |
| `GET` | `/stats` | Get patient statistics | ✅ (Admin/NGO) |
| `GET` | `/ngo/{ngoId}` | Get NGO's patients | ✅ (NGO Admin) |
| `GET` | `/blood-type/{bloodType}` | Filter by blood type | ✅ (Admin/NGO) |
| `GET` | `/medical-summary` | Get medical summary | ✅ (Patient/Doctor) |
| `GET` | `/exists/{id}` | Check if patient exists | ✅ |
| `GET` | `/count` | Get total patient count | ✅ (Admin) |

**Patient Medical Data:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "userId": "234f5678-f90a-23e4-b567-537836285222",
  "fullName": "Ahmed Mahmoud",
  "dateOfBirth": "1985-06-15",
  "gender": "Male",
  "bloodType": "O+",
  "allergies": ["Penicillin", "Sulfa drugs"],
  "chronicConditions": ["Type 2 Diabetes", "Hypertension"],
  "currentMedications": ["Metformin 500mg", "Lisinopril 10mg"],
  "emergencyContact": {
    "name": "Fatima Mahmoud",
    "phone": "+970599123456",
    "relationship": "Wife"
  },
  "ngoId": "345g6789-g01b-34f5-c678-647947396333",
  "isVerified": true,
  "createdAt": "2025-01-10T08:30:00Z"
}
```

### Module 5: Emergency Services 🚑
*Emergency response coordination*

**Base Path:** `/api/emergency`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET` | `/` | Get emergency cases | ✅ (Admin/Responder) |
| `GET` | `/{id}` | Get case by ID | ✅ (Admin/Responder) |
| `POST` | `/alert` | Create emergency alert | ✅ |
| `PUT` | `/{id}/assign-responder` | Assign responder | ✅ (Admin/Coordinator) |
| `GET` | `/nearby-responders` | Find nearby responders | ✅ (Admin/Coordinator) |
| `POST` | `/responders` | Register as responder | ✅ |

**Emergency Priority Levels:**
1. **Critical** - Life-threatening (immediate response)
2. **High** - Urgent care needed (30 min response)
3. **Medium** - Serious but stable (2 hour response)
4. **Low** - Non-urgent (4+ hour response)

**Example Emergency Alert:**
```http
POST /api/emergency/alert HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json

{
  "patientId": "123e4567-e89b-12d3-a456-426614174000",
  "emergencyType": "CardiacArrest",
  "priority": "Critical",
  "location": {
    "latitude": 31.9474,
    "longitude": 35.2272,
    "address": "Ramallah City Center, Building 5"
  },
  "symptoms": "Chest pain, shortness of breath, unconscious",
  "additionalNotes": "Patient has history of heart disease, last ate 2 hours ago"
}
```

**Emergency Response:**
```json
{
  "data": {
    "id": "abc12345-de67-f890-1234-567890abcdef",
    "patientId": "123e4567-e89b-12d3-a456-426614174000",
    "emergencyType": "CardiacArrest",
    "priority": "Critical",
    "status": "Assigned",
    "location": {
      "latitude": 31.9474,
      "longitude": 35.2272,
      "address": "Ramallah City Center, Building 5"
    },
    "assignedResponder": {
      "id": "def67890-gh12-i345-6789-012345ijklmn",
      "name": "EMS Team Alpha",
      "estimatedArrival": "5 minutes",
      "vehicleType": "Ambulance"
    },
    "createdAt": "2025-12-10T14:25:00Z",
    "updatedAt": "2025-12-10T14:26:30Z"
  },
  "message": "Emergency alert created and responders dispatched",
  "isSuccess": true
}
```

