# HealthAid API - Wiki Documentation

## Table of Contents

### 1. [Project Overview](#project-overview)
### 2. [Architecture & Technology Stack](#architecture--technology-stack)
### 3. [Database Models & Schema](#database-models--schema)
### 4. [API Endpoints Documentation](#api-endpoints-documentation)
### 5. [Authentication & Authorization](#authentication--authorization)
### 6. [External API Integrations](#external-api-integrations)
### 7. [Testing Strategy](#testing-strategy)
### 8. [Deployment & Configuration](#deployment--configuration)
### 9. [Development Guidelines](#development-guidelines)
### 10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### HealthAid - Digital Healthcare Platform for Palestinians

**HealthAid** is a comprehensive RESTful API built as part of the Advanced Software Engineering course project (Fall 2025). The platform serves as a digital healthcare solution designed to provide Palestinians with access to medical support, remote consultations, medicine coordination, and donation-driven treatment sponsorships.

### Problem Statement
The healthcare system in Palestine faces challenges due to political instability, restricted movement, and limited resources. HealthAid addresses these issues by creating a digital bridge between patients, doctors, donors, and medical NGOs.

### Core Objectives
1. Provide accessible remote medical consultations
2. Facilitate transparent medical sponsorship
3. Coordinate medication and equipment distribution
4. Offer mental health support
5. Integrate with NGO medical missions
6. Deliver health education and public alerts

### Key Features
- **Remote Consultations**: Virtual clinic access with low-bandwidth support
- **Medical Sponsorship**: Transparent donation system for treatments
- **Medicine Coordination**: Request and fulfillment system for critical medications
- **Mental Health Support**: Counseling sessions and support groups
- **NGO Integration**: Verified network and mission scheduling
- **Health Education**: Localized guides and public health alerts

---

## Architecture & Technology Stack

### Technology Selection Justification

#### Backend Framework: ASP.NET Core (C#)
**Why ASP.NET Core was chosen:**
1. **Performance**: High-performance web framework with efficient async/await support
2. **Security**: Built-in security features (authentication, authorization, data protection)
3. **Scalability**: Easy horizontal scaling with microservices support
4. **Cross-platform**: Runs on Windows, Linux, and macOS
5. **Enterprise Ready**: Extensive library ecosystem and strong typing

#### Database: MySQL
**Why MySQL was chosen:**
1. **ACID Compliance**: Ensures data integrity for critical healthcare data
2. **Performance**: Efficient handling of complex queries and large datasets
3. **Cost-effective**: Open-source with robust community support
4. **Reliability**: Proven track record in production environments

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Applications                       │
│   (Web, Mobile, Third-party integrations)                   │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS/JSON
┌──────────────────────────▼──────────────────────────────────┐
│                    API Gateway                               │
│                    • Rate Limiting                          │
│                    • Request Validation                     │
│                    • CORS Management                        │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    HealthAid API                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ Controllers │  │   Services  │  │  Reposito-  │         │
│  │ (25+)       │◄─┤   Layer     │◄─┤   ries      │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    Data Access Layer                         │
│                    • Entity Framework Core                   │
│                    • Database Context                        │
│                    • Migrations                              │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    MySQL Database                            │
│                    • 30+ Tables                             │
│                    • Stored Procedures                      │
│                    • Indexes & Optimizations                │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    External Services                         │
│                    • Email Service (SMTP)                   │
│                    • External Medical APIs                  │
│                    • Payment Gateway                        │
│                    • Geolocation Services                   │
└─────────────────────────────────────────────────────────────┘
```

### Key Components

#### 1. **Controllers Layer** (25+ Controllers)
- Handle HTTP requests and responses
- Input validation and model binding
- Authentication and authorization checks

#### 2. **Services Layer**
- Business logic implementation
- External service integration
- Data transformation and enrichment

#### 3. **Repository Layer**
- Database operations abstraction
- CRUD operations
- Query optimization

#### 4. **Helpers**
- `APIResponse.cs`: Standardized API response format
- `AutoMapperProfile.cs`: Object-object mapping configurations
- `PagedResults.cs`: Pagination implementation
- `ValidationAttributes.cs`: Custom validation rules

### Design Patterns Used
1. **Repository Pattern**: Abstraction of data access layer
2. **Dependency Injection**: Loose coupling between components
3. **DTO Pattern**: Data transfer objects for API communication
4. **Service Layer Pattern**: Separation of business logic
5. **Strategy Pattern**: For different notification types
6. **Factory Pattern**: For creating different report types

---

## Database Models & Schema

### Complete Entity List (30+ Models)

#### User Management
```csharp
public class User
{
    public int Id { get; set; }
    public string Username { get; set; }
    public string Email { get; set; }
    public string PasswordHash { get; set; }
    public string Role { get; set; } // Patient, Doctor, Admin, Donor, NGO
    public bool IsActive { get; set; }
    public DateTime CreatedAt { get; set; }
}

public class Patient
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public string MedicalHistory { get; set; }
    public string BloodType { get; set; }
    public string Allergies { get; set; }
    public string EmergencyContact { get; set; }
}

public class Doctor
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public string Specialization { get; set; }
    public string LicenseNumber { get; set; }
    public int YearsOfExperience { get; set; }
    public bool IsAvailable { get; set; }
}
```

#### Medical Services
```csharp
public class Appointment
{
    public int Id { get; set; }
    public int PatientId { get; set; }
    public int DoctorId { get; set; }
    public DateTime AppointmentDate { get; set; }
    public string Status { get; set; } // Scheduled, Confirmed, Completed, Cancelled
    public string Notes { get; set; }
}

public class Consultation
{
    public int Id { get; set; }
    public int AppointmentId { get; set; }
    public string ConsultationMode { get; set; } // Video, Audio, Chat
    public string Diagnosis { get; set; }
    public string PrescriptionNotes { get; set; }
    public decimal ConsultationFee { get; set; }
}

public class Prescription
{
    public int Id { get; set; }
    public int ConsultationId { get; set; }
    public string MedicationName { get; set; }
    public string Dosage { get; set; }
    public string Frequency { get; set; }
    public int DurationDays { get; set; }
    public DateTime ExpiryDate { get; set; }
}
```

#### Donation & Sponsorship System
```csharp
public class Sponsorship
{
    public int Id { get; set; }
    public int PatientId { get; set; }
    public string TreatmentType { get; set; }
    public decimal TargetAmount { get; set; }
    public decimal CollectedAmount { get; set; }
    public string Status { get; set; } // Active, Completed, Cancelled
    public DateTime Deadline { get; set; }
}

public class Donation
{
    public int Id { get; set; }
    public int SponsorshipId { get; set; }
    public int DonorId { get; set; }
    public decimal Amount { get; set; }
    public string PaymentMethod { get; set; }
    public string TransactionId { get; set; }
    public DateTime DonationDate { get; set; }
}

public class Transaction
{
    public int Id { get; set; }
    public string TransactionType { get; set; } // Donation, Consultation, Service
    public decimal Amount { get; set; }
    public string Status { get; set; }
    public DateTime TransactionDate { get; set; }
}
```

#### Emergency & Crisis Management
```csharp
public class EmergencyCase
{
    public int Id { get; set; }
    public int PatientId { get; set; }
    public string EmergencyType { get; set; }
    public string Location { get; set; }
    public string Status { get; set; } // Reported, Assigned, Resolved
    public DateTime ReportedAt { get; set; }
}

public class EmergencyResponder
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public string Specialization { get; set; }
    public bool IsAvailable { get; set; }
    public double CurrentLatitude { get; set; }
    public double CurrentLongitude { get; set; }
}
```

#### NGO & Medical Missions
```csharp
public class NGO
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string RegistrationNumber { get; set; }
    public string FocusArea { get; set; }
    public bool IsVerified { get; set; }
    public string ContactInfo { get; set; }
}

public class NgoMission
{
    public int Id { get; set; }
    public int NgoId { get; set; }
    public string MissionType { get; set; }
    public string Location { get; set; }
    public DateTime StartDate { get; set; }
    public DateTime EndDate { get; set; }
    public string Status { get; set; }
}
```

#### Equipment & Resource Management
```csharp
public class Equipment
{
    public int Id { get; set; }
    public string EquipmentType { get; set; } // Oxygen Tank, Wheelchair, etc.
    public string SerialNumber { get; set; }
    public string Status { get; set; } // Available, In Use, Maintenance
    public int? CurrentLocationId { get; set; }
    public DateTime LastMaintenanceDate { get; set; }
}

public class MedicineRequest
{
    public int Id { get; set; }
    public int PatientId { get; set; }
    public string MedicineName { get; set; }
    public int Quantity { get; set; }
    public string UrgencyLevel { get; set; } // Low, Medium, High, Critical
    public string Status { get; set; } // Pending, Fulfilled, Cancelled
}
```

#### Mental Health Support
```csharp
public class MentalSupportSession
{
    public int Id { get; set; }
    public int PatientId { get; set; }
    public int TherapistId { get; set; }
    public string SessionType { get; set; } // Individual, Group
    public DateTime SessionDate { get; set; }
    public int DurationMinutes { get; set; }
    public string Status { get; set; }
}
```

#### Health Education
```csharp
public class HealthGuide
{
    public int Id { get; set; }
    public string Title { get; set; }
    public string Content { get; set; }
    public string Category { get; set; } // First Aid, Nutrition, etc.
    public string Language { get; set; } // Arabic, English
    public bool IsPublished { get; set; }
    public int Likes { get; set; }
}
```

#### Public Health
```csharp
public class PublicAlert
{
    public int Id { get; set; }
    public string AlertType { get; set; } // Disease, Weather, Security
    public string Message { get; set; }
    public string Severity { get; set; } // Low, Medium, High
    public DateTime AlertDate { get; set; }
    public DateTime? ExpiryDate { get; set; }
}
```

#### Analytics & Monitoring
```csharp
public class SystemAnalytics
{
    public int Id { get; set; }
    public int TotalUsers { get; set; }
    public int ActiveConsultations { get; set; }
    public int PendingRequests { get; set; }
    public decimal TotalDonations { get; set; }
    public DateTime RecordedAt { get; set; }
}

public class UserActivity
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public string ActivityType { get; set; }
    public string Description { get; set; }
    public DateTime ActivityTime { get; set; }
    public string IPAddress { get; set; }
}
```

### Database Relationships

```
User (1) ────── (1) Patient/Doctor/Donor/NGO
User (1) ────── (0..*) Appointments
Patient (1) ─── (0..*) Sponsorships
Sponsorship (1) ─ (0..*) Donations
Appointment (1) ─ (0..1) Consultation
Consultation (1) ─ (0..*) Prescriptions
NGO (1) ─────── (0..*) NgoMissions
NGO (1) ─────── (0..*) Equipment
Patient (1) ─── (0..*) MedicineRequests
```

### Indexing Strategy
1. **Primary Keys**: All tables have auto-increment integer IDs
2. **Foreign Keys**: Indexed for join performance
3. **Search Fields**: Username, Email, Specialization indexed
4. **Date Fields**: CreatedAt, AppointmentDate indexed for time-based queries
5. **Geospatial**: Location coordinates indexed for proximity searches

---

## API Endpoints Documentation

### Base URL
```
https://api.healthaid.org/v1
```

### Authentication
All endpoints (except public ones) require JWT token in Authorization header:
```
Authorization: Bearer {token}
```

### Response Format
All API responses follow this structure:
```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": {...},
  "errors": null,
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "1.0"
  }
}
```

### Pagination
List endpoints support pagination:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 10,
    "totalCount": 150,
    "totalPages": 15
  }
}
```

Query parameters:
- `page` (default: 1)
- `pageSize` (default: 10, max: 100)
- `sortBy` (field name)
- `sortOrder` (asc/desc)

### Endpoints by Category

#### 1. **Authentication** (`/api/Auth`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/login` | User login | No |
| POST | `/register` | User registration | No |
| POST | `/refresh-token` | Refresh JWT token | Yes |
| POST | `/change-password` | Change password | Yes |
| POST | `/forgot-password` | Request password reset | No |
| POST | `/reset-password` | Reset password with token | No |
| POST | `/verify-email` | Verify email address | No |
| POST | `/logout` | Invalidate token | Yes |

**Example Login Request:**
```json
POST /api/Auth/login
{
  "username": "patient01",
  "password": "SecurePass123!",
  "deviceId": "mobile-12345"
}
```

**Example Response:**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2ggdG9rZW4K",
    "user": {
      "id": 1,
      "username": "patient01",
      "email": "patient@example.com",
      "role": "Patient",
      "profileCompleted": true
    }
  }
}
```

#### 2. **Appointments** (`/api/Appointments`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get appointments (paginated) | Yes |
| POST | `/` | Create new appointment | Yes |
| GET | `/{id}` | Get appointment by ID | Yes |
| PUT | `/{id}` | Update appointment | Yes (Owner/Admin) |
| DELETE | `/{id}` | Delete appointment | Yes (Owner/Admin) |
| PATCH | `/{id}/reschedule` | Reschedule appointment | Yes |
| PATCH | `/{id}/cancel` | Cancel appointment | Yes |
| PATCH | `/{id}/confirm` | Confirm appointment | Yes (Doctor) |
| PATCH | `/{id}/complete` | Mark as completed | Yes (Doctor) |
| GET | `/stats` | Appointment statistics | Yes (Admin) |
| GET | `/upcoming` | Get upcoming appointments | Yes |
| GET | `/doctor/{doctorId}` | Get doctor's appointments | Yes |
| GET | `/patient/{patientId}` | Get patient's appointments | Yes |
| GET | `/availability` | Check doctor availability | Yes |

**Example Create Appointment:**
```json
POST /api/Appointments
{
  "patientId": 1,
  "doctorId": 5,
  "appointmentDate": "2024-01-20T14:30:00Z",
  "reason": "Follow-up consultation",
  "preferredMode": "Video",
  "notes": "Need prescription refill"
}
```

#### 3. **Consultations** (`/api/Consultations`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get consultations (paginated) | Yes |
| POST | `/` | Create consultation record | Yes (Doctor) |
| GET | `/{id}` | Get consultation by ID | Yes |
| PUT | `/{id}` | Update consultation | Yes (Doctor) |
| DELETE | `/{id}` | Delete consultation | Yes (Admin) |
| PATCH | `/{id}/status` | Update consultation status | Yes (Doctor) |
| GET | `/stats` | Consultation statistics | Yes (Admin) |
| GET | `/modes` | Get available consultation modes | Yes |
| GET | `/exists/{id}` | Check if consultation exists | Yes |

#### 4. **Doctors** (`/api/Doctors`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get doctors (paginated) | Yes |
| POST | `/` | Register as doctor | Yes (Admin) |
| GET | `/{id}` | Get doctor by ID | Yes |
| PUT | `/{id}` | Update doctor profile | Yes (Doctor/Admin) |
| DELETE | `/{id}` | Deactivate doctor | Yes (Admin) |
| GET | `/user/{userId}` | Get doctor by user ID | Yes |
| POST | `/{id}/toggle-availability` | Toggle availability | Yes (Doctor) |
| GET | `/specializations` | Get all specializations | Yes |
| GET | `/stats` | Doctor statistics | Yes (Admin) |
| GET | `/available` | Get available doctors | Yes |
| GET | `/specialization/{specialization}` | Get doctors by specialization | Yes |
| GET | `/check-license/{licenseNumber}` | Check license validity | Yes |

#### 5. **Emergency** (`/api/Emergency`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get emergency cases (paginated) | Yes (Responder/Admin) |
| GET | `/{id}` | Get emergency case by ID | Yes |
| POST | `/alert` | Report emergency | Yes |
| PUT | `/{id}/assign-responder` | Assign responder | Yes (Admin) |
| GET | `/nearby-responders` | Find nearby responders | Yes (Admin) |
| POST | `/responders` | Register as responder | Yes |

**Example Emergency Alert:**
```json
POST /api/Emergency/alert
{
  "patientId": 1,
  "emergencyType": "Cardiac",
  "latitude": 31.9474,
  "longitude": 35.2272,
  "description": "Chest pain and difficulty breathing",
  "severity": "Critical"
}
```

#### 6. **Equipment** (`/api/Equipment`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get equipment (paginated) | Yes |
| POST | `/` | Add equipment | Yes (NGO/Admin) |
| GET | `/{id}` | Get equipment by ID | Yes |
| PUT | `/{id}` | Update equipment | Yes (Owner/Admin) |
| DELETE | `/{id}` | Remove equipment | Yes (Owner/Admin) |
| PATCH | `/{id}/maintenance` | Schedule maintenance | Yes (Owner) |
| PATCH | `/{id}/transfer` | Transfer equipment | Yes (Admin) |
| DELETE | `/ngo/{ngoId}` | Remove NGO's equipment | Yes (Admin) |
| GET | `/type/{type}` | Get equipment by type | Yes |
| GET | `/location/{location}` | Get equipment by location | Yes |
| GET | `/critical` | Get critically needed equipment | Yes |
| GET | `/maintenance-needed` | Get equipment needing maintenance | Yes |
| GET | `/stats` | Equipment statistics | Yes (Admin) |
| GET | `/count/ngo/{ngoId}` | Count NGO's equipment | Yes |

#### 7. **Health Guides** (`/api/HealthGuides`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get health guides (paginated) | No |
| POST | `/` | Create health guide | Yes (Admin/Doctor) |
| GET | `/{id}` | Get guide by ID | No |
| PUT | `/{id}` | Update guide | Yes (Admin/Doctor) |
| DELETE | `/{id}` | Delete guide | Yes (Admin) |
| POST | `/{id}/like` | Like/unlike guide | Yes |
| PATCH | `/{id}/toggle-publish` | Toggle publish status | Yes (Admin) |
| GET | `/categories` | Get all categories | No |
| GET | `/languages` | Get available languages | No |
| GET | `/stats` | Guide statistics | Yes (Admin) |
| GET | `/popular` | Get popular guides | No |
| GET | `/{id}/related` | Get related guides | No |

#### 8. **Medicine Requests** (`/api/MedicineRequests`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get medicine requests (paginated) | Yes |
| POST | `/` | Create medicine request | Yes (Patient) |
| GET | `/{id}` | Get request by ID | Yes |
| PUT | `/{id}` | Update request | Yes (Owner/NGO) |
| DELETE | `/{id}` | Delete request | Yes (Owner/Admin) |
| PATCH | `/{id}/status` | Update request status | Yes (NGO/Admin) |
| GET | `/stats` | Request statistics | Yes (Admin) |
| GET | `/urgent` | Get urgent requests | Yes |
| GET | `/overdue` | Get overdue requests | Yes (Admin) |
| GET | `/patient/{patientId}` | Get patient's requests | Yes |
| POST | `/{id}/fulfill` | Mark request as fulfilled | Yes (NGO) |
| POST | `/{id}/cancel` | Cancel request | Yes (Owner) |

#### 9. **Mental Health Support** (`/api/MentalSupportSessions`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get sessions (paginated) | Yes |
| POST | `/` | Book session | Yes (Patient) |
| GET | `/{id}` | Get session by ID | Yes |
| PUT | `/{id}` | Update session | Yes (Therapist/Admin) |
| DELETE | `/{id}` | Cancel session | Yes (Owner/Admin) |
| POST | `/{id}/complete` | Mark session as complete | Yes (Therapist) |
| POST | `/{id}/cancel` | Cancel session | Yes (Owner/Therapist) |
| GET | `/stats` | Session statistics | Yes (Admin) |
| GET | `/upcoming` | Get upcoming sessions | Yes |
| GET | `/patient/{patientId}` | Get patient's sessions | Yes |
| GET | `/doctor/{doctorId}` | Get therapist's sessions | Yes |
| GET | `/availability/{doctorId}` | Check therapist availability | Yes |
| POST | `/{id}/reschedule` | Reschedule session | Yes (Owner/Therapist) |
| GET | `/types` | Get session types | Yes |

#### 10. **NGO Management** (`/api/NGOs`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get NGOs (paginated) | Yes |
| POST | `/` | Register NGO | Yes (Admin) |
| GET | `/{id}` | Get NGO by ID | Yes |
| PUT | `/{id}` | Update NGO | Yes (Owner/Admin) |
| DELETE | `/{id}` | Deactivate NGO | Yes (Admin) |
| DELETE | `/by-name/{name}` | Delete by name | Yes (Admin) |
| GET | `/status/{status}` | Get NGOs by status | Yes |
| GET | `/search/{keyword}` | Search NGOs | Yes |
| GET | `/area/{area}` | Get NGOs by area | Yes |
| GET | `/with-mission-count` | Get NGOs with mission count | Yes |
| GET | `/stats` | NGO statistics | Yes (Admin) |
| PATCH | `/{id}/verify` | Verify NGO | Yes (Admin) |

#### 11. **Patients** (`/api/Patients`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get patients (paginated) | Yes (Doctor/Admin) |
| POST | `/` | Create patient profile | Yes (Admin) |
| GET | `/{id}` | Get patient by ID | Yes (Owner/Doctor/Admin) |
| PUT | `/{id}` | Update patient | Yes (Owner/Admin) |
| DELETE | `/{id}` | Deactivate patient | Yes (Admin) |
| GET | `/user/{userId}` | Get patient by user ID | Yes (Owner) |
| POST | `/{id}/toggle-status` | Toggle active status | Yes (Admin) |
| GET | `/blood-types` | Get all blood types | Yes |
| GET | `/stats` | Patient statistics | Yes (Admin) |
| GET | `/ngo/{ngoId}` | Get patients by NGO | Yes (NGO/Admin) |
| GET | `/blood-type/{bloodType}` | Get patients by blood type | Yes (Doctor/Admin) |
| GET | `/medical-summary` | Get medical summary | Yes (Patient/Doctor) |
| GET | `/exists/{id}` | Check if patient exists | Yes |
| GET | `/count` | Count patients | Yes (Admin) |

#### 12. **Sponsorships** (`/api/Sponsorships`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get sponsorships (paginated) | Yes |
| POST | `/` | Create sponsorship | Yes (Patient/Admin) |
| GET | `/{id}` | Get sponsorship by ID | Yes |
| PUT | `/{id}` | Update sponsorship | Yes (Owner/Admin) |
| DELETE | `/{id}` | Delete sponsorship | Yes (Admin) |
| POST | `/{id}/donate` | Donate to sponsorship | Yes |
| PATCH | `/{id}/status` | Update sponsorship status | Yes (Admin) |
| GET | `/status` | Get sponsorships by status | Yes |
| GET | `/urgent` | Get urgent sponsorships | Yes |
| GET | `/featured` | Get featured sponsorships | Yes |
| GET | `/patient/{patientId}/total-raised` | Get total raised for patient | Yes |
| POST | `/{id}/close` | Close sponsorship | Yes (Admin) |

**Example Create Sponsorship:**
```json
POST /api/Sponsorships
{
  "patientId": 1,
  "title": "Cancer Treatment for Ahmed",
  "description": "Ahmed needs chemotherapy for stage 2 lymphoma",
  "treatmentType": "Cancer Treatment",
  "targetAmount": 50000.00,
  "deadline": "2024-06-30T23:59:59Z",
  "medicalDocuments": ["doc1.pdf", "doc2.pdf"]
}
```

#### 13. **Users** (`/api/Users`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get users (paginated) | Yes (Admin) |
| POST | `/` | Create user | Yes (Admin) |
| GET | `/{id}` | Get user by ID | Yes (Owner/Admin) |
| PUT | `/{id}` | Update user | Yes (Owner/Admin) |
| DELETE | `/{id}` | Delete user | Yes (Admin) |
| POST | `/{id}/change-password` | Change password | Yes (Owner/Admin) |
| POST | `/{id}/deactivate` | Deactivate user | Yes (Admin) |
| POST | `/{id}/activate` | Activate user | Yes (Admin) |
| GET | `/role/{role}` | Get users by role | Yes (Admin) |
| GET | `/check-email/{email}` | Check email availability | No |
| GET | `/dashboard/stats` | Get dashboard statistics | Yes (Admin) |
| DELETE | `/delete-by-email` | Delete user by email | Yes (Admin) |

### Complete Endpoint Table

| Category | Endpoints Count | Key Features |
|----------|----------------|--------------|
| Authentication | 8 | JWT, Refresh Tokens, Password Reset |
| Appointments | 14 | Scheduling, Rescheduling, Availability |
| Consultations | 9 | Medical records, Diagnosis, Prescriptions |
| Doctors | 13 | Specializations, Availability, Licensing |
| Emergency | 6 | Real-time alerts, Responder assignment |
| Equipment | 15 | Inventory, Maintenance, Transfers |
| Health Guides | 13 | Education, Localization, Analytics |
| Medicine Requests | 12 | Urgency levels, Fulfillment tracking |
| Mental Health | 14 | Sessions, Therapists, Scheduling |
| NGO Management | 13 | Verification, Missions, Statistics |
| Patients | 15 | Medical history, Blood types, NGO linking |
| Sponsorships | 12 | Donations, Transparency, Progress tracking |
| Users | 13 | Role management, Statistics, Security |
| **Total** | **167+** | Comprehensive healthcare platform |

---

## Authentication & Authorization

### Authentication Flow

#### JWT-Based Authentication
1. **Login**: User provides credentials → Server validates → Returns JWT + Refresh Token
2. **Token Structure**:
   ```json
   {
     "sub": "user123",
     "email": "user@example.com",
     "role": "Patient",
     "userId": 1,
     "exp": 1705305600,
     "iat": 1705302000
   }
   ```
3. **Refresh Token**: Long-lived token (30 days) for obtaining new JWT tokens
4. **Token Storage**: Client stores in secure HTTP-only cookies or secure storage

### Authorization Roles

#### Role Hierarchy:
1. **Admin** (Highest privileges)
   - Full system access
   - User management
   - NGO verification
   - System configuration

2. **Doctor** (Medical professional)
   - Patient consultations
   - Prescription management
   - Appointment confirmation
   - Medical record access

3. **Patient** (Healthcare recipient)
   - Book appointments
   - Request medicines
   - Create sponsorships
   - Access health guides

4. **NGO** (Organization)
   - Manage missions
   - Equipment listing
   - Medicine fulfillment
   - Patient sponsorship

5. **Donor** (Financial contributor)
   - Browse sponsorships
   - Make donations
   - Track contributions
   - View transparency reports

6. **EmergencyResponder** (Crisis response)
   - Emergency alerts
   - Location sharing
   - Case assignment
   - Status updates

### Permission Matrix

| Resource | Patient | Doctor | NGO | Admin | Donor | Responder |
|----------|---------|--------|-----|-------|-------|-----------|
| View own profile | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| View other profiles | - | Limited | Limited | ✓ | - | Limited |
| Create appointments | ✓ | - | - | ✓ | - | - |
| Update appointments | Owner only | Own only | - | ✓ | - | - |
| Create consultations | - | ✓ | - | ✓ | - | - |
| Access medical records | Own only | Assigned | - | ✓ | - | Emergency |
| Create sponsorships | ✓ | - | ✓ | ✓ | - | - |
| Make donations | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Manage equipment | - | - | Own only | ✓ | - | - |
| Report emergencies | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Respond to emergencies | - | - | - | ✓ | - | ✓ |
| Create health guides | - | ✓ | - | ✓ | - | - |
| Verify NGOs | - | - | - | ✓ | - | - |

### Security Measures

#### 1. **Password Security**
- BCrypt hashing with work factor 12
- Minimum 8 characters with complexity requirements
- Password history (prevents reuse)
- Account lockout after 5 failed attempts

#### 2. **Token Security**
- JWT signed with HMAC SHA-256
- Short expiry (15 minutes for access tokens)
- Secure refresh token rotation
- Blacklist for revoked tokens

#### 3. **API Security**
- Rate limiting per endpoint
- IP-based restrictions for sensitive operations
- CORS configuration for trusted domains
- Request size limits to prevent DoS

#### 4. **Data Security**
- Encryption at rest for sensitive data
- TLS 1.3 for all communications
- SQL injection prevention (parameterized queries)
- XSS protection headers

### Session Management

```csharp
// Example of secure session configuration
services.AddSession(options =>
{
    options.Cookie.HttpOnly = true;
    options.Cookie.Secure = true;
    options.Cookie.SameSite = SameSiteMode.Strict;
    options.IdleTimeout = TimeSpan.FromMinutes(30);
});
```

---

## External API Integrations

### Integrated External Services

#### 1. **Medical Information API** (`/api/MedicalInfo`)
- **Provider**: OpenFDA or Drugs.com API
- **Purpose**: Drug information, interactions, side effects
- **Endpoints**:
  - `GET /drug-search?name={drugName}` - Search drug information
  - `GET /interactions?drugs={commaSeparated}` - Check drug interactions
  - `GET /side-effects/{drugId}` - Get side effects

**Example Response:**
```json
{
  "drugName": "Paracetamol",
  "genericName": "Acetaminophen",
  "dosageForms": ["Tablet", "Syrup", "Injection"],
  "sideEffects": ["Nausea", "Headache", "Liver damage (overdose)"],
  "interactions": ["Warfarin", "Alcohol"],
  "pregnancyCategory": "B"
}
```

#### 2. **Geolocation Services**
- **Provider**: Google Maps API / OpenStreetMap
- **Purpose**: Location-based services, routing
- **Features**:
  - Emergency responder proximity search
  - Medical facility location
  - Service area verification
  - Route optimization for deliveries

#### 3. **Payment Gateway**
- **Provider**: Stripe / PayPal
- **Purpose**: Secure donation processing
- **Features**:
  - Multiple currency support
  - Recurring donations
  - Refund processing
  - Transaction reporting

#### 4. **SMS/Notification Service**
- **Provider**: Twilio / Firebase Cloud Messaging
- **Purpose**: Real-time notifications
- **Features**:
  - Appointment reminders
  - Emergency alerts
  - Medicine request updates
  - Two-factor authentication

#### 5. **Translation Service**
- **Provider**: Google Translate API
- **Purpose**: Arabic-English medical translation
- **Features**:
  - Real-time consultation translation
  - Health guide localization
  - Medical term dictionary

### Integration Patterns

#### Circuit Breaker Pattern
```csharp
public class ExternalApiService
{
    private readonly CircuitBreaker _circuitBreaker;
    
    public async Task<DrugInfo> GetDrugInfo(string drugName)
    {
        return await _circuitBreaker.ExecuteAsync(async () =>
        {
            // Call external API
            var response = await _httpClient.GetAsync($"https://api.external.com/drugs?name={drugName}");
            
            if (!response.IsSuccessStatusCode)
                throw new ExternalApiException("API call failed");
                
            return await response.Content.ReadAsAsync<DrugInfo>();
        });
    }
}
```

#### Fallback Strategy
```csharp
public async Task<DrugInfo> GetDrugInfoWithFallback(string drugName)
{
    try
    {
        return await GetDrugInfo(drugName);
    }
    catch (ExternalApiException)
    {
        // Return cached data or basic information
        return GetCachedDrugInfo(drugName) ?? new DrugInfo 
        { 
            Name = drugName,
            Source = "Cache"
        };
    }
}
```

### API Rate Limits and Quotas

| Service | Rate Limit | Quota | Cost |
|---------|------------|-------|------|
| Medical Info API | 100 calls/min | 10,000 calls/month | Free tier |
| Geolocation | 1,000 calls/day | 30,000 calls/month | $200/month |
| Payment Gateway | Unlimited | 2% transaction fee | Volume-based |
| SMS Notifications | 60 calls/min | Included in plan | $0.01/SMS |
| Translation | 500,000 chars/month | 1M chars/month | $20/month |

---

## Testing Strategy

### Testing Pyramid Implementation

```
          ┌─────────────────┐
          │   E2E Tests     │  (10%)
          │  API Contracts  │
          └────────┬────────┘
                   │
          ┌────────▼────────┐
          │ Integration     │  (20%)
          │ Tests           │
          └────────┬────────┘
                   │
          ┌────────▼────────┐
          │ Unit Tests      │  (70%)
          │ Business Logic  │
          └─────────────────┘
```

### 1. Unit Testing

#### Test Coverage Goals
- **Controllers**: 80% coverage
- **Services**: 90% coverage
- **Business Logic**: 95% coverage
- **Helpers/Utilities**: 100% coverage

#### Example Unit Test
```csharp
[TestFixture]
public class AppointmentServiceTests
{
    private Mock<IAppointmentRepository> _mockRepo;
    private AppointmentService _service;
    
    [SetUp]
    public void Setup()
    {
        _mockRepo = new Mock<IAppointmentRepository>();
        _service = new AppointmentService(_mockRepo.Object);
    }
    
    [Test]
    public async Task CreateAppointment_ValidData_ReturnsAppointment()
    {
        // Arrange
        var dto = new CreateAppointmentDto
        {
            PatientId = 1,
            DoctorId = 2,
            AppointmentDate = DateTime.UtcNow.AddDays(1)
        };
        
        _mockRepo.Setup(r => r.IsDoctorAvailable(2, It.IsAny<DateTime>()))
                .ReturnsAsync(true);
        
        // Act
        var result = await _service.CreateAppointmentAsync(dto);
        
        // Assert
        Assert.IsNotNull(result);
        Assert.AreEqual(dto.PatientId, result.PatientId);
        Assert.AreEqual("Scheduled", result.Status);
    }
    
    [Test]
    public void CreateAppointment_DoctorUnavailable_ThrowsException()
    {
        // Arrange
        var dto = new CreateAppointmentDto
        {
            PatientId = 1,
            DoctorId = 2,
            AppointmentDate = DateTime.UtcNow.AddDays(1)
        };
        
        _mockRepo.Setup(r => r.IsDoctorAvailable(2, It.IsAny<DateTime>()))
                .ReturnsAsync(false);
        
        // Act & Assert
        Assert.ThrowsAsync<DoctorUnavailableException>(
            async () => await _service.CreateAppointmentAsync(dto)
        );
    }
}
```

### 2. Integration Testing

#### Database Integration Tests
```csharp
[TestFixture]
public class AppointmentIntegrationTests : IDisposable
{
    private ApplicationDbContext _context;
    private AppointmentService _service;
    
    [SetUp]
    public void Setup()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;
            
        _context = new ApplicationDbContext(options);
        SeedTestData(_context);
        
        var repo = new AppointmentRepository(_context);
        _service = new AppointmentService(repo);
    }
    
    [Test]
    public async Task CreateAppointment_PersistsToDatabase()
    {
        // Arrange
        var dto = new CreateAppointmentDto
        {
            PatientId = 1,
            DoctorId = 1,
            AppointmentDate = DateTime.UtcNow.AddDays(1)
        };
        
        // Act
        var result = await _service.CreateAppointmentAsync(dto);
        
        // Assert
        var savedAppointment = await _context.Appointments.FindAsync(result.Id);
        Assert.IsNotNull(savedAppointment);
        Assert.AreEqual(dto.PatientId, savedAppointment.PatientId);
    }
    
    public void Dispose()
    {
        _context?.Dispose();
    }
}
```

### 3. API Contract Testing

#### Using Postman/Newman
```javascript
// tests/appointment-tests.js
pm.test("Create appointment returns 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Response has correct structure", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('success', true);
    pm.expect(jsonData).to.have.property('data');
    pm.expect(jsonData.data).to.have.property('id');
    pm.expect(jsonData.data).to.have.property('status', 'Scheduled');
});

pm.test("Appointment is in the future", function () {
    var jsonData = pm.response.json();
    var appointmentDate = new Date(jsonData.data.appointmentDate);
    var now = new Date();
    pm.expect(appointmentDate > now).to.be.true;
});
```

### 4. Performance Testing

#### Load Testing Scenarios
```yaml
scenarios:
  appointment_booking:
    weight: 40
    requests:
      - post: /api/appointments
        json:
          patientId: "{{patientId}}"
          doctorId: "{{doctorId}}"
          appointmentDate: "{{futureDate}}"
          
  consultation_creation:
    weight: 30
    requests:
      - post: /api/consultations
        json:
          appointmentId: "{{appointmentId}}"
          diagnosis: "Common cold"
          
  emergency_alert:
    weight: 20
    requests:
      - post: /api/emergency/alert
        json:
          patientId: "{{patientId}}"
          emergencyType: "Cardiac"
          
  medicine_request:
    weight: 10
    requests:
      - post: /api/medicinerequests
        json:
          patientId: "{{patientId}}"
          medicineName: "Paracetamol"
```

### 5. Security Testing

#### OWASP Top 10 Coverage
1. **SQL Injection**: Parameterized queries, ORM protection
2. **Broken Authentication**: JWT validation, secure password storage
3. **Sensitive Data Exposure**: Encryption at rest and in transit
4. **XXE**: Input validation, XML parser configuration
5. **Broken Access Control**: Role-based authorization
6. **Security Misconfiguration**: Secure defaults, environment-based config
7. **XSS**: Output encoding, CSP headers
8. **Insecure Deserialization**: Type checking, validation
9. **Using Components with Known Vulnerabilities**: Regular dependency updates
10. **Insufficient Logging & Monitoring**: Comprehensive audit logs

### Test Automation Pipeline

```yaml
# GitHub Actions workflow
name: Test Pipeline

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup .NET
      uses: actions/setup-dotnet@v1
      with:
        dotnet-version: '6.0.x'
    
    - name: Restore dependencies
      run: dotnet restore
    
    - name: Run unit tests
      run: dotnet test --filter "Category=Unit" --logger trx
    
    - name: Run integration tests
      run: dotnet test --filter "Category=Integration" --logger trx
    
    - name: Upload test results
      uses: actions/upload-artifact@v2
      with:
        name: test-results
        path: TestResults/
        
    - name: Run API tests
      run: newman run tests/HealthAid.postman_collection.json
      
    - name: Security scan
      uses: microsoft/OSSGadget/github-action@main
      with:
        scan-type: credentialscan
```

---

## Deployment & Configuration

### Environment Configuration

#### 1. **Development Environment**
```json
// appsettings.Development.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=HealthAidDev;User=sa;Password=dev123;"
  },
  "Jwt": {
    "Key": "DevelopmentKey-ChangeInProduction",
    "Issuer": "HealthAidDev",
    "Audience": "HealthAidUsers",
    "ExpiryMinutes": 60
  },
  "ExternalApis": {
    "MedicalInfo": {
      "BaseUrl": "https://api.external-dev.com",
      "ApiKey": "dev-key-123",
      "TimeoutSeconds": 30
    }
  },
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  }
}
```

#### 2. **Production Environment**
```json
// appsettings.Production.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=prod-db.healthaid.org;Database=HealthAidProd;User=app_user;Password=${DB_PASSWORD};"
  },
  "Jwt": {
    "Key": "${JWT_SECRET_KEY}",
    "Issuer": "HealthAidAPI",
    "Audience": "https://healthaid.org",
    "ExpiryMinutes": 15
  },
  "ExternalApis": {
    "MedicalInfo": {
      "BaseUrl": "https://api.external-prod.com",
      "ApiKey": "${MEDICAL_API_KEY}",
      "TimeoutSeconds": 10
    }
  },
  "Cors": {
    "AllowedOrigins": ["https://healthaid.org", "https://app.healthaid.org"]
  },
  "RateLimiting": {
    "PermitLimit": 100,
    "Window": 60,
    "QueueLimit": 10
  }
}
```

### Deployment Architecture

#### Docker Configuration
```dockerfile
# Dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
WORKDIR /src
COPY ["HealthAidAPI.csproj", "."]
RUN dotnet restore "HealthAidAPI.csproj"
COPY . .
RUN dotnet build "HealthAidAPI.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "HealthAidAPI.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "HealthAidAPI.dll"]
```

#### Docker Compose
```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8080:80"
      - "8443:443"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ConnectionStrings__DefaultConnection=Server=db;Database=HealthAid;User=root;Password=${DB_PASSWORD}
    depends_on:
      - db
      - cache
    volumes:
      - ./logs:/app/logs
    networks:
      - healthaid-network

  db:
    image: mysql:8.0
    environment:
      - MYSQL_ROOT_PASSWORD=${DB_ROOT_PASSWORD}
      - MYSQL_DATABASE=HealthAid
      - MYSQL_USER=app_user
      - MYSQL_PASSWORD=${DB_PASSWORD}
    volumes:
      - mysql-data:/var/lib/mysql
    ports:
      - "3306:3306"
    networks:
      - healthaid-network

  cache:
    image: redis:alpine
    ports:
      - "6379:6379"
    networks:
      - healthaid-network

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - api
    networks:
      - healthaid-network

volumes:
  mysql-data:

networks:
  healthaid-network:
    driver: bridge
```

### CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup .NET
      uses: actions/setup-dotnet@v1
      with:
        dotnet-version: '6.0.x'
    
    - name: Run tests
      run: dotnet test --configuration Release
    
    - name: Build Docker image
      run: |
        docker build -t healthaid-api:${{ github.sha }} .
        docker tag healthaid-api:${{ github.sha }} healthaid-api:latest
    
    - name: Push to Container Registry
      run: |
        echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin
        docker push healthaid-api:${{ github.sha }}
        docker push healthaid-api:latest
    
    - name: Deploy to Production
      env:
        SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
        DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
      run: |
        echo "$SSH_PRIVATE_KEY" > private_key && chmod 600 private_key
        ssh -i private_key -o StrictHostKeyChecking=no deploy@$DEPLOY_HOST "
          docker pull healthaid-api:latest &&
          docker-compose down &&
          docker-compose up -d
        "
```

### Monitoring & Logging

#### Application Insights Configuration
```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddApplicationInsightsTelemetry(Configuration["APPLICATIONINSIGHTS_CONNECTION_STRING"]);
    
    services.AddHealthChecks()
        .AddMySql(Configuration.GetConnectionString("DefaultConnection"))
        .AddRedis(Configuration["Redis:ConnectionString"])
        .AddUrlGroup(new Uri("https://api.external.com/health"), "External API");
        
    services.AddLogging(logging =>
    {
        logging.AddApplicationInsights();
        logging.AddFile("Logs/healthaid-{Date}.txt", 
            fileSizeLimitBytes: 10485760, 
            retainedFileCountLimit: 5);
    });
}
```

#### Health Check Endpoints
- `GET /health` - Overall system health
- `GET /health/ready` - Readiness probe
- `GET /health/live` - Liveness probe
- `GET /health/details` - Detailed health information

### Scaling Strategy

#### Horizontal Scaling
```yaml
# Kubernetes Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: healthaid-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: healthaid-api
  template:
    metadata:
      labels:
        app: healthaid-api
    spec:
      containers:
      - name: api
        image: healthaid-api:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health/live
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
```

#### Database Scaling
1. **Read Replicas**: For reporting and analytics
2. **Connection Pooling**: 100-200 connections per instance
3. **Query Optimization**: Indexing, query caching
4. **Sharding**: By region or user group if needed

---

## Development Guidelines

### Code Standards

#### 1. **Naming Conventions**
```csharp
// Correct
public class PatientService { }
public interface IPatientRepository { }
public record CreateAppointmentDto { }
public const int MaxRetryAttempts = 3;
private readonly ILogger<PatientService> _logger;

// Incorrect
public class patientService { }
public interface IpatientRepository { }
public class createAppointmentDTO { }
public const int MAX_RETRY_ATTEMPTS = 3;
private ILogger<PatientService> logger;
```

#### 2. **Folder Structure**
```
HealthAidAPI/
├── Controllers/          # API Controllers
│   ├── AnalyticsController.cs
│   ├── AppointmentsController.cs
│   └── ...
├── Data/                # Data Access
│   ├── ApplicationDbContext.cs
│   ├── Migrations/
│   └── SeedData.cs
├── Models/              # Domain Models
│   ├── Analytics/
│   ├── Emergency/
│   └── ...
├── DTOs/               # Data Transfer Objects
│   ├── Analytics/
│   ├── Appointments/
│   └── ...
├── Services/           # Business Logic
│   ├── Analytics/
│   ├── Appointment/
│   └── ...
├── Repositories/       # Data Access Abstraction
│   ├── IAppointmentRepository.cs
│   ├── AppointmentRepository.cs
│   └── ...
├── Helpers/           # Utilities
│   ├── ApiResponse.cs
│   ├── AutoMapperProfile.cs
│   └── ...
├── Middleware/        # Custom Middleware
│   ├── ErrorHandlingMiddleware.cs
│   └── ...
├── Validators/        # Fluent Validation
│   ├── CreateAppointmentDtoValidator.cs
│   └── ...
└── Properties/
    └── launchSettings.json
```

### Git Workflow

#### Branch Strategy
```
main (protected)
├── develop
│   ├── feature/appointment-reminders
│   ├── feature/emergency-notifications
│   └── bugfix/login-validation
├── release/v1.2.0
└── hotfix/critical-security-patch
```

#### Commit Message Convention
```
feat: add emergency alert system
fix: resolve appointment timezone issue
docs: update API documentation
test: add unit tests for patient service
refactor: simplify donation processing logic
chore: update dependencies
```

### API Design Principles

#### 1. **RESTful Design**
- Resources as nouns (not verbs)
- Proper HTTP methods (GET, POST, PUT, DELETE, PATCH)
- Plural resource names (`/api/appointments`, not `/api/appointment`)
- Nested resources for relationships (`/api/patients/1/appointments`)

#### 2. **Versioning**
```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
public class AppointmentsController : ControllerBase
{
    // Endpoints
}
```

#### 3. **Error Handling**
```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.6.1",
  "title": "An error occurred while processing your request.",
  "status": 400,
  "detail": "Invalid appointment date. Date must be in the future.",
  "instance": "/api/appointments",
  "errors": {
    "AppointmentDate": ["Date must be in the future"]
  },
  "traceId": "00-0af7651916cd43dd8448eb211c80319c-c9c287f34e3de2d4-00"
}
```

#### 4. **Validation**
```csharp
public class CreateAppointmentDto
{
    [Required]
    public int PatientId { get; set; }
    
    [Required]
    public int DoctorId { get; set; }
    
    [Required]
    [FutureDate(ErrorMessage = "Appointment date must be in the future")]
    public DateTime AppointmentDate { get; set; }
    
    [StringLength(500, ErrorMessage = "Notes cannot exceed 500 characters")]
    public string Notes { get; set; }
}
```

### Performance Optimization

#### 1. **Database Optimization**
```csharp
// Use projection instead of loading entire entities
public async Task<List<AppointmentDto>> GetUpcomingAppointments(int patientId)
{
    return await _context.Appointments
        .Where(a => a.PatientId == patientId && a.AppointmentDate > DateTime.UtcNow)
        .Select(a => new AppointmentDto
        {
            Id = a.Id,
            DoctorName = a.Doctor.User.FullName,
            AppointmentDate = a.AppointmentDate,
            Status = a.Status
        })
        .Take(10)
        .ToListAsync();
}
```

#### 2. **Caching Strategy**
```csharp
public class CachedAppointmentService : IAppointmentService
{
    private readonly IAppointmentService _decorated;
    private readonly IDistributedCache _cache;
    
    public async Task<AppointmentDto> GetAppointmentById(int id)
    {
        var cacheKey = $"appointment:{id}";
        var cachedAppointment = await _cache.GetStringAsync(cacheKey);
        
        if (!string.IsNullOrEmpty(cachedAppointment))
        {
            return JsonSerializer.Deserialize<AppointmentDto>(cachedAppointment);
        }
        
        var appointment = await _decorated.GetAppointmentById(id);
        
        await _cache.SetStringAsync(cacheKey, 
            JsonSerializer.Serialize(appointment),
            new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)
            });
            
        return appointment;
    }
}
```

#### 3. **Async/Await Best Practices**
```csharp
public async Task<ApiResponse<AppointmentDto>> CreateAppointment(CreateAppointmentDto dto)
{
    // Validate input
    var validationResult = await _validator.ValidateAsync(dto);
    if (!validationResult.IsValid)
        return ApiResponse<AppointmentDto>.Failure(validationResult.Errors);
    
    // Check doctor availability (concurrent operations)
    var availabilityTask = _doctorService.IsDoctorAvailableAsync(dto.DoctorId, dto.AppointmentDate);
    var patientTask = _patientService.GetPatientAsync(dto.PatientId);
    
    await Task.WhenAll(availabilityTask, patientTask);
    
    if (!await availabilityTask)
        throw new DoctorUnavailableException();
    
    // Create appointment
    var appointment = _mapper.Map<Appointment>(dto);
    await _appointmentRepository.AddAsync(appointment);
    await _appointmentRepository.SaveChangesAsync();
    
    // Send notifications (fire and forget)
    _ = _notificationService.SendAppointmentConfirmationAsync(appointment.Id);
    
    return ApiResponse<AppointmentDto>.Success(
        _mapper.Map<AppointmentDto>(appointment),
        "Appointment created successfully");
}
```

### Security Best Practices

#### 1. **Input Validation**
```csharp
[HttpPost]
public async Task<IActionResult> CreateAppointment([FromBody] CreateAppointmentDto dto)
{
    // Model state validation
    if (!ModelState.IsValid)
        return BadRequest(ModelState);
    
    // Business logic validation
    var validator = new CreateAppointmentDtoValidator();
    var validationResult = await validator.ValidateAsync(dto);
    if (!validationResult.IsValid)
        return BadRequest(validationResult.Errors);
    
    // Sanitization
    dto.Notes = _htmlSanitizer.Sanitize(dto.Notes);
    
    // Process request
    var result = await _appointmentService.CreateAppointmentAsync(dto);
    return Ok(result);
}
```

#### 2. **SQL Injection Prevention**
```csharp
// BAD: String concatenation
var query = $"SELECT * FROM Users WHERE Username = '{username}'";

// GOOD: Parameterized queries
var user = await _context.Users
    .FirstOrDefaultAsync(u => u.Username == username);

// GOOD: Stored procedures
var users = await _context.Users
    .FromSqlRaw("EXEC GetUsersByRole @Role = {0}", role)
    .ToListAsync();
```

#### 3. **Cross-Site Scripting (XSS) Protection**
```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddAntiforgery(options => 
    {
        options.HeaderName = "X-CSRF-TOKEN";
    });
    
    services.AddCors(options =>
    {
        options.AddPolicy("SecurePolicy", builder =>
        {
            builder.WithOrigins("https://healthaid.org")
                   .AllowAnyHeader()
                   .AllowAnyMethod()
                   .AllowCredentials();
        });
    });
}

// In controller
[AutoValidateAntiforgeryToken]
[EnableCors("SecurePolicy")]
public class AppointmentsController : ControllerBase
{
    // Controller actions
}
```

---

## Troubleshooting

### Common Issues and Solutions

#### 1. **Database Connection Issues**
**Symptoms**: `MySqlException: Unable to connect to any of the specified MySQL hosts`

**Solutions**:
```bash
# Check if MySQL is running
sudo systemctl status mysql

# Check connection settings
mysql -h localhost -u root -p

# Update connection string
"Server=localhost;Port=3306;Database=HealthAid;User=root;Password=yourpassword;"
```

#### 2. **JWT Authentication Issues**
**Symptoms**: `401 Unauthorized` even with valid token

**Solutions**:
- Verify token hasn't expired
- Check token signature matches server secret
- Ensure `Authorization` header format: `Bearer {token}`
- Confirm user account is active

#### 3. **Performance Issues**
**Symptoms**: Slow API responses, high database CPU

**Solutions**:
```sql
-- Identify slow queries
SHOW PROCESSLIST;
EXPLAIN SELECT * FROM Appointments WHERE PatientId = 1;

-- Add missing indexes
CREATE INDEX IX_Appointments_PatientId ON Appointments(PatientId);
CREATE INDEX IX_Appointments_DoctorId_Date ON Appointments(DoctorId, AppointmentDate);
```

#### 4. **Memory Leaks**
**Symptoms**: Increasing memory usage, application crashes

**Solutions**:
```csharp
// Dispose objects properly
public async Task ProcessData()
{
    using (var stream = new MemoryStream())
    using (var reader = new StreamReader(stream))
    {
        // Process data
    }
}

// Use IAsyncDisposable for async cleanup
public class DataProcessor : IAsyncDisposable
{
    private HttpClient _httpClient;
    
    public async ValueTask DisposeAsync()
    {
        if (_httpClient != null)
        {
            _httpClient.Dispose();
            _httpClient = null;
        }
    }
}
```

### Logging and Monitoring

#### Log Levels Configuration
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information",
      "Microsoft.EntityFrameworkCore.Database.Command": "Warning",
      "HealthAidAPI": "Debug"
    }
  }
}
```

#### Structured Logging
```csharp
public class AppointmentService
{
    private readonly ILogger<AppointmentService> _logger;
    
    public async Task CreateAppointment(CreateAppointmentDto dto)
    {
        _logger.LogInformation(
            "Creating appointment for patient {PatientId} with doctor {DoctorId}",
            dto.PatientId, dto.DoctorId);
        
        try
        {
            // Business logic
        }
        catch (Exception ex)
        {
            _logger.LogError(ex,
                "Failed to create appointment. PatientId: {PatientId}, DoctorId: {DoctorId}",
                dto.PatientId, dto.DoctorId);
            throw;
        }
    }
}
```

#### Health Check Monitoring
```bash
# Check API health
curl https://api.healthaid.org/health

# Check database connectivity
curl https://api.healthaid.org/health/ready

# Detailed health information
curl https://api.healthaid.org/health/details
```

### Debugging Tips

#### 1. **Enable Detailed Errors**
```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
        app.UseDatabaseErrorPage();
    }
    else
    {
        app.UseExceptionHandler("/error");
        app.UseHsts();
    }
}
```

#### 2. **Use Swagger for Testing**
- Navigate to `/swagger` for interactive API documentation
- Test endpoints with sample data
- View request/response schemas

#### 3. **Postman Collection**
- Import `HealthAidAPI.postman_collection.json`
- Use environment variables for different configurations
- Run automated test suites

#### 4. **Database Debugging**
```sql
-- Monitor slow queries
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 2;

-- Check locks
SHOW ENGINE INNODB STATUS;

-- Analyze query performance
ANALYZE TABLE Appointments;
```

### Support Channels

1. **Documentation**: Complete API documentation at `/swagger`
2. **GitHub Issues**: Report bugs and feature requests
3. **Email Support**: api-support@healthaid.org
4. **Emergency Contact**: For production issues: +1-800-HEALTH-AID
5. **Slack Channel**: #healthaid-api-support

---

## Conclusion

The HealthAid API represents a comprehensive healthcare platform designed with scalability, security, and maintainability in mind. With over 167 endpoints across 25+ domains, it provides a robust foundation for digital healthcare services in challenging environments.

### Key Achievements:
1. **Comprehensive Coverage**: All core healthcare domains addressed
2. **Enterprise-Grade Security**: JWT authentication, role-based authorization, data encryption
3. **High Performance**: Optimized queries, caching strategy, async operations
4. **Scalable Architecture**: Docker containerization, horizontal scaling support
5. **Developer-Friendly**: Complete documentation, testing suite, CI/CD pipeline

### Future Enhancements:
1. **Real-time Features**: WebSocket support for live consultations
2. **AI Integration**: Predictive analytics for disease outbreaks
3. **Mobile Optimization**: Push notifications, offline capabilities
4. **Blockchain**: Transparent donation tracking
5. **IoT Integration**: Medical device connectivity

This documentation serves as a comprehensive guide for developers, administrators, and stakeholders working with the HealthAid API platform.