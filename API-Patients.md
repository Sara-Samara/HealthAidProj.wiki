# 📋 Patients API Documentation

## Overview
The Patients API provides comprehensive management of patient profiles within the HealthAid system. This includes creating, retrieving, updating, and deleting patient records, as well as specialized endpoints for medical filtering, statistics, and health summaries.

## Base URL
```
https://api.healthaid.com/api/Patients
```

## Authentication
All endpoints require JWT authentication with appropriate role-based authorization:

- **Admin**: Full access to all endpoints
- **Manager**: Most management operations
- **Doctor**: Read access to patient medical information
- **Patient**: Limited to own patient data

## Models

### Patient Model
```csharp
public class Patient
{
    public int PatientId { get; set; }
    public string PatientName { get; set; } = string.Empty;
    public string? MedicalHistory { get; set; }
    public DateTime? DateOfBirth { get; set; }
    public string? Gender { get; set; }
    public string? BloodType { get; set; }
    public int UserId { get; set; }
    public int? NGOId { get; set; }
    public virtual User? User { get; set; }
    public virtual NGO? NGO { get; set; }
    public bool IsActive { get; set; } = true;
}
```

### CreatePatientDto
```json
{
  "patientName": "John Doe",
  "medicalHistory": "Diabetes type 2, allergic to penicillin",
  "dateOfBirth": "1985-05-15",
  "gender": "Male",
  "bloodType": "A+",
  "userId": 101,
  "ngoId": 5
}
```

### UpdatePatientDto
```json
{
  "patientName": "John Doe Updated",
  "medicalHistory": "Updated medical history",
  "dateOfBirth": "1985-05-15",
  "gender": "Male",
  "bloodType": "A+",
  "ngoId": 5
}
```

### PatientFilterDto
```json
{
  "search": "John",
  "gender": "Male",
  "bloodType": "A+",
  "ngoId": 5,
  "minAge": 18,
  "maxAge": 60,
  "hasMedicalHistory": true,
  "page": 1,
  "pageSize": 10,
  "sortBy": "name",
  "sortDesc": false
}
```

## Endpoints

### 1. Get All Patients
**GET** `/api/Patients`

Retrieves a paginated list of patients with advanced filtering, sorting, and search capabilities.

#### Authorization
- Roles: Admin, Manager, Doctor

#### Query Parameters
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| search | string | No | Search by name or medical history | ?search=John |
| gender | string | No | Filter by gender (Male/Female) | ?gender=Male |
| bloodType | string | No | Filter by blood type | ?bloodType=A+ |
| ngoId | integer | No | Filter by NGO ID | ?ngoId=5 |
| minAge | integer | No | Minimum age filter | ?minAge=18 |
| maxAge | integer | No | Maximum age filter | ?maxAge=65 |
| hasMedicalHistory | boolean | No | Filter patients with/without medical history | ?hasMedicalHistory=true |
| page | integer | No | Page number (default: 1) | ?page=2 |
| pageSize | integer | No | Items per page (default: 10) | ?pageSize=20 |
| sortBy | string | No | Sort field (name, age, gender, bloodtype) | ?sortBy=age |
| sortDesc | boolean | No | Sort descending (default: false) | ?sortDesc=true |

#### Response
```json
{
  "items": [
    {
      "patientId": 1,
      "patientName": "John Doe",
      "medicalHistory": "Previous surgery in 2020",
      "dateOfBirth": "1985-05-15",
      "gender": "Male",
      "bloodType": "A+",
      "userId": 101,
      "ngoId": 5,
      "user": {
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "phone": "+1-555-123-4567"
      },
      "ngo": {
        "ngoId": 5,
        "organizationName": "Health Support NGO"
      },
      "totalConsultations": 12,
      "totalAppointments": 8,
      "totalMedicineRequests": 3,
      "age": 38,
      "isActive": true
    }
  ],
  "totalCount": 150,
  "page": 1,
  "pageSize": 10,
  "totalPages": 15
}
```

#### HTTP Status Codes
- **200 OK** - Success
- **400 Bad Request** - Invalid parameters
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

### 2. Get Patient by ID
**GET** `/api/Patients/{id}`

Retrieves a specific patient by their unique identifier.

#### Authorization
- Roles: Admin, Manager, Doctor, Patient (own data only)

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Patient ID |

#### Response
```json
{
  "patientId": 1,
  "patientName": "John Doe",
  "medicalHistory": "Previous surgery in 2020",
  "dateOfBirth": "1985-05-15",
  "gender": "Male",
  "bloodType": "A+",
  "userId": 101,
  "ngoId": 5,
  "user": {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com"
  },
  "ngo": {
    "ngoId": 5,
    "organizationName": "Health Support NGO"
  },
  "totalConsultations": 12,
  "totalAppointments": 8,
  "totalMedicineRequests": 3,
  "age": 38,
  "isActive": true
}
```

#### Privacy Considerations
- Patients can only access their own records
- Doctors see full medical history for their patients
- Contact details may be limited based on role

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Cannot access other patients' data
- **404 Not Found** - Patient not found

---

### 3. Get Patient by User ID
**GET** `/api/Patients/user/{userId}`

Retrieves a patient profile associated with a specific user account.

#### Authorization
- Roles: Admin, Manager, Doctor, Patient (own data only)

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| userId | integer | Yes | User ID |

#### Response
```json
{
  "patientId": 1,
  "patientName": "John Doe",
  "medicalHistory": "Previous surgery in 2020",
  "dateOfBirth": "1985-05-15",
  "gender": "Male",
  "bloodType": "A+",
  "userId": 101,
  "ngoId": 5,
  "user": {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com"
  },
  "totalConsultations": 12,
  "totalAppointments": 8,
  "totalMedicineRequests": 3,
  "age": 38,
  "isActive": true
}
```

#### Use Cases
- Patient accessing own profile
- Admin managing patient-user associations
- Profile lookup during authentication
- Role verification

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - User cannot access this patient profile
- **404 Not Found** - Patient not found for this user

---

### 4. Create Patient Profile
**POST** `/api/Patients`

Creates a new patient profile.

#### Authorization
- Roles: Admin, Manager

#### Request Body
```json
{
  "patientName": "Jane Smith",
  "medicalHistory": "Diabetes type 2, controlled with medication",
  "dateOfBirth": "1990-08-22",
  "gender": "Female",
  "bloodType": "O+",
  "userId": 105,
  "ngoId": 3
}
```

#### Validation Rules
- `patientName`: Required, 3-50 characters
- `medicalHistory`: Optional, max 1000 characters
- `dateOfBirth`: Valid date format
- `gender`: Must be "Male" or "Female"
- `bloodType`: Must match valid blood type pattern (A+, A-, B+, B-, AB+, AB-, O+, O-)
- `userId`: Required, must exist in Users table
- `ngoId`: Optional, must exist in NGOs table if provided

#### Response
```json
{
  "patientId": 156,
  "patientName": "Jane Smith",
  "medicalHistory": "Diabetes type 2, controlled with medication",
  "dateOfBirth": "1990-08-22",
  "gender": "Female",
  "bloodType": "O+",
  "userId": 105,
  "ngoId": 3,
  "user": {
    "firstName": "Jane",
    "lastName": "Smith",
    "email": "jane.smith@example.com"
  },
  "ngo": {
    "ngoId": 3,
    "organizationName": "Medical Aid Foundation"
  },
  "totalConsultations": 0,
  "totalAppointments": 0,
  "totalMedicineRequests": 0,
  "age": 33,
  "isActive": true
}
```

#### Business Logic
1. Validates user exists
2. Updates user role to "Patient" if needed
3. Validates NGO exists if provided
4. Creates patient profile linked to user
5. Returns complete profile with user data

#### HTTP Status Codes
- **201 Created** - Patient created successfully
- **400 Bad Request** - Invalid data or validation errors
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - User or NGO not found

---

### 5. Update Patient Profile
**PUT** `/api/Patients/{id}`

Updates an existing patient profile.

#### Authorization
- Roles: Admin, Manager, Patient (own data only)

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Patient ID |

#### Request Body
```json
{
  "patientName": "Jane Smith Updated",
  "medicalHistory": "Updated medical information with recent tests",
  "bloodType": "O-",
  "ngoId": 4
}
```

#### Response
```json
{
  "patientId": 1,
  "patientName": "Jane Smith Updated",
  "medicalHistory": "Updated medical information with recent tests",
  "dateOfBirth": "1990-08-22",
  "gender": "Female",
  "bloodType": "O-",
  "userId": 105,
  "ngoId": 4,
  "user": {
    "firstName": "Jane",
    "lastName": "Smith",
    "email": "jane.smith@example.com"
  },
  "ngo": {
    "ngoId": 4,
    "organizationName": "New Health Organization"
  },
  "totalConsultations": 12,
  "totalAppointments": 8,
  "totalMedicineRequests": 3,
  "age": 33,
  "isActive": true
}
```

#### Partial Update Support
- Only provided fields are updated
- Null values are ignored (not set to null)
- NGO validated for existence if provided
- Access control: Patients can only update their own profile

#### HTTP Status Codes
- **200 OK** - Success
- **400 Bad Request** - Invalid data or validation errors
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions or not owner
- **404 Not Found** - Patient not found

---

### 6. Delete Patient Profile
**DELETE** `/api/Patients/{id}`

Permanently deletes a patient profile.

#### Authorization
- Roles: Admin only

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Patient ID |

#### Response
- **204 No Content** - Successful deletion (no response body)

#### Deletion Logic
1. Checks for related records (consultations, appointments, medicine requests)
2. Removes patient profile from database
3. Updates user role if no other patient profiles exist
4. Maintains user account (doesn't delete user)
5. Consider soft delete for audit trails

#### HTTP Status Codes
- **204 No Content** - Success
- **400 Bad Request** - Patient has related records
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions (Admin only)
- **404 Not Found** - Patient not found

---

### 7. Toggle Patient Active Status
**POST** `/api/Patients/{id}/toggle-status`

Toggles a patient's active/inactive status.

#### Authorization
- Roles: Admin, Manager

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Patient ID |

#### Response
```json
{
  "message": "Active status toggled successfully"
}
```

#### Availability Logic
- Toggles between active/inactive states
- Affects system access and notifications
- Can be based on account status or manual setting
- Real-time updates for appointment system

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Patient not found

---

### 8. Get All Blood Types
**GET** `/api/Patients/blood-types`

Retrieves all unique blood types present in the patient system.

#### Authorization
- Roles: Admin, Manager, Doctor

#### Response
```json
[
  "A+",
  "A-",
  "B+",
  "B-",
  "AB+",
  "AB-",
  "O+",
  "O-"
]
```

#### Use Cases
- Populate blood type dropdowns in UI
- Filter patients by blood type
- Report on blood type distribution
- Emergency blood matching

#### HTTP Status Codes
- **200 OK** - Success

---

### 9. Get Patient Statistics
**GET** `/api/Patients/stats`

Retrieves comprehensive patient statistics.

#### Authorization
- Roles: Admin, Manager

#### Response
```json
{
  "totalPatients": 245,
  "genderDistribution": {
    "Male": 125,
    "Female": 120
  },
  "bloodTypeDistribution": {
    "A+": 65,
    "O+": 70,
    "B+": 50,
    "AB+": 20,
    "A-": 15,
    "O-": 10,
    "B-": 8,
    "AB-": 7
  },
  "averageAge": 42.5,
  "patientsWithMedicalHistory": 180,
  "newPatientsThisMonth": 25
}
```

#### Statistics Included
- **Total Patients**: Count of all patients in system
- **Gender Distribution**: Breakdown by gender
- **Blood Type Distribution**: Breakdown by blood type
- **Average Age**: Mean age of patients
- **Patients with Medical History**: Count of patients with recorded medical history
- **New Patients This Month**: Patients added in last 30 days

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

### 10. Get Patients by NGO
**GET** `/api/Patients/ngo/{ngoId}`

Retrieves all patients associated with a specific NGO.

#### Authorization
- Roles: Admin, Manager

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| ngoId | integer | Yes | NGO ID |

#### Response
```json
[
  {
    "patientId": 1,
    "patientName": "John Doe",
    "medicalHistory": "Previous surgery",
    "dateOfBirth": "1985-05-15",
    "gender": "Male",
    "bloodType": "A+",
    "userId": 101,
    "ngoId": 5,
    "user": {
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com"
    },
    "totalConsultations": 12,
    "totalAppointments": 8,
    "totalMedicineRequests": 3,
    "age": 38,
    "isActive": true
  }
]
```

#### NGO Matching
- Exact NGO ID match
- Includes patient details with user information
- Useful for NGO reporting and management
- Supports sponsorship tracking

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - NGO not found or no patients

---

### 11. Get Patients by Blood Type
**GET** `/api/Patients/blood-type/{bloodType}`

Retrieves all patients with a specific blood type.

#### Authorization
- Roles: Admin, Manager, Doctor

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| bloodType | string | Yes | Blood type (e.g., A+, O-) |

#### Response
```json
[
  {
    "patientId": 1,
    "patientName": "John Doe",
    "medicalHistory": "Previous surgery",
    "dateOfBirth": "1985-05-15",
    "gender": "Male",
    "bloodType": "A+",
    "userId": 101,
    "ngoId": 5,
    "user": {
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com"
    },
    "totalConsultations": 12,
    "totalAppointments": 8,
    "totalMedicineRequests": 3,
    "age": 38,
    "isActive": true
  }
]
```

#### Blood Type Matching
- Case-sensitive exact match
- Validates blood type format
- Useful for medical emergencies and blood donation
- Supports donor-recipient matching

#### HTTP Status Codes
- **200 OK** - Success
- **400 Bad Request** - Invalid blood type format
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - No patients with this blood type

---

### 12. Get Patients Medical Summary
**GET** `/api/Patients/medical-summary`

Retrieves a medical summary for all patients, including chronic condition detection.

#### Authorization
- Roles: Admin, Manager, Doctor

#### Response
```json
[
  {
    "patientId": 1,
    "patientName": "John Doe",
    "bloodType": "A+",
    "hasMedicalHistory": true,
    "totalConsultations": 12,
    "totalMedicineRequests": 3,
    "lastConsultationDate": "2024-01-15T10:30:00Z",
    "hasChronicConditions": true
  }
]
```

#### Medical Summary Features
- **Chronic Condition Detection**: Automatically detects conditions like diabetes, hypertension, asthma
- **Consultation History**: Total number of consultations
- **Medicine Usage**: Total medicine requests
- **Last Activity**: Most recent consultation date
- **Medical History Flag**: Indicates if patient has recorded medical history

#### Chronic Condition Detection Logic
The system scans medical history for keywords:
- "diabetes" (case-insensitive)
- "hypertension" (case-insensitive)
- "asthma" (case-insensitive)

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

### 13. Check Patient Exists
**GET** `/api/Patients/exists/{id}`

Checks if a patient with the given ID exists in the system.

#### Authorization
- Roles: Admin, Manager, Doctor

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Patient ID |

#### Response
```json
true
```
or
```json
false
```

#### Use Cases
- Validate patient ID before operations
- Prevent duplicate patient creation
- Patient verification workflows
- Compliance monitoring

#### HTTP Status Codes
- **200 OK** - Success (returns boolean)
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

### 14. Get Total Patients Count
**GET** `/api/Patients/count`

Retrieves the total count of patients in the system.

#### Authorization
- Roles: Admin, Manager

#### Response
```json
245
```

#### Use Cases
- Dashboard statistics
- System monitoring
- Capacity planning
- Performance metrics

#### HTTP Status Codes
- **200 OK** - Success
- **401 Unauthorized** - Missing or invalid token
- **403 Forbidden** - Insufficient permissions

---

## Data Transfer Objects (DTOs)

### CreatePatientDto
```csharp
public class CreatePatientDto
{
    [Required]
    [StringLength(50, MinimumLength = 3)]
    public string PatientName { get; set; } = string.Empty;

    [StringLength(1000)]
    public string? MedicalHistory { get; set; }

    [DataType(DataType.Date)]
    public DateTime? DateOfBirth { get; set; }

    [RegularExpression("^(Male|Female)$")]
    public string? Gender { get; set; }

    [RegularExpression("^(A\\+|A-|B\\+|B-|AB\\+|AB-|O\\+|O-)$")]
    public string? BloodType { get; set; }

    [Required]
    public int UserId { get; set; }

    public int? NGOId { get; set; }
}
```

### PatientDto
```csharp
public class PatientDto
{
    public int PatientId { get; set; }
    public string PatientName { get; set; } = string.Empty;
    public string? MedicalHistory { get; set; }
    public DateTime? DateOfBirth { get; set; }
    public string? Gender { get; set; }
    public string? BloodType { get; set; }
    public int? UserId { get; set; }
    public int? NGOId { get; set; }
    public UserDto? User { get; set; }
    public NGODto? NGO { get; set; }
    public int TotalConsultations { get; set; }
    public int TotalAppointments { get; set; }
    public int TotalMedicineRequests { get; set; }
    public int? Age { get; set; }
    public bool IsActive { get; set; } = true;
}
```

### PatientFilterDto
```csharp
public class PatientFilterDto
{
    public string? Search { get; set; }
    public string? Gender { get; set; }
    public string? BloodType { get; set; }
    public int? NGOId { get; set; }
    public int? MinAge { get; set; }
    public int? MaxAge { get; set; }
    public bool? HasMedicalHistory { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = false;
}
```

### UpdatePatientDto
```csharp
public class UpdatePatientDto
{
    [StringLength(50, MinimumLength = 3)]
    public string? PatientName { get; set; }

    [StringLength(1000)]
    public string? MedicalHistory { get; set; }

    [DataType(DataType.Date)]
    public DateTime? DateOfBirth { get; set; }

    [RegularExpression("^(Male|Female)$")]
    public string? Gender { get; set; }

    [RegularExpression("^(A\\+|A-|B\\+|B-|AB\\+|AB-|O\\+|O-)$")]
    public string? BloodType { get; set; }

    public int? NGOId { get; set; }
}
```

### PatientMedicalSummaryDto
```csharp
public class PatientMedicalSummaryDto
{
    public int PatientId { get; set; }
    public string PatientName { get; set; } = string.Empty;
    public string? BloodType { get; set; }
    public bool HasMedicalHistory { get; set; }
    public int TotalConsultations { get; set; }
    public int TotalMedicineRequests { get; set; }
    public DateTime? LastConsultationDate { get; set; }
    public bool HasChronicConditions { get; set; }
}
```

### PatientStatsDto
```csharp
public class PatientStatsDto
{
    public int TotalPatients { get; set; }
    public Dictionary<string, int> GenderDistribution { get; set; } = new();
    public Dictionary<string, int> BloodTypeDistribution { get; set; } = new();
    public double AverageAge { get; set; }
    public int PatientsWithMedicalHistory { get; set; }
    public int NewPatientsThisMonth { get; set; }
}
```

### NGODto
```csharp
public class NGODto
{
    public int NGOId { get; set; }
    public string OrganizationName { get; set; } = string.Empty;
    public string? ContactInfo { get; set; }
    public string? Email { get; set; }
    public string? Phone { get; set; }
}
```

---

## Service Layer

### IPatientService Interface
```csharp
public interface IPatientService
{
    Task<PagedResult<PatientDto>> GetPatientsAsync(PatientFilterDto filter);
    Task<PatientDto?> GetPatientByIdAsync(int id);
    Task<PatientDto?> GetPatientByUserIdAsync(int userId);
    Task<PatientDto> CreatePatientAsync(CreatePatientDto patientDto);
    Task<PatientDto?> UpdatePatientAsync(int id, UpdatePatientDto patientDto);
    Task<bool> DeletePatientAsync(int id);
    Task<bool> ToggleActiveStatusAsync(int id);
    Task<IEnumerable<string>> GetBloodTypesAsync();
    Task<PatientStatsDto> GetPatientStatsAsync();
    Task<IEnumerable<PatientDto>> GetPatientsByNGOAsync(int ngoId);
    Task<IEnumerable<PatientDto>> GetPatientsByBloodTypeAsync(string bloodType);
    Task<bool> PatientExistsAsync(int id);
    Task<int> GetTotalPatientsCountAsync();
    Task<IEnumerable<PatientMedicalSummaryDto>> GetPatientsMedicalSummaryAsync();
}
```

### Key Service Methods

#### CreatePatientAsync
```csharp
public async Task<PatientDto> CreatePatientAsync(CreatePatientDto patientDto)
{
    // Validate user exists
    var user = await _context.Users.FindAsync(patientDto.UserId);
    if (user == null)
        throw new ArgumentException("User not found");

    // Update user role to Patient if not already
    if (user.Role != "Patient")
    {
        user.Role = "Patient";
        _context.Users.Update(user);
    }

    // Validate NGO exists if provided
    if (patientDto.NGOId.HasValue)
    {
        var ngoExists = await _context.NGOs.AnyAsync(n => n.NGOId == patientDto.NGOId.Value);
        if (!ngoExists)
            throw new ArgumentException("NGO not found");
    }

    var patient = new Patient
    {
        PatientName = patientDto.PatientName.Trim(),
        MedicalHistory = patientDto.MedicalHistory?.Trim(),
        DateOfBirth = patientDto.DateOfBirth,
        Gender = patientDto.Gender,
        BloodType = patientDto.BloodType,
        UserId = patientDto.UserId,
        NGOId = patientDto.NGOId
    };

    _context.Patients.Add(patient);
    await _context.SaveChangesAsync();

    _logger.LogInformation("Patient {PatientId} created successfully for user {UserId}",
        patient.PatientId, patientDto.UserId);

    return await GetPatientByIdAsync(patient.PatientId);
}
```

#### GetPatientStatsAsync
```csharp
public async Task<PatientStatsDto> GetPatientStatsAsync()
{
    var totalPatients = await _context.Patients.CountAsync();

    var genderStats = await _context.Patients
        .GroupBy(p => p.Gender ?? "Unknown")
        .Select(g => new { Gender = g.Key, Count = g.Count() })
        .ToDictionaryAsync(x => x.Gender, x => x.Count);

    var bloodTypeStats = await _context.Patients
        .Where(p => p.BloodType != null)
        .GroupBy(p => p.BloodType!)
        .Select(g => new { BloodType = g.Key, Count = g.Count() })
        .ToDictionaryAsync(x => x.BloodType, x => x.Count);

    var averageAge = await _context.Patients
        .Where(p => p.DateOfBirth.HasValue)
        .AverageAsync(p => (double)(DateTime.UtcNow.Year - p.DateOfBirth.Value.Year));

    var patientsWithMedicalHistory = await _context.Patients
        .CountAsync(p => !string.IsNullOrEmpty(p.MedicalHistory));

    var newPatientsThisMonth = await _context.Patients
        .Where(p => p.User.CreatedAt >= DateTime.UtcNow.AddMonths(-1))
        .CountAsync();

    return new PatientStatsDto
    {
        TotalPatients = totalPatients,
        GenderDistribution = genderStats,
        BloodTypeDistribution = bloodTypeStats,
        AverageAge = Math.Round(averageAge, 1),
        PatientsWithMedicalHistory = patientsWithMedicalHistory,
        NewPatientsThisMonth = newPatientsThisMonth
    };
}
```

---

## Architecture Patterns

### Domain-Driven Design
```csharp
public class Patient : IAggregateRoot
{
    public int PatientId { get; private set; }
    public string PatientName { get; private set; }
    public string? MedicalHistory { get; private set; }
    public string? BloodType { get; private set; }
    public bool IsActive { get; private set; }

    public void UpdateMedicalHistory(string medicalHistory)
    {
        if (string.IsNullOrWhiteSpace(medicalHistory))
            throw new ArgumentException("Medical history cannot be empty");

        MedicalHistory = medicalHistory;
        AddDomainEvent(new PatientMedicalHistoryUpdatedEvent(this));
    }

    public void UpdateBloodType(string bloodType)
    {
        if (string.IsNullOrWhiteSpace(bloodType))
            throw new ArgumentException("Blood type cannot be empty");

        if (!IsValidBloodType(bloodType))
            throw new ArgumentException("Invalid blood type format");

        BloodType = bloodType;
        AddDomainEvent(new PatientBloodTypeUpdatedEvent(this));
    }

    public void SetActiveStatus(bool isActive, string reason = null)
    {
        IsActive = isActive;
        var statusEvent = isActive ?
            new PatientActivatedEvent(this, reason) :
            new PatientDeactivatedEvent(this, reason);

        AddDomainEvent(statusEvent);
    }

    private bool IsValidBloodType(string bloodType)
    {
        var validBloodTypes = new[] 
        {
            "A+", "A-", "B+", "B-", "AB+", "AB-", "O+", "O-"
        };
        return validBloodTypes.Contains(bloodType);
    }
}
```

### CQRS Pattern for Patient Queries
```csharp
public interface IPatientQueryService
{
    Task<PatientDetailDto> GetPatientDetailAsync(int patientId);
    Task<PagedResult<PatientSearchResultDto>> SearchPatientsAsync(PatientSearchQuery query);
    Task<IEnumerable<PatientMedicalHistoryDto>> GetPatientMedicalHistoryAsync(int patientId);
    Task<PatientStatisticsDto> GetPatientStatisticsAsync(int patientId);
}

public interface IPatientCommandService
{
    Task<int> RegisterPatientAsync(RegisterPatientCommand command);
    Task UpdatePatientProfileAsync(UpdatePatientProfileCommand command);
    Task SetPatientActiveStatusAsync(SetPatientActiveStatusCommand command);
    Task DeletePatientAsync(DeletePatientCommand command);
}
```

---

## Security & Privacy

### Medical Data Protection
```csharp
public class MedicalDataProtectionService
{
    private readonly IDataProtector _protector;

    public MedicalDataProtectionService(IDataProtectionProvider provider)
    {
        _protector = provider.CreateProtector("MedicalHistory");
    }

    public string ProtectMedicalHistory(string medicalHistory)
    {
        // Encrypt sensitive medical information
        return _protector.Protect(medicalHistory);
    }

    public string UnprotectMedicalHistory(string protectedMedicalHistory)
    {
        // Decrypt for authorized access
        return _protector.Unprotect(protectedMedicalHistory);
    }

    public string MaskSensitiveInfo(string medicalHistory)
    {
        // Mask sensitive information for limited view
        var sensitiveKeywords = new[] 
        {
            "HIV", "AIDS", "mental health", "suicide", 
            "addiction", "STD", "cancer"
        };

        foreach (var keyword in sensitiveKeywords)
        {
            if (medicalHistory.Contains(keyword, StringComparison.OrdinalIgnoreCase))
            {
                return "[Sensitive medical information - Doctor access required]";
            }
        }

        return medicalHistory;
    }
}
```

### Role-Based Access Control
```csharp
public class PatientAuthorizationHandler : AuthorizationHandler<PatientAccessRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        PatientAccessRequirement requirement)
    {
        var user = context.User;
        var patientId = requirement.PatientId;

        // Admin has full access
        if (user.IsInRole("Admin"))
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }

        // Manager can access most operations
        if (user.IsInRole("Manager") && requirement.Operation != "Delete")
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }

        // Doctor can access medical information
        if (user.IsInRole("Doctor") && requirement.Operation == "Read")
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }

        // Patient can access own profile
        if (user.IsInRole("Patient"))
        {
            var userId = user.GetUserId();
            var patientUserId = GetPatientUserId(patientId);

            if (userId == patientUserId && requirement.Operation != "Delete")
            {
                context.Succeed(requirement);
                return Task.CompletedTask;
            }
        }

        return Task.CompletedTask;
    }
}
```

---

## Performance Optimization

### Database Indexing Strategy
```sql
-- Essential indexes for Patients table
CREATE INDEX IX_Patients_UserId ON Patients(UserId);
CREATE INDEX IX_Patients_NGOId ON Patients(NGOId);
CREATE INDEX IX_Patients_BloodType ON Patients(BloodType);
CREATE INDEX IX_Patients_Gender ON Patients(Gender);
CREATE INDEX IX_Patients_DateOfBirth ON Patients(DateOfBirth);
CREATE INDEX IX_Patients_IsActive ON Patients(IsActive);

-- Composite indexes for common queries
CREATE INDEX IX_Patients_Search ON Patients(PatientName, MedicalHistory, UserId);
CREATE INDEX IX_Patients_Medical ON Patients(BloodType, Gender, DateOfBirth);
CREATE INDEX IX_Patients_User_NGO ON Patients(UserId, NGOId, IsActive);
```

### Caching Strategy
```csharp
public class PatientCacheService
{
    private readonly IMemoryCache _cache;
    private readonly IDistributedCache _distributedCache;

    public async Task<PatientDto> GetPatientWithCacheAsync(int patientId)
    {
        var cacheKey = $"patient_{patientId}";

        // Try memory cache first
        if (_cache.TryGetValue(cacheKey, out PatientDto cachedPatient))
            return cachedPatient;

        // Try distributed cache
        var distributedCacheData = await _distributedCache.GetStringAsync(cacheKey);
        if (distributedCacheData != null)
        {
            var patient = JsonSerializer.Deserialize<PatientDto>(distributedCacheData);
            _cache.Set(cacheKey, patient, TimeSpan.FromMinutes(5));
            return patient;
        }

        // Load from database
        var patient = await LoadPatientFromDatabaseAsync(patientId);

        // Cache in both memory and distributed cache
        var cacheOptions = new MemoryCacheEntryOptions()
            .SetAbsoluteExpiration(TimeSpan.FromMinutes(10))
            .SetSlidingExpiration(TimeSpan.FromMinutes(2));

        _cache.Set(cacheKey, patient, cacheOptions);
        await _distributedCache.SetStringAsync(cacheKey,
            JsonSerializer.Serialize(patient),
            new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30) });

        return patient;
    }

    public async Task InvalidatePatientCacheAsync(int patientId)
    {
        var cacheKey = $"patient_{patientId}";
        _cache.Remove(cacheKey);
        await _distributedCache.RemoveAsync(cacheKey);
    }
}
```

### Query Optimization Techniques
```csharp
public class OptimizedPatientQuery
{
    public async Task<PagedResult<PatientSearchResultDto>> SearchPatientsOptimizedAsync(
        PatientSearchQuery query)
    {
        // Use compiled query for performance
        var compiledQuery = EF.CompileAsyncQuery(
            (ApplicationDbContext context, string search, string bloodType, int? ngoId, bool? hasMedicalHistory) =>
                context.Patients
                    .AsNoTracking()
                    .Where(p =>
                        (string.IsNullOrEmpty(search) || p.PatientName.Contains(search) || p.MedicalHistory.Contains(search)) &&
                        (string.IsNullOrEmpty(bloodType) || p.BloodType == bloodType) &&
                        (!ngoId.HasValue || p.NGOId == ngoId.Value) &&
                        (!hasMedicalHistory.HasValue || 
                            (hasMedicalHistory.Value && !string.IsNullOrEmpty(p.MedicalHistory)) ||
                            (!hasMedicalHistory.Value && string.IsNullOrEmpty(p.MedicalHistory))))
                    .Select(p => new PatientSearchResultDto
                    {
                        PatientId = p.PatientId,
                        PatientName = p.PatientName,
                        BloodType = p.BloodType,
                        Gender = p.Gender,
                        Age = p.DateOfBirth.HasValue ? 
                            DateTime.UtcNow.Year - p.DateOfBirth.Value.Year : null,
                        HasMedicalHistory = !string.IsNullOrEmpty(p.MedicalHistory),
                        NGOId = p.NGOId
                    })
        );

        var results = await compiledQuery(_context, query.Search, query.BloodType, query.NGOId, query.HasMedicalHistory)
            .Skip((query.Page - 1) * query.PageSize)
            .Take(query.PageSize)
            .ToListAsync();

        var totalCount = await _context.Patients
            .CountAsync(p =>
                (string.IsNullOrEmpty(query.Search) || p.PatientName.Contains(query.Search) || p.MedicalHistory.Contains(query.Search)) &&
                (string.IsNullOrEmpty(query.BloodType) || p.BloodType == query.BloodType) &&
                (!query.NGOId.HasValue || p.NGOId == query.NGOId.Value) &&
                (!query.HasMedicalHistory.HasValue || 
                    (query.HasMedicalHistory.Value && !string.IsNullOrEmpty(p.MedicalHistory)) ||
                    (!query.HasMedicalHistory.Value && string.IsNullOrEmpty(p.MedicalHistory))));

        return new PagedResult<PatientSearchResultDto>(results, totalCount, query.Page, query.PageSize);
    }
}
```

---

## Integration Points

### With Consultations System
```csharp
public class PatientConsultationIntegrationService
{
    public async Task<IEnumerable<ConsultationSummary>> GetPatientConsultationsAsync(int patientId, DateTime? startDate, DateTime? endDate)
    {
        var patient = await _patientService.GetPatientByIdAsync(patientId);
        if (patient == null)
            throw new ArgumentException("Patient not found");

        // Get patient's consultations
        var consultations = await _consultationService.GetConsultationsByPatientAsync(patientId, startDate, endDate);

        // Calculate consultation statistics
        var totalConsultations = consultations.Count();
        var completedConsultations = consultations.Count(c => c.Status == "Completed");
        var upcomingConsultations = consultations.Count(c => c.Status == "Scheduled");
        var averageDuration = consultations.Any() ? 
            consultations.Average(c => (c.EndTime - c.StartTime).TotalMinutes) : 0;

        return new ConsultationSummary
        {
            PatientId = patientId,
            PatientName = patient.PatientName,
            TotalConsultations = totalConsultations,
            CompletedConsultations = completedConsultations,
            UpcomingConsultations = upcomingConsultations,
            CompletionRate = totalConsultations > 0 ? 
                (double)completedConsultations / totalConsultations * 100 : 0,
            AverageConsultationDuration = Math.Round(averageDuration, 1),
            LastConsultationDate = consultations.Any() ? 
                consultations.Max(c => c.StartTime) : null,
            CommonConditions = ExtractCommonConditions(consultations)
        };
    }

    private List<string> ExtractCommonConditions(IEnumerable<Consultation> consultations)
    {
        var conditions = new Dictionary<string, int>();
        
        foreach (var consultation in consultations)
        {
            if (!string.IsNullOrEmpty(consultation.Diagnosis))
            {
                var diagnosis = consultation.Diagnosis.ToLower();
                if (conditions.ContainsKey(diagnosis))
                    conditions[diagnosis]++;
                else
                    conditions[diagnosis] = 1;
            }
        }

        return conditions
            .OrderByDescending(x => x.Value)
            .Take(5)
            .Select(x => CultureInfo.CurrentCulture.TextInfo.ToTitleCase(x.Key))
            .ToList();
    }
}
```

### With Appointments System
```csharp
public class PatientAppointmentService
{
    public async Task<bool> CanPatientScheduleAppointmentAsync(int patientId, DateTime appointmentDate)
    {
        var patient = await _patientService.GetPatientByIdAsync(patientId);
        if (patient == null || !patient.IsActive)
            return false;

        // Check if patient has reached appointment limit
        var monthlyAppointments = await _appointmentService.GetPatientAppointmentsAsync(
            patientId, appointmentDate.AddMonths(-1), appointmentDate);

        if (monthlyAppointments.Count() >= patient.MaxMonthlyAppointments)
            return false;

        // Check if patient has any upcoming appointments at same time
        var conflictingAppointments = monthlyAppointments
            .Where(a => a.StartTime.Date == appointmentDate.Date &&
                       Math.Abs((a.StartTime - appointmentDate).TotalHours) < 2);

        return !conflictingAppointments.Any();
    }

    public async Task<AppointmentHistory> GetPatientAppointmentHistoryAsync(int patientId, int months = 6)
    {
        var startDate = DateTime.UtcNow.AddMonths(-months);
        var appointments = await _appointmentService.GetPatientAppointmentsAsync(patientId, startDate, DateTime.UtcNow);

        return new AppointmentHistory
        {
            PatientId = patientId,
            TotalAppointments = appointments.Count(),
            CompletedAppointments = appointments.Count(a => a.Status == "Completed"),
            CancelledAppointments = appointments.Count(a => a.Status == "Cancelled"),
            NoShowAppointments = appointments.Count(a => a.Status == "NoShow"),
            AverageWaitTime = CalculateAverageWaitTime(appointments),
            FavoriteDoctors = GetFavoriteDoctors(appointments),
            PreferredTimeSlots = GetPreferredTimeSlots(appointments)
        };
    }
}
```

### With Medicine Requests System
```csharp
public class PatientMedicineService
{
    public async Task<MedicineUsageReport> GetPatientMedicineUsageAsync(int patientId, DateTime startDate, DateTime endDate)
    {
        var patient = await _patientService.GetPatientByIdAsync(patientId);
        if (patient == null)
            throw new ArgumentException("Patient not found");

        // Get medicine requests
        var medicineRequests = await _medicineService.GetMedicineRequestsByPatientAsync(patientId, startDate, endDate);

        // Calculate usage statistics
        var totalRequests = medicineRequests.Count();
        var approvedRequests = medicineRequests.Count(m => m.Status == "Approved");
        var pendingRequests = medicineRequests.Count(m => m.Status == "Pending");
        var totalMedicines = medicineRequests.Sum(m => m.MedicineItems?.Count ?? 0);

        // Group by medicine type
        var medicineTypes = medicineRequests
            .SelectMany(m => m.MedicineItems ?? new List<MedicineItem>())
            .GroupBy(m => m.MedicineType)
            .Select(g => new MedicineTypeUsage
            {
                Type = g.Key,
                Count = g.Count(),
                TotalQuantity = g.Sum(x => x.Quantity)
            })
            .OrderByDescending(x => x.Count)
            .ToList();

        return new MedicineUsageReport
        {
            PatientId = patientId,
            PatientName = patient.PatientName,
            Period = $"{startDate:yyyy-MM-dd} to {endDate:yyyy-MM-dd}",
            TotalRequests = totalRequests,
            ApprovedRequests = approvedRequests,
            PendingRequests = pendingRequests,
            ApprovalRate = totalRequests > 0 ? (double)approvedRequests / totalRequests * 100 : 0,
            TotalMedicines = totalMedicines,
            MedicineTypes = medicineTypes,
            AverageRequestProcessingTime = CalculateAverageProcessingTime(medicineRequests),
            MostRequestedMedicine = GetMostRequestedMedicine(medicineRequests)
        };
    }
}
```

---

## Error Handling & Validation

### Custom Exceptions
```csharp
public class PatientException : Exception
{
    public PatientException(string message) : base(message) {}
}

public class PatientNotFoundException : PatientException
{
    public PatientNotFoundException(int patientId)
        : base($"Patient with ID {patientId} not found") {}
}

public class PatientAccessDeniedException : PatientException
{
    public PatientAccessDeniedException(int patientId, int userId)
        : base($"User {userId} does not have access to patient {patientId}") {}
}

public class PatientHasRelatedDataException : PatientException
{
    public PatientHasRelatedDataException(int patientId)
        : base($"Cannot delete patient {patientId} with related consultations, appointments, or medicine requests") {}
}

public class InvalidBloodTypeException : PatientException
{
    public InvalidBloodTypeException(string bloodType)
        : base($"Invalid blood type: {bloodType}. Valid types are: A+, A-, B+, B-, AB+, AB-, O+, O-") {}
}
```

### Global Exception Handler
```csharp
public class GlobalExceptionMiddleware
{
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (PatientNotFoundException ex)
        {
            context.Response.StatusCode = 404;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "PatientNotFound",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
        catch (PatientAccessDeniedException ex)
        {
            context.Response.StatusCode = 403;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "AccessDenied",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
        catch (PatientHasRelatedDataException ex)
        {
            context.Response.StatusCode = 409;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "HasRelatedData",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
        catch (InvalidBloodTypeException ex)
        {
            context.Response.StatusCode = 400;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "InvalidBloodType",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
    }
}
```

### Validation Rules
```csharp
public class PatientValidator : AbstractValidator<CreatePatientDto>
{
    public PatientValidator()
    {
        RuleFor(x => x.PatientName)
            .NotEmpty().WithMessage("Patient name is required")
            .Length(3, 50).WithMessage("Patient name must be 3-50 characters")
            .Matches(@"^[a-zA-Z\s]+$").WithMessage("Patient name can only contain letters and spaces");

        RuleFor(x => x.MedicalHistory)
            .MaximumLength(1000).WithMessage("Medical history cannot exceed 1000 characters");

        RuleFor(x => x.DateOfBirth)
            .Must(BeValidDate).WithMessage("Date of birth must be a valid date")
            .Must(BePastDate).WithMessage("Date of birth cannot be in the future");

        RuleFor(x => x.Gender)
            .Must(BeValidGender).WithMessage("Gender must be Male or Female");

        RuleFor(x => x.BloodType)
            .Must(BeValidBloodType).WithMessage("Invalid blood type. Valid types: A+, A-, B+, B-, AB+, AB-, O+, O-");

        RuleFor(x => x.UserId)
            .NotEmpty().WithMessage("User ID is required")
            .GreaterThan(0).WithMessage("User ID must be positive");
    }

    private bool BeValidDate(DateTime? date)
    {
        return !date.HasValue || date.Value <= DateTime.UtcNow;
    }

    private bool BePastDate(DateTime? date)
    {
        return !date.HasValue || date.Value < DateTime.UtcNow;
    }

    private bool BeValidGender(string gender)
    {
        if (string.IsNullOrEmpty(gender)) return true;
        return gender == "Male" || gender == "Female";
    }

    private bool BeValidBloodType(string bloodType)
    {
        if (string.IsNullOrEmpty(bloodType)) return true;
        var validTypes = new[] { "A+", "A-", "B+", "B-", "AB+", "AB-", "O+", "O-" };
        return validTypes.Contains(bloodType);
    }
}
```

---

## Analytics & Reporting

### Advanced Patient Analytics
```csharp
public class PatientAnalyticsService
{
    public async Task<PatientHealthReport> GetPatientHealthReportAsync(int patientId, DateTime startDate, DateTime endDate)
    {
        var patient = await _patientService.GetPatientByIdAsync(patientId);
        if (patient == null)
            throw new ArgumentException("Patient not found");

        // Get all related data
        var consultations = await _consultationService.GetConsultationsByPatientAsync(patientId, startDate, endDate);
        var appointments = await _appointmentService.GetPatientAppointmentsAsync(patientId, startDate, endDate);
        var medicineRequests = await _medicineService.GetMedicineRequestsByPatientAsync(patientId, startDate, endDate);
        var labResults = await _labService.GetPatientLabResultsAsync(patientId, startDate, endDate);

        // Calculate health metrics
        var healthScore = CalculateHealthScore(consultations, labResults);
        var riskFactors = IdentifyRiskFactors(patient, consultations, labResults);
        var treatmentCompliance = CalculateTreatmentCompliance(medicineRequests, appointments);

        return new PatientHealthReport
        {
            PatientId = patientId,
            PatientName = patient.PatientName,
            Period = $"{startDate:yyyy-MM-dd} to {endDate:yyyy-MM-dd}",

            // Health Metrics
            HealthScore = healthScore,
            RiskLevel = DetermineRiskLevel(riskFactors),
            BloodPressureTrend = CalculateBloodPressureTrend(labResults),
            BloodSugarTrend = CalculateBloodSugarTrend(labResults),
            CholesterolLevels = CalculateCholesterolLevels(labResults),

            // Activity Metrics
            ConsultationFrequency = CalculateConsultationFrequency(consultations),
            AppointmentAdherence = CalculateAppointmentAdherence(appointments),
            MedicineCompliance = treatmentCompliance,
            EmergencyVisits = CountEmergencyVisits(consultations),

            // Risk Factors
            IdentifiedRiskFactors = riskFactors,
            ChronicConditions = IdentifyChronicConditions(patient.MedicalHistory),
            LifestyleFactors = AnalyzeLifestyleFactors(consultations),

            // Recommendations
            HealthRecommendations = GenerateHealthRecommendations(healthScore, riskFactors, treatmentCompliance),
            FollowUpActions = DetermineFollowUpActions(consultations, labResults),
            PreventiveMeasures = SuggestPreventiveMeasures(patient, riskFactors)
        };
    }

    private List<string> GenerateHealthRecommendations(int healthScore, List<string> riskFactors, double complianceRate)
    {
        var recommendations = new List<string>();

        if (healthScore < 70)
            recommendations.Add("Schedule a comprehensive health check-up");

        if (riskFactors.Contains("High Blood Pressure"))
            recommendations.Add("Monitor blood pressure daily and reduce sodium intake");

        if (riskFactors.Contains("High Cholesterol"))
            recommendations.Add("Consider dietary changes and regular exercise");

        if (complianceRate < 80)
            recommendations.Add("Improve medication and appointment adherence");

        if (riskFactors.Contains("Diabetes"))
            recommendations.Add("Regular blood sugar monitoring and diet management");

        return recommendations;
    }
}
```

### Export Functionality
```csharp
public class PatientExportService
{
    public async Task<byte[]> ExportPatientsToExcelAsync(PatientFilterDto filter)
    {
        var patients = await _patientService.GetPatientsAsync(filter);

        using var package = new ExcelPackage();
        var worksheet = package.Workbook.Worksheets.Add("Patients");

        // Add headers
        worksheet.Cells[1, 1].Value = "Patient ID";
        worksheet.Cells[1, 2].Value = "Patient Name";
        worksheet.Cells[1, 3].Value = "Date of Birth";
        worksheet.Cells[1, 4].Value = "Age";
        worksheet.Cells[1, 5].Value = "Gender";
        worksheet.Cells[1, 6].Value = "Blood Type";
        worksheet.Cells[1, 7].Value = "Medical History";
        worksheet.Cells[1, 8].Value = "NGO";
        worksheet.Cells[1, 9].Value = "Consultations";
        worksheet.Cells[1, 10].Value = "Appointments";
        worksheet.Cells[1, 11].Value = "Medicine Requests";
        worksheet.Cells[1, 12].Value = "Status";

        // Add data
        int row = 2;
        foreach (var patient in patients.Items)
        {
            worksheet.Cells[row, 1].Value = patient.PatientId;
            worksheet.Cells[row, 2].Value = patient.PatientName;
            worksheet.Cells[row, 3].Value = patient.DateOfBirth?.ToString("yyyy-MM-dd");
            worksheet.Cells[row, 4].Value = patient.Age;
            worksheet.Cells[row, 5].Value = patient.Gender;
            worksheet.Cells[row, 6].Value = patient.BloodType;
            worksheet.Cells[row, 7].Value = patient.MedicalHistory;
            worksheet.Cells[row, 8].Value = patient.NGO?.OrganizationName;
            worksheet.Cells[row, 9].Value = patient.TotalConsultations;
            worksheet.Cells[row, 10].Value = patient.TotalAppointments;
            worksheet.Cells[row, 11].Value = patient.TotalMedicineRequests;
            worksheet.Cells[row, 12].Value = patient.IsActive ? "Active" : "Inactive";
            row++;
        }

        // Format headers
        using (var range = worksheet.Cells[1, 1, 1, 12])
        {
            range.Style.Font.Bold = true;
            range.Style.Fill.PatternType = ExcelFillStyle.Solid;
            range.Style.Fill.BackgroundColor.SetColor(Color.LightGray);
        }

        // Auto-fit columns
        worksheet.Cells[worksheet.Dimension.Address].AutoFitColumns();

        return package.GetAsByteArray();
    }

    public async Task<byte[]> ExportPatientMedicalRecordAsync(int patientId)
    {
        var patient = await _patientService.GetPatientByIdAsync(patientId);
        if (patient == null)
            throw new ArgumentException("Patient not found");

        var document = new Document();
        using var memoryStream = new MemoryStream();
        var writer = PdfWriter.GetInstance(document, memoryStream);

        document.Open();

        // Add header
        document.Add(new Paragraph("PATIENT MEDICAL RECORD")
        {
            Alignment = Element.ALIGN_CENTER,
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 18)
        });

        document.Add(new Paragraph($"Generated: {DateTime.Now:yyyy-MM-dd HH:mm}"));
        document.Add(Chunk.NEWLINE);

        // Add patient information
        document.Add(new Paragraph("Patient Information")
        {
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14)
        });

        var infoTable = new PdfPTable(2)
        {
            WidthPercentage = 100,
            SpacingBefore = 10f,
            SpacingAfter = 10f
        };

        infoTable.AddCell("Patient ID:");
        infoTable.AddCell(patient.PatientId.ToString());
        infoTable.AddCell("Name:");
        infoTable.AddCell(patient.PatientName);
        infoTable.AddCell("Date of Birth:");
        infoTable.AddCell(patient.DateOfBirth?.ToString("yyyy-MM-dd") ?? "N/A");
        infoTable.AddCell("Age:");
        infoTable.AddCell(patient.Age?.ToString() ?? "N/A");
        infoTable.AddCell("Gender:");
        infoTable.AddCell(patient.Gender ?? "N/A");
        infoTable.AddCell("Blood Type:");
        infoTable.AddCell(patient.BloodType ?? "N/A");

        document.Add(infoTable);

        // Add medical history
        if (!string.IsNullOrEmpty(patient.MedicalHistory))
        {
            document.Add(new Paragraph("Medical History")
            {
                Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
                SpacingBefore = 20f
            });
            document.Add(new Paragraph(patient.MedicalHistory)
            {
                SpacingBefore = 10f
            });
        }

        // Add statistics
        document.Add(new Paragraph("Medical Statistics")
        {
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
            SpacingBefore = 20f
        });

        var statsTable = new PdfPTable(2)
        {
            WidthPercentage = 100,
            SpacingBefore = 10f
        };

        statsTable.AddCell("Total Consultations:");
        statsTable.AddCell(patient.TotalConsultations.ToString());
        statsTable.AddCell("Total Appointments:");
        statsTable.AddCell(patient.TotalAppointments.ToString());
        statsTable.AddCell("Medicine Requests:");
        statsTable.AddCell(patient.TotalMedicineRequests.ToString());

        document.Add(statsTable);

        document.Close();
        return memoryStream.ToArray();
    }
}
```

---

## Best Practices

### For API Consumers
1. **Use Filtering**: Always filter patients by relevant criteria when possible
2. **Implement Caching**: Cache patient lists and profiles for better performance
3. **Handle Pagination**: Implement proper pagination for large patient datasets
4. **Validate Data**: Check patient existence and validity before operations
5. **Monitor Activity**: Track patient engagement and health metrics

### For Implementation
1. **Database Transactions**: Use transactions for patient profile updates
2. **Soft Deletes**: Consider soft delete pattern for audit trails
3. **Background Jobs**: Process statistics and reports asynchronously
4. **Rate Limiting**: Implement rate limiting for patient data access
5. **Monitoring**: Track API performance and patient data access patterns

### Security Best Practices
1. **Medical Data Protection**: Encrypt sensitive medical information
2. **Access Control**: Implement strict role-based access control
3. **Input Validation**: Validate all inputs, especially free-text medical fields
4. **Audit Logging**: Log all patient data access and modifications
5. **Data Retention**: Follow healthcare data retention regulations (HIPAA, GDPR)

---

## Future Enhancements

### Planned Features
1. **Advanced Health Monitoring**:
   - `POST /api/Patients/{id}/vitals` - Record patient vitals
   - `GET /api/Patients/{id}/vitals` - Get patient vital history
   - `GET /api/Patients/{id}/health-timeline` - Health timeline visualization
   - `POST /api/Patients/{id}/health-alerts` - Set up health alerts
   - `GET /api/Patients/{id}/risk-assessment` - Health risk assessment

2. **Family & Emergency Contacts**:
   - `POST /api/Patients/{id}/emergency-contacts` - Add emergency contact
   - `GET /api/Patients/{id}/emergency-contacts` - Get emergency contacts
   - `POST /api/Patients/{id}/family-members` - Add family member
   - `GET /api/Patients/{id}/family-history` - Family medical history

3. **Integration Endpoints**:
   - `POST /api/Patients/import` - Bulk import patients
   - `GET /api/Patients/export` - Export patients data
   - `POST /api/Patients/{id}/medical-records` - Upload medical records
   - `GET /api/Patients/{id}/insurance` - Get insurance information
   - `POST /api/Patients/{id}/insurance` - Update insurance info

4. **Telehealth Features**:
   - `POST /api/Patients/{id}/enable-telehealth` - Enable telehealth access
   - `GET /api/Patients/telehealth` - Get telehealth patients
   - `POST /api/Patients/{id}/device-sync` - Sync health device data
   - `GET /api/Patients/{id}/device-data` - Get device data

---

## Testing Strategy

### Unit Tests
```csharp
[TestClass]
public class PatientServiceTests
{
    [TestMethod]
    public async Task CreatePatientAsync_ValidData_CreatesPatient()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        var mockMapper = new Mock<IMapper>();
        var mockLogger = new Mock<ILogger<PatientService>>();
        var service = new PatientService(mockContext.Object, mockMapper.Object, mockLogger.Object);
        
        var dto = new CreatePatientDto
        {
            PatientName = "John Doe",
            UserId = 1,
            Gender = "Male",
            BloodType = "A+"
        };

        // Act
        var result = await service.CreatePatientAsync(dto);

        // Assert
        Assert.IsNotNull(result);
        Assert.AreEqual("John Doe", result.PatientName);
        Assert.AreEqual("A+", result.BloodType);
    }

    [TestMethod]
    [ExpectedException(typeof(ArgumentException))]
    public async Task CreatePatientAsync_InvalidUserId_ThrowsException()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        mockContext.Setup(c => c.Users.FindAsync(It.IsAny<int>())).ReturnsAsync((User)null);
        var service = new PatientService(mockContext.Object, mockMapper.Object, mockLogger.Object);

        var dto = new CreatePatientDto
        {
            PatientName = "John Doe",
            UserId = 999, // Non-existent user
            Gender = "Male",
            BloodType = "A+"
        };

        // Act & Assert
        await service.CreatePatientAsync(dto);
    }
}
```

### Integration Tests
```csharp
[TestClass]
public class PatientsControllerIntegrationTests : IntegrationTestBase
{
    [TestMethod]
    public async Task GetPatients_AdminUser_ReturnsPatients()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Admin);

        // Act
        var response = await client.GetAsync("/api/Patients");

        // Assert
        response.EnsureSuccessStatusCode();
        var patients = await response.Content.ReadFromJsonAsync<PagedResult<PatientDto>>();
        Assert.IsNotNull(patients);
        Assert.IsTrue(patients.Items.Count > 0);
    }

    [TestMethod]
    public async Task CreatePatient_AdminUser_CreatesPatient()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Admin);
        var createDto = new CreatePatientDto
        {
            PatientName = "Test Patient",
            UserId = 1, // Existing user
            Gender = "Male",
            BloodType = "O+"
        };

        // Act
        var response = await client.PostAsJsonAsync("/api/Patients", createDto);

        // Assert
        response.EnsureSuccessStatusCode();
        var patient = await response.Content.ReadFromJsonAsync<PatientDto>();
        Assert.IsNotNull(patient);
        Assert.AreEqual("Test Patient", patient.PatientName);
        Assert.AreEqual("O+", patient.BloodType);
    }
}
```

### Performance Tests
```csharp
[TestClass]
public class PatientPerformanceTests
{
    [TestMethod]
    public async Task GetPatients_WithFilters_PerformanceTest()
    {
        // Arrange
        var stopwatch = new Stopwatch();
        var service = new PatientService(/* dependencies */);
        var filter = new PatientFilterDto
        {
            Gender = "Male",
            MinAge = 18,
            PageSize = 50
        };

        // Act
        stopwatch.Start();
        var result = await service.GetPatientsAsync(filter);
        stopwatch.Stop();

        // Assert
        Assert.IsTrue(stopwatch.ElapsedMilliseconds < 500,
            $"Query took {stopwatch.ElapsedMilliseconds}ms, expected < 500ms");
        Assert.AreEqual(50, result.Items.Count);
    }
}
```

---

## Support & Documentation

### Getting Help
- **API Support**: patients-api@healthaid.com
- **Technical Issues**: dev-support@healthaid.com
- **Medical Data Inquiries**: medical-data@healthaid.com
- **Documentation**: https://docs.healthaid.com/api/patients
- **Developer Portal**: https://developer.healthaid.com

### Service Level Agreement (SLA)
- **Availability**: 99.9% uptime for critical endpoints
- **Response Time**: < 200ms for 95% of requests
- **Support Hours**: 24/7 for critical medical systems
- **Data Freshness**: Patient data updated in real-time

### Emergency Contact
- **Critical System Issues**: +1-800-HEALTH-AID (24/7)
- **Patient Data Emergencies**: patients-emergency@healthaid.com
- **Medical Emergency Coordination**: emergency-coordination@healthaid.com

---

## Related APIs
- **Users API**: User account management
- **Doctors API**: Healthcare provider information
- **Appointments API**: Patient appointment scheduling
- **Consultations API**: Doctor-patient consultations
- **Medicine API**: Medicine requests and prescriptions
- **NGOs API**: Non-governmental organizations
- **Laboratory API**: Test results and reports

---

## Changelog

### v1.3.0 (Current)
- Added patient medical summary endpoint
- Enhanced filtering with age range and medical history flags
- Added comprehensive statistics endpoint
- Added blood type validation and management
- Improved performance with optimized queries

### v1.2.0
- Added patient-by-NGO lookup endpoint
- Added patient-by-user lookup endpoint
- Enhanced security and access control
- Added blood types listing endpoint
- Improved validation and error handling

### v1.1.0
- Added toggle active status endpoint
- Added patient statistics
- Added medical history chronic condition detection
- Added patient existence check
- Improved validation and error handling

### v1.0.0
- Initial release with basic CRUD operations
- Role-based access control
- Integration with user management
- Basic filtering and pagination
- NGO association support

### Planned for v1.4.0
- Advanced health monitoring and vitals tracking
- Family medical history and emergency contacts
- Bulk import/export functionality
- Telehealth integration
- Real-time health alerts and notifications
- Insurance information management
