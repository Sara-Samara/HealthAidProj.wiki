# 🏗️ System Architecture

## I. Architectural Principles

The HealthPal API is implemented as a **Modular Monolith** based on the **Layered Architecture**. This approach balances the efficiency of a unified codebase with the maintainability and scalability benefits of modern, decoupled design patterns.

### Key Architectural Decisions Rationale

| Principle | Description | Implementation Impact (HealthPal Files) |
| :--- | :--- | :--- |
| **Layered Architecture** | Strict separation of concerns across Presentation (`Controllers`), Business Logic (`Services`), and Data (`Models`). | Enables high Testability (via mocking `IServices`) and maintains clear code boundaries. |
| **CQRS (Command-Query Segregation)** | Separate models and data access methods for reading (Queries) vs. writing (Commands) where performance is critical (e.g., Analytics). | Read operations (e.g., `GET /Consultations/stats`) use optimized paths, while Write operations (e.g., `POST /Consultations`) ensure data integrity. |
| **Event-Driven (Emergency)** | Critical events (like an Emergency Alert) trigger immediate, decoupled actions (assigning a responder, sending notifications). | Handled by specialized services (e.g., `EmergencyService.cs`) that dispatch notifications without blocking the main API thread. |
| **API Gateway** | While a full microservice architecture is planned for Phase 2, the `Controllers` layer currently acts as a pseudo-gateway, managing all routing and initial security checks. | Simplifies client access with a single entry point for all domains (e.g., Appointments, Sponsorships, Users). |

## II. Layered Implementation Deep Dive

The project structure is organized around the primary architectural layers:

### A. Presentation Layer (`Controllers`)

| Controller Example | Responsibility | Key Endpoints |
| :--- | :--- | :--- |
| `AppointmentsController.cs` | Receives HTTP requests, validates `CreateAppointmentDto`, and calls `IAppointmentService`. | `GET /upcoming`, `PATCH /{id}/reschedule`, `GET /doctor/{doctorId}` |
| `AuthsController.cs` | Manages user identity and token issuance. | `POST /login`, `POST /register`, `POST /refresh-token` |
| `PublicAlertsController.cs` | Manages real-time public safety communications. | `POST /PublicAlerts`, `PATCH /{id}/status` |

### B. Business Logic Layer (`Services` & `IServices`)

This layer is the core of the system, implementing all the business rules defined in the Project Overview.

*   **Service Interfaces (`IServices`):** Define the contract for the business logic (e.g., `IEquipmentService.cs`). This is fundamental for **Decoupling** and **Unit Testing**.
*   **Service Implementations:** Contain the logic. For example, `SponsorshipService.cs` holds the complex logic for total raised calculations, closing campaigns, and handling donation transactions.

### C. Data Transfer Objects (DTOs) Strategy

DTOs are strictly used for every input and output operation to enforce data contract boundaries and adhere to the **Privacy by Design** principle.

| DTO Example | Purpose | Associated Action |
| :--- | :--- | :--- |
| `BulkEquipmentUpdateDto` | Streamlining mass updates. | `PATCH /api/Equipment/bulk-update` |
| `UpdateConsultationStatusDto` | Securely manages state changes. | `PATCH /api/Consultations/{id}/status` |
| `FinancialSummaryDto` | Custom query output for transparency. | `GET /api/Transactions/financial-summary` |
| `LogUserActivityDto` | Input for the analytics tracking system. | `POST /api/Analytics/activities` |

## III. External API Integration

To fulfill the Interoperability requirement, the platform integrates with external medical data sources:

*   **Controller:** `MedicalInfoController.cs`
*   **Service:** `IExternalMedicalService.cs`
*   **Endpoint:** `GET /api/MedicalInfo/drug-search`
*   **Data Model:** Uses the `HealthAidAPI.DTOs.External.DrugInfoDto` schema to standardize external data before it is presented to the client.

---
**Next Section:** [🔒 Security & Authentication →](Security-and-Authentication) | **Previous:** [🏠 Home ←](Home)