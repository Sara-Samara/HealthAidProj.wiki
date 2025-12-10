# 🏗️ System Architecture

## Overview

HealthAid Pro follows a **modern, layered N-Tier architecture** designed for scalability, maintainability, and security. This architecture separates concerns cleanly while allowing each layer to evolve independently.

## Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        CL1[Web Browser]
        CL2[Mobile App]
        CL3[Third-party Systems]
    end
    
    subgraph "Load Balancer"
        LB[Azure Load Balancer]
    end
    
    subgraph "API Gateway Layer"
        GW1[API Gateway 1]
        GW2[API Gateway 2]
    end
    
    subgraph "Presentation Layer"
        A1[Appointments Controller]
        A2[Patients Controller]
        A3[Doctors Controller]
        A4[...16+ Controllers]
    end
    
    subgraph "Business Logic Layer"
        S1[Appointment Service]
        S2[Patient Service]
        S3[Doctor Service]
        S4[... Service Layer]
    end
    
    subgraph "Data Access Layer"
        R1[Appointment Repository]
        R2[Patient Repository]
        R3[Doctor Repository]
        R4[Unit of Work]
    end
    
    subgraph "Persistence Layer"
        EF[Entity Framework Core]
    end
    
    subgraph "Data Storage"
        DB[(SQL Server<br/>Primary Database)]
        CACHE[(Redis Cache<br/>Session & Cache)]
        BLOB[Azure Blob Storage<br/>Medical Documents]
    end
    
    subgraph "External Services"
        EXT1[Payment Gateway]
        EXT2[Email Service]
        EXT3[SMS Gateway]
        EXT4[Drug API]
    end
    
    CL1 --> LB
    CL2 --> LB
    CL3 --> LB
    LB --> GW1
    LB --> GW2
    GW1 --> A1
    GW1 --> A2
    GW2 --> A3
    GW2 --> A4
    A1 --> S1
    A2 --> S2
    A3 --> S3
    A4 --> S4
    S1 --> R1
    S2 --> R2
    S3 --> R3
    S1 --> R4
    R1 --> EF
    R2 --> EF
    R3 --> EF
    EF --> DB
    EF --> CACHE
    S4 --> BLOB
    S1 --> EXT1
    S2 --> EXT2
    S3 --> EXT3
    S4 --> EXT4
    
    style DB fill:#e1f5fe
    style CACHE fill:#f3e5f5
    style BLOB fill:#e8f5e8
    style EXT1 fill:#fff3e0
    style EXT2 fill:#fff3e0
    style EXT3 fill:#fff3e0
    style EXT4 fill:#fff3e0
```

## Technology Stack & Justification

### Backend Framework

| Technology | Version | Justification |
|------------|---------|---------------|
| **ASP.NET Core** | 8.0 | **Enterprise-grade performance** with built-in dependency injection, robust middleware pipeline, and excellent support for building RESTful APIs. The strong typing system reduces runtime errors in critical healthcare applications. |
| **C#** | 12.0 | **Modern language features** (records, pattern matching, primary constructors) combined with **strong typing** ensure data integrity and prevent common errors in healthcare data processing. Excellent async/await support for high concurrency. |

### Database & ORM

| Technology | Justification |
|------------|---------------|
| **SQL Server** | **Mandatory requirement** per course specifications. Provides **ACID compliance**, **transactional integrity**, and **advanced security features** (TDE, Always Encrypted) essential for healthcare data. Excellent integration with Azure for potential cloud deployment. |
| **Entity Framework Core** | **Productivity boost** through code-first migrations, LINQ support, and change tracking. Reduces boilerplate data access code while maintaining type safety. Supports complex healthcare data relationships and transactions. |

### API Design & Documentation

| Technology | Justification |
|------------|---------------|
| **RESTful Architecture** | **Industry standard** with predictable resource-based URLs, stateless operations, and HTTP semantics. Easier for frontend/mobile consumption compared to GraphQL for our structured data model. Supports HTTP caching strategies. |
| **Swagger/OpenAPI 3.0** | **Automatic documentation** that stays synchronized with code changes. Provides interactive testing interface for developers and clear API contracts. Required by course specifications for API documentation. |

### Authentication & Security

| Technology | Justification |
|------------|---------------|
| **JWT Bearer Tokens** | **Stateless authentication** that scales well across multiple servers. Standardized approach widely supported by client libraries. Allows fine-grained permission control through claims and roles. Short-lived tokens enhance security. |
| **ASP.NET Core Identity** | **Built-in security features** for password hashing, user management, and role-based authorization. Extensible for custom healthcare-specific requirements. Provides 2FA support for enhanced security. |
| **Role-Based Access Control** | **Granular permissions** system matching healthcare workflow requirements. Clear separation between patient, doctor, NGO admin, and system admin roles with appropriate access levels. |

### Development & Operations

| Technology | Justification |
|------------|---------------|
| **Git & GitHub** | **Mandatory version control** as per course requirements. Enables collaborative development, branching strategies, and code review workflows essential for team projects. Integration with CI/CD pipelines. |
| **xUnit & Moq** | **Testing framework** integrated with .NET ecosystem for unit and integration testing. Supports test-driven development practices. Mocking library for isolating dependencies during testing. |
| **Serilog** | **Structured logging** for better debugging and monitoring. Supports multiple sinks (Console, File, Database, Elasticsearch). Essential for audit trails in healthcare applications. |

## Design Patterns & Principles

### 1. Repository Pattern
```csharp
// 📁 Data/Repositories/IAppointmentRepository.cs
public interface IAppointmentRepository
{
    Task<Appointment> GetByIdAsync(Guid id);
    Task<IEnumerable<Appointment>> GetByPatientIdAsync(Guid patientId);
    Task<IEnumerable<Appointment>> GetByDoctorIdAsync(Guid doctorId);
    Task<IEnumerable<Appointment>> GetUpcomingAsync(DateTime fromDate);
    Task<Appointment> AddAsync(Appointment appointment);
    Task UpdateAsync(Appointment appointment);
    Task DeleteAsync(Guid id);
    Task<bool> ExistsAsync(Guid id);
}

// 📁 Data/Repositories/AppointmentRepository.cs
public class AppointmentRepository : IAppointmentRepository
{
    private readonly HealthAidDbContext _context;
    
    public AppointmentRepository(HealthAidDbContext context)
    {
        _context = context;
    }
    
    public async Task<Appointment> GetByIdAsync(Guid id)
    {
        return await _context.Appointments
            .Include(a => a.Patient)
            .Include(a => a.Doctor)
            .FirstOrDefaultAsync(a => a.Id == id);
    }
    
    // Implementation continues...
}
```
**Justification**: Abstracts data access logic, making the business layer independent of persistence details. Facilitates unit testing through mocking. Centralizes data access logic for each entity.

### 2. Unit of Work Pattern
```csharp
// 📁 Data/UnitOfWork/IUnitOfWork.cs
public interface IUnitOfWork : IDisposable
{
    IAppointmentRepository Appointments { get; }
    IPatientRepository Patients { get; }
    IDoctorRepository Doctors { get; }
    IConsultationRepository Consultations { get; }
    // ... other repositories
    
    Task<int> CompleteAsync();
    Task BeginTransactionAsync();
    Task CommitTransactionAsync();
    Task RollbackTransactionAsync();
}

// 📁 Data/UnitOfWork/UnitOfWork.cs
public class UnitOfWork : IUnitOfWork
{
    private readonly HealthAidDbContext _context;
    private IDbContextTransaction _transaction;
    
    private IAppointmentRepository _appointments;
    private IPatientRepository _patients;
    // ... other repository instances
    
    public UnitOfWork(HealthAidDbContext context)
    {
        _context = context;
    }
    
    public IAppointmentRepository Appointments =>
        _appointments ??= new AppointmentRepository(_context);
    
    public async Task<int> CompleteAsync()
    {
        return await _context.SaveChangesAsync();
    }
    
    public async Task BeginTransactionAsync()
    {
        _transaction = await _context.Database.BeginTransactionAsync();
    }
    
    // Implementation continues...
}
```
**Justification**: Ensures data consistency by grouping multiple operations into a single transaction. Simplifies repository management and ensures all repositories use the same DbContext instance.

### 3. Service Layer Pattern
```csharp
// 📁 Services/Interfaces/IAppointmentService.cs
public interface IAppointmentService
{
    Task<AppointmentDto> GetByIdAsync(Guid id);
    Task<PagedResult<AppointmentDto>> GetAllAsync(int page, int pageSize);
    Task<AppointmentDto> CreateAsync(CreateAppointmentDto dto);
    Task<AppointmentDto> UpdateAsync(Guid id, UpdateAppointmentDto dto);
    Task<bool> DeleteAsync(Guid id);
    Task<AppointmentDto> RescheduleAsync(Guid id, RescheduleAppointmentDto dto);
    Task<AppointmentDto> CancelAsync(Guid id, string cancellationReason);
    Task<IEnumerable<AppointmentDto>> GetUpcomingAsync(Guid userId, UserRole role);
    Task<AppointmentStatsDto> GetStatsAsync();
}

// 📁 Services/AppointmentService.cs
public class AppointmentService : IAppointmentService
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly IMapper _mapper;
    private readonly INotificationService _notificationService;
    private readonly ILogger<AppointmentService> _logger;
    
    public AppointmentService(
        IUnitOfWork unitOfWork,
        IMapper mapper,
        INotificationService notificationService,
        ILogger<AppointmentService> logger)
    {
        _unitOfWork = unitOfWork;
        _mapper = mapper;
        _notificationService = notificationService;
        _logger = logger;
    }
    
    public async Task<AppointmentDto> CreateAsync(CreateAppointmentDto dto)
    {
        _logger.LogInformation("Creating appointment for patient {PatientId}", dto.PatientId);
        
        // Business logic validation
        var patient = await _unitOfWork.Patients.GetByIdAsync(dto.PatientId);
        if (patient == null)
            throw new NotFoundException($"Patient with ID {dto.PatientId} not found");
        
        var doctor = await _unitOfWork.Doctors.GetByIdAsync(dto.DoctorId);
        if (doctor == null)
            throw new NotFoundException($"Doctor with ID {dto.DoctorId} not found");
        
        // Check doctor availability
        var isAvailable = await IsDoctorAvailableAsync(doctor.Id, dto.ScheduledTime);
        if (!isAvailable)
            throw new ConflictException("Doctor is not available at the requested time");
        
        // Create appointment
        var appointment = _mapper.Map<Appointment>(dto);
        appointment.Status = AppointmentStatus.Pending;
        appointment.CreatedAt = DateTime.UtcNow;
        
        await _unitOfWork.Appointments.AddAsync(appointment);
        await _unitOfWork.CompleteAsync();
        
        // Send notifications
        await _notificationService.SendAppointmentCreatedAsync(appointment);
        
        _logger.LogInformation("Appointment {AppointmentId} created successfully", appointment.Id);
        
        return _mapper.Map<AppointmentDto>(appointment);
    }
    
    private async Task<bool> IsDoctorAvailableAsync(Guid doctorId, DateTime scheduledTime)
    {
        var existingAppointments = await _unitOfWork.Appointments
            .GetByDoctorIdAndDateAsync(doctorId, scheduledTime.Date);
            
        return !existingAppointments.Any(a => 
            a.ScheduledTime <= scheduledTime && 
            a.ScheduledTime.AddMinutes(a.DurationMinutes) > scheduledTime &&
            a.Status != AppointmentStatus.Cancelled);
    }
}
```
**Justification**: Encapsulates business logic separately from controllers, promoting single responsibility and testability. Centralizes business rules and validation logic.

### 4. DTO Pattern (Data Transfer Objects)
```csharp
// 📁 DTOs/Appointments/CreateAppointmentDto.cs
using System.ComponentModel.DataAnnotations;

namespace HealthAidAPI.DTOs.Appointments
{
    /// <summary>
    /// 📋 DTO for creating a new medical appointment
    /// </summary>
    public class CreateAppointmentDto
    {
        [Required(ErrorMessage = "Patient ID is required")]
        public Guid PatientId { get; set; }
        
        [Required(ErrorMessage = "Doctor ID is required")]
        public Guid DoctorId { get; set; }
        
        [Required(ErrorMessage = "Scheduled time is required")]
        [FutureDate(ErrorMessage = "Scheduled time must be in the future")]
        public DateTime ScheduledTime { get; set; }
        
        [Range(15, 120, ErrorMessage = "Duration must be between 15 and 120 minutes")]
        public int DurationMinutes { get; set; } = 30;
        
        [Required(ErrorMessage = "Consultation type is required")]
        [RegularExpression("^(Video|Audio|InPerson)$", 
            ErrorMessage = "Consultation type must be Video, Audio, or InPerson")]
        public string ConsultationType { get; set; }
        
        [StringLength(500, ErrorMessage = "Reason cannot exceed 500 characters")]
        public string Reason { get; set; }
        
        public string Notes { get; set; }
    }
    
    // Custom validation attribute
    public class FutureDateAttribute : ValidationAttribute
    {
        protected override ValidationResult IsValid(object value, ValidationContext context)
        {
            if (value is DateTime dateTime)
            {
                if (dateTime <= DateTime.UtcNow)
                {
                    return new ValidationResult(ErrorMessage ?? "Date must be in the future");
                }
            }
            return ValidationResult.Success;
        }
    }
}

// 📁 DTOs/Appointments/AppointmentDto.cs
public class AppointmentDto
{
    public Guid Id { get; set; }
    public string PatientName { get; set; }
    public string DoctorName { get; set; }
    public DateTime ScheduledTime { get; set; }
    public int DurationMinutes { get; set; }
    public string Status { get; set; }
    public string ConsultationType { get; set; }
    public string Reason { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
}
```
**Justification**: Separates API contracts from internal domain models, enhancing security (prevents over-posting attacks) and allowing independent evolution of API and domain layers. Provides clear data contracts for clients.

### 5. Dependency Injection
```csharp
// 📁 Program.cs
var builder = WebApplication.CreateBuilder(args);

// Add services to the container
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Database Context
builder.Services.AddDbContext<HealthAidDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

// Repositories
builder.Services.AddScoped<IAppointmentRepository, AppointmentRepository>();
builder.Services.AddScoped<IPatientRepository, PatientRepository>();
builder.Services.AddScoped<IDoctorRepository, DoctorRepository>();
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();

// Services
builder.Services.AddScoped<IAppointmentService, AppointmentService>();
builder.Services.AddScoped<IPatientService, PatientService>();
builder.Services.AddScoped<IDoctorService, DoctorService>();
builder.Services.AddScoped<INotificationService, NotificationService>();

// AutoMapper
builder.Services.AddAutoMapper(typeof(Program).Assembly);

// JWT Authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]))
        };
    });

// Authorization Policies
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("PatientOnly", policy => 
        policy.RequireRole("Patient"));
    
    options.AddPolicy("DoctorOnly", policy => 
        policy.RequireRole("Doctor"));
    
    options.AddPolicy("NGOAdmin", policy => 
        policy.RequireRole("NGOAdmin"));
    
    options.AddPolicy("SystemAdmin", policy => 
        policy.RequireRole("SystemAdmin"));
});
```
**Justification**: Promotes loose coupling, improves testability through constructor injection, and manages object lifetimes automatically. Centralized configuration makes it easy to swap implementations.

## Folder Structure

```
HealthAidAPI/
├── 📁 Controllers/                    # API Endpoints (Presentation Layer)
│   ├── AppointmentsController.cs
│   ├── PatientsController.cs
│   ├── DoctorsController.cs
│   ├── ConsultationsController.cs
│   ├── AuthController.cs
│   ├── NGOsController.cs
│   └── ... (16+ controllers)
│
├── 📁 Models/                         # Domain Entities (Business Layer)
│   ├── Appointment.cs
│   ├── Patient.cs
│   ├── Doctor.cs
│   ├── Consultation.cs
│   ├── Prescription.cs
│   ├── NGO.cs
│   └── ... (all domain models)
│
├── 📁 DTOs/                           # Data Transfer Objects
│   ├── 📁 Appointments/
│   │   ├── AppointmentDto.cs
│   │   ├── CreateAppointmentDto.cs
│   │   ├── UpdateAppointmentDto.cs
│   │   └── RescheduleAppointmentDto.cs
│   ├── 📁 Patients/
│   ├── 📁 Doctors/
│   └── ... (DTOs for all modules)
│
├── 📁 Services/                       # Business Logic Layer
│   ├── 📁 Interfaces/                 # Service Contracts
│   │   ├── IAppointmentService.cs
│   │   ├── IPatientService.cs
│   │   ├── IDoctorService.cs
│   │   └── ...
│   ├── 📁 Implementations/            # Service Implementations
│   │   ├── AppointmentService.cs
│   │   ├── PatientService.cs
│   │   ├── DoctorService.cs
│   │   └── ...
│   └── 📁 Validators/                 # Fluent Validation
│       ├── CreateAppointmentValidator.cs
│       ├── CreatePatientValidator.cs
│       └── ...
│
├── 📁 Data/                           # Data Access Layer
│   ├── 📁 Repositories/               # Repository Implementations
│   │   ├── IAppointmentRepository.cs
│   │   ├── AppointmentRepository.cs
│   │   ├── IPatientRepository.cs
│   │   ├── PatientRepository.cs
│   │   └── ...
│   ├── 📁 UnitOfWork/                 # Unit of Work Pattern
│   │   ├── IUnitOfWork.cs
│   │   └── UnitOfWork.cs
│   └── 📁 Context/                    # Entity Framework Context
│       └── HealthAidDbContext.cs
│
├── 📁 Helpers/                        # Utilities and Helpers
│   ├── ApiResponse.cs                 # Standard API response wrapper
│   ├── PagedResult.cs                 # Pagination helper
│   ├── Exceptions/                    # Custom exceptions
│   │   ├── NotFoundException.cs
│   │   ├── ValidationException.cs
│   │   └── ...
│   └── 📁 Extensions/                 # Extension methods
│       ├── ServiceExtensions.cs
│       ├── ClaimsPrincipalExtensions.cs
│       └── ...
│
├── 📁 Migrations/                     # Entity Framework migrations
├── 📁 Properties/                     # Project properties
│   └── launchSettings.json
│
├── 📁 Middleware/                     # Custom middleware
│   ├── ErrorHandlingMiddleware.cs
│   ├── RequestLoggingMiddleware.cs
│   └── ...
│
├── 📁 Configuration/                  # Configuration files
│   ├── appsettings.json
│   ├── appsettings.Development.json
│   └── ...
│
├── Program.cs                         # Application entry point
├── Startup.cs                         # Startup configuration
├── HealthAidAPI.csproj                # Project file
└── HealthAidAPI.sln                   # Solution file
```

## Key Architectural Decisions

### 1. Why REST over GraphQL?
| Aspect | REST Choice | Justification |
|--------|------------|---------------|
| **Caching** | HTTP-level caching | Built-in support via HTTP cache headers, CDN-friendly |
| **Complexity** | Simpler to implement | Faster development for structured healthcare data |
| **Security** | Clear permission model | Easier to implement role-based access control per endpoint |
| **Tooling** | Better tooling support | Swagger/Postman integration for comprehensive documentation |
| **Learning Curve** | Lower learning curve | Team members familiar with REST conventions |

### 2. Why SQL Server over NoSQL?
| Requirement | SQL Server Solution | Justification |
|-------------|---------------------|---------------|
| **Data Consistency** | ACID transactions | Critical for medical records and financial transactions |
| **Complex Queries** | SQL joins and aggregations | Needed for analytics and reporting dashboards |
| **Structured Data** | Fixed schema with relationships | Healthcare data has well-defined relationships |
| **Security** | Row-level security, encryption | HIPAA compliance requirements |
| **Maturity** | 30+ years of development | Proven reliability for critical systems |

### 3. Why ASP.NET Core over Spring Boot or Django?
| Criteria | ASP.NET Core Advantage | Justification |
|----------|------------------------|---------------|
| **Performance** | Top-tier benchmarks | Higher throughput for concurrent healthcare requests |
| **Async Support** | Native async/await | Better handling of I/O-bound operations (database, external APIs) |
| **Ecosystem** | Microsoft ecosystem | Better Azure integration, Enterprise support |
| **Type Safety** | Strongly typed C# | Reduces runtime errors in healthcare logic |
| **Learning** | Course alignment | Team familiarity with .NET stack |

## Security Architecture

### Multi-Layer Security Approach
```mermaid
graph TD
    A[Client Request] --> B[HTTPS/TLS 1.3]
    B --> C[API Gateway]
    C --> D[Rate Limiting]
    D --> E[JWT Validation]
    E --> F[Role-Based Authorization]
    F --> G[Input Validation]
    G --> H[SQL Injection Prevention]
    H --> I[Business Logic Validation]
    I --> J[Data Encryption at Rest]
    
    style B fill:#c8e6c9
    style E fill:#bbdefb
    style F fill:#fff9c4
    style J fill:#ffcdd2
```

### Security Implementation Details

#### 1. Transport Security
```csharp
// Program.cs - Configure HTTPS
builder.WebHost.ConfigureKestrel(options =>
{
    options.ConfigureHttpsDefaults(httpsOptions =>
    {
        httpsOptions.SslProtocols = SslProtocols.Tls13 | SslProtocols.Tls12;
    });
});

// Enforce HTTPS in production
if (!app.Environment.IsDevelopment())
{
    app.UseHsts();
    app.UseHttpsRedirection();
}
```

#### 2. JWT Token Configuration
```json
{
  "Jwt": {
    "Key": "super-secret-key-minimum-32-characters-long",
    "Issuer": "HealthAidAPI",
    "Audience": "HealthAidClients",
    "AccessTokenExpirationMinutes": 60,
    "RefreshTokenExpirationDays": 7
  }
}
```

#### 3. Role-Based Authorization
```csharp
[Authorize(Roles = "Doctor,SystemAdmin")]
[HttpPatch("{id}/confirm")]
public async Task<IActionResult> ConfirmAppointment(Guid id)
{
    // Only doctors and admins can confirm appointments
    var result = await _appointmentService.ConfirmAsync(id);
    return Ok(result);
}

[Authorize(Policy = "PatientOnly")]
[HttpGet("my-appointments")]
public async Task<IActionResult> GetMyAppointments()
{
    var userId = User.GetUserId();
    var appointments = await _appointmentService.GetByPatientIdAsync(userId);
    return Ok(appointments);
}
```

#### 4. Input Validation & Sanitization
```csharp
// Custom validators for healthcare data
public class CreatePatientValidator : AbstractValidator<CreatePatientDto>
{
    public CreatePatientValidator()
    {
        RuleFor(x => x.FullName)
            .NotEmpty().WithMessage("Full name is required")
            .MaximumLength(100).WithMessage("Name cannot exceed 100 characters")
            .Matches(@"^[\p{L}\s.'-]+$").WithMessage("Invalid name format");
        
        RuleFor(x => x.DateOfBirth)
            .NotEmpty().WithMessage("Date of birth is required")
            .LessThan(DateTime.Today.AddYears(-120)).WithMessage("Invalid date of birth")
            .GreaterThan(DateTime.Today.AddYears(-18)).When(x => x.IsMinor == false)
            .WithMessage("Patient must be at least 18 years old");
        
        RuleFor(x => x.BloodType)
            .Matches(@"^(A|B|AB|O)[+-]$").WithMessage("Invalid blood type");
        
        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email is required")
            .EmailAddress().WithMessage("Invalid email format")
            .MustAsync(BeUniqueEmail).WithMessage("Email already registered");
    }
    
    private async Task<bool> BeUniqueEmail(string email, CancellationToken cancellationToken)
    {
        // Check database for existing email
        return await _patientService.IsEmailUniqueAsync(email);
    }
}
```

## Performance Optimization

### 1. Database Optimization
```sql
-- Indexes for frequently queried columns
CREATE NONCLUSTERED INDEX IX_Appointments_Status 
ON Appointments(Status) 
INCLUDE (ScheduledTime, PatientId, DoctorId);

CREATE NONCLUSTERED INDEX IX_Patients_NGOId_Status 
ON Patients(NGOId, IsActive) 
INCLUDE (FullName, DateOfBirth);

-- Partition large tables by date
CREATE PARTITION FUNCTION PF_AppointmentsByMonth (datetime)
AS RANGE RIGHT FOR VALUES (
    '2024-01-01', '2024-02-01', '2024-03-01',
    -- ... continue for each month
);

CREATE PARTITION SCHEME PS_AppointmentsByMonth
AS PARTITION PF_AppointmentsByMonth
ALL TO ([PRIMARY]);
```

### 2. Caching Strategy
```csharp
// Redis caching for frequently accessed data
public class CachedDoctorService : IDoctorService
{
    private readonly IDoctorService _decoratedService;
    private readonly IDistributedCache _cache;
    
    public async Task<IEnumerable<DoctorDto>> GetAvailableDoctorsAsync()
    {
        var cacheKey = "available_doctors";
        var cachedData = await _cache.GetStringAsync(cacheKey);
        
        if (!string.IsNullOrEmpty(cachedData))
        {
            return JsonSerializer.Deserialize<IEnumerable<DoctorDto>>(cachedData);
        }
        
        var doctors = await _decoratedService.GetAvailableDoctorsAsync();
        var serializedDoctors = JsonSerializer.Serialize(doctors);
        
        await _cache.SetStringAsync(cacheKey, serializedDoctors, new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)
        });
        
        return doctors;
    }
}
```

### 3. Async Programming Pattern
```csharp
public async Task<AppointmentDto> GetAppointmentWithDetailsAsync(Guid id)
{
    // Parallel execution for independent operations
    var appointmentTask = _unitOfWork.Appointments.GetByIdAsync(id);
    var patientTask = _unitOfWork.Patients.GetByIdAsync(id);
    var doctorTask = _unitOfWork.Doctors.GetByIdAsync(id);
    
    await Task.WhenAll(appointmentTask, patientTask, doctorTask);
    
    var appointment = await appointmentTask;
    var patient = await patientTask;
    var doctor = await doctorTask;
    
    // Combine results
    return new AppointmentDto
    {
        Id = appointment.Id,
        PatientName = patient?.FullName,
        DoctorName = doctor?.FullName,
        // ... map other properties
    };
}
```

## Monitoring & Logging

### Structured Logging with Serilog
```csharp
// Program.cs
builder.Host.UseSerilog((context, services, configuration) => 
{
    configuration
        .ReadFrom.Configuration(context.Configuration)
        .ReadFrom.Services(services)
        .Enrich.FromLogContext()
        .Enrich.WithMachineName()
        .Enrich.WithProperty("Application", "HealthAidAPI")
        .WriteTo.Console()
        .WriteTo.File(
            path: "Logs/healthaid-.log",
            rollingInterval: RollingInterval.Day,
            retainedFileCountLimit: 30)
        .WriteTo.Seq(serverUrl: context.Configuration["Seq:ServerUrl"])
        .WriteTo.ApplicationInsights(
            services.GetRequiredService<TelemetryConfiguration>(),
            TelemetryConverter.Traces);
});

// Usage in services
_logger.LogInformation(
    "Appointment {AppointmentId} created for patient {PatientId} by doctor {DoctorId}",
    appointment.Id, appointment.PatientId, appointment.DoctorId);

_logger.LogWarning(
    "Failed to send notification for appointment {AppointmentId}. Error: {Error}",
    appointmentId, ex.Message);

_logger.LogError(ex,
    "Error creating appointment. PatientId: {PatientId}, DoctorId: {DoctorId}",
    dto.PatientId, dto.DoctorId);
```

## Deployment Architecture

```mermaid
graph TB
    subgraph "Azure Cloud"
        LB[Azure Load Balancer]
        
        subgraph "App Service Plan"
            API1[App Service Instance 1]
            API2[App Service Instance 2]
            API3[App Service Instance 3]
        end
        
        DB[Azure SQL Database<br/>Geo-Replicated]
        REDIS[Azure Redis Cache<br/>Premium Tier]
        STORAGE[Azure Blob Storage<br/>Medical Documents]
        INSIGHTS[Application Insights<br/>Monitoring]
        
        CDN[Azure CDN<br/>Static Content]
    end
    
    subgraph "External Services"
        PAY[Stripe/PayPal<br/>Payment Processing]
        EMAIL[SendGrid<br/>Email Service]
        SMS[Twilio<br/>SMS Gateway]
        MAPS[Google Maps API<br/>Location Services]
    end
    
    Internet --> LB
    LB --> API1
    LB --> API2
    LB --> API3
    
    API1 --> DB
    API2 --> DB
    API3 --> DB
    
    API1 --> REDIS
    API2 --> REDIS
    API3 --> REDIS
    
    API1 --> STORAGE
    API2 --> STORAGE
    API3 --> STORAGE
    
    API1 --> INSIGHTS
    API2 --> INSIGHTS
    API3 --> INSIGHTS
    
    API1 --> PAY
    API2 --> EMAIL
    API3 --> SMS
    
    CDN --> STORAGE
    
    style DB fill:#e1f5fe
    style REDIS fill:#f3e5f5
    style INSIGHTS fill:#fff3e0
```

## Scalability Considerations

### 1. Horizontal Scaling
```yaml
# Azure DevOps Pipeline for auto-scaling
trigger:
- main

resources:
- repo: self

variables:
  azureSubscription: 'HealthAid-Production'
  appName: 'healthaid-api'
  
steps:
- task: AzureWebApp@1
  inputs:
    azureSubscription: '$(azureSubscription)'
    appName: '$(appName)'
    deployToSlotOrASE: true
    slotName: 'production'
    
# Auto-scaling rules
- scale out when CPU > 70% for 5 minutes
- scale in when CPU < 30% for 10 minutes
- minimum instances: 2
- maximum instances: 10
```

### 2. Database Scaling
```sql
-- Read replicas for reporting queries
CREATE DATABASE HealthAid_Reporting 
AS COPY OF HealthAid_Primary;

-- Elastic pools for cost optimization
CREATE ELASTIC POOL HealthAidPool
( SERVICE_OBJECTIVE = ELASTIC_POOL ( name = HealthAidPool ) );

ALTER DATABASE HealthAid_Primary
MODIFY ( SERVICE_OBJECTIVE = ELASTIC_POOL ( name = HealthAidPool ) );
```

## Disaster Recovery

### Backup Strategy
```sql
-- Full backup daily at 2 AM
BACKUP DATABASE HealthAid_Primary
TO URL = 'https://healthaid.blob.core.windows.net/backups/full/'
WITH COMPRESSION, STATS = 5;

-- Transaction log backups every 15 minutes
BACKUP LOG HealthAid_Primary
TO URL = 'https://healthaid.blob.core.windows.net/backups/log/'
WITH COMPRESSION;

-- Point-in-time restore capability
RESTORE DATABASE HealthAid_Primary
FROM URL = 'https://healthaid.blob.core.windows.net/backups/full/'
WITH STANDBY = 'https://healthaid.blob.core.windows.net/backups/standby/',
MOVE 'HealthAid_Primary' TO '/var/opt/mssql/data/HealthAid_Primary.mdf',
MOVE 'HealthAid_Primary_log' TO '/var/opt/mssql/data/HealthAid_Primary_log.ldf';
```

This architecture provides a **robust, scalable, and secure foundation** for the HealthAid Pro platform, meeting both current requirements and future growth needs while maintaining compliance with healthcare industry standards.