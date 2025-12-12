Based on the course requirements detailed in the PDF and the actual implementation of your project, here is the comprehensive, professional **Wiki Documentation**.

You can copy this content directly into your GitHub Wiki **Home** page or a dedicated **ProjectReport.md** file. It is written in a formal, academic tone suitable for submission to Dr. Amjad AbuHassan.

***

# HealthAid - Digital Healthcare Platform Documentation

## 1. Project Overview

**HealthAid** is a comprehensive, RESTful Digital Healthcare Platform designed to address the critical challenges facing the healthcare sector in Palestine. In light of infrastructure limitations and accessibility issues, this platform serves as a centralized backend system bridging the gap between patients, medical professionals, humanitarian NGOs, and donors.

This project was architected and developed as part of the **Advanced Software Engineering Course (Fall 2025)**. It demonstrates the practical application of advanced software engineering principles, including N-Tier Architecture, SOLID design principles, and secure API development practices.

### Core Objectives
*   **Accessibility:** Facilitating remote medical consultations for patients in restricted areas.
*   **Emergency Response:** Providing real-time, geo-location-based alerts to connect patients with the nearest medical responders.
*   **Humanitarian Aid:** Ensuring transparent management of medical sponsorships and financial donations.
*   **Resource Optimization:** Digitizing the tracking of medicine shortages and medical equipment distribution.

---

## 2. System Architecture

The system utilizes a robust **N-Tier Architecture** to ensure the separation of concerns, maintainability, and scalability. The application logic is divided into distinct layers:

1.  **Presentation Layer (Controllers):** Handles incoming HTTP requests, validates input data using Data Transfer Objects (DTOs), and returns standardized JSON responses. This layer does not contain business logic.
2.  **Service Layer (Business Logic):** Encapsulates the core business rules (e.g., matching patients with doctors, calculating donation progress, processing emergency alerts). It interacts with the database via the Data Access layer.
3.  **Data Access Layer (ORM):** Managed by **Entity Framework Core**, providing an abstraction over the SQL Server database.
4.  **Domain Layer (Models):** Represents the core database entities and their relationships.

### Design Principles
The development process strictly adhered to **SOLID principles**:
*   **Single Responsibility Principle (SRP):** Each service handles a specific domain (e.g., `DoctorService` manages doctor profiles only).
*   **Dependency Inversion Principle (DIP):** Controllers depend on abstractions (Interfaces), not concrete implementations, facilitating unit testing and modularity.

---

## 3. Technology Stack and Motivation

The selection of technologies was driven by the requirements for scalability, security, and type safety.

| Component | Technology | Justification |
| :--- | :--- | :--- |
| **Framework** | **ASP.NET Core 8 Web API** | Selected over Node.js and Django for its strict static typing (C#), superior performance in enterprise scenarios, and built-in Dependency Injection (DI) container which is crucial for the N-Tier architecture. |
| **Database** | **SQL Server** | A Relational Database Management System (RDBMS) was mandatory to ensure ACID compliance and data integrity, given the complex relationships between users, medical records, and financial transactions. |
| **ORM** | **Entity Framework Core** | Enables rapid development using the Code-First approach and provides LINQ support for complex querying and analytics without writing raw SQL. |
| **Documentation** | **Swagger / OpenAPI** | Essential for documenting the API endpoints, allowing frontend developers and stakeholders to visualize and test the API interactively. |
| **Mapping** | **AutoMapper** | Used to decouple internal Domain Models from external DTOs, preventing over-posting attacks and circular reference issues during serialization. |
| **Real-Time** | **SignalR** | Implemented to support critical real-time features, such as broadcasting emergency SOS alerts to nearby responders immediately. |

---

## 4. Database Design

The system relies on a normalized relational schema designed to handle complex healthcare interactions.

### Key Entity Relationships
*   **User Hierarchy:** A centralized `User` table manages authentication, linked one-to-one with specialized profile tables (`Patient`, `Doctor`, `Donor`, `NGO`).
*   **Clinical Data:** `Appointments` link Patients and Doctors. A completed appointment generates a `Consultation` record, which can subsequently contain multiple `Prescriptions`.
*   **Aid & Finance:** `Sponsorship` entities track funding goals. `Donations` are linked to sponsorships and donors, with a `Transaction` log ensuring financial auditability.
*   **Geo-Spatial Data:** `EmergencyCase` and `MedicalFacility` entities store latitude and longitude coordinates to facilitate proximity-based searches.

---

## 5. API Specification

The backend exposes a comprehensive dataset via a **RESTful API**. The API is designed around resources and uses standard HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`).

### Module Breakdown

#### A. Identity & Security Module
*   **Controllers:** `AuthController`, `UsersController`.
*   **Functionality:** Handles JWT token generation, user registration, role-based access control (RBAC), and password management.

#### B. Clinical Operations Module
*   **Controllers:** `AppointmentsController`, `ConsultationsController`, `PrescriptionsController`, `MedicineRequestsController`.
*   **Functionality:** Manages the lifecycle of medical care, from booking appointments (checking availability and conflicts) to issuing digital prescriptions.

#### C. Emergency & Location Module
*   **Controllers:** `EmergencyController`, `LocationController`, `PublicAlertController`.
*   **Functionality:** Processes SOS signals, calculates distances to find nearby responders, and manages public health alerts.

#### D. Humanitarian Aid Module
*   **Controllers:** `SponsorshipsController`, `DonationsController`, `NgoController`.
*   **Functionality:** Facilitates the creation of medical funding cases and processes secure donations with status tracking.

> **Note:** Full API documentation, including request bodies and response schemas, is available via the Swagger UI embedded in the application.

---

## 6. Testing Strategy

Ensuring the reliability of the HealthAid API was a priority. The testing phase involved a structured approach using manual verification tools.

### Testing Tools
*   **Swagger UI:** Used for rapid endpoint testing and schema verification during the development phase.
*   **Postman:** Used for comprehensive scenario testing, managing authentication tokens, and simulating complex workflows.

### Test Scenarios
1.  **Authentication & Security:** Verified that protected endpoints (e.g., `GET /api/Users`) return `401 Unauthorized` without a token and `403 Forbidden` if the user lacks the required role.
2.  **Functional Testing (Happy Path):** Validated the complete lifecycle of core features, such as:
    *   Registering a patient and a doctor.
    *   Booking an appointment and confirming it via the Doctor account.
    *   Processing a donation and verifying the update of the sponsorship fund.
3.  **Edge Case Testing:** Validated input constraints using Data Annotations (e.g., ensuring appointment dates are in the future, and donation amounts are positive).
4.  **Data Seeding:** Implemented a `DbSeeder` class to populate the database with realistic demo data (Doctors, Patients, Emergency Cases) to facilitate consistent testing sessions.


###  Identity & Security Module
*Core authentication and user profile management.*

| API Group | Description |
| :--- | :--- |
| **[ Auth](API-Auth)** | Login, Register, Refresh Tokens, Password Reset, Email Verification. |
| **[ Users](API-Users)** | Admin controls, User listing, Dashboard stats, Account management. |
| **[ Doctors](API-Doctors)** | Professional profiles, Bio, License verification, Availability status. |
| **[ Patients](API-Patients)** | Medical history, Blood types, Insurance details, Patient stats. |
| **[ Donors](API-Donors)** | Donor profiles, Organization details, Top contributors list. |

###  Clinical Operations Module
*The heart of the medical process, connecting doctors with patients.*

| API Group | Description |
| :--- | :--- |
| **[ Appointments](API-Appointments)** | Booking, Rescheduling, Confirming, Canceling, and Status tracking. |
| **[ Consultations](API-Consultations)** | Medical session records, Diagnosis notes, Modes (Online/In-person). |
| **[ Prescriptions](API-Prescriptions)** | Issuing digital prescriptions, Refill requests, Dosage instructions. |
| **[ Medicine Requests](API-MedicineRequests)** | Patient requests for specific unavailable medications and fulfillment. |
| **[ Mental Support](API-MentalSupportSessions)** | Specialized sessions for trauma counseling and psychological support. |
| **[ Medical Facility](API-MedicalFacility)** | Hospitals/Clinics management, Reviews, Nearby search, Operating hours. |
| **[ Medical Info](API-MedicalInfo)** | Drug information search and external medical data lookup. |

###  Emergency & IoT Module
*Real-time response systems for critical situations.*

| API Group | Description |
| :--- | :--- |
| **[ Emergency](API-Emergency)** | Triggering SOS, Dispatching Responders, Case logging, Real-time alerts. |
| **[ Location](API-Location)** | GPS Tracking, Service Areas, Distance calculations, Emergency services search. |
| **[ Public Alerts](API-PublicAlerts)** | Broadcasting health warnings, Disease outbreaks, and Security alerts. |
| **[ Blood Bank](API-BloodBank)** | Urgent blood requests, Donor matching, and Active needs feed. |
| **[ Vitals](API-Vitals)** | IoT integration for syncing wearable device data (Heart rate, Oxygen). |

###  Humanitarian Aid & Logistics
*Managing funds, resources, and field missions.*

| API Group | Description |
| :--- | :--- |
| **[ Sponsorships](API-Sponsorships)** | Medical cases requiring financial adoption and funding progress. |
| **[ Donations](API-Donations)** | Processing contributions, linking them to cases, and anonymous giving. |
| **[ Payment](API-Payment)** | Stripe integration for real-time checkout and payment success handling. |
| **[ Transactions](API-Transactions)** | Financial audit trails, Revenue stats, and Transaction history. |
| **[ Equipment](API-Equipment)** | Medical device inventory, Loan status, Maintenance tracking. |
| **[ NGOs](API-NGOs)** | NGO profiles, Verification status, and Area of work. |
| **[ NGO Missions](API-NgoMissions)** | Field missions planning, Volunteering, and Aid distribution. |

###  Intelligence & Core Utilities
*Advanced features powering the platform.*

| API Group | Description |
| :--- | :--- |
| **[ AI Services](API-Ai)** | Symptom Checker (OpenAI integration) & smart medical analysis. |
| **[ Analytics](API-Analytics)** | System-wide dashboards, Consultation stats, User activity logs. |
| **[ Recommendation](API-Recommendation)** | Intelligent Doctor-Patient matching algorithm and Health Profiles. |
| **[ Pharmacy](API-Pharmacy)** | Pharmacy inventory stock tracking and medicine search engine. |
| **[ Health Guides](API-HealthGuides)** | Educational content, Articles, Categories, and Multi-language support. |
| **[ Messages](API-Messages)** | Secure Chat, Private messaging between Doctor/Patient. |
| **[ Notifications](API-Notifications)** | System alerts, Push notifications, and Read status. |
| **[ Ratings](API-Ratings)** | Feedback system for doctors, facilities, and services. |
| **[ Files](API-Files)** | Uploading Medical Reports, X-Rays, and Profile Images. |
| **[ Services](API-Services)** | General platform services lookup and categorization. |
| **[ Sync](API-Sync)** | Handling data synchronization for offline-first capabilities. |
| **[ Localization & Internationalization ](API-Localization )** | Health check endpoints to verify API availability. |


## 7. Conclusion

HealthAid represents a robust software engineering solution tailored to a specific humanitarian context. By leveraging modern .NET technologies and adhering to strict architectural patterns, the platform ensures scalability, security, and maintainability, meeting and exceeding the requirements of the Advanced Software Engineering course.
