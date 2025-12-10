# 🗄️ Database Design (Entity Relationship Overview)

## I. Design Philosophy

The HealthPal database is architected on **MySQL 8.0** using **Entity Framework Core**. The schema is highly normalized to enforce **ACID compliance** for crucial medical and financial data. The structure is categorized into distinct domains: Identity, Consultations, Finance, Logistics, and Utility.

## II. Core Entity Domains (Models Folder)

### A. Identity and Profiles

| Core Entity | Key Attributes & Logic | Critical Relationships | Purpose in HealthPal |
| :--- | :--- | :--- | :--- |
| **`User.cs`** | `Role`, `Email`, `PasswordHash`, `Status` | **1:1** with `Patient`, `Doctor`, `Donor`. | Central identity and security management (authentication, authorization). |
| **`Patient.cs`** | `MedicalHistory`, `BloodType`, `Gender` | M:1 with `User`. 1:M with `Appointment`, `Sponsorship`. | Stores medical profile and is the primary subject for all healthcare services. |
| **`Doctor.cs`** | `Specialization`, `LicenseNumber`, `YearsExperience` | M:1 with `User`. 1:M with `Appointment`, `Consultation`. | Stores professional credentials, enabling role-based access to write prescriptions/diagnoses. |
| **`NGO.cs`** | `OrganizationName`, `AreaOfWork`, `VerifiedStatus` | 1:M with `NgoMission`, `Equipment`. | Tracks organizational partners involved in logistics and aid distribution. |
| **`Donor.cs`** | `Organization`, `TotalDonated` | M:1 with `User`. 1:M with `Donation`. | Tracks entities/individuals providing financial support to campaigns. |

### B. Consultations, Prescriptions, and Sessions

| Core Entity | Key Attributes & Logic | Critical Relationships | API Endpoints Enabled |
| :--- | :--- | :--- | :--- |
| **`Appointment.cs`** | `AppointmentDate`, `Status` | M:1 with `Doctor` and `Patient`. 1:M with `Consultation`. | Manages the initial scheduling and rescheduling of virtual/in-person meetings. |
| **`Consultation.cs`**| `Diagnosis`, `Mode`, `Fee`, `Status` | M:1 with `Doctor` and `Patient`. 1:M with `Prescription`, `Transaction`. | Stores the core medical record and is the central hub for the patient visit. |
| **`Prescription.cs`** | `MedicineName`, `Dosages`, `RefillsRemaining` | M:1 with `Consultation`. | Legal and medical record of medication dispensed. Used by `GET /Prescriptions/expiring`. |
| **`MentalSupportSession.cs`**| `SessionType`, `Duration`, `Status` | M:1 with `Doctor` and `Patient`. | Tracks specialized sessions for the Mental Health Crisis feature. |

### C. Financial and Sponsorship

| Core Entity | Key Attributes & Logic | Critical Relationships | Financial Transparency |
| :--- | :--- | :--- | :--- |
| **`Sponsorship.cs`** | `GoalAmount`, `AmountRaised`, `ProgressPercentage` (Computed) | M:1 with `Patient`. 1:M with `Donation`. | Represents the crowd-funding campaign for a patient's medical need. |
| **`Donation.cs`** | `Amount`, `PaymentMethod`, `IsAnonymous` | M:1 with `Sponsorship` and `Donor`. 1:M with `Transaction`. | Records the raw contribution event. |
| **`Transaction.cs`**| `Amount`, `Status`, `Date` | M:1 with `User`, `Consultation`, `Donation`, `MedicineRequest`. | The core audit trail. Used by `GET /Transactions/financial-summary` to prove fund allocation. |

### D. Logistics, Emergency, and Utility

| Core Entity | Key Attributes & Logic | Critical Relationships | Feature Application |
| :--- | :--- | :--- | :--- |
| **`Equipment.cs`** | `CurrentLocation`, `AvailableStatus`, `NeedsMaintenance` (Computed) | M:1 with `NGO`. | The inventory tracker for essential medical devices (e.g., oxygen tanks). |
| **`MedicineRequest.cs`**| `MedicineName`, `Priority`, `Status` | M:1 with `Patient`. | Tracks patient-driven requests for critical medication. |
| **`NgoMission.cs`** | `StartDate`, `Location`, `MissionType` | M:1 with `NGO`. | Schedules and tracks humanitarian missions (e.g., mobile clinics). |
| **`EmergencyCase.cs`** | `EmergencyType`, `Latitude`, `Longitude`, `Status` | M:1 with `Patient`, `Doctor`, `Responder`. 1:M with `EmergencyLog`. | Manages the lifecycle of a critical emergency event. |
| **`EmergencyResponder.cs`**| `Type`, `IsAvailable`, `ResponseRadius` | M:1 with `User`. | Tracks certified personnel available for dispatch (used by `GET /Emergency/nearby-responders`). |

### E. Analytics and Utility

| Core Entity | Key Attributes & Logic | API Endpoints Enabled | Principle Enforced |
| :--- | :--- | :--- | :--- |
| **`UserActivity.cs`** | `ActivityType`, `UserId`, `IpAddress` | `POST /api/Analytics/activities`, `GET /api/Analytics/activities` | Auditing and user behavior analysis. |
| **`SystemAnalytic.cs`**| `TotalUsers`, `TotalDonationAmount`, `AverageResponseTime` | `GET /api/Analytics/dashboard` | **CQRS:** Optimized data store for dashboard read operations. |
| **`PublicAlert.cs`** | `Title`, `Region`, `AlertType`, `Severity`, `IsCurrentlyActive` (Computed) | `GET /api/PublicAlerts/active` | Real-time dissemination of public safety information. |
| **`Rating.cs`** | `TargetType`, `TargetId`, `Value` | `GET /api/Ratings/average/{targetType}/{targetId}` | Tracks user feedback on doctors, NGOs, and services. |
| **`HealthGuide.cs`** | `Title`, `Category`, `Language`, `ReadingTime` (Computed) | `GET /api/HealthGuides/popular`, `POST /{id}/like` | Manages educational and public health content. |