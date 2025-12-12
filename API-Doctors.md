# 📚 **Doctors API Documentation**

## 📌 **Overview**
The Doctors API provides comprehensive management of healthcare provider profiles within the HealthAid system. This API allows creating, updating, and retrieving doctor information, managing availability, and accessing specialized medical professional data.

---

## 🔗 **Base URL**
```
https://api.healthaid.com/api/Doctors
```

---

## 🔐 **Authentication & Authorization**
Endpoints have varied authentication requirements from public access to admin-only operations.

### **Roles and Permissions:**
- **Admin**: Full access to all endpoints
- **Manager**: Most access except sensitive operations
- **Doctor**: Access to own profile, availability toggle
- **Public**: Read-only access to doctor listings
- **Patients**: Can view doctor information for appointments

```http
Authorization: Bearer {your_jwt_token}  # For authenticated endpoints
```

---

## 📊 **Models**

### **Doctor Model** (`Models/Doctor.cs`)
```csharp
public class Doctor
{
    public int DoctorId { get; set; }
    public string Specialization { get; set; } = string.Empty;
    public int YearsExperience { get; set; }
    public string? Bio { get; set; }
    public string LicenseNumber { get; set; } = string.Empty;
    public string? AvailableHours { get; set; }
    public int UserId { get; set; }
    public virtual User User { get; set; } = null!;
    public virtual ICollection<Consultation> Consultations { get; set; }
    public virtual ICollection<MentalSupportSession> MentalSupportSessions { get; set; }
    public virtual ICollection<Appointment> Appointments { get; set; }
}
```

### **Key Properties:**
- **Specialization**: Medical specialty (Cardiology, Pediatrics, etc.)
- **LicenseNumber**: Unique medical license identifier
- **YearsExperience**: Professional experience in years
- **Bio**: Professional background and qualifications
- **AvailableHours**: Scheduling availability description

### **Relationships:**
- **One-to-One** with `User` (each doctor has one user account)
- **One-to-Many** with `Consultations` (doctor can have multiple consultations)
- **One-to-Many** with `MentalSupportSessions` (specialized mental health sessions)
- **One-to-Many** with `Appointments` (doctor's scheduled appointments)

---

## 📋 **API Endpoints**

### **1. 📥 Get All Doctors** `GET /api/Doctors`

Retrieves a paginated list of doctors with advanced filtering and sorting capabilities. **Public access allowed.**

#### **Request Parameters (Query String):**
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `Specialization` | string | No | Filter by medical specialization | `?Specialization=Cardiology` |
| `Search` | string | No | Search by name, specialization, or bio | `?Search=Dr. Smith` |
| `MinYearsExperience` | int | No | Minimum years of experience | `?MinYearsExperience=5` |
| `MaxYearsExperience` | int | No | Maximum years of experience | `?MaxYearsExperience=30` |
| `IsAvailable` | bool | No | Filter by availability status | `?IsAvailable=true` |
| `City` | string | No | Filter by doctor's city | `?City=New York` |
| `Country` | string | No | Filter by doctor's country | `?Country=USA` |
| `Page` | int | No | Page number (default: 1) | `?Page=2` |
| `PageSize` | int | No | Items per page (default: 10) | `?PageSize=25` |
| `SortBy` | string | No | Sort field: `experience`, `specialization`, `name` | `?SortBy=experience` |
| `SortDesc` | bool | No | Sort descending (default: false) | `?SortDesc=true` |

#### **Response:**
```json
{
  "items": [
    {
      "doctorId": 1,
      "specialization": "Cardiology",
      "yearsExperience": 15,
      "bio": "Board-certified cardiologist specializing in heart diseases...",
      "licenseNumber": "MED-12345",
      "availableHours": "Mon-Fri: 9 AM - 5 PM",
      "userId": 12,
      "user": {
        "firstName": "Sarah",
        "lastName": "Johnson",
        "email": "sarah.johnson@healthaid.com",
        "phone": "+1-555-123-4567",
        "city": "New York",
        "country": "USA",
        "profileImage": "https://example.com/profiles/sarah.jpg"
      },
      "totalConsultations": 1250,
      "averageRating": 4.8,
      "isAvailable": true
    }
  ],
  "totalCount": 150,
  "page": 1,
  "pageSize": 10,
  "totalPages": 15
}
```

#### **Public Access Features:**
- No authentication required for listing
- Patients can search for doctors by specialization
- Filter by location, experience, and availability
- Sort by relevance or experience

#### **HTTP Status Codes:**
- `200 OK` - Success
- `400 Bad Request` - Invalid parameters
- `500 Internal Server Error` - Server error

---

### **2. 📄 Get Doctor by ID** `GET /api/Doctors/{id}`

Retrieves a specific doctor by their ID. **Public access allowed.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Doctor ID |

#### **Response:**
```json
{
  "doctorId": 1,
  "specialization": "Cardiology",
  "yearsExperience": 15,
  "bio": "Board-certified cardiologist with 15 years of experience...",
  "licenseNumber": "MED-12345",
  "availableHours": "Mon-Fri: 9 AM - 5 PM",
  "userId": 12,
  "user": {
    "firstName": "Sarah",
    "lastName": "Johnson",
    "email": "sarah.johnson@healthaid.com",
    "phone": "+1-555-123-4567",
    "city": "New York",
    "country": "USA",
    "profileImage": "https://example.com/profiles/sarah.jpg"
  },
  "totalConsultations": 1250,
  "averageRating": 4.8,
  "isAvailable": true
}
```

#### **Privacy Considerations:**
- Public can view basic doctor information
- Contact details may be limited for privacy
- Full profile accessible to patients with appointments

#### **HTTP Status Codes:**
- `200 OK` - Success
- `404 Not Found` - Doctor not found

---

### **3. 👤 Get Doctor by User ID** `GET /api/Doctors/user/{userId}`

Retrieves a doctor profile associated with a specific user account. **Requires authentication.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `userId` | int | Yes | User ID |

#### **Response:**
```json
{
  "doctorId": 1,
  "specialization": "Cardiology",
  "yearsExperience": 15,
  "bio": "Board-certified cardiologist with 15 years of experience...",
  "licenseNumber": "MED-12345",
  "availableHours": "Mon-Fri: 9 AM - 5 PM",
  "userId": 12,
  "user": {
    "firstName": "Sarah",
    "lastName": "Johnson",
    "email": "sarah.johnson@healthaid.com"
  },
  "totalConsultations": 1250,
  "averageRating": 4.8,
  "isAvailable": true
}
```

#### **Use Cases:**
- Doctor accessing own profile
- Admin managing doctor-user associations
- Profile lookup during authentication
- Role verification

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - User cannot access this doctor profile
- `404 Not Found` - Doctor not found for this user

---

### **4. ➕ Create Doctor Profile** `POST /api/Doctors`

Creates a new doctor profile. **Admin or Manager role required.**

#### **Request Body:**
```json
{
  "specialization": "Cardiology",
  "yearsExperience": 15,
  "bio": "Board-certified cardiologist specializing in heart diseases...",
  "licenseNumber": "MED-12345",
  "availableHours": "Mon-Fri: 9 AM - 5 PM",
  "userId": 12
}
```

#### **Validation Rules:**
- `specialization`: Required, 3-50 characters
- `yearsExperience`: Required, 0-60 years
- `licenseNumber`: Required, 5-20 characters, must be unique
- `userId`: Required, must exist in Users table
- `bio`: Optional, max 500 characters
- `availableHours`: Optional, max 200 characters

#### **Response:**
```json
{
  "doctorId": 156,
  "specialization": "Cardiology",
  "yearsExperience": 15,
  "bio": "Board-certified cardiologist specializing in heart diseases...",
  "licenseNumber": "MED-12345",
  "availableHours": "Mon-Fri: 9 AM - 5 PM",
  "userId": 12,
  "user": {
    "firstName": "Sarah",
    "lastName": "Johnson",
    "email": "sarah.johnson@healthaid.com"
  },
  "totalConsultations": 0,
  "averageRating": null,
  "isAvailable": true
}
```

#### **Business Logic:**
1. Validates license number uniqueness
2. Verifies user exists
3. Updates user role to "Doctor" if needed
4. Creates doctor profile linked to user
5. Returns complete profile with user data

#### **HTTP Status Codes:**
- `201 Created` - Doctor created successfully
- `400 Bad Request` - Invalid data or duplicate license
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - User not found

---

### **5. ✏️ Update Doctor Profile** `PUT /api/Doctors/{id}`

Updates an existing doctor profile. **Admin, Manager, or the doctor themselves can update.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Doctor ID |

#### **Request Body:**
```json
{
  "specialization": "Interventional Cardiology",
  "yearsExperience": 16,
  "bio": "Updated bio with new certifications...",
  "licenseNumber": "MED-12345-A",
  "availableHours": "Mon-Thu: 8 AM - 4 PM",
  "isAvailable": true
}
```

#### **Response:**
```json
{
  "doctorId": 1,
  "specialization": "Interventional Cardiology",
  "yearsExperience": 16,
  "bio": "Updated bio with new certifications...",
  "licenseNumber": "MED-12345-A",
  "availableHours": "Mon-Thu: 8 AM - 4 PM",
  "userId": 12,
  "user": {
    "firstName": "Sarah",
    "lastName": "Johnson",
    "email": "sarah.johnson@healthaid.com"
  },
  "totalConsultations": 1250,
  "averageRating": 4.8,
  "isAvailable": true
}
```

#### **Partial Update Support:**
- Only provided fields are updated
- Null values are ignored (not set to null)
- License number validated for uniqueness
- Access control: Doctors can only update their own profile

#### **HTTP Status Codes:**
- `200 OK` - Success
- `400 Bad Request` - Invalid data or duplicate license
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions or not owner
- `404 Not Found` - Doctor not found

---

### **6. 🗑️ Delete Doctor Profile** `DELETE /api/Doctors/{id}`

Permanently deletes a doctor profile. **Admin role only.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Doctor ID |

#### **Response:**
`204 No Content` - Successful deletion (no response body)

#### **Deletion Logic:**
1. Removes doctor profile from database
2. Updates user role if no other doctor profiles exist
3. Maintains user account (doesn't delete user)
4. Consider soft delete for audit trails

#### **HTTP Status Codes:**
- `204 No Content` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions (Admin only)
- `404 Not Found` - Doctor not found

---

### **7. 🔄 Toggle Doctor Availability** `POST /api/Doctors/{id}/toggle-availability`

Toggles a doctor's availability status. **Admin, Manager, or the doctor themselves can toggle.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Doctor ID |

#### **Response:**
```json
{
  "message": "Availability toggled successfully"
}
```

#### **Availability Logic:**
- Toggles between available/unavailable states
- Affects appointment scheduling
- Can be based on schedule, capacity, or manual setting
- Real-time updates for appointment system

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions or not owner
- `404 Not Found` - Doctor not found

---

### **8. 🎓 Get All Specializations** `GET /api/Doctors/specializations`

Retrieves all unique medical specializations in the system. **Public access allowed.**

#### **Response:**
```json
[
  "Allergy and Immunology",
  "Anesthesiology",
  "Cardiology",
  "Dermatology",
  "Emergency Medicine",
  "Family Medicine",
  "Gastroenterology",
  "Internal Medicine",
  "Neurology",
  "Obstetrics and Gynecology",
  "Ophthalmology",
  "Orthopedics",
  "Pediatrics",
  "Psychiatry",
  "Radiology",
  "Surgery",
  "Urology"
]
```

#### **Use Cases:**
- Populate specialization dropdowns in UI
- Filter doctors by specialty
- Report on medical service offerings
- Market analysis by specialty

#### **HTTP Status Codes:**
- `200 OK` - Success

---

### **9. 📊 Get Doctor Statistics** `GET /api/Doctors/stats`

Retrieves comprehensive doctor statistics. **Admin or Manager role required.**

#### **Response:**
```json
{
  "totalDoctors": 245,
  "availableDoctors": 180,
  "specializationsCount": {
    "Cardiology": 25,
    "Pediatrics": 40,
    "Internal Medicine": 35,
    "Orthopedics": 30,
    "Dermatology": 20,
    "Other": 95
  },
  "averageExperience": 12.5,
  "newDoctorsThisMonth": 8
}
```

#### **Statistics Included:**
- **Total Doctors**: Count of all doctors in system
- **Available Doctors**: Count of currently available doctors
- **Specializations Distribution**: Breakdown by medical specialty
- **Average Experience**: Mean years of experience
- **Monthly Growth**: New doctors added in last 30 days

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions

---

### **10. ✅ Get Available Doctors** `GET /api/Doctors/available`

Retrieves all currently available doctors. **Public access allowed.**

#### **Response:**
```json
[
  {
    "doctorId": 1,
    "specialization": "Cardiology",
    "yearsExperience": 15,
    "bio": "Available for consultations...",
    "licenseNumber": "MED-12345",
    "availableHours": "Mon-Fri: 9 AM - 5 PM",
    "userId": 12,
    "user": {
      "firstName": "Sarah",
      "lastName": "Johnson",
      "email": "sarah.johnson@healthaid.com"
    },
    "totalConsultations": 1250,
    "averageRating": 4.8,
    "isAvailable": true
  }
]
```

#### **Availability Criteria:**
- Currently accepting new patients
- Has appointment slots available
- Not on vacation or leave
- Within working hours
- Not at maximum patient capacity

#### **HTTP Status Codes:**
- `200 OK` - Success

---

### **11. 🩺 Get Doctors by Specialization** `GET /api/Doctors/specialization/{specialization}`

Retrieves all doctors with a specific medical specialization. **Public access allowed.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `specialization` | string | Yes | Medical specialization name |

#### **Response:**
```json
[
  {
    "doctorId": 1,
    "specialization": "Cardiology",
    "yearsExperience": 15,
    "bio": "Cardiology specialist...",
    "licenseNumber": "MED-12345",
    "availableHours": "Mon-Fri: 9 AM - 5 PM",
    "userId": 12,
    "user": {
      "firstName": "Sarah",
      "lastName": "Johnson",
      "email": "sarah.johnson@healthaid.com"
    },
    "totalConsultations": 1250,
    "averageRating": 4.8,
    "isAvailable": true
  },
  {
    "doctorId": 2,
    "specialization": "Cardiology",
    "yearsExperience": 10,
    "bio": "Another cardiology specialist...",
    "licenseNumber": "MED-67890",
    "availableHours": "Tue-Sat: 10 AM - 6 PM",
    "userId": 15,
    "user": {
      "firstName": "Michael",
      "lastName": "Chen",
      "email": "michael.chen@healthaid.com"
    },
    "totalConsultations": 850,
    "averageRating": 4.9,
    "isAvailable": true
  }
]
```

#### **Specialization Matching:**
- Case-insensitive search
- Exact match or contains logic
- Can include sub-specialties
- Useful for patient referrals

#### **HTTP Status Codes:**
- `200 OK` - Success
- `404 Not Found` - No doctors with this specialization

---

### **12. 🔍 Check License Number Exists** `GET /api/Doctors/check-license/{licenseNumber}`

Checks if a medical license number already exists in the system. **Public access allowed.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `licenseNumber` | string | Yes | Medical license number to check |

#### **Response:**
```json
true
```
or
```json
false
```

#### **Use Cases:**
- Validate license uniqueness during registration
- Prevent duplicate doctor profiles
- License verification workflows
- Compliance monitoring

#### **HTTP Status Codes:**
- `200 OK` - Success (returns boolean)

---

## 📝 **Data Transfer Objects (DTOs)**

### **CreateDoctorDto**
```csharp
public class CreateDoctorDto
{
    [Required] public string Specialization { get; set; } = string.Empty;
    [Required] [Range(0, 60)] public int YearsExperience { get; set; }
    [StringLength(500)] public string? Bio { get; set; }
    [Required] [StringLength(20, MinimumLength = 5)] 
    public string LicenseNumber { get; set; } = string.Empty;
    [StringLength(200)] public string? AvailableHours { get; set; }
    [Required] public int UserId { get; set; }
}
```

### **DoctorDto**
```csharp
public class DoctorDto
{
    public int DoctorId { get; set; }
    public string Specialization { get; set; } = string.Empty;
    public int YearsExperience { get; set; }
    public string? Bio { get; set; }
    public string LicenseNumber { get; set; } = string.Empty;
    public string? AvailableHours { get; set; }
    public int UserId { get; set; }
    public UserDto? User { get; set; }
    public int TotalConsultations { get; set; }
    public double? AverageRating { get; set; }
    public bool IsAvailable { get; set; } = true;
}
```

### **DoctorFilterDto**
```csharp
public class DoctorFilterDto
{
    public string? Specialization { get; set; }
    public string? Search { get; set; }
    public int? MinYearsExperience { get; set; }
    public int? MaxYearsExperience { get; set; }
    public bool? IsAvailable { get; set; }
    public string? City { get; set; }
    public string? Country { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = false;
}
```

### **UpdateDoctorDto**
```csharp
public class UpdateDoctorDto
{
    [StringLength(50, MinimumLength = 3)] public string? Specialization { get; set; }
    [Range(0, 60)] public int? YearsExperience { get; set; }
    [StringLength(500)] public string? Bio { get; set; }
    [StringLength(20, MinimumLength = 5)] public string? LicenseNumber { get; set; }
    [StringLength(200)] public string? AvailableHours { get; set; }
    public bool? IsAvailable { get; set; }
}
```

### **DoctorStatsDto**
```csharp
public class DoctorStatsDto
{
    public int TotalDoctors { get; set; }
    public int AvailableDoctors { get; set; }
    public Dictionary<string, int> SpecializationsCount { get; set; } = new();
    public double AverageExperience { get; set; }
    public int NewDoctorsThisMonth { get; set; }
}
```

---

## 🔧 **Service Layer**

### **IDoctorService Interface**
```csharp
public interface IDoctorService
{
    Task<PagedResult<DoctorDto>> GetDoctorsAsync(DoctorFilterDto filter);
    Task<DoctorDto?> GetDoctorByIdAsync(int id);
    Task<DoctorDto?> GetDoctorByUserIdAsync(int userId);
    Task<DoctorDto> CreateDoctorAsync(CreateDoctorDto doctorDto);
    Task<DoctorDto?> UpdateDoctorAsync(int id, UpdateDoctorDto doctorDto);
    Task<bool> DeleteDoctorAsync(int id);
    Task<bool> ToggleAvailabilityAsync(int id);
    Task<IEnumerable<string>> GetSpecializationsAsync();
    Task<DoctorStatsDto> GetDoctorStatsAsync();
    Task<IEnumerable<DoctorDto>> GetAvailableDoctorsAsync();
    Task<IEnumerable<DoctorDto>> GetDoctorsBySpecializationAsync(string specialization);
    Task<bool> LicenseNumberExistsAsync(string licenseNumber);
}
```

### **Key Service Methods:**

#### **CreateDoctorAsync**
```csharp
public async Task<DoctorDto> CreateDoctorAsync(CreateDoctorDto doctorDto)
{
    // License uniqueness check
    if (await LicenseNumberExistsAsync(doctorDto.LicenseNumber))
        throw new ArgumentException("License number already exists");
    
    // User validation and role update
    var user = await _context.Users.FindAsync(doctorDto.UserId);
    if (user == null) throw new ArgumentException("User not found");
    
    if (user.Role != "Doctor")
    {
        user.Role = "Doctor";
        _context.Users.Update(user);
    }
    
    // Create doctor profile
    var doctor = new Doctor
    {
        Specialization = doctorDto.Specialization,
        YearsExperience = doctorDto.YearsExperience,
        Bio = doctorDto.Bio,
        LicenseNumber = doctorDto.LicenseNumber,
        AvailableHours = doctorDto.AvailableHours,
        UserId = doctorDto.UserId
    };
    
    _context.Doctors.Add(doctor);
    await _context.SaveChangesAsync();
    
    return await GetDoctorByIdAsync(doctor.DoctorId);
}
```

#### **GetDoctorStatsAsync**
```csharp
public async Task<DoctorStatsDto> GetDoctorStatsAsync()
{
    var totalDoctors = await _context.Doctors.CountAsync();
    var availableDoctors = await _context.Doctors.CountAsync(d => d.IsAvailable);
    
    var specializationsCount = await _context.Doctors
        .GroupBy(d => d.Specialization)
        .Select(g => new { Specialization = g.Key, Count = g.Count() })
        .ToDictionaryAsync(x => x.Specialization, x => x.Count);
    
    var averageExperience = await _context.Doctors
        .AverageAsync(d => (double)d.YearsExperience);
    
    var newDoctorsThisMonth = await _context.Doctors
        .CountAsync(d => d.User.CreatedAt >= DateTime.UtcNow.AddMonths(-1));
    
    return new DoctorStatsDto
    {
        TotalDoctors = totalDoctors,
        AvailableDoctors = availableDoctors,
        SpecializationsCount = specializationsCount,
        AverageExperience = Math.Round(averageExperience, 1),
        NewDoctorsThisMonth = newDoctorsThisMonth
    };
}
```

---

## 🏗️ **Architecture Patterns**

### **Domain-Driven Design:**
```csharp
public class Doctor : IAggregateRoot
{
    public int DoctorId { get; private set; }
    public string LicenseNumber { get; private set; }
    public string Specialization { get; private set; }
    public bool IsAvailable { get; private set; }
    public DoctorSchedule Schedule { get; private set; }
    
    public void UpdateSpecialization(string specialization)
    {
        if (string.IsNullOrWhiteSpace(specialization))
            throw new ArgumentException("Specialization cannot be empty");
        
        Specialization = specialization;
        AddDomainEvent(new DoctorSpecializationUpdatedEvent(this));
    }
    
    public void UpdateLicense(string licenseNumber)
    {
        if (string.IsNullOrWhiteSpace(licenseNumber))
            throw new ArgumentException("License number cannot be empty");
        
        if (licenseNumber.Length < 5 || licenseNumber.Length > 20)
            throw new ArgumentException("License number must be 5-20 characters");
        
        LicenseNumber = licenseNumber;
        AddDomainEvent(new DoctorLicenseUpdatedEvent(this));
    }
    
    public void SetAvailability(bool isAvailable, string reason = null)
    {
        IsAvailable = isAvailable;
        var availabilityEvent = isAvailable ? 
            new DoctorBecameAvailableEvent(this, reason) : 
            new DoctorBecameUnavailableEvent(this, reason);
        
        AddDomainEvent(availabilityEvent);
    }
}

public class DoctorSchedule : ValueObject
{
    public Dictionary<DayOfWeek, List<TimeSlot>> WeeklySchedule { get; }
    public List<DateTime> Holidays { get; }
    public List<DateTime> TimeOff { get; }
    
    public bool IsAvailable(DateTime dateTime)
    {
        var dayOfWeek = dateTime.DayOfWeek;
        var timeOfDay = dateTime.TimeOfDay;
        
        if (Holidays.Contains(dateTime.Date) || TimeOff.Contains(dateTime.Date))
            return false;
        
        if (!WeeklySchedule.ContainsKey(dayOfWeek))
            return false;
        
        return WeeklySchedule[dayOfWeek]
            .Any(slot => slot.Start <= timeOfDay && slot.End >= timeOfDay);
    }
}
```

### **CQRS Pattern for Doctor Queries:**
```csharp
public interface IDoctorQueryService
{
    Task<DoctorDetailDto> GetDoctorDetailAsync(int doctorId);
    Task<PagedResult<DoctorSearchResultDto>> SearchDoctorsAsync(DoctorSearchQuery query);
    Task<IEnumerable<DoctorAvailabilityDto>> GetDoctorAvailabilityAsync(int doctorId, DateTime startDate, DateTime endDate);
    Task<DoctorStatisticsDto> GetDoctorStatisticsAsync(int doctorId);
}

public interface IDoctorCommandService
{
    Task<int> RegisterDoctorAsync(RegisterDoctorCommand command);
    Task UpdateDoctorProfileAsync(UpdateDoctorProfileCommand command);
    Task SetDoctorAvailabilityAsync(SetDoctorAvailabilityCommand command);
    Task DeleteDoctorAsync(DeleteDoctorCommand command);
}
```

---

## 🔒 **Security & Privacy**

### **Medical License Protection:**
```csharp
public class LicenseNumberProtectionService
{
    private readonly IDataProtector _protector;
    
    public LicenseNumberProtectionService(IDataProtectionProvider provider)
    {
        _protector = provider.CreateProtector("LicenseNumbers");
    }
    
    public string ProtectLicenseNumber(string licenseNumber)
    {
        // Encrypt license number for storage
        return _protector.Protect(licenseNumber);
    }
    
    public string UnprotectLicenseNumber(string protectedLicense)
    {
        // Decrypt for verification
        return _protector.Unprotect(protectedLicense);
    }
    
    public string MaskLicenseNumber(string licenseNumber)
    {
        // Display masked version: MED-*****-***
        if (string.IsNullOrEmpty(licenseNumber) || licenseNumber.Length < 6)
            return "******";
        
        var visiblePart = licenseNumber.Substring(0, 4);
        var maskedPart = new string('*', Math.Max(licenseNumber.Length - 4, 0));
        return $"{visiblePart}{maskedPart}";
    }
}
```

### **Role-Based Access Control:**
```csharp
public class DoctorAuthorizationHandler : AuthorizationHandler<DoctorAccessRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        DoctorAccessRequirement requirement)
    {
        var user = context.User;
        var doctorId = requirement.DoctorId;
        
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
        
        // Doctor can access own profile
        if (user.IsInRole("Doctor"))
        {
            var userId = user.GetUserId();
            var doctorUserId = GetDoctorUserId(doctorId);
            
            if (userId == doctorUserId)
            {
                context.Succeed(requirement);
                return Task.CompletedTask;
            }
        }
        
        // Public can only read
        if (requirement.Operation == "Read" && doctorId > 0)
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }
        
        return Task.CompletedTask;
    }
}
```

---

## 📈 **Performance Optimization**

### **Database Indexing Strategy:**
```sql
-- Essential indexes for Doctors table
CREATE INDEX IX_Doctors_UserId ON Doctors(UserId);
CREATE INDEX IX_Doctors_Specialization ON Doctors(Specialization);
CREATE INDEX IX_Doctors_LicenseNumber ON Doctors(LicenseNumber);
CREATE INDEX IX_Doctors_YearsExperience ON Doctors(YearsExperience);
CREATE INDEX IX_Doctors_IsAvailable ON Doctors(IsAvailable);
CREATE INDEX IX_Doctors_UserId_Specialization ON Doctors(UserId, Specialization);

-- Composite indexes for common queries
CREATE INDEX IX_Doctors_Search ON Doctors(Specialization, YearsExperience, IsAvailable);
CREATE INDEX IX_Doctors_Availability ON Doctors(IsAvailable, Specialization, UserId);
```

### **Caching Strategy:**
```csharp
public class DoctorCacheService
{
    private readonly IMemoryCache _cache;
    private readonly IDistributedCache _distributedCache;
    
    public async Task<DoctorDto> GetDoctorWithCacheAsync(int doctorId)
    {
        var cacheKey = $"doctor_{doctorId}";
        
        // Try memory cache first
        if (_cache.TryGetValue(cacheKey, out DoctorDto cachedDoctor))
            return cachedDoctor;
        
        // Try distributed cache
        var distributedCacheData = await _distributedCache.GetStringAsync(cacheKey);
        if (distributedCacheData != null)
        {
            var doctor = JsonSerializer.Deserialize<DoctorDto>(distributedCacheData);
            _cache.Set(cacheKey, doctor, TimeSpan.FromMinutes(5));
            return doctor;
        }
        
        // Load from database
        var doctor = await LoadDoctorFromDatabaseAsync(doctorId);
        
        // Cache in both memory and distributed cache
        var cacheOptions = new MemoryCacheEntryOptions()
            .SetAbsoluteExpiration(TimeSpan.FromMinutes(10))
            .SetSlidingExpiration(TimeSpan.FromMinutes(2));
        
        _cache.Set(cacheKey, doctor, cacheOptions);
        await _distributedCache.SetStringAsync(cacheKey, 
            JsonSerializer.Serialize(doctor),
            new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(1) });
        
        return doctor;
    }
    
    public async Task InvalidateDoctorCacheAsync(int doctorId)
    {
        var cacheKey = $"doctor_{doctorId}";
        _cache.Remove(cacheKey);
        await _distributedCache.RemoveAsync(cacheKey);
    }
}
```

### **Query Optimization Techniques:**
```csharp
public class OptimizedDoctorQuery
{
    public async Task<PagedResult<DoctorSearchResultDto>> SearchDoctorsOptimizedAsync(
        DoctorSearchQuery query)
    {
        // Use compiled query for performance
        var compiledQuery = EF.CompileAsyncQuery(
            (ApplicationDbContext context, string specialization, string city, bool? isAvailable) =>
                context.Doctors
                    .AsNoTracking()
                    .Where(d => 
                        (string.IsNullOrEmpty(specialization) || d.Specialization.Contains(specialization)) &&
                        (string.IsNullOrEmpty(city) || d.User.City == city) &&
                        (!isAvailable.HasValue || d.IsAvailable == isAvailable.Value))
                    .Select(d => new DoctorSearchResultDto
                    {
                        DoctorId = d.DoctorId,
                        Specialization = d.Specialization,
                        YearsExperience = d.YearsExperience,
                        FullName = d.User.FirstName + " " + d.User.LastName,
                        City = d.User.City,
                        IsAvailable = d.IsAvailable
                    })
        );
        
        var results = await compiledQuery(_context, query.Specialization, query.City, query.IsAvailable)
            .Skip((query.Page - 1) * query.PageSize)
            .Take(query.PageSize)
            .ToListAsync();
        
        var totalCount = await _context.Doctors
            .CountAsync(d => 
                (string.IsNullOrEmpty(query.Specialization) || d.Specialization.Contains(query.Specialization)) &&
                (string.IsNullOrEmpty(query.City) || d.User.City == query.City) &&
                (!query.IsAvailable.HasValue || d.IsAvailable == query.IsAvailable.Value));
        
        return new PagedResult<DoctorSearchResultDto>(results, totalCount, query.Page, query.PageSize);
    }
}
```

---

## 🔄 **Integration Points**

### **With Appointments System:**
```csharp
public class DoctorAppointmentIntegrationService
{
    public async Task<IEnumerable<TimeSlot>> GetAvailableTimeSlotsAsync(int doctorId, DateTime date)
    {
        var doctor = await _doctorService.GetDoctorByIdAsync(doctorId);
        if (doctor == null || !doctor.IsAvailable)
            return Enumerable.Empty<TimeSlot>();
        
        // Get doctor's schedule
        var schedule = await GetDoctorScheduleAsync(doctorId);
        
        // Get existing appointments for the day
        var appointments = await _appointmentService.GetDoctorAppointmentsAsync(doctorId, date);
        
        // Calculate available time slots
        var availableSlots = schedule.GetTimeSlotsForDate(date.Date)
            .Where(slot => !appointments.Any(appt => 
                appt.StartTime <= slot.EndTime && appt.EndTime >= slot.StartTime))
            .Where(slot => slot.StartTime >= DateTime.Now) // Don't show past slots
            .OrderBy(slot => slot.StartTime);
        
        return availableSlots;
    }
    
    public async Task<bool> CanDoctorAcceptAppointmentAsync(int doctorId, DateTime startTime, DateTime endTime)
    {
        var doctor = await _doctorService.GetDoctorByIdAsync(doctorId);
        if (doctor == null || !doctor.IsAvailable)
            return false;
        
        // Check if doctor is at capacity
        var dailyAppointments = await _appointmentService.GetDoctorAppointmentsAsync(
            doctorId, startTime.Date);
        
        if (dailyAppointments.Count() >= doctor.MaxDailyAppointments)
            return false;
        
        // Check if time slot is available
        var conflictingAppointments = dailyAppointments
            .Where(a => a.StartTime < endTime && a.EndTime > startTime);
        
        return !conflictingAppointments.Any();
    }
}
```

### **With Telemedicine Platform:**
```csharp
public class DoctorTelemedicineService
{
    public async Task<TelemedicineSession> StartVideoConsultationAsync(int doctorId, int patientId)
    {
        var doctor = await _doctorService.GetDoctorByIdAsync(doctorId);
        if (doctor == null || !doctor.IsAvailable)
            throw new InvalidOperationException("Doctor is not available");
        
        // Verify doctor has telemedicine capabilities
        if (!doctor.TelemedicineEnabled)
            throw new InvalidOperationException("Doctor does not offer telemedicine");
        
        // Create video consultation session
        var session = new TelemedicineSession
        {
            DoctorId = doctorId,
            PatientId = patientId,
            StartTime = DateTime.UtcNow,
            Status = "Active",
            RoomId = GenerateRoomId(),
            AccessToken = GenerateAccessToken()
        };
        
        // Notify doctor and patient
        await _notificationService.SendTelemedicineNotificationAsync(
            doctor.UserId, patientId, session.RoomId);
        
        // Log session for billing and records
        await _telemetryService.LogSessionStartAsync(session);
        
        return session;
    }
}
```

### **With Billing System:**
```csharp
public class DoctorBillingService
{
    public async Task<DoctorFinancialReport> GetDoctorFinancialReportAsync(int doctorId, DateTime startDate, DateTime endDate)
    {
        var doctor = await _doctorService.GetDoctorByIdAsync(doctorId);
        if (doctor == null)
            throw new ArgumentException("Doctor not found");
        
        // Get all consultations in date range
        var consultations = await _consultationService.GetConsultationsByDoctorAsync(
            doctorId, startDate, endDate);
        
        // Get all appointments in date range
        var appointments = await _appointmentService.GetDoctorAppointmentsAsync(
            doctorId, startDate, endDate);
        
        // Calculate revenue
        var consultationRevenue = consultations
            .Where(c => c.Status == "Completed")
            .Sum(c => c.Fee ?? 0);
        
        var appointmentRevenue = appointments
            .Where(a => a.Status == "Completed")
            .Sum(a => a.Fee ?? 0);
        
        // Calculate metrics
        var totalSessions = consultations.Count + appointments.Count;
        var completedSessions = consultations.Count(c => c.Status == "Completed") +
                               appointments.Count(a => a.Status == "Completed");
        var completionRate = totalSessions > 0 ? 
            (double)completedSessions / totalSessions * 100 : 0;
        
        return new DoctorFinancialReport
        {
            DoctorId = doctorId,
            DoctorName = $"{doctor.User.FirstName} {doctor.User.LastName}",
            Period = $"{startDate:yyyy-MM-dd} to {endDate:yyyy-MM-dd}",
            TotalRevenue = consultationRevenue + appointmentRevenue,
            ConsultationCount = consultations.Count,
            AppointmentCount = appointments.Count,
            CompletedSessions = completedSessions,
            CompletionRate = Math.Round(completionRate, 2),
            AverageSessionDuration = CalculateAverageDuration(consultations, appointments),
            PeakHours = CalculatePeakHours(consultations, appointments)
        };
    }
}
```

---

## ⚠️ **Error Handling & Validation**

### **Custom Exceptions:**
```csharp
public class DoctorException : Exception
{
    public DoctorException(string message) : base(message) { }
}

public class DoctorNotFoundException : DoctorException
{
    public DoctorNotFoundException(int doctorId) 
        : base($"Doctor with ID {doctorId} not found") { }
}

public class LicenseNumberExistsException : DoctorException
{
    public LicenseNumberExistsException(string licenseNumber) 
        : base($"License number '{licenseNumber}' already exists in the system") { }
}

public class DoctorNotAvailableException : DoctorException
{
    public DoctorNotAvailableException(int doctorId) 
        : base($"Doctor with ID {doctorId} is not currently available") { }
}

public class DoctorAccessDeniedException : DoctorException
{
    public DoctorAccessDeniedException(int doctorId, int userId) 
        : base($"User {userId} does not have access to doctor {doctorId}") { }
}
```

### **Global Exception Handler:**
```csharp
public class GlobalExceptionMiddleware
{
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (DoctorNotFoundException ex)
        {
            context.Response.StatusCode = 404;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "DoctorNotFound",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
        catch (LicenseNumberExistsException ex)
        {
            context.Response.StatusCode = 409; // Conflict
            await context.Response.WriteAsJsonAsync(new
            {
                error = "LicenseNumberExists",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
        catch (DoctorAccessDeniedException ex)
        {
            context.Response.StatusCode = 403;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "AccessDenied",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
    }
}
```

### **Validation Rules:**
```csharp
public class DoctorValidator : AbstractValidator<CreateDoctorDto>
{
    public DoctorValidator()
    {
        RuleFor(x => x.Specialization)
            .NotEmpty().WithMessage("Specialization is required")
            .Length(3, 50).WithMessage("Specialization must be 3-50 characters")
            .Must(BeValidSpecialization).WithMessage("Invalid medical specialization");
        
        RuleFor(x => x.YearsExperience)
            .NotEmpty().WithMessage("Years of experience is required")
            .InclusiveBetween(0, 60).WithMessage("Years of experience must be 0-60");
        
        RuleFor(x => x.LicenseNumber)
            .NotEmpty().WithMessage("License number is required")
            .Length(5, 20).WithMessage("License number must be 5-20 characters")
            .Matches(@"^[A-Z0-9\-]+$").WithMessage("License number can only contain uppercase letters, numbers, and hyphens");
        
        RuleFor(x => x.UserId)
            .NotEmpty().WithMessage("User ID is required")
            .GreaterThan(0).WithMessage("User ID must be positive");
        
        RuleFor(x => x.Bio)
            .MaximumLength(500).WithMessage("Bio cannot exceed 500 characters");
        
        RuleFor(x => x.AvailableHours)
            .MaximumLength(200).WithMessage("Available hours description cannot exceed 200 characters");
    }
    
    private bool BeValidSpecialization(string specialization)
    {
        var validSpecializations = new[]
        {
            "Cardiology", "Pediatrics", "Internal Medicine", "Orthopedics",
            "Dermatology", "Neurology", "Psychiatry", "Surgery"
            // Add more as needed
        };
        
        return validSpecializations.Contains(specialization, StringComparer.OrdinalIgnoreCase);
    }
}
```

---

## 📊 **Analytics & Reporting**

### **Advanced Doctor Analytics:**
```csharp
public class DoctorAnalyticsService
{
    public async Task<DoctorPerformanceReport> GetDoctorPerformanceAsync(int doctorId, DateTime startDate, DateTime endDate)
    {
        var doctor = await _doctorService.GetDoctorByIdAsync(doctorId);
        if (doctor == null)
            throw new ArgumentException("Doctor not found");
        
        // Get consultations data
        var consultations = await _consultationService.GetConsultationsByDoctorAsync(
            doctorId, startDate, endDate);
        
        // Get appointments data
        var appointments = await _appointmentService.GetDoctorAppointmentsAsync(
            doctorId, startDate, endDate);
        
        // Get patient feedback
        var feedback = await _feedbackService.GetDoctorFeedbackAsync(doctorId, startDate, endDate);
        
        // Calculate metrics
        var totalSessions = consultations.Count + appointments.Count;
        var completedSessions = consultations.Count(c => c.Status == "Completed") +
                               appointments.Count(a => a.Status == "Completed");
        
        var avgRating = feedback.Any() ? feedback.Average(f => f.Rating) : (double?)null;
        var responseTime = CalculateAverageResponseTime(consultations, appointments);
        var patientRetentionRate = CalculatePatientRetentionRate(consultations);
        
        return new DoctorPerformanceReport
        {
            DoctorId = doctorId,
            DoctorName = $"{doctor.User.FirstName} {doctor.User.LastName}",
            Period = $"{startDate:yyyy-MM-dd} to {endDate:yyyy-MM-dd}",
            
            // Volume Metrics
            TotalSessions = totalSessions,
            CompletedSessions = completedSessions,
            CancellationRate = CalculateCancellationRate(consultations, appointments),
            NoShowRate = CalculateNoShowRate(appointments),
            
            // Quality Metrics
            AverageRating = avgRating,
            PatientSatisfactionScore = CalculatePatientSatisfaction(feedback),
            ResponseTimeMinutes = responseTime?.TotalMinutes,
            
            // Efficiency Metrics
            AverageSessionDuration = CalculateAverageDuration(consultations, appointments),
            PatientsPerDay = CalculatePatientsPerDay(consultations, appointments),
            PeakUtilizationHours = CalculatePeakHours(consultations, appointments),
            
            // Financial Metrics
            TotalRevenue = CalculateRevenue(consultations, appointments),
            RevenuePerSession = CalculateRevenuePerSession(consultations, appointments),
            InsuranceClaimRate = CalculateInsuranceClaimRate(consultations),
            
            // Patient Metrics
            NewPatients = CalculateNewPatients(consultations),
            ReturningPatients = CalculateReturningPatients(consultations),
            PatientRetentionRate = patientRetentionRate,
            
            // Recommendations
            Recommendations = GenerateRecommendations(
                totalSessions, completedSessions, avgRating, responseTime, patientRetentionRate)
        };
    }
    
    private List<string> GenerateRecommendations(int totalSessions, int completedSessions, 
        double? avgRating, TimeSpan? responseTime, double? retentionRate)
    {
        var recommendations = new List<string>();
        
        if (totalSessions < 20)
            recommendations.Add("Consider increasing availability to see more patients");
        
        if (completedSessions < totalSessions * 0.8)
            recommendations.Add("Work on reducing cancellations and no-shows");
        
        if (avgRating.HasValue && avgRating < 4.0)
            recommendations.Add("Focus on improving patient satisfaction scores");
        
        if (responseTime.HasValue && responseTime.Value.TotalHours > 24)
            recommendations.Add("Improve response time to patient inquiries");
        
        if (retentionRate.HasValue && retentionRate < 0.6)
            recommendations.Add("Implement follow-up strategies to improve patient retention");
        
        return recommendations;
    }
}
```

### **Export Functionality:**
```csharp
public class DoctorExportService
{
    public async Task<byte[]> ExportDoctorsToExcelAsync(DoctorFilterDto filter)
    {
        var doctors = await _doctorService.GetDoctorsAsync(filter);
        
        using var package = new ExcelPackage();
        var worksheet = package.Workbook.Worksheets.Add("Doctors");
        
        // Add headers
        worksheet.Cells[1, 1].Value = "Doctor ID";
        worksheet.Cells[1, 2].Value = "Full Name";
        worksheet.Cells[1, 3].Value = "Specialization";
        worksheet.Cells[1, 4].Value = "Years Experience";
        worksheet.Cells[1, 5].Value = "License Number";
        worksheet.Cells[1, 6].Value = "Email";
        worksheet.Cells[1, 7].Value = "Phone";
        worksheet.Cells[1, 8].Value = "City";
        worksheet.Cells[1, 9].Value = "Country";
        worksheet.Cells[1, 10].Value = "Available";
        worksheet.Cells[1, 11].Value = "Consultations";
        worksheet.Cells[1, 12].Value = "Joined Date";
        
        // Add data
        int row = 2;
        foreach (var doctor in doctors.Items)
        {
            worksheet.Cells[row, 1].Value = doctor.DoctorId;
            worksheet.Cells[row, 2].Value = $"{doctor.User.FirstName} {doctor.User.LastName}";
            worksheet.Cells[row, 3].Value = doctor.Specialization;
            worksheet.Cells[row, 4].Value = doctor.YearsExperience;
            worksheet.Cells[row, 5].Value = doctor.LicenseNumber;
            worksheet.Cells[row, 6].Value = doctor.User.Email;
            worksheet.Cells[row, 7].Value = doctor.User.Phone;
            worksheet.Cells[row, 8].Value = doctor.User.City;
            worksheet.Cells[row, 9].Value = doctor.User.Country;
            worksheet.Cells[row, 10].Value = doctor.IsAvailable ? "Yes" : "No";
            worksheet.Cells[row, 11].Value = doctor.TotalConsultations;
            worksheet.Cells[row, 12].Value = doctor.User.CreatedAt?.ToString("yyyy-MM-dd");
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
    
    public async Task<byte[]> ExportDoctorDetailsToPdfAsync(int doctorId)
    {
        var doctor = await _doctorService.GetDoctorByIdAsync(doctorId);
        if (doctor == null)
            throw new ArgumentException("Doctor not found");
        
        var document = new Document();
        using var memoryStream = new MemoryStream();
        var writer = PdfWriter.GetInstance(document, memoryStream);
        
        document.Open();
        
        // Add header
        document.Add(new Paragraph("DOCTOR PROFILE")
        {
            Alignment = Element.ALIGN_CENTER,
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 18)
        });
        
        document.Add(new Paragraph($"Generated: {DateTime.Now:yyyy-MM-dd HH:mm}"));
        document.Add(Chunk.NEWLINE);
        
        // Add doctor information
        document.Add(new Paragraph("Basic Information")
        {
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14)
        });
        
        var infoTable = new PdfPTable(2)
        {
            WidthPercentage = 100,
            SpacingBefore = 10f,
            SpacingAfter = 10f
        };
        
        infoTable.AddCell("Doctor ID:");
        infoTable.AddCell(doctor.DoctorId.ToString());
        infoTable.AddCell("Name:");
        infoTable.AddCell($"{doctor.User.FirstName} {doctor.User.LastName}");
        infoTable.AddCell("Specialization:");
        infoTable.AddCell(doctor.Specialization);
        infoTable.AddCell("License Number:");
        infoTable.AddCell(doctor.LicenseNumber);
        infoTable.AddCell("Years Experience:");
        infoTable.AddCell(doctor.YearsExperience.ToString());
        infoTable.AddCell("Availability:");
        infoTable.AddCell(doctor.IsAvailable ? "Available" : "Not Available");
        
        document.Add(infoTable);
        
        // Add contact information
        document.Add(new Paragraph("Contact Information")
        {
            Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
            SpacingBefore = 20f
        });
        
        var contactTable = new PdfPTable(2)
        {
            WidthPercentage = 100,
            SpacingBefore = 10f
        };
        
        contactTable.AddCell("Email:");
        contactTable.AddCell(doctor.User.Email ?? "N/A");
        contactTable.AddCell("Phone:");
        contactTable.AddCell(doctor.User.Phone ?? "N/A");
        contactTable.AddCell("Address:");
        contactTable.AddCell($"{doctor.User.City}, {doctor.User.Country}");
        
        document.Add(contactTable);
        
        // Add bio if available
        if (!string.IsNullOrEmpty(doctor.Bio))
        {
            document.Add(new Paragraph("Professional Bio")
            {
                Font = FontFactory.GetFont(FontFactory.HELVETICA_BOLD, 14),
                SpacingBefore = 20f
            });
            
            document.Add(new Paragraph(doctor.Bio)
            {
                SpacingBefore = 10f
            });
        }
        
        document.Close();
        return memoryStream.ToArray();
    }
}
```

---

## 🎯 **Best Practices**

### **For API Consumers:**
1. **Use Filtering**: Always filter doctors by specialization/location when possible
2. **Implement Caching**: Cache doctor lists and profiles
3. **Handle Pagination**: Implement proper pagination for large datasets
4. **Validate License Numbers**: Check license uniqueness before submission
5. **Monitor Availability**: Check doctor availability before scheduling appointments

### **For Implementation:**
1. **Database Transactions**: Use transactions for profile updates
2. **Soft Deletes**: Consider soft delete pattern for audit trails
3. **Background Jobs**: Process statistics and reports asynchronously
4. **Rate Limiting**: Implement rate limiting for public endpoints
5. **Monitoring**: Track API performance and doctor availability

### **Security Best Practices:**
1. **License Protection**: Encrypt sensitive license information
2. **Access Control**: Implement strict role-based access control
3. **Input Validation**: Validate all inputs, especially free-text fields
4. **Audit Logging**: Log all doctor profile modifications
5. **Data Retention**: Follow medical data retention regulations

---

## 🚀 **Future Enhancements**

### **Planned Features:**

#### **1. Advanced Availability Management:**
```http
POST   /api/Doctors/{id}/schedule              # Set doctor schedule
GET    /api/Doctors/{id}/schedule              # Get doctor schedule
POST   /api/Doctors/{id}/time-off              # Request time off
GET    /api/Doctors/{id}/availability-slots    # Get available time slots
POST   /api/Doctors/{id}/emergency-available   # Set emergency availability
```

#### **2. Doctor Performance & Reviews:**
```http
GET    /api/Doctors/{id}/reviews               # Get doctor reviews
POST   /api/Doctors/{id}/reviews               # Submit review
GET    /api/Doctors/{id}/performance           # Get performance metrics
GET    /api/Doctors/{id}/patient-feedback      # Get patient feedback
GET    /api/Doctors/leaderboard                # Doctor leaderboard
```

#### **3. Integration Endpoints:**
```http
POST   /api/Doctors/import                     # Bulk import doctors
GET    /api/Doctors/export                     # Export doctors data
POST   /api/Doctors/{id}/verify-license        # Verify license with medical board
GET    /api/Doctors/{id}/credentials           # Get doctor credentials
POST   /api/Doctors/{id}/credentials           # Update credentials
```

#### **4. Telemedicine Features:**
```http
POST   /api/Doctors/{id}/enable-telemedicine   # Enable telemedicine
GET    /api/Doctors/telemedicine               # Get telemedicine doctors
POST   /api/Doctors/{id}/video-settings        # Configure video settings
GET    /api/Doctors/{id}/telemedicine-stats    # Telemedicine statistics
```

---

## 🧪 **Testing Strategy**

### **Unit Tests:**
```csharp
[TestClass]
public class DoctorServiceTests
{
    [TestMethod]
    public async Task CreateDoctorAsync_ValidData_CreatesDoctor()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        var mockMapper = new Mock<IMapper>();
        var mockLogger = new Mock<ILogger<DoctorService>>();
        var service = new DoctorService(mockContext.Object, mockMapper.Object, mockLogger.Object);
        
        var dto = new CreateDoctorDto
        {
            Specialization = "Cardiology",
            YearsExperience = 15,
            LicenseNumber = "MED-12345",
            UserId = 1
        };
        
        // Act
        var result = await service.CreateDoctorAsync(dto);
        
        // Assert
        Assert.IsNotNull(result);
        Assert.AreEqual("Cardiology", result.Specialization);
        Assert.AreEqual(15, result.YearsExperience);
        Assert.AreEqual("MED-12345", result.LicenseNumber);
    }
    
    [TestMethod]
    [ExpectedException(typeof(ArgumentException))]
    public async Task CreateDoctorAsync_DuplicateLicense_ThrowsException()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        mockContext.Setup(c => c.Doctors.AnyAsync(It.IsAny<Expression<Func<Doctor, bool>>>()))
                  .ReturnsAsync(true);
        var service = new DoctorService(mockContext.Object, mockMapper.Object, mockLogger.Object);
        
        var dto = new CreateDoctorDto
        {
            Specialization = "Cardiology",
            YearsExperience = 15,
            LicenseNumber = "MED-12345", // Already exists
            UserId = 1
        };
        
        // Act & Assert
        await service.CreateDoctorAsync(dto);
    }
}
```

### **Integration Tests:**
```csharp
[TestClass]
public class DoctorsControllerIntegrationTests : IntegrationTestBase
{
    [TestMethod]
    public async Task GetDoctors_PublicAccess_ReturnsDoctors()
    {
        // Arrange
        var client = _factory.CreateClient();
        
        // Act
        var response = await client.GetAsync("/api/Doctors");
        
        // Assert
        response.EnsureSuccessStatusCode();
        var doctors = await response.Content.ReadFromJsonAsync<PagedResult<DoctorDto>>();
        Assert.IsNotNull(doctors);
        Assert.IsTrue(doctors.Items.Count > 0);
    }
    
    [TestMethod]
    public async Task CreateDoctor_AdminUser_CreatesDoctor()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Admin);
        var createDto = new CreateDoctorDto
        {
            Specialization = "TestSpecialty",
            YearsExperience = 5,
            LicenseNumber = "TEST-12345",
            UserId = 1 // Existing user
        };
        
        // Act
        var response = await client.PostAsJsonAsync("/api/Doctors", createDto);
        
        // Assert
        response.EnsureSuccessStatusCode();
        var doctor = await response.Content.ReadFromJsonAsync<DoctorDto>();
        Assert.IsNotNull(doctor);
        Assert.AreEqual("TestSpecialty", doctor.Specialization);
        Assert.AreEqual("TEST-12345", doctor.LicenseNumber);
    }
}
```

### **Performance Tests:**
```csharp
[TestClass]
public class DoctorPerformanceTests
{
    [TestMethod]
    public async Task GetDoctors_WithFilters_PerformanceTest()
    {
        // Arrange
        var stopwatch = new Stopwatch();
        var service = new DoctorService(/* dependencies */);
        var filter = new DoctorFilterDto
        {
            Specialization = "Cardiology",
            MinYearsExperience = 5,
            PageSize = 50
        };
        
        // Act
        stopwatch.Start();
        var result = await service.GetDoctorsAsync(filter);
        stopwatch.Stop();
        
        // Assert
        Assert.IsTrue(stopwatch.ElapsedMilliseconds < 500, 
            $"Query took {stopwatch.ElapsedMilliseconds}ms, expected < 500ms");
        Assert.AreEqual(50, result.Items.Count);
    }
}
```

---

## 📞 **Support & Documentation**

### **Getting Help:**
- **API Support**: doctors-api@healthaid.com
- **Technical Issues**: dev-support@healthaid.com
- **Medical Verification**: licensing@healthaid.com
- **Documentation**: https://docs.healthaid.com/api/doctors
- **Developer Portal**: https://developer.healthaid.com

### **Service Level Agreement (SLA):**
- **Availability**: 99.9% uptime for critical endpoints
- **Response Time**: < 200ms for 95% of requests
- **Support Hours**: 24/7 for critical medical systems
- **Data Freshness**: Doctor availability updated in real-time

### **Emergency Contact:**
- **Critical System Issues**: +1-800-HEALTH-AID (24/7)
- **Doctor Availability Emergencies**: doctors-emergency@healthaid.com
- **License Verification Urgent**: licensing-urgent@healthaid.com

---

## 🔗 **Related APIs**
- **Users API**: User account management
- **Appointments API**: Doctor appointment scheduling
- **Consultations API**: Doctor-patient consultations
- **Patients API**: Patient information and history
- **Scheduling API**: Doctor schedule management
- **Billing API**: Doctor payments and revenue

---

## 📋 **Changelog**

### **v1.3.0 (Current)**
- Added doctor availability management
- Enhanced filtering and search capabilities
- Added comprehensive statistics endpoint
- Added license number validation
- Improved performance with optimized queries

### **v1.2.0**
- Added specialization-based doctor lookup
- Added doctor-by-user lookup endpoint
- Enhanced security and access control
- Added public endpoints for patient search

### **v1.1.0**
- Added toggle availability endpoint
- Added doctor statistics
- Added specializations listing
- Improved validation and error handling

### **v1.0.0**
- Initial release with basic CRUD operations
- Role-based access control
- Integration with user management
- Basic filtering and pagination

### **Planned for v1.4.0:**
- Advanced scheduling and availability system
- Doctor performance analytics
- Telemedicine integration
- Bulk import/export functionality
- Real-time availability updates
- Doctor credential verification system
