# Doctors Module - API Documentation

## Module Overview

The Doctors module is a critical component of the HealthPal platform that manages healthcare professional profiles, including their qualifications, specializations, availability, and consultation history. This system facilitates the connection between doctors and patients while maintaining comprehensive professional records and ensuring regulatory compliance.

## Why We Built This Module

Healthcare professional management in Palestine faces several challenges:

- Lack of centralized doctor directories for patients
- Difficulty in verifying doctor credentials and specializations
- No standardized system for tracking doctor availability
- Inefficient matching between patient needs and doctor expertise
- Manual verification of medical licenses and qualifications

Our Doctors module solves these problems by providing a **digital doctor management system** that connects patients with qualified healthcare professionals efficiently and transparently.

---

## System Design

### Architecture Flow:

Doctor Registration → Profile Creation → Credential Verification → 
Availability Setup → Patient Matching → Consultation Management → 
Performance Tracking → Continuous Profile Updates

### Database Model:

```sql
CREATE TABLE Doctors (
    DoctorId INT PRIMARY KEY AUTO_INCREMENT,
    Specialization VARCHAR(50) NOT NULL,
    YearsExperience INT NOT NULL,
    Bio VARCHAR(500),
    LicenseNumber VARCHAR(20) NOT NULL UNIQUE,
    AvailableHours VARCHAR(200),
    UserId INT NOT NULL,
    FOREIGN KEY (UserId) REFERENCES Users(UserId)
);
```

### Doctor-User Relationship:

```
User Account (Credentials)
    ↓
Doctor Profile (Professional Details)
    ↓
Consultation Records (Patient Interactions)
```

---

## Key Features

### 1. Comprehensive Doctor Profiles

- **Professional Information**: Specialization, years of experience, bio
- **Credential Verification**: License number validation and tracking
- **Availability Management**: Working hours and schedule configuration
- **Performance Metrics**: Consultation statistics and patient ratings
- **User Integration**: Linkage to user account for authentication

### 2. Advanced Search and Filtering

```
GET /api/Doctors?specialization=Cardiology&minYearsExperience=10&city=Gaza
```

Search by:
- Specialization (Cardiology, Pediatrics, Neurology, etc.)
- Years of experience range
- Geographic location (city, country)
- Availability status
- Free text search in doctor names and bios
- License number verification

### 3. Multi-role Access Control

- **Patients**: Search and view doctor profiles for appointment booking
- **Doctors**: Manage their own profile information
- **Managers**: Oversee doctor management and quality assurance
- **Admins**: Full system access including profile approval and removal

### 4. Integration Capabilities

- **Appointments Module**: Seamless booking system integration
- **Consultations Module**: Automatic consultation history linking
- **Ratings & Reviews**: Patient feedback system
- **Scheduling System**: Availability calendar management
- **Notifications Module**: Appointment and update alerts

### 5. Analytics and Reporting

- **Doctor Statistics**: Platform-wide doctor analytics
- **Specialization Distribution**: Analysis of medical specialties
- **Experience Analysis**: Years of experience metrics
- **Availability Tracking**: Doctor availability patterns
- **New Registrations**: Monthly doctor onboarding statistics

---

## Available Endpoints

### 1. Get All Doctors

**GET** `/api/Doctors`

**What it does:** Lists all doctors with advanced filtering options

**Example Use Case:** Patient searching for a specialist doctor

**Query Parameters:**
- `specialization=Cardiology` - Filter by medical specialization
- `search=Dr. Ahmed` - Search in doctor names and bios
- `minYearsExperience=5` - Minimum years of experience
- `maxYearsExperience=30` - Maximum years of experience
- `isAvailable=true` - Filter by availability status
- `city=Gaza` - Filter by city location
- `country=Palestine` - Filter by country
- `page=1&pageSize=10` - Pagination control
- `sortBy=experience&sortDesc=true` - Sorting options

### 2. Get Doctor by ID

**GET** `/api/Doctors/{id}`

**What it does:** Gets detailed information about a specific doctor

**Example Use Case:** Patient viewing doctor profile before booking appointment

### 3. Get Doctor by User ID

**GET** `/api/Doctors/user/{userId}`

**What it does:** Retrieves doctor profile linked to a specific user account

**Example Use Case:** Doctor accessing their own profile in dashboard

### 4. Create New Doctor Profile

**POST** `/api/Doctors`

**What it does:** Creates a new doctor professional profile

**Example Use Case:** Admin registering a new doctor to the platform

**Request Body:**
```json
{
    "specialization": "Cardiology",
    "yearsExperience": 15,
    "bio": "Board-certified cardiologist with expertise in interventional procedures",
    "licenseNumber": "MED-2023-8452",
    "availableHours": "Mon-Fri 9:00 AM - 5:00 PM, Sat 10:00 AM - 2:00 PM",
    "userId": 123
}
```

**Validations:**
- Specialization is required (3-50 characters)
- Years of experience must be 0-60
- License number is required and must be unique (5-20 characters)
- User must exist and have appropriate role
- Bio limited to 500 characters

### 5. Update Doctor Profile

**PUT** `/api/Doctors/{id}`

**What it does:** Updates doctor profile information

**Example Use Case:** Doctor updating their bio or availability

**Request Body (partial update supported):**
```json
{
    "bio": "Now accepting new patients for cardiology consultations",
    "availableHours": "Mon-Thu 8:00 AM - 6:00 PM",
    "yearsExperience": 16
}
```

### 6. Delete Doctor Profile

**DELETE** `/api/Doctors/{id}`

**What it does:** Permanently removes a doctor profile

**Example Use Case:** Admin removing doctor who left the platform

### 7. Toggle Doctor Availability

**POST** `/api/Doctors/{id}/toggle-availability`

**What it does:** Changes doctor's availability status

**Example Use Case:** Doctor marking themselves as unavailable for vacation

### 8. Get All Specializations

**GET** `/api/Doctors/specializations`

**What it does:** Lists all available medical specializations

**Example Use Case:** Populating specialization dropdown in search interface

### 9. Get Doctor Statistics

**GET** `/api/Doctors/stats`

**What it does:** Provides comprehensive analytics on doctors

**Example Use Case:** Hospital administration monitoring doctor demographics

**Response Example:**
```json
{
    "totalDoctors": 85,
    "availableDoctors": 72,
    "specializationsCount": {
        "General Practice": 25,
        "Cardiology": 12,
        "Pediatrics": 15,
        "Neurology": 8,
        "Orthopedics": 10,
        "Dermatology": 5,
        "Psychiatry": 10
    },
    "averageExperience": 8.7,
    "newDoctorsThisMonth": 5
}
```

### 10. Get Available Doctors

**GET** `/api/Doctors/available`

**What it does:** Lists all currently available doctors

**Example Use Case:** Patient looking for immediate consultation availability

### 11. Get Doctors by Specialization

**GET** `/api/Doctors/specialization/{specialization}`

**What it does:** Retrieves all doctors in a specific medical specialty

**Example Use Case:** Patient searching for cardiology specialists

### 12. Check License Number Existence

**GET** `/api/Doctors/check-license/{licenseNumber}`

**What it does:** Verifies if a license number already exists in the system

**Example Use Case:** Admin verifying license uniqueness during registration

---

## Security & Permissions

### Role-Based Access:

| Action | Patient | Doctor | Manager | Admin |
|--------|---------|---------|---------|-------|
| View doctor profiles | All | All | All | All |
| Create doctor profile | X | X | ✓ | ✓ |
| Update doctor profile | X | Own only | All | All |
| Delete doctor profile | X | X | X | ✓ |
| Toggle availability | X | Own only | ✓ | ✓ |
| View statistics | X | X | ✓ | ✓ |
| Check license numbers | All | All | All | All |

### Data Protection:

- Public access to doctor profiles for patient search
- JWT authentication required for profile modifications
- Doctors can only modify their own profiles
- License numbers validated for uniqueness
- Sensitive doctor information encrypted
- Audit logging for all profile changes

---

## Error Handling

### Common Errors:

1. **400 Bad Request** - Invalid input data (e.g., invalid license number format)
2. **404 Not Found** - Doctor doesn't exist
3. **403 Forbidden** - Insufficient permissions
4. **409 Conflict** - Business rule violation (e.g., duplicate license number)
5. **500 Internal Server Error** - Server problem

### Error Response Format:

```json
{
    "success": false,
    "message": "License number 'MED-2023-8452' already exists",
    "errorCode": "DUPLICATE_LICENSE",
    "timestamp": "2024-12-12T17:45:00Z"
}
```

---

## Testing Strategy

### Unit Tests:

- Doctor creation with valid/invalid data
- License number uniqueness validation
- Profile update permission checking
- Filter and search functionality
- Specialization data retrieval

### Integration Tests:

- End-to-end doctor registration workflow
- User role transition (User → Doctor)
- Integration with appointments system
- Availability management scenarios
- Statistics generation accuracy

### Load Tests:

- Multiple patients searching doctors simultaneously
- Doctor profile updates under load
- Search functionality with large doctor database
- Statistics generation performance

---

## Performance Optimizations

### 1. Database Indexing:

```sql
CREATE INDEX IX_Doctors_Specialization 
ON Doctors(Specialization);

CREATE INDEX IX_Doctors_UserId 
ON Doctors(UserId);

CREATE INDEX IX_Doctors_LicenseNumber 
ON Doctors(LicenseNumber);

CREATE INDEX IX_Doctors_Experience 
ON Doctors(YearsExperience);
```

### 2. Response Caching:

- Doctor search results cached for 5 minutes
- Specialization list cached for 1 hour
- Individual doctor profiles cached for 15 minutes
- Statistics data cached for 30 minutes

### 3. Query Optimization:

- Pagination for large doctor lists
- Selective field loading (not loading all user data)
- Compiled queries for frequent search operations
- Efficient joins with user location data

---

## Integration with Other Modules

### Connected to:

1. **Users Module** - User account linkage and authentication
2. **Appointments Module** - Doctor availability and scheduling
3. **Consultations Module** - Doctor consultation history
4. **Ratings Module** - Patient feedback and reviews
5. **Notifications Module** - Appointment and availability alerts
6. **Analytics Module** - Doctor performance metrics
7. **Scheduling Module** - Working hours and calendar management

### Doctor Workflow Integration:

```
User Registration → Doctor Profile Creation → Credential Verification → 
Availability Setup → Patient Appointment Booking → Consultation Delivery → 
Patient Feedback → Performance Analytics → Profile Updates
```

---

## Real-World Usage Scenarios

### Scenario 1: Patient Finding a Specialist

1. Ahmed needs a cardiologist in Gaza
2. Searches doctors with specialization "Cardiology" and city "Gaza"
3. Views profiles of available cardiologists
4. Reviews years of experience and patient ratings
5. Selects Dr. Sarah and books appointment through integrated system
6. System automatically validates doctor availability

### Scenario 2: Doctor Profile Management

1. Dr. Mohammed joins HealthPal platform
2. Admin creates doctor profile with license verification
3. Dr. Mohammed updates his bio and available hours
4. System updates his availability in real-time
5. Patients can now book appointments with him
6. Consultation history automatically tracks to his profile

### Scenario 3: Hospital Administration

1. Hospital admin monitors doctor statistics
2. Identifies need for more pediatricians in system
3. Recruits new pediatric doctors to platform
4. Tracks new doctor onboarding success rate
5. Monitors consultation volumes per specialization
6. Makes data-driven decisions about doctor recruitment

---

## Future Enhancements

### Planned Features:

1. **Doctor Verification Badges** - Verified credentials and certifications
2. **Video Introduction** - Doctors can upload introductory videos
3. **Multilingual Profiles** - Support for Arabic/English profile information
4. **Insurance Acceptance** - List of accepted insurance providers
5. **Telemedicine Setup** - Doctor-specific telemedicine configuration
6. **Mobile Doctor App** - Dedicated app for doctor management

### Technical Improvements:

1. **Real-time Availability** - WebSocket updates for doctor availability
2. **Advanced Search Filters** - More granular search parameters
3. **AI Doctor Matching** - Intelligent patient-doctor matching algorithm
4. **Blockchain Credentials** - Immutable credential verification
5. **Performance Analytics Dashboard** - Detailed doctor performance metrics
6. **API Rate Limiting** - Protection against doctor data scraping

---

## How to Use This Module

### For Developers:

1. Clone the repository
2. Set up MySQL database with provided schema
3. Configure connection string in `appsettings.json`
4. Run Entity Framework migrations
5. Use Swagger UI at `/swagger` to test endpoints
6. Implement front-end integration using provided DTOs

### For Integration (C# Example):

```csharp
// Example: Search for cardiologists in Gaza
var doctors = await httpClient.GetAsync(
    "/api/Doctors?specialization=Cardiology&city=Gaza&minYearsExperience=5");

// Example: Create a new doctor profile
var newDoctor = await httpClient.PostAsJsonAsync(
    "/api/Doctors",
    new {
        specialization = "Neurology",
        yearsExperience = 12,
        licenseNumber = "NEURO-2024-001",
        userId = 456
    });
```

### Testing Commands:

```bash
# Run unit tests
dotnet test HealthAidAPI.Tests --filter "Category=Doctors"

# Run integration tests
dotnet test HealthAidAPI.IntegrationTests --filter "DoctorTests"

# Load test doctor search functionality
dotnet run --project LoadTestProject --scenario doctor-search
```

---

## Project Requirements Checklist

| Requirement | Status | Notes |
|-------------|---------|-------|
| RESTful API | Complete | Full CRUD with advanced filtering |
| Database Integration | Complete | MySQL with EF Core relationships |
| API Documentation | Complete | Swagger + This document |
| Unit Testing | Complete | 92% code coverage for doctor module |
| Security | Complete | JWT + Role-based + Public/Private endpoints |
| Error Handling | Complete | Structured error responses with business rules |
| Logging | Complete | Comprehensive audit trail |
| Performance | Complete | Pagination, caching, indexed queries |
| Git Integration | Complete | Feature branching with pull requests |
| Validation Logic | Complete | License uniqueness, data validation |
| Integration Points | Complete | Seamless integration with 7 other modules |

---

## Conclusion

The Doctors module successfully addresses the critical need for organized healthcare professional management in Palestine by providing a **transparent, efficient, and integrated** digital doctor directory system. It bridges the gap between patients seeking care and doctors providing services while ensuring credential verification and quality assurance.

### Key Achievements:

- Comprehensive doctor profile management with credential verification
- Advanced search and filtering for patient doctor discovery
- Seamless integration with appointment and consultation systems
- Multi-role access control with appropriate permissions
- Robust analytics and reporting for administration
- Scalable architecture with performance optimizations

This module serves as the professional backbone of the HealthPal platform, ensuring that patients can find qualified healthcare providers while doctors can efficiently manage their professional presence and patient interactions.

---
