# 🏗️ System Architecture

## Overview
HealthAid Pro follows a modern, layered N-Tier architecture designed for **scalability, maintainability, and security**. This architecture separates concerns cleanly while allowing each layer to evolve independently.

---

## High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Web App] 
        B[Mobile App]
        C[3rd Party Integrations]
    end

    subgraph "API Gateway Layer"
        D[Request Routing & Composition]
        E[Rate Limiting & Caching]
        F[API Versioning]
    end

    subgraph "Presentation Layer"
        G[ASP.NET Core Controllers]
    end

    subgraph "Business Logic Layer"
        H[Services]
        I[Domain Models]
    end

    subgraph "Data Access Layer"
        J[Repositories/UnitOfWork]
        K[Entity Framework Core]
    end

    subgraph "Data Storage Layer"
        L[SQL Server]
        M[Redis Cache]
    end

    A --> D
    B --> D
    C --> D
    D --> G
    G --> H
    H --> J
    J --> K
    K --> L
    K --> M
    I --> H


---

# 💻 Technology Stack & Justification

## Backend Framework
| Technology   | Version | Justification |
|-------------|---------|---------------|
| ASP.NET Core | 8.0     | Enterprise-grade performance with built-in dependency injection, robust middleware pipeline, and excellent support for building RESTful APIs. The strong typing system reduces runtime errors in critical healthcare applications. |
| C#           | 12.0    | Modern language features (records, pattern matching) combined with strong typing ensure data integrity and prevent common errors in healthcare data processing. |

---

## Database & ORM
| Technology            | Justification |
|----------------------|---------------|
| SQL Server            | Mandatory requirement per course specifications. Provides ACID compliance, transactional integrity, and advanced security features essential for healthcare data. Excellent integration with Azure for potential cloud deployment. |
| Entity Framework Core | Productivity boost through code-first migrations, LINQ support, and change tracking. Reduces boilerplate data access code while maintaining type safety. Supports complex healthcare data relationships. |

---

## API Design & Documentation
| Technology           | Justification |
|---------------------|---------------|
| RESTful Architecture | Industry standard with predictable resource-based URLs, stateless operations, and HTTP semantics. Easier for frontend/mobile consumption compared to GraphQL for our structured data model. |
| Swagger/OpenAPI 3.0  | Automatic documentation that stays synchronized with code changes. Provides interactive testing interface for developers and clear API contracts. |

---

## Authentication & Security
| Technology           | Justification |
|---------------------|---------------|
| JWT Bearer Tokens     | Stateless authentication that scales well across multiple servers. Standardized approach widely supported by client libraries. Allows fine-grained permission control through claims. |
| ASP.NET Core Identity | Built-in security features for password hashing, user management, and role-based authorization. Extensible for custom healthcare-specific requirements. |

---

## Development Tools
| Technology  | Justification |
|------------|---------------|
| Git & GitHub | Mandatory version control as per course requirements. Enables collaborative development, branching strategies, and code review workflows essential for team projects. |
| xUnit        | Testing framework integrated with .NET ecosystem for unit and integration testing. Supports test-driven development practices. |

---

# 🛠️ Design Patterns & Principles

### Repository Pattern
```csharp
public interface IAppointmentRepository
{
    Task<Appointment> GetByIdAsync(Guid id);
    Task<IEnumerable<Appointment>> GetByPatientIdAsync(Guid patientId);
    Task<Appointment> AddAsync(Appointment appointment);
    Task UpdateAsync(Appointment appointment);
    Task DeleteAsync(Guid id);
}

Justification: Abstracts data access logic, making the business layer independent of persistence details. Facilitates unit testing through mocking.

Service Layer Pattern
public class AppointmentService : IAppointmentService
{
    private readonly IAppointmentRepository _repository;
    private readonly INotificationService _notificationService;
    
    public async Task<Appointment> CreateAppointmentAsync(CreateAppointmentDto dto)
    {
        // Business logic validation
        // Domain rule enforcement
        // Coordination of multiple repositories
        // Transaction management
    }
}


Justification: Encapsulates business logic separately from controllers, promoting single responsibility and testability.

DTO Pattern (Data Transfer Objects)
public class CreateAppointmentDto
{
    [Required] public Guid PatientId { get; set; }
    [Required] public Guid DoctorId { get; set; }
    [Required] public DateTime ScheduledTime { get; set; }
    public string Reason { get; set; }
}

public class AppointmentDto
{
    public Guid Id { get; set; }
    public string PatientName { get; set; }
    public string DoctorName { get; set; }
    public DateTime ScheduledTime { get; set; }
    public string Status { get; set; }
}


Justification: Separates API contracts from internal domain models, enhancing security (prevents over-posting) and allows independent evolution of API and domain layers.

Dependency Injection
services.AddScoped<IAppointmentService, AppointmentService>();
services.AddScoped<IAppointmentRepository, AppointmentRepository>();
services.AddScoped<IDoctorService, DoctorService>();


Justification: Promotes loose coupling, improves testability through constructor injection, and manages object lifetimes automatically.

📂 Folder Structure
HealthAidAPI/
├── Controllers/          # API endpoints (Appointments, Patients, Doctors, etc.)
├── Models/               # Domain entities and database models
├── DTOs/                 # Data Transfer Objects for API contracts
│   ├── Appointments/
│   ├── Patients/
│   └── ...
├── Services/             # Business logic implementation
│   ├── Interfaces/      # Service contracts
│   └── Implementations/ # Service implementations
├── Data/                 # Data access layer
│   ├── Repositories/    # Repository implementations
│   └── Context/         # Entity Framework DbContext
├── Helpers/             # Utilities and helpers
│   ├── ApiResponse.cs
│   ├── PagedResult.cs
│   └── ...
├── Migrations/           # Entity Framework migrations
├── Properties/           # Project properties
├── Program.cs            # Application entry point
├── appsettings.json      # Configuration
└── HealthAidAPI.csproj   # Project file

🔑 Key Architectural Decisions
1. Why REST over GraphQL?

Predictable caching at HTTP level

Simpler security model with standard HTTP methods

Better tooling for documentation and testing

Clearer separation of concerns

Easier implementation of role-based permissions

2. Why SQL Server over NoSQL?

Strong consistency needed for medical records

Complex relationships between entities

Transaction support for financial operations

Mature security features for compliance

3. Why ASP.NET Core over Spring Boot or Django?

Native performance on Windows/Linux servers

Excellent async/await support for high concurrency

Strong corporate backing with long-term support

Rich ecosystem for enterprise applications

Better integration with Microsoft ecosystem (Azure, SQL Server)

🛡️ Security Architecture
Multi-Layer Security Approach

Transport Layer: HTTPS/TLS 1.3 for all communications

Authentication Layer: JWT tokens with short expiration

Authorization Layer: Role-based and claim-based permissions

Data Layer: Encryption at rest for sensitive fields

Application Layer: Input validation, SQL injection prevention

Audit Logging

All critical operations log:

User ID and role

Timestamp

Action performed

Before/after state

IP address and user agent