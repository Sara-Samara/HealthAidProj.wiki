# 🏗 System Architecture

## 2.1 High-Level Architecture

### Client Layer
- **Mobile App** (Flutter / React Native)  
- **Web Portal** (React / Angular)  
- **NGO Dashboard**  
- **Admin Panel**

---

### API Gateway Layer
- **ASP.NET Core Web API**  
- **Authentication & Authorization Middleware**  
- **Rate Limiting & Throttling**  
- **Request Validation & Logging**

---

### Business Logic Layer
- **Domain Services (C#)**  
- **Business Rules Engine**  
- **External API Integration**  
- **Notification Service**

---

### Data Access Layer
- **Entity Framework Core**  
- **Repository Pattern**  
- **Unit of Work**  
- **Caching (Redis / MemoryCache)**

---

### Data Storage Layer
- **MySQL Database (Primary)**  
- **Azure Blob Storage (Medical Documents)**  
- **Redis Cache (Session & Performance)**  
- **Elasticsearch (Logs & Analytics)**

---

## 2.2 Architecture Patterns Implemented
- **Clean Architecture** → Separation of concerns with distinct layers  
- **Repository Pattern** → Abstract data access logic  
- **Service Pattern** → Encapsulate business logic  
- **DTO Pattern** → Data Transfer Objects for API contracts  
- **Middleware Pattern** → Cross-cutting concerns (auth, logging, validation)

---

## 2.3 Key Design Decisions

| Decision            | Reasoning                                                   | Impact                                   |
|---------------------|-------------------------------------------------------------|------------------------------------------|
| **ASP.NET Core**    | Enterprise-grade security, strong typing, extensive ecosystem | High maintainability & scalability       |
| **MySQL**           | Required by project, ACID compliance, relational data        | Reliable transaction management          |
| **Repository Pattern** | Testability, abstraction of data access                     | Easier unit testing, flexible data sources |
| **JWT Authentication** | Stateless, scalable, industry standard                      | Secure API access, easy integration      |
| **Swagger/OpenAPI** | Automatic documentation, interactive testing                 | Better developer experience              |

---