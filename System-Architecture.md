# 🏗️ System Architecture & Tech Stack

## 📐 Architectural Pattern
We adopted a robust **N-Tier Architecture** to ensure Separation of Concerns (SoC), scalability, and maintainability.

```mermaid
graph TD
    Client[Client Apps (Mobile/Web)] -->|HTTP/JSON| Controller[Presentation Layer (Controllers)]
    Controller -->|DTOs| Service[Service Layer (Business Logic)]
    Service -->|Domain Models| Repo[Data Access Layer (EF Core)]
    Repo -->|SQL| DB[(SQL Server Database)]