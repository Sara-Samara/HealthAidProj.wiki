# System Architecture

The HealthAid API follows a strict **Layered Architecture** to ensure the **Separation of Concerns (SoC)**. This design allows for easier unit testing and modular development.

## 🏛️ Architectural Layers

### 1. Presentation Layer (Controllers)
* **Location**: `/Controllers`
* **Role**: The entry point for all HTTP requests.
* **Function**: Controllers (e.g., `AppointmentsController`, `EmergencyController`) handle request validation, call the appropriate Service, and return standardized HTTP responses (`ApiResponse`). They contain **no business logic**.

### 2. Business Logic Layer (Services)
* **Location**: `/Services`
* **Role**: The heart of the application.
* **Function**: Contains the core logic. Each service defines an Interface (e.g., `IDoctorService`) and an Implementation (`DoctorService`).
* **Pattern**: We use **Dependency Injection (DI)** to inject these services into controllers, promoting loose coupling.

### 3. Data Access Layer (Data & Models)
* **Location**: `/Data` and `/Models`
* **Role**: Database interaction.
* **Function**:
    * **AppDbContext**: Manages the EF Core database context.
    * **Models**: Represents the database entities (e.g., `Patient`, `Consultation`).

### 4. Data Transfer Objects (DTOs)
* **Location**: `/DTOs`
* **Role**: Data transport.
* **Function**: Defines the shape of data sent over the network. We use separate DTOs for Requests (e.g., `CreateDoctorDto`) and Responses (e.g., `DoctorDto`) to hide internal database structure and enhance security.

## 🛠️ Design Patterns Used
* **Repository Pattern (via EF Core)**: Abstraction of data access.
* **Dependency Injection**: Built-in .NET Core DI container for managing service lifecycles.
* **AutoMapper Pattern**: To automatically map Entity objects to DTOs, reducing boilerplate code.