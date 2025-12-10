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