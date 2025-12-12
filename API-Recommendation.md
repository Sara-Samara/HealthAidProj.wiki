# Recommendation System - API Documentation

## Overview
The Recommendation System is an intelligent module that provides personalized doctor recommendations based on patient health profiles. It uses health data, doctor specializations, and historical ratings to suggest the most suitable healthcare providers for each patient's specific needs.

---

## Table of Contents
1. [System Architecture](#system-architecture)
2. [Models](#models)
3. [Data Transfer Objects (DTOs)](#data-transfer-objects-dtos)
4. [API Endpoints](#api-endpoints)
5. [Service Layer](#service-layer)
6. [Recommendation Algorithm](#recommendation-algorithm)
7. [Health Profile Management](#health-profile-management)
8. [Authorization & Security](#authorization--security)
9. [Error Handling](#error-handling)
10. [Database Schema](#database-schema)
11. [Integration Points](#integration-points)
12. [Performance Considerations](#performance-considerations)
13. [Testing Strategy](#testing-strategy)
14. [Future Enhancements](#future-enhancements)

---

## System Architecture

### Components:
```
┌─────────────────────────────────────────────────────────────┐
│                    Recommendation Module                     │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌───────────────────┐   │
│  │   Controller │  │    Service   │  │    Data Models    │   │
│  └─────────────┘  └─────────────┘  └───────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Recommendation Engine                     │  │
│  │  • Match Scoring                                      │  │
│  │  • Priority Ranking                                  │  │
│  │  • Personalization Logic                             │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow:
1. **Input**: Patient health profile + Doctor database
2. **Processing**: Match scoring algorithm
3. **Output**: Ranked doctor recommendations
4. **Storage**: Recommendations persisted for future reference

---

## Models

### 1. DoctorRecommendation Entity
Stores generated recommendations for patients.

#### Properties:
| Property | Type | Constraints | Description |
|----------|------|-------------|-------------|
| Id | int | PK, Identity | Unique identifier |
| PatientId | int | Required, FK | Reference to patient |
| DoctorId | int | Required, FK | Reference to doctor |
| RecommendationType | string | Max 50 chars | Type of recommendation |
| Reason | string | Text field | Explanation for recommendation |
| MatchScore | decimal(5,4) | 0.0000-1.0000 | Compatibility score (0-1) |
| Priority | string | Max 20 chars | High/Medium/Low priority |
| IsViewed | bool | Default: false | Whether patient has seen it |
| CreatedAt | DateTime | Auto-generated | Creation timestamp |
| Patient | Patient | Navigation | Patient entity |
| Doctor | Doctor | Navigation | Doctor entity |

#### Recommendation Types:
- `Consultation`: General doctor consultation
- `Specialist`: Specialist referral
- `FollowUp`: Follow-up appointment
- `Emergency`: Urgent care recommendation
- `Preventive`: Preventive care suggestion

#### Priority Levels:
- `High`: Critical/urgent recommendations
- `Medium`: Important but not urgent
- `Low`: Optional/suggestive recommendations

### 2. PatientHealthProfile Entity
Stores comprehensive health information for patients.

#### Properties:
| Property | Type | Constraints | Description |
|----------|------|-------------|-------------|
| Id | int | PK, Identity | Unique identifier |
| PatientId | int | Required, FK | Reference to patient |
| BloodType | string | Max 5 chars | A+, B-, O+, AB+, etc. |
| Height | decimal(5,2) | 0-300 cm | Height in centimeters |
| Weight | decimal(5,2) | 0-500 kg | Weight in kilograms |
| ChronicDiseases | string | Text field | Comma-separated list |
| Allergies | string | Text field | Comma-separated list |
| Medications | string | Text field | Current medications |
| FamilyMedicalHistory | string | Text field | Hereditary conditions |
| Lifestyle | string | Max 50 chars | Activity level, diet, etc. |
| Smoking | bool | Default: false | Smoking status |
| Alcohol | bool | Default: false | Alcohol consumption |
| LastCheckup | DateTime? | Date only | Last medical checkup |
| EmergencyContactName | string | Max 255 chars | Emergency contact |
| EmergencyContactNumber | string | Max 20 chars | Contact phone number |
| CreatedAt | DateTime | Auto-generated | Creation timestamp |
| UpdatedAt | DateTime | Auto-updated | Last update timestamp |
| Patient | Patient | Navigation | Patient entity |

#### Lifestyle Categories:
- `Sedentary`: Little to no exercise
- `LightlyActive`: Light exercise 1-3 days/week
- `ModeratelyActive`: Moderate exercise 3-5 days/week
- `VeryActive`: Hard exercise 6-7 days/week
- `ExtremelyActive`: Very hard exercise, physical job

---

## Data Transfer Objects (DTOs)

### 1. CreateHealthProfileDto
Used for creating new health profiles.

#### Properties:
```csharp
public int PatientId { get; set; }                // Required
public string BloodType { get; set; }             // Max 5 chars
public decimal? Height { get; set; }              // 0-300 cm
public decimal? Weight { get; set; }              // 0-500 kg
public string ChronicDiseases { get; set; }       // Optional
public string Allergies { get; set; }             // Optional
public string Medications { get; set; }           // Optional
public string FamilyMedicalHistory { get; set; }  // Optional
public string Lifestyle { get; set; }             // Max 50 chars
public bool Smoking { get; set; }                 // Default: false
public bool Alcohol { get; set; }                 // Default: false
public DateTime? LastCheckup { get; set; }        // Optional
public string EmergencyContactName { get; set; }  // Max 255 chars
public string EmergencyContactNumber { get; set; } // Max 20 chars
```

### 2. UpdateHealthProfileDto
Used for partial updates to health profiles.

#### Properties:
```csharp
// All properties are optional for partial updates
public string? BloodType { get; set; }
public decimal? Height { get; set; }
public decimal? Weight { get; set; }
public string? ChronicDiseases { get; set; }
public string? Allergies { get; set; }
public string? Medications { get; set; }
public string? FamilyMedicalHistory { get; set; }
public string? Lifestyle { get; set; }
public bool? Smoking { get; set; }
public bool? Alcohol { get; set; }
public DateTime? LastCheckup { get; set; }
public string? EmergencyContactName { get; set; }
public string? EmergencyContactNumber { get; set; }
```

### 3. PatientHealthProfileDto
Returned when fetching health profiles.

#### Properties:
```csharp
public int Id { get; set; }
public int PatientId { get; set; }
public string BloodType { get; set; }
public decimal? Height { get; set; }
public decimal? Weight { get; set; }
public string ChronicDiseases { get; set; }
public string Allergies { get; set; }
public string Medications { get; set; }
public string FamilyMedicalHistory { get; set; }
public string Lifestyle { get; set; }
public bool Smoking { get; set; }
public bool Alcohol { get; set; }
public DateTime? LastCheckup { get; set; }
public string EmergencyContactName { get; set; }
public string EmergencyContactNumber { get; set; }
public DateTime CreatedAt { get; set; }
public DateTime UpdatedAt { get; set; }
```

### 4. DoctorRecommendationDto
Returned for doctor recommendations.

#### Properties:
```csharp
public int Id { get; set; }
public int PatientId { get; set; }
public int DoctorId { get; set; }
public string DoctorName { get; set; }           // "FirstName LastName"
public string Specialization { get; set; }       // Doctor's specialty
public string RecommendationType { get; set; }   // Type of recommendation
public string Reason { get; set; }               // Explanation
public decimal MatchScore { get; set; }          // 0.0000-1.0000
public string Priority { get; set; }             // High/Medium/Low
public bool IsViewed { get; set; }               // View status
public DateTime CreatedAt { get; set; }          // Creation time
```

### 5. RecommendationFilterDto
Used for filtering recommendations (extensible).

#### Properties:
```csharp
public int? PatientId { get; set; }
public int? DoctorId { get; set; }
public string? Priority { get; set; }
public bool? IsViewed { get; set; }
public DateTime? CreatedFrom { get; set; }
public DateTime? CreatedTo { get; set; }
public int Page { get; set; } = 1;
public int PageSize { get; set; } = 10;
public string? SortBy { get; set; }
public bool SortDesc { get; set; } = false;
```

---

## API Endpoints

### Base URL: `/api/Recommendation`

### 1. GET `/doctors/{patientId}`
**Description:** Generate new doctor recommendations for a patient based on their health profile.

**Authorization:** Patient, Doctor, Admin

**Response:** `200 OK` with `List<DoctorRecommendationDto>`

**Logic:**
- Fetches patient health profile
- Retrieves all available doctors
- Calculates match scores for each doctor
- Generates 5 top recommendations
- Stores recommendations in database
- Returns DTOs with doctor details

**Example Response:**
```json
{
  "success": true,
  "message": "Doctor recommendations generated successfully",
  "data": [
    {
      "id": 1,
      "patientId": 123,
      "doctorId": 456,
      "doctorName": "Dr. Sarah Johnson",
      "specialization": "Cardiology",
      "recommendationType": "Consultation",
      "reason": "Doctor specializes in Cardiology with rating 4.8",
      "matchScore": 0.85,
      "priority": "High",
      "isViewed": false,
      "createdAt": "2024-01-15T10:30:00Z"
    }
  ]
}
```

### 2. GET `/recommendations/{patientId}`
**Description:** Retrieve stored (unviewed) recommendations for a patient.

**Authorization:** Patient, Doctor, Admin

**Response:** `200 OK` with `List<DoctorRecommendationDto>`

**Logic:**
- Fetches recommendations where `IsViewed = false`
- Includes doctor information
- Orders by match score (descending)
- Returns unviewed recommendations only

**Example Request:**
```http
GET /api/Recommendation/recommendations/123
Authorization: Bearer {patient-token}
```

### 3. POST `/health-profile`
**Description:** Create a new health profile for a patient.

**Authorization:** Patient, Doctor, Admin

**Request Body:** `CreateHealthProfileDto`

**Response:** `201 Created` with `PatientHealthProfileDto`

**Validation:**
- Patient must exist
- Blood type format validation
- Height/weight range validation
- Required fields validation

**Example Request:**
```json
{
  "patientId": 123,
  "bloodType": "A+",
  "height": 175.5,
  "weight": 70.2,
  "chronicDiseases": "Hypertension,Type 2 Diabetes",
  "allergies": "Penicillin,Peanuts",
  "medications": "Lisinopril 10mg, Metformin 500mg",
  "lifestyle": "ModeratelyActive",
  "smoking": false,
  "alcohol": true,
  "lastCheckup": "2024-01-10",
  "emergencyContactName": "John Smith",
  "emergencyContactNumber": "+1234567890"
}
```

### 4. GET `/health-profile/{patientId}`
**Description:** Retrieve a patient's health profile.

**Authorization:** Patient (own profile), Doctor, Admin

**Response:** `200 OK` with `PatientHealthProfileDto` or `404 Not Found`

**Access Control:**
- Patients can view their own profile
- Doctors can view their patients' profiles
- Admins can view all profiles

### 5. PUT `/health-profile/{patientId}`
**Description:** Update an existing health profile.

**Authorization:** Patient (own profile), Doctor, Admin

**Request Body:** `UpdateHealthProfileDto` (partial updates supported)

**Response:** `200 OK` with updated `PatientHealthProfileDto`

**Logic:**
- Updates only provided fields
- Sets `UpdatedAt` timestamp
- Returns complete updated profile

---

## Service Layer

### IRecommendationService Interface

#### Methods:
```csharp
Task<List<DoctorRecommendationDto>> GenerateDoctorRecommendationsAsync(int patientId);
Task<List<DoctorRecommendationDto>> GetStoredRecommendationsAsync(int patientId);
Task<PatientHealthProfileDto> CreateHealthProfileAsync(CreateHealthProfileDto dto);
Task<PatientHealthProfileDto?> GetHealthProfileAsync(int patientId);
Task<PatientHealthProfileDto?> UpdateHealthProfileAsync(int patientId, UpdateHealthProfileDto dto);
```

### RecommendationService Implementation

#### Key Features:
1. **Recommendation Generation**:
   - Fetches patient health profile
   - Retrieves all doctors with their ratings
   - Calculates match scores
   - Generates top 5 recommendations
   - Stores results for future reference

2. **Health Profile Management**:
   - CRUD operations for health profiles
   - Partial update support
   - Automatic timestamp updates
   - Data validation and sanitization

3. **Data Access**:
   - Entity Framework Core with eager loading
   - Efficient query optimization
   - Transaction management for data integrity

---

## Recommendation Algorithm

### Current Implementation:
```csharp
private decimal CalculateMatchScore(Patient patient, Doctor doctor)
{
    decimal score = 0.5m; // Base score
    
    // 1. Doctor Rating Weight (30%)
    var ratingScore = GetDoctorRatingScore(doctor);
    score += ratingScore * 0.3m;
    
    // 2. Specialization Match (40%)
    var specializationScore = GetSpecializationMatchScore(patient, doctor);
    score += specializationScore * 0.4m;
    
    // 3. Availability Score (20%)
    var availabilityScore = GetAvailabilityScore(doctor);
    score += availabilityScore * 0.2m;
    
    // 4. Location Proximity (10%) - Future enhancement
    var locationScore = GetLocationScore(patient, doctor);
    score += locationScore * 0.1m;
    
    return Math.Min(Math.Max(score, 0.0m), 1.0m);
}
```

### Scoring Components:

#### 1. Doctor Rating Score
```csharp
private decimal GetDoctorRatingScore(Doctor doctor)
{
    var averageRating = _context.Ratings
        .Where(r => r.TargetType == "Doctor" && r.TargetId == doctor.DoctorId)
        .Select(r => (double?)r.Value)
        .AverageAsync() ?? 0;
    
    // Normalize to 0-1 scale (assuming 1-5 star rating)
    return (decimal)averageRating / 5.0m;
}
```

#### 2. Specialization Match Score
```csharp
private decimal GetSpecializationMatchScore(Patient patient, Doctor doctor)
{
    var healthProfile = GetPatientHealthProfile(patient.PatientId);
    
    // Check if doctor's specialization matches patient's conditions
    if (healthProfile == null) return 0.3m;
    
    // Example: Cardiologist for heart conditions
    if (doctor.Specialization.Contains("Cardio") && 
        healthProfile.ChronicDiseases.Contains("Hypertension"))
        return 0.9m;
    
    // Example: Endocrinologist for diabetes
    if (doctor.Specialization.Contains("Endocrino") && 
        healthProfile.ChronicDiseases.Contains("Diabetes"))
        return 0.8m;
    
    return 0.3m; // Default score for non-specific matches
}
```

#### 3. Availability Score
```csharp
private decimal GetAvailabilityScore(Doctor doctor)
{
    var upcomingAppointments = _context.MentalSupportSessions
        .Count(s => s.DoctorId == doctor.DoctorId && 
                   s.Date > DateTime.UtcNow && 
                   s.Status == "Scheduled");
    
    // Higher score for doctors with fewer appointments
    if (upcomingAppointments < 5) return 0.9m;
    if (upcomingAppointments < 10) return 0.7m;
    if (upcomingAppointments < 15) return 0.5m;
    return 0.3m;
}
```

### Priority Determination:
```csharp
private string DeterminePriority(decimal matchScore, PatientHealthProfile profile)
{
    // High priority for critical conditions
    if (profile.ChronicDiseases.Contains("Heart Disease") || 
        profile.ChronicDiseases.Contains("Cancer"))
        return "High";
    
    // Medium priority for chronic conditions
    if (profile.ChronicDiseases.Contains("Diabetes") || 
        profile.ChronicDiseases.Contains("Hypertension"))
        return matchScore > 0.7m ? "High" : "Medium";
    
    // Low priority for general wellness
    return matchScore > 0.8m ? "Medium" : "Low";
}
```

---

## Health Profile Management

### Data Structure:

#### Blood Type System:
```
A+, A-, B+, B-, AB+, AB-, O+, O-
```

#### Chronic Diseases Format:
```json
"Hypertension, Type 2 Diabetes, Asthma"
```

#### Allergies Format:
```json
"Penicillin, Peanuts, Latex, Pollen"
```

#### Medications Format:
```json
"Lisinopril 10mg daily, Metformin 500mg twice daily"
```

#### Lifestyle Categories:
```csharp
public enum LifestyleCategory
{
    Sedentary,          // Little to no exercise
    LightlyActive,      // Light exercise 1-3 days/week
    ModeratelyActive,   // Moderate exercise 3-5 days/week
    VeryActive,         // Hard exercise 6-7 days/week
    ExtremelyActive     // Very hard exercise, physical job
}
```

### Health Metrics Calculations:

#### BMI Calculation:
```csharp
public decimal? CalculateBMI(decimal height, decimal weight)
{
    if (height <= 0 || weight <= 0) return null;
    
    // Convert height from cm to meters
    decimal heightMeters = height / 100;
    
    // BMI = weight(kg) / height(m)^2
    return weight / (heightMeters * heightMeters);
}

public string GetBMICategory(decimal bmi)
{
    if (bmi < 18.5m) return "Underweight";
    if (bmi < 25m) return "Normal weight";
    if (bmi < 30m) return "Overweight";
    return "Obese";
}
```

#### Health Risk Assessment:
```csharp
public List<string> AssessHealthRisks(PatientHealthProfile profile)
{
    var risks = new List<string>();
    
    // Smoking risk
    if (profile.Smoking)
        risks.Add("High risk of cardiovascular disease and lung cancer");
    
    // Obesity risk
    if (profile.Height.HasValue && profile.Weight.HasValue)
    {
        var bmi = CalculateBMI(profile.Height.Value, profile.Weight.Value);
        if (bmi > 30m)
            risks.Add("Obesity-related health risks");
    }
    
    // Chronic disease risks
    if (!string.IsNullOrEmpty(profile.ChronicDiseases))
    {
        if (profile.ChronicDiseases.Contains("Diabetes"))
            risks.Add("Diabetes management required");
        if (profile.ChronicDiseases.Contains("Hypertension"))
            risks.Add("Blood pressure monitoring needed");
    }
    
    return risks;
}
```

---

## Authorization & Security

### Access Matrix:

| Endpoint | Patient (Own Data) | Doctor | Admin | Notes |
|----------|-------------------|--------|-------|-------|
| GET /doctors/{id} | ✓ | ✓ | ✓ | Generate recommendations |
| GET /recommendations/{id} | ✓ | ✓ | ✓ | View stored recommendations |
| POST /health-profile | ✓ | ✓ | ✓ | Create profile |
| GET /health-profile/{id} | ✓ | ✓ | ✓ | Patients only own profile |
| PUT /health-profile/{id} | ✓ | ✓ | ✓ | Patients only own profile |

### Security Measures:

#### 1. Data Privacy:
```csharp
[Authorize]
public class RecommendationController : ControllerBase
{
    // Controller methods with role-based authorization
}

// Patient-specific authorization check
private async Task<bool> CanAccessPatientData(int patientId, string userId)
{
    var user = await _userManager.FindByIdAsync(userId);
    
    if (await _userManager.IsInRoleAsync(user, "Admin"))
        return true;
    
    if (await _userManager.IsInRoleAsync(user, "Doctor"))
    {
        // Check if patient is assigned to this doctor
        return await _context.PatientDoctors
            .AnyAsync(pd => pd.PatientId == patientId && 
                           pd.DoctorId == GetDoctorIdFromUserId(userId));
    }
    
    if (await _userManager.IsInRoleAsync(user, "Patient"))
    {
        // Patients can only access their own data
        var patient = await _context.Patients
            .FirstOrDefaultAsync(p => p.UserId == userId);
        return patient?.PatientId == patientId;
    }
    
    return false;
}
```

#### 2. Data Encryption:
```csharp
// Sensitive fields should be encrypted
public class PatientHealthProfile
{
    [Encrypted]
    public string Medications { get; set; }
    
    [Encrypted]
    public string FamilyMedicalHistory { get; set; }
}
```

#### 3. Audit Logging:
```csharp
private void LogHealthProfileAccess(int patientId, string userId, string action)
{
    _logger.LogInformation(
        "Health Profile {Action}: PatientId={PatientId}, UserId={UserId}, Time={Timestamp}",
        action, patientId, userId, DateTime.UtcNow);
}
```

---

## Error Handling

### Response Format:
```json
{
  "success": false,
  "message": "Error description",
  "data": null,
  "errorCode": "HEALTH_PROFILE_NOT_FOUND"
}
```

### Custom Exceptions:

#### 1. HealthProfileNotFoundException:
```csharp
public class HealthProfileNotFoundException : Exception
{
    public int PatientId { get; }
    
    public HealthProfileNotFoundException(int patientId)
        : base($"Health profile not found for patient ID {patientId}")
    {
        PatientId = patientId;
    }
}
```

#### 2. InvalidHealthDataException:
```csharp
public class InvalidHealthDataException : Exception
{
    public string FieldName { get; }
    public object InvalidValue { get; }
    
    public InvalidHealthDataException(string fieldName, object invalidValue, string message)
        : base(message)
    {
        FieldName = fieldName;
        InvalidValue = invalidValue;
    }
}
```

### Global Exception Handler:
```csharp
public class GlobalExceptionHandler : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        var response = exception switch
        {
            HealthProfileNotFoundException ex => new
            {
                StatusCode = StatusCodes.Status404NotFound,
                Message = ex.Message,
                ErrorCode = "HEALTH_PROFILE_NOT_FOUND"
            },
            InvalidHealthDataException ex => new
            {
                StatusCode = StatusCodes.Status400BadRequest,
                Message = ex.Message,
                ErrorCode = "INVALID_HEALTH_DATA"
            },
            _ => new
            {
                StatusCode = StatusCodes.Status500InternalServerError,
                Message = "An unexpected error occurred",
                ErrorCode = "INTERNAL_SERVER_ERROR"
            }
        };
        
        httpContext.Response.StatusCode = response.StatusCode;
        await httpContext.Response.WriteAsJsonAsync(new
        {
            success = false,
            message = response.Message,
            errorCode = response.ErrorCode
        }, cancellationToken);
        
        return true;
    }
}
```

---

## Database Schema

### DoctorRecommendations Table:
```sql
CREATE TABLE DoctorRecommendations (
    Id INT PRIMARY KEY IDENTITY(1,1),
    PatientId INT NOT NULL,
    DoctorId INT NOT NULL,
    RecommendationType NVARCHAR(50),
    Reason NVARCHAR(MAX),
    MatchScore DECIMAL(5,4) CHECK (MatchScore BETWEEN 0.0000 AND 1.0000),
    Priority NVARCHAR(20),
    IsViewed BIT DEFAULT 0,
    CreatedAt DATETIME2 DEFAULT GETUTCDATE(),
    
    FOREIGN KEY (PatientId) REFERENCES Patients(PatientId),
    FOREIGN KEY (DoctorId) REFERENCES Doctors(DoctorId),
    
    INDEX IX_DoctorRecommendations_PatientId (PatientId),
    INDEX IX_DoctorRecommendations_DoctorId (DoctorId),
    INDEX IX_DoctorRecommendations_CreatedAt (CreatedAt),
    INDEX IX_DoctorRecommendations_MatchScore (MatchScore DESC)
);
```

### PatientHealthProfiles Table:
```sql
CREATE TABLE PatientHealthProfiles (
    Id INT PRIMARY KEY IDENTITY(1,1),
    PatientId INT NOT NULL UNIQUE,
    BloodType NVARCHAR(5),
    Height DECIMAL(5,2) CHECK (Height BETWEEN 0 AND 300),
    Weight DECIMAL(5,2) CHECK (Weight BETWEEN 0 AND 500),
    ChronicDiseases NVARCHAR(MAX),
    Allergies NVARCHAR(MAX),
    Medications NVARCHAR(MAX),
    FamilyMedicalHistory NVARCHAR(MAX),
    Lifestyle NVARCHAR(50),
    Smoking BIT DEFAULT 0,
    Alcohol BIT DEFAULT 0,
    LastCheckup DATE,
    EmergencyContactName NVARCHAR(255),
    EmergencyContactNumber NVARCHAR(20),
    CreatedAt DATETIME2 DEFAULT GETUTCDATE(),
    UpdatedAt DATETIME2 DEFAULT GETUTCDATE(),
    
    FOREIGN KEY (PatientId) REFERENCES Patients(PatientId),
    
    INDEX IX_PatientHealthProfiles_PatientId (PatientId),
    INDEX IX_PatientHealthProfiles_UpdatedAt (UpdatedAt DESC)
);
```

### Data Retention Policy:
```sql
-- Archive old recommendations (older than 6 months)
CREATE PROCEDURE ArchiveOldRecommendations
AS
BEGIN
    INSERT INTO DoctorRecommendations_Archive
    SELECT * FROM DoctorRecommendations
    WHERE CreatedAt < DATEADD(MONTH, -6, GETUTCDATE());
    
    DELETE FROM DoctorRecommendations
    WHERE CreatedAt < DATEADD(MONTH, -6, GETUTCDATE());
END
```

---

## Integration Points

### 1. Integration with User Service:
```csharp
public interface IUserServiceIntegration
{
    Task<UserDto> GetUserByIdAsync(int userId);
    Task<bool> ValidatePatientDoctorRelationship(int patientId, int doctorId);
    Task<List<int>> GetPatientAssignedDoctors(int patientId);
}
```

### 2. Integration with Appointment Service:
```csharp
public interface IAppointmentServiceIntegration
{
    Task<bool> CheckDoctorAvailability(int doctorId, DateTime date);
    Task<List<DateTime>> GetDoctorAvailableSlots(int doctorId, DateTime date);
    Task<AppointmentDto> ScheduleAppointmentFromRecommendation(int recommendationId);
}
```

### 3. Integration with Notification Service:
```csharp
public interface INotificationServiceIntegration
{
    Task SendRecommendationNotification(int patientId, int recommendationId);
    Task SendHealthProfileUpdateNotification(int patientId, string updateType);
    Task SendEmergencyContactNotification(int patientId, string message);
}
```

### 4. Integration with Analytics Service:
```csharp
public interface IAnalyticsServiceIntegration
{
    Task TrackRecommendationView(int recommendationId);
    Task TrackRecommendationConversion(int recommendationId, bool scheduledAppointment);
    Task<List<RecommendationAnalyticsDto>> GetRecommendationAnalytics(int patientId);
}
```

---

## Performance Considerations

### 1. Caching Strategy:
```csharp
public class CachedRecommendationService : IRecommendationService
{
    private readonly IMemoryCache _cache;
    private readonly IRecommendationService _innerService;
    
    public async Task<List<DoctorRecommendationDto>> GetStoredRecommendationsAsync(int patientId)
    {
        var cacheKey = $"recommendations_{patientId}";
        
        return await _cache.GetOrCreateAsync(cacheKey, async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(15);
            return await _innerService.GetStoredRecommendationsAsync(patientId);
        });
    }
}
```

### 2. Database Optimization:
```sql
-- Composite index for common queries
CREATE INDEX IX_DoctorRecommendations_Patient_Viewed 
ON DoctorRecommendations(PatientId, IsViewed) 
INCLUDE (MatchScore, CreatedAt);

-- Index for health profile queries
CREATE INDEX IX_PatientHealthProfiles_Lifestyle_Smoking
ON PatientHealthProfiles(Lifestyle, Smoking, Alcohol);
```

### 3. Batch Processing:
```csharp
public async Task<List<DoctorRecommendationDto>> BatchGenerateRecommendations(List<int> patientIds)
{
    var results = new ConcurrentBag<List<DoctorRecommendationDto>>();
    
    await Parallel.ForEachAsync(patientIds, async (patientId, cancellationToken) =>
    {
        var recommendations = await GenerateDoctorRecommendationsAsync(patientId);
        results.Add(recommendations);
    });
    
    return results.SelectMany(r => r).ToList();
}
```

### 4. Performance Monitoring:
```csharp
public class RecommendationMetrics
{
    private readonly Counter<int> _recommendationCounter;
    private readonly Histogram<double> _generationTimeHistogram;
    
    public async Task<List<DoctorRecommendationDto>> GenerateWithMetrics(int patientId)
    {
        using var timer = _generationTimeHistogram.NewTimer();
        
        var recommendations = await GenerateDoctorRecommendationsAsync(patientId);
        
        _recommendationCounter.Increment(recommendations.Count);
        
        return recommendations;
    }
}
```

---

## Testing Strategy

### Unit Tests:

#### 1. Recommendation Algorithm Tests:
```csharp
[TestFixture]
public class RecommendationAlgorithmTests
{
    [Test]
    public void CalculateMatchScore_ReturnsCorrectScore()
    {
        // Arrange
        var patient = new Patient { /* ... */ };
        var doctor = new Doctor { Specialization = "Cardiology" };
        var algorithm = new RecommendationAlgorithm();
        
        // Act
        var score = algorithm.CalculateMatchScore(patient, doctor);
        
        // Assert
        Assert.That(score, Is.InRange(0.0m, 1.0m));
    }
    
    [Test]
    public void DeterminePriority_ReturnsHighForCriticalCondition()
    {
        // Arrange
        var profile = new PatientHealthProfile 
        { 
            ChronicDiseases = "Heart Disease" 
        };
        
        // Act
        var priority = algorithm.DeterminePriority(0.8m, profile);
        
        // Assert
        Assert.AreEqual("High", priority);
    }
}
```

#### 2. Health Profile Validation Tests:
```csharp
[TestFixture]
public class HealthProfileValidatorTests
{
    [Test]
    public void ValidateBloodType_AcceptsValidTypes()
    {
        var validator = new HealthProfileValidator();
        
        Assert.IsTrue(validator.IsValidBloodType("A+"));
        Assert.IsTrue(validator.IsValidBloodType("O-"));
        Assert.IsFalse(validator.IsValidBloodType("XYZ"));
    }
    
    [Test]
    public void ValidateBMI_CalculatesCorrectly()
    {
        var calculator = new HealthMetricsCalculator();
        
        var bmi = calculator.CalculateBMI(175, 70);
        
        Assert.That(bmi, Is.EqualTo(22.86).Within(0.01));
    }
}
```

### Integration Tests:

#### 1. API Endpoint Tests:
```csharp
[TestFixture]
public class RecommendationControllerTests
{
    [Test]
    public async Task GenerateRecommendations_ReturnsValidResponse()
    {
        // Arrange
        var client = _factory.CreateClient();
        
        // Act
        var response = await client.GetAsync("/api/Recommendation/doctors/1");
        
        // Assert
        response.EnsureSuccessStatusCode();
        var content = await response.Content.ReadFromJsonAsync<ApiResponse<List<DoctorRecommendationDto>>>();
        Assert.IsNotNull(content);
        Assert.IsTrue(content.Success);
        Assert.That(content.Data, Has.Count.AtMost(5));
    }
}
```

#### 2. Database Integration Tests:
```csharp
[TestFixture]
public class RecommendationServiceIntegrationTests
{
    [Test]
    public async Task CreateHealthProfile_PersistsToDatabase()
    {
        using var scope = _factory.Services.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
        var service = new RecommendationService(context);
        
        // Act
        var dto = new CreateHealthProfileDto { /* ... */ };
        var result = await service.CreateHealthProfileAsync(dto);
        
        // Assert
        var savedProfile = await context.PatientHealthProfiles.FindAsync(result.Id);
        Assert.IsNotNull(savedProfile);
        Assert.AreEqual(dto.BloodType, savedProfile.BloodType);
    }
}
```

### Performance Tests:

#### 1. Load Testing:
```csharp
[TestFixture]
public class RecommendationLoadTests
{
    [Test]
    public async Task GenerateRecommendations_UnderLoad()
    {
        const int concurrentRequests = 100;
        var tasks = new List<Task>();
        
        // Simulate concurrent requests
        for (int i = 0; i < concurrentRequests; i++)
        {
            tasks.Add(Task.Run(async () =>
            {
                var response = await _client.GetAsync($"/api/Recommendation/doctors/{i % 10 + 1}");
                response.EnsureSuccessStatusCode();
            }));
        }
        
        // Wait for all requests with timeout
        var completed = await Task.WhenAll(tasks);
        Assert.That(completed, Has.Length.EqualTo(concurrentRequests));
    }
}
```

---

## Future Enhancements

### 1. Advanced Recommendation Algorithms:
```csharp
public interface IAdvancedRecommendationEngine
{
    // Machine Learning Integration
    Task<List<DoctorRecommendationDto>> GetMLBasedRecommendations(int patientId);
    
    // Collaborative Filtering
    Task<List<DoctorRecommendationDto>> GetCollaborativeFilteredRecommendations(int patientId);
    
    // Content-Based Filtering
    Task<List<DoctorRecommendationDto>> GetContentBasedRecommendations(int patientId);
    
    // Hybrid Recommendation System
    Task<List<DoctorRecommendationDto>> GetHybridRecommendations(int patientId);
}
```

### 2. Real-time Health Monitoring:
```csharp
public interface IHealthMonitorIntegration
{
    // Wearable Device Integration
    Task SyncHealthDataFromWearable(int patientId, WearableData data);
    
    // Real-time Health Alerts
    Task<List<HealthAlertDto>> GetHealthAlerts(int patientId);
    
    // Predictive Health Analytics
    Task<HealthPredictionDto> PredictHealthRisks(int patientId);
}
```

### 3. Enhanced Health Profile Features:
```csharp
public class EnhancedHealthProfile
{
    // Genetic Information
    public GeneticProfileDto GeneticData { get; set; }
    
    // Medical Imaging Results
    public List<MedicalImageDto> MedicalImages { get; set; }
    
    // Lab Test Results
    public List<LabResultDto> LabResults { get; set; }
    
    // Vaccination History
    public VaccinationHistoryDto VaccinationHistory { get; set; }
    
    // Mental Health Assessment
    public MentalHealthAssessmentDto MentalHealth { get; set; }
}
```

### 4. Telemedicine Integration:
```csharp
public interface ITelemedicineIntegration
{
    // Video Consultation Scheduling
    Task<VideoConsultationDto> ScheduleVideoConsultation(int recommendationId);
    
    // E-Prescription Integration
    Task<EPrescriptionDto> GenerateEPrescription(int patientId, int doctorId);
    
    // Remote Patient Monitoring
    Task<RemoteMonitoringSessionDto> StartRemoteMonitoring(int patientId);
}
```

### 5. Personalized Health Plans:
```csharp
public interface IPersonalizedHealthPlanService
{
    // Generate Custom Health Plans
    Task<HealthPlanDto> GeneratePersonalizedHealthPlan(int patientId);
    
    // Progress Tracking
    Task<HealthProgressDto> TrackHealthProgress(int patientId);
    
    // Goal Setting and Achievement
    Task<HealthGoalDto> SetHealthGoals(int patientId, HealthGoalRequest request);
    
    // Motivational Content Delivery
    Task<List<MotivationalContentDto>> GetPersonalizedContent(int patientId);
}
```

### 6. AI-Powered Features:
```csharp
public class AIPoweredRecommendationService
{
    // Natural Language Processing for Symptoms
    public async Task<List<DoctorRecommendationDto>> GetRecommendationsFromSymptoms(string symptomsText)
    {
        // Use NLP to analyze symptoms and match with doctor specializations
    }
    
    // Predictive Analytics for Disease Prevention
    public async Task<PreventionRecommendationDto> GetPreventionRecommendations(int patientId)
    {
        // Analyze health data to predict and prevent potential health issues
    }
    
    // Chatbot Integration for Health Queries
    public async Task<ChatbotResponseDto> GetHealthAssistantResponse(string query, int patientId)
    {
        // AI-powered health assistant for preliminary advice
    }
}
```

### 7. Blockchain Integration for Health Data:
```csharp
public interface IBlockchainHealthService
{
    // Secure Health Data Storage
    Task<string> StoreHealthDataOnBlockchain(HealthDataDto data);
    
    // Immutable Health History
    Task<HealthHistoryDto> GetImmutableHealthHistory(int patientId);
    
    // Consent Management
    Task<ConsentRecordDto> ManageDataConsent(int patientId, ConsentRequest request);
    
    // Interoperability with Other Healthcare Providers
    Task<SharedHealthRecordDto> ShareHealthData(int patientId, SharingRequest request);
}
```

### 8. Gamification and Engagement:
```csharp
public interface IHealthGamificationService
{
    // Health Challenges and Rewards
    Task<HealthChallengeDto> CreatePersonalizedChallenge(int patientId);
    
    // Progress Badges and Achievements
    Task<List<AchievementDto>> GetHealthAchievements(int patientId);
    
    // Social Features for Support Groups
    Task<SupportGroupDto> FindSupportGroups(int patientId);
    
    // Health Competition and Leaderboards
    Task<LeaderboardDto> GetHealthLeaderboard(string category);
}
```

---

## Deployment and Monitoring

### 1. Docker Configuration:
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["HealthAidAPI/HealthAidAPI.csproj", "HealthAidAPI/"]
RUN dotnet restore "HealthAidAPI/HealthAidAPI.csproj"
COPY . .
WORKDIR "/src/HealthAidAPI"
RUN dotnet build "HealthAidAPI.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "HealthAidAPI.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "HealthAidAPI.dll"]
```

### 2. Kubernetes Deployment:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: recommendation-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: recommendation-service
  template:
    metadata:
      labels:
        app: recommendation-service
    spec:
      containers:
      - name: recommendation-service
        image: healthaid/recommendation-service:latest
        ports:
        - containerPort: 80
        env:
        - name: ConnectionStrings__DefaultConnection
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: connection-string
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
```

### 3. Health Checks:
```csharp
public class RecommendationHealthCheck : IHealthCheck
{
    private readonly ApplicationDbContext _context;
    
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context, 
        CancellationToken cancellationToken = default)
    {
        try
        {
            // Check database connection
            await _context.Database.CanConnectAsync(cancellationToken);
            
            // Check recommendation generation
            var testPatientId = 1; // Use test patient
            var recommendations = await GenerateTestRecommendations(testPatientId);
            
            return recommendations.Count > 0
                ? HealthCheckResult.Healthy("Recommendation service is healthy")
                : HealthCheckResult.Degraded("No recommendations generated");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("Recommendation service is unhealthy", ex);
        }
    }
}
```

### 4. Monitoring Dashboard:
```json
{
  "metrics": {
    "recommendations_generated_total": 1250,
    "recommendations_viewed_total": 980,
    "recommendation_conversion_rate": 0.35,
    "health_profiles_created_total": 500,
    "average_recommendation_score": 0.78,
    "api_response_time_ms": 120,
    "error_rate": 0.02
  },
  "alerts": [
    {
      "name": "HighErrorRate",
      "condition": "error_rate > 0.05",
      "severity": "warning"
    },
    {
      "name": "LowConversionRate",
      "condition": "recommendation_conversion_rate < 0.2",
      "severity": "critical"
    }
  ]
}
```

---

## Conclusion

The Recommendation System is a critical component of the HealthAid platform, providing intelligent, personalized healthcare provider recommendations based on comprehensive patient health profiles. The system combines medical data analysis, doctor rating evaluation, and availability assessment to deliver the most suitable healthcare matches for each patient's unique needs.

### Key Strengths:
1. **Personalization**: Tailored recommendations based on individual health profiles
2. **Data-Driven**: Uses comprehensive health data for accurate matching
3. **Scalability**: Designed to handle growing patient and doctor databases
4. **Security**: Robust data protection and privacy measures
5. **Extensibility**: Modular architecture for future enhancements

### Business Impact:
- **Improved Patient Outcomes**: Better doctor-patient matches lead to improved care
- **Increased Engagement**: Personalized recommendations increase platform usage
- **Operational Efficiency**: Automated matching reduces administrative workload
- **Data Insights**: Valuable analytics for healthcare service optimization

### Continuous Improvement:
The system is designed with extensibility in mind, allowing for:
- Integration of advanced AI/ML algorithms
- Expansion to additional healthcare services
- Integration with external health data sources
- Enhanced personalization features
