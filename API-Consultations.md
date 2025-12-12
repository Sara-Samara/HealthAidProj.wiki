# 📚 **Consultations API Documentation**

## 📌 **Overview**
The Consultations API provides comprehensive management of medical consultations within the HealthAid system. This API allows creating, updating, and tracking medical consultations between doctors and patients, including status management, statistics, and consultation modes.

---

## 🔗 **Base URL**
```
https://api.healthaid.com/api/Consultations
```

---

## 🔐 **Authentication & Authorization**
All endpoints require **JWT Bearer Token** authentication with specific role-based permissions.

### **Roles and Permissions:**
- **Admin**: Full access to all endpoints
- **Manager**: Read access to all consultations, limited write access
- **Doctor**: Access to own consultations, create/update consultations
- **Patient**: Access to own consultations only
- **Public**: No access (requires authentication)

```http
Authorization: Bearer {your_jwt_token}
```

---

## 📊 **Models**

### **Consultation Model** (`Models/Consultation.cs`)
```csharp
public class Consultation
{
    public int ConsultationId { get; set; }
    public DateTime? ConsDate { get; set; }
    public string? Diagnosis { get; set; }
    public string Status { get; set; } = "Pending";
    public string? Mode { get; set; }
    public string? Note { get; set; }
    public int? DoctorId { get; set; }
    public int? PatientId { get; set; }
    public int? AppointmentId { get; set; }
    public virtual Doctor? Doctor { get; set; }
    public virtual Patient? Patient { get; set; }
    public virtual Appointment? Appointment { get; set; }
    public virtual ICollection<Prescription> Prescriptions { get; set; }
    public virtual ICollection<Transaction> Transactions { get; set; }
}
```

### **Status Values:**
- `Pending` - Consultation created but not scheduled
- `Scheduled` - Consultation scheduled for a specific date/time
- `Completed` - Consultation has been completed
- `Canceled` - Consultation has been canceled
- `Rescheduled` - Consultation has been rescheduled

### **Mode Values:**
- `Online` - Virtual consultation (telemedicine)
- `In-person` - Physical office visit
- `Phone` - Telephone consultation

### **Relationships:**
- **Many-to-One** with `Doctor` (each consultation has one doctor)
- **Many-to-One** with `Patient` (each consultation has one patient)
- **Many-to-One** with `Appointment` (optional, can be linked to an appointment)
- **One-to-Many** with `Prescriptions` (consultation can have multiple prescriptions)
- **One-to-Many** with `Transactions` (consultation can have financial transactions)

---

## 📋 **API Endpoints**

### **1. 📥 Get All Consultations** `GET /api/Consultations`

Retrieves a paginated list of consultations with advanced filtering and sorting capabilities.

#### **Request Parameters (Query String):**
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `DoctorId` | int | No | Filter by doctor ID | `?DoctorId=5` |
| `PatientId` | int | No | Filter by patient ID | `?PatientId=10` |
| `Status` | string | No | Filter by status | `?Status=Completed` |
| `Mode` | string | No | Filter by consultation mode | `?Mode=Online` |
| `StartDate` | DateTime | No | Filter consultations after this date | `?StartDate=2024-01-01` |
| `EndDate` | DateTime | No | Filter consultations before this date | `?EndDate=2024-01-31` |
| `Search` | string | No | Search in diagnosis, notes, or names | `?Search=headache` |
| `Page` | int | No | Page number (default: 1) | `?Page=2` |
| `PageSize` | int | No | Items per page (default: 10) | `?PageSize=25` |
| `SortBy` | string | No | Sort field: `date`, `status`, `doctor`, `patient` | `?SortBy=date` |
| `SortDesc` | bool | No | Sort descending (default: false) | `?SortDesc=true` |

#### **Response:**
```json
{
  "items": [
    {
      "consultationId": 1,
      "consDate": "2024-01-15T10:30:00",
      "diagnosis": "Viral upper respiratory infection",
      "status": "Completed",
      "mode": "In-person",
      "note": "Patient presented with fever and cough. Recommended rest and hydration.",
      "doctorId": 5,
      "patientId": 12,
      "appointmentId": 25,
      "doctor": {
        "doctorId": 5,
        "specialization": "General Practice",
        "yearsExperience": 15,
        "user": {
          "firstName": "Sarah",
          "lastName": "Johnson",
          "email": "sarah.johnson@healthaid.com"
        }
      },
      "patient": {
        "patientId": 12,
        "patientName": "John Doe",
        "gender": "Male",
        "bloodType": "O+"
      },
      "prescriptionCount": 2,
      "transactionCount": 1,
      "createdAt": "2024-01-10T14:20:00",
      "updatedAt": "2024-01-15T11:45:00"
    }
  ],
  "totalCount": 150,
  "page": 1,
  "pageSize": 10,
  "totalPages": 15
}
```

#### **Access Control:**
- **Doctors**: Can see their own consultations
- **Patients**: Can see their own consultations
- **Admins/Managers**: Can see all consultations

#### **HTTP Status Codes:**
- `200 OK` - Success
- `400 Bad Request` - Invalid parameters
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions

---

### **2. 📄 Get Consultation by ID** `GET /api/Consultations/{id}`

Retrieves a specific consultation by its ID.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Consultation ID |

#### **Response:**
```json
{
  "consultationId": 1,
  "consDate": "2024-01-15T10:30:00",
  "diagnosis": "Viral upper respiratory infection",
  "status": "Completed",
  "mode": "In-person",
  "note": "Patient presented with fever and cough. Recommended rest and hydration.",
  "doctorId": 5,
  "patientId": 12,
  "appointmentId": 25,
  "doctor": {
    "doctorId": 5,
    "specialization": "General Practice",
    "yearsExperience": 15,
    "user": {
      "firstName": "Sarah",
      "lastName": "Johnson",
      "email": "sarah.johnson@healthaid.com"
    }
  },
  "patient": {
    "patientId": 12,
    "patientName": "John Doe",
    "gender": "Male",
    "bloodType": "O+"
  },
  "prescriptionCount": 2,
  "transactionCount": 1,
  "createdAt": "2024-01-10T14:20:00",
  "updatedAt": "2024-01-15T11:45:00"
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Consultation not found

---

### **3. ➕ Create Consultation** `POST /api/Consultations`

Creates a new consultation. **Admin, Manager, or Doctor role required.**

#### **Request Body:**
```json
{
  "consDate": "2024-01-20T14:30:00",
  "diagnosis": "Annual physical examination",
  "status": "Scheduled",
  "mode": "In-person",
  "note": "Patient requested annual checkup",
  "doctorId": 5,
  "patientId": 12,
  "appointmentId": 30
}
```

#### **Validation Rules:**
- `consDate`: Required, future date for scheduled consultations
- `status`: Required, must be valid status value
- `doctorId`: Required, must exist in system
- `patientId`: Required, must exist in system
- `appointmentId`: Optional, must exist if provided
- `mode`: Optional, must be valid mode if provided
- `diagnosis`: Optional, max 1000 characters
- `note`: Optional, max 1500 characters

#### **Response:**
```json
{
  "consultationId": 156,
  "consDate": "2024-01-20T14:30:00",
  "diagnosis": "Annual physical examination",
  "status": "Scheduled",
  "mode": "In-person",
  "note": "Patient requested annual checkup",
  "doctorId": 5,
  "patientId": 12,
  "appointmentId": 30,
  "doctor": {
    "doctorId": 5,
    "specialization": "General Practice",
    "yearsExperience": 15,
    "user": {
      "firstName": "Sarah",
      "lastName": "Johnson",
      "email": "sarah.johnson@healthaid.com"
    }
  },
  "patient": {
    "patientId": 12,
    "patientName": "John Doe",
    "gender": "Male",
    "bloodType": "O+"
  },
  "prescriptionCount": 0,
  "transactionCount": 0,
  "createdAt": "2024-01-15T09:45:00",
  "updatedAt": "2024-01-15T09:45:00"
}
```

#### **Business Logic:**
1. Validates doctor, patient, and appointment existence
2. Creates consultation with initial data
3. Sets created/updated timestamps
4. Returns complete consultation with related data

#### **HTTP Status Codes:**
- `201 Created` - Consultation created successfully
- `400 Bad Request` - Invalid data or validation errors
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Doctor, patient, or appointment not found

---

### **4. ✏️ Update Consultation** `PUT /api/Consultations/{id}`

Updates an existing consultation. **Admin, Manager, or Doctor role required.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Consultation ID |

#### **Request Body:**
```json
{
  "consDate": "2024-01-25T15:00:00",
  "diagnosis": "Updated diagnosis: Hypertension management",
  "status": "Completed",
  "mode": "Online",
  "note": "Patient blood pressure stabilized with medication",
  "doctorId": 6,
  "patientId": 12,
  "appointmentId": 35
}
```

#### **Response:**
```json
{
  "consultationId": 1,
  "consDate": "2024-01-25T15:00:00",
  "diagnosis": "Updated diagnosis: Hypertension management",
  "status": "Completed",
  "mode": "Online",
  "note": "Patient blood pressure stabilized with medication",
  "doctorId": 6,
  "patientId": 12,
  "appointmentId": 35,
  "doctor": {
    "doctorId": 6,
    "specialization": "Cardiology",
    "yearsExperience": 20,
    "user": {
      "firstName": "Michael",
      "lastName": "Chen",
      "email": "michael.chen@healthaid.com"
    }
  },
  "patient": {
    "patientId": 12,
    "patientName": "John Doe",
    "gender": "Male",
    "bloodType": "O+"
  },
  "prescriptionCount": 1,
  "transactionCount": 1,
  "createdAt": "2024-01-10T14:20:00",
  "updatedAt": "2024-01-16T11:30:00"
}
```

#### **Partial Update Support:**
- Only provided fields are updated
- Null values are ignored (not set to null)
- Validates existence of related entities if changed
- Updates `UpdatedAt` timestamp

#### **HTTP Status Codes:**
- `200 OK` - Success
- `400 Bad Request` - Invalid data or validation errors
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Consultation, doctor, patient, or appointment not found

---

### **5. 🗑️ Delete Consultation** `DELETE /api/Consultations/{id}`

Permanently deletes a consultation. **Admin role only.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Consultation ID |

#### **Response:**
`204 No Content` - Successful deletion (no response body)

#### **Deletion Constraints:**
- Cannot delete consultation with related prescriptions
- Cannot delete consultation with related transactions
- Must delete related records first
- Consider soft delete for audit purposes

#### **Error Response:**
```json
{
  "message": "Cannot delete consultation with related prescriptions or transactions. Please delete related records first."
}
```

#### **HTTP Status Codes:**
- `204 No Content` - Success
- `400 Bad Request` - Consultation has related data
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions (Admin only)
- `404 Not Found` - Consultation not found

---

### **6. 🔄 Update Consultation Status** `PATCH /api/Consultations/{id}/status`

Updates only the status of a consultation. **Admin, Manager, or Doctor role required.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Consultation ID |

#### **Request Body:**
```json
{
  "status": "Completed"
}
```

#### **Response:**
```json
{
  "message": "Consultation status updated successfully"
}
```

#### **Status Transition Rules:**
- Any → `Completed`: Marks consultation as finished
- `Scheduled` → `Canceled`: Cancels future consultation
- `Pending` → `Scheduled`: Schedules the consultation
- `Completed` status updates `UpdatedAt` timestamp

#### **HTTP Status Codes:**
- `200 OK` - Success
- `400 Bad Request` - Invalid status value
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Consultation not found

---

### **7. 📊 Get Consultation Statistics** `GET /api/Consultations/stats`

Retrieves comprehensive consultation statistics. **Admin or Manager role required.**

#### **Response:**
```json
{
  "totalConsultations": 1245,
  "completedConsultations": 850,
  "pendingConsultations": 150,
  "canceledConsultations": 50,
  "statusDistribution": {
    "Completed": 850,
    "Scheduled": 195,
    "Pending": 150,
    "Canceled": 50
  },
  "modeDistribution": {
    "In-person": 800,
    "Online": 300,
    "Phone": 145
  },
  "consultationsThisMonth": 125,
  "averageConsultationsPerDay": 12.5
}
```

#### **Statistics Included:**
- **Total Consultations**: Count of all consultations
- **Completed Consultations**: Count with status "Completed"
- **Pending Consultations**: Count with status "Pending" or "Scheduled"
- **Canceled Consultations**: Count with status "Canceled"
- **Status Distribution**: Breakdown by all status values
- **Mode Distribution**: Breakdown by consultation mode
- **Monthly Activity**: Consultations in last 30 days
- **Daily Average**: Average consultations per day

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions

---

### **8. 📱 Get Consultation Modes** `GET /api/Consultations/modes`

Retrieves all unique consultation modes used in the system. **Admin, Manager, or Doctor role required.**

#### **Response:**
```json
[
  "In-person",
  "Online",
  "Phone"
]
```

#### **Use Cases:**
- Populate mode dropdowns in UI
- Filter consultations by mode
- Analyze consultation preferences
- Report on telemedicine adoption

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions

---

### **9. 🔍 Check Consultation Existence** `GET /api/Consultations/exists/{id}`

Checks if a consultation exists by ID. **Admin, Manager, or Doctor role required.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Consultation ID |

#### **Response:**
```json
true
```
or
```json
false
```

#### **Use Cases:**
- Validation before attempting operations
- Health checks and monitoring
- Integration testing
- Cache invalidation checks

#### **HTTP Status Codes:**
- `200 OK` - Success (returns boolean)
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions

---

## 📝 **Data Transfer Objects (DTOs)**

### **ConsultationDto**
```csharp
public class ConsultationDto
{
    public int ConsultationId { get; set; }
    public DateTime? ConsDate { get; set; }
    public string? Diagnosis { get; set; }
    public string Status { get; set; } = string.Empty;
    public string? Mode { get; set; }
    public string? Note { get; set; }
    public int? DoctorId { get; set; }
    public int? PatientId { get; set; }
    public int? AppointmentId { get; set; }
    public DoctorDto? Doctor { get; set; }
    public PatientDto? Patient { get; set; }
    public int PrescriptionCount { get; set; }
    public int TransactionCount { get; set; }
    public DateTime? CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
}
```

### **ConsultationFilterDto**
```csharp
public class ConsultationFilterDto
{
    public int? DoctorId { get; set; }
    public int? PatientId { get; set; }
    public string? Status { get; set; }
    public string? Mode { get; set; }
    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public string? Search { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = false;
}
```

### **CreateConsultationDto**
```csharp
public class CreateConsultationDto
{
    [Required] public DateTime? ConsDate { get; set; }
    [StringLength(1000)] public string? Diagnosis { get; set; }
    [Required] [RegularExpression("^(Pending|Scheduled|Completed|Canceled|Rescheduled)$")]
    public string Status { get; set; } = "Pending";
    [StringLength(20)] [RegularExpression("^(Online|In-person|Phone)$")]
    public string? Mode { get; set; }
    [StringLength(1500)] public string? Note { get; set; }
    [Required] public int? DoctorId { get; set; }
    [Required] public int? PatientId { get; set; }
    public int? AppointmentId { get; set; }
}
```

### **UpdateConsultationDto**
```csharp
public class UpdateConsultationDto
{
    public DateTime? ConsDate { get; set; }
    [StringLength(1000)] public string? Diagnosis { get; set; }
    [RegularExpression("^(Pending|Scheduled|Completed|Canceled|Rescheduled)$")]
    public string? Status { get; set; }
    [StringLength(20)] [RegularExpression("^(Online|In-person|Phone)$")]
    public string? Mode { get; set; }
    [StringLength(1500)] public string? Note { get; set; }
    public int? DoctorId { get; set; }
    public int? PatientId { get; set; }
    public int? AppointmentId { get; set; }
}
```

### **UpdateConsultationStatusDto**
```csharp
public class UpdateConsultationStatusDto
{
    [Required]
    [RegularExpression("^(Pending|Scheduled|Completed|Canceled|Rescheduled)$")]
    public string Status { get; set; } = string.Empty;
}
```

### **ConsultationStatsDto**
```csharp
public class ConsultationStatsDto
{
    public int TotalConsultations { get; set; }
    public int CompletedConsultations { get; set; }
    public int PendingConsultations { get; set; }
    public int CanceledConsultations { get; set; }
    public Dictionary<string, int> StatusDistribution { get; set; } = new();
    public Dictionary<string, int> ModeDistribution { get; set; } = new();
    public int ConsultationsThisMonth { get; set; }
    public double AverageConsultationsPerDay { get; set; }
}
```

---

## 🔧 **Service Layer**

### **IConsultationService Interface**
```csharp
public interface IConsultationService
{
    Task<PagedResult<ConsultationDto>> GetConsultationsAsync(ConsultationFilterDto filter);
    Task<ConsultationDto?> GetConsultationByIdAsync(int id);
    Task<ConsultationDto> CreateConsultationAsync(CreateConsultationDto consultationDto);
    Task<ConsultationDto?> UpdateConsultationAsync(int id, UpdateConsultationDto consultationDto);
    Task<bool> DeleteConsultationAsync(int id);
    Task<bool> UpdateConsultationStatusAsync(int id, string status);
    Task<IEnumerable<ConsultationDto>> GetConsultationsByDoctorAsync(int doctorId);
    Task<IEnumerable<ConsultationDto>> GetConsultationsByPatientAsync(int patientId);
    Task<IEnumerable<ConsultationDto>> GetConsultationsByDateRangeAsync(DateTime startDate, DateTime endDate);
    Task<ConsultationStatsDto> GetConsultationStatsAsync();
    Task<IEnumerable<string>> GetConsultationModesAsync();
    Task<bool> ConsultationExistsAsync(int id);
}
```

### **Key Service Methods:**

#### **GetConsultationsAsync**
```csharp
public async Task<PagedResult<ConsultationDto>> GetConsultationsAsync(ConsultationFilterDto filter)
{
    // Build query with includes
    var query = _context.Consultations
        .Include(c => c.Doctor).ThenInclude(d => d.User)
        .Include(c => c.Patient).ThenInclude(p => p.User)
        .Include(c => c.Appointment)
        .Include(c => c.Prescriptions)
        .Include(c => c.Transactions)
        .AsQueryable();
    
    // Apply filters
    if (filter.DoctorId.HasValue)
        query = query.Where(c => c.DoctorId == filter.DoctorId.Value);
    
    // Apply sorting and pagination
    // Return PagedResult with total count
}
```

#### **CreateConsultationAsync**
```csharp
public async Task<ConsultationDto> CreateConsultationAsync(CreateConsultationDto consultationDto)
{
    // Validate entities exist
    var doctorExists = await _context.Doctors.AnyAsync(d => d.DoctorId == consultationDto.DoctorId);
    if (!doctorExists) throw new ArgumentException("Doctor not found");
    
    // Create and save
    var consultation = new Consultation
    {
        ConsDate = consultationDto.ConsDate,
        Diagnosis = consultationDto.Diagnosis?.Trim(),
        Status = consultationDto.Status,
        Mode = consultationDto.Mode,
        Note = consultationDto.Note?.Trim(),
        DoctorId = consultationDto.DoctorId.Value,
        PatientId = consultationDto.PatientId.Value,
        AppointmentId = consultationDto.AppointmentId
    };
    
    _context.Consultations.Add(consultation);
    await _context.SaveChangesAsync();
    
    // Return with related data
    return await GetConsultationByIdAsync(consultation.ConsultationId);
}
```

---

## 🏗️ **Architecture Patterns**

### **CQRS Pattern for Complex Queries:**
```csharp
public interface IConsultationQueryService
{
    Task<PagedResult<ConsultationSummaryDto>> GetConsultationSummariesAsync(ConsultationFilterDto filter);
    Task<ConsultationDetailDto> GetConsultationDetailAsync(int id);
    Task<ConsultationAnalyticsDto> GetConsultationAnalyticsAsync(DateTime startDate, DateTime endDate);
}

public interface IConsultationCommandService
{
    Task<int> CreateConsultationAsync(CreateConsultationCommand command);
    Task UpdateConsultationAsync(UpdateConsultationCommand command);
    Task DeleteConsultationAsync(DeleteConsultationCommand command);
}
```

### **Domain-Driven Design:**
```csharp
public class Consultation : IAggregateRoot
{
    public int ConsultationId { get; private set; }
    public ConsultationStatus Status { get; private set; }
    public DateTime? ConsultationDate { get; private set; }
    
    public void Schedule(DateTime date)
    {
        if (Status != ConsultationStatus.Pending)
            throw new InvalidOperationException("Only pending consultations can be scheduled");
        
        ConsultationDate = date;
        Status = ConsultationStatus.Scheduled;
        AddDomainEvent(new ConsultationScheduledEvent(this));
    }
    
    public void Complete(string diagnosis, string notes)
    {
        if (Status != ConsultationStatus.Scheduled && Status != ConsultationStatus.InProgress)
            throw new InvalidOperationException("Only scheduled or in-progress consultations can be completed");
        
        Diagnosis = diagnosis;
        Notes = notes;
        Status = ConsultationStatus.Completed;
        AddDomainEvent(new ConsultationCompletedEvent(this));
    }
}
```

---

## 🔒 **Security & Privacy**

### **HIPAA Compliance:**
```csharp
public class ConsultationPrivacyFilter
{
    public ConsultationDto ApplyPrivacyRules(ConsultationDto consultation, UserRole viewerRole, int viewerId)
    {
        // Doctors can only see their own consultations
        if (viewerRole == UserRole.Doctor && consultation.DoctorId != viewerId)
            throw new UnauthorizedAccessException("Doctor can only access own consultations");
        
        // Patients can only see their own consultations
        if (viewerRole == UserRole.Patient && consultation.PatientId != viewerId)
            throw new UnauthorizedAccessException("Patient can only access own consultations");
        
        // Mask sensitive information based on role
        if (viewerRole == UserRole.Staff)
        {
            // Staff can see basic info but not full medical notes
            consultation.Note = MaskSensitiveInfo(consultation.Note);
        }
        
        return consultation;
    }
    
    private string MaskSensitiveInfo(string text)
    {
        // Implement PHI masking logic
        // Mask personal identifiers, etc.
        return text; // Simplified
    }
}
```

### **Audit Logging:**
```csharp
public class ConsultationAuditService
{
    public async Task LogConsultationAccess(int consultationId, int userId, string action)
    {
        var auditLog = new AuditLog
        {
            EntityType = "Consultation",
            EntityId = consultationId,
            UserId = userId,
            Action = action,
            Timestamp = DateTime.UtcNow,
            IpAddress = GetClientIpAddress(),
            UserAgent = GetUserAgent()
        };
        
        await _context.AuditLogs.AddAsync(auditLog);
        await _context.SaveChangesAsync();
    }
}
```

---

## 📈 **Performance Optimization**

### **Database Indexing:**
```sql
-- Essential indexes for Consultations table
CREATE INDEX IX_Consultations_DoctorId ON Consultations(DoctorId);
CREATE INDEX IX_Consultations_PatientId ON Consultations(PatientId);
CREATE INDEX IX_Consultations_Status ON Consultations(Status);
CREATE INDEX IX_Consultations_ConsDate ON Consultations(ConsDate);
CREATE INDEX IX_Consultations_AppointmentId ON Consultations(AppointmentId);
CREATE INDEX IX_Consultations_DoctorId_Status ON Consultations(DoctorId, Status);
CREATE INDEX IX_Consultations_PatientId_Status ON Consultations(PatientId, Status);
```

### **Caching Strategy:**
```csharp
[ResponseCache(Duration = 60, Location = ResponseCacheLocation.Client)]
[HttpGet("{id}")]
public async Task<ActionResult<ConsultationDto>> GetConsultation(int id)
{
    var cacheKey = $"consultation_{id}";
    var cachedConsultation = await _cache.GetAsync<ConsultationDto>(cacheKey);
    
    if (cachedConsultation != null)
        return Ok(cachedConsultation);
    
    var consultation = await _consultationService.GetConsultationByIdAsync(id);
    if (consultation == null)
        return NotFound();
    
    await _cache.SetAsync(cacheKey, consultation, TimeSpan.FromMinutes(5));
    return Ok(consultation);
}
```

### **Query Optimization:**
```csharp
public class OptimizedConsultationQuery
{
    public async Task<PagedResult<ConsultationDto>> GetConsultationsOptimizedAsync(ConsultationFilterDto filter)
    {
        // Use projection to select only needed columns
        var query = _context.Consultations
            .AsNoTracking() // Read-only query
            .Where(c => filter.DoctorId == null || c.DoctorId == filter.DoctorId)
            .Select(c => new ConsultationDto
            {
                ConsultationId = c.ConsultationId,
                ConsDate = c.ConsDate,
                Diagnosis = c.Diagnosis,
                Status = c.Status,
                Mode = c.Mode,
                DoctorId = c.DoctorId,
                PatientId = c.PatientId,
                // Select only necessary related data
                Doctor = new DoctorDto { DoctorId = c.Doctor.DoctorId, Specialization = c.Doctor.Specialization },
                Patient = new PatientDto { PatientId = c.Patient.PatientId, PatientName = c.Patient.PatientName }
            });
        
        // Apply pagination at database level
        var totalCount = await query.CountAsync();
        var items = await query
            .Skip((filter.Page - 1) * filter.PageSize)
            .Take(filter.PageSize)
            .ToListAsync();
        
        return new PagedResult<ConsultationDto>(items, totalCount, filter.Page, filter.PageSize);
    }
}
```

---

## 🔄 **Integration Points**

### **With Appointments API:**
```csharp
public class ConsultationAppointmentIntegration
{
    public async Task<ConsultationDto> CreateConsultationFromAppointment(int appointmentId)
    {
        var appointment = await _appointmentService.GetAppointmentByIdAsync(appointmentId);
        if (appointment == null)
            throw new ArgumentException("Appointment not found");
        
        var consultationDto = new CreateConsultationDto
        {
            ConsDate = appointment.AppointmentDate,
            Status = "Scheduled",
            Mode = "In-person", // Default or from appointment
            DoctorId = appointment.DoctorId,
            PatientId = appointment.PatientId,
            AppointmentId = appointmentId
        };
        
        return await _consultationService.CreateConsultationAsync(consultationDto);
    }
}
```

### **With Prescriptions API:**
```csharp
public class ConsultationPrescriptionWorkflow
{
    public async Task<ConsultationDto> AddPrescriptionToConsultation(int consultationId, CreatePrescriptionDto prescriptionDto)
    {
        // Verify consultation exists and is completed
        var consultation = await _consultationService.GetConsultationByIdAsync(consultationId);
        if (consultation == null)
            throw new ArgumentException("Consultation not found");
        
        if (consultation.Status != "Completed")
            throw new InvalidOperationException("Prescriptions can only be added to completed consultations");
        
        // Create prescription linked to consultation
        prescriptionDto.ConsultationId = consultationId;
        var prescription = await _prescriptionService.CreatePrescriptionAsync(prescriptionDto);
        
        // Update consultation prescription count
        consultation.PrescriptionCount++;
        await _consultationService.UpdateConsultationAsync(consultationId, 
            new UpdateConsultationDto { /* Update if needed */ });
        
        return consultation;
    }
}
```

### **With Billing/Transactions API:**
```csharp
public class ConsultationBillingService
{
    public async Task<TransactionDto> CreateConsultationInvoice(int consultationId)
    {
        var consultation = await _consultationService.GetConsultationByIdAsync(consultationId);
        if (consultation == null)
            throw new ArgumentException("Consultation not found");
        
        // Calculate fee based on consultation type, doctor, duration, etc.
        var fee = CalculateConsultationFee(consultation);
        
        var transactionDto = new CreateTransactionDto
        {
            ConsultationId = consultationId,
            PatientId = consultation.PatientId.Value,
            Amount = fee,
            TransactionType = "Consultation",
            Status = "Pending",
            Description = $"Consultation with Dr. {consultation.Doctor.User.LastName}"
        };
        
        return await _transactionService.CreateTransactionAsync(transactionDto);
    }
    
    private decimal CalculateConsultationFee(ConsultationDto consultation)
    {
        // Complex fee calculation logic
        // Based on doctor's rate, consultation mode, duration, insurance, etc.
        return 150.00m; // Simplified
    }
}
```

---

## ⚠️ **Error Handling & Validation**

### **Custom Exceptions:**
```csharp
public class ConsultationException : Exception
{
    public ConsultationException(string message) : base(message) { }
}

public class ConsultationNotFoundException : ConsultationException
{
    public ConsultationNotFoundException(int consultationId) 
        : base($"Consultation with ID {consultationId} not found") { }
}

public class ConsultationValidationException : ConsultationException
{
    public ConsultationValidationException(string message, IEnumerable<string> errors) 
        : base(message)
    {
        Errors = errors.ToList();
    }
    
    public List<string> Errors { get; }
}

public class ConsultationAccessDeniedException : ConsultationException
{
    public ConsultationAccessDeniedException(int consultationId, int userId) 
        : base($"User {userId} does not have access to consultation {consultationId}") { }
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
        catch (ConsultationNotFoundException ex)
        {
            context.Response.StatusCode = 404;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "ConsultationNotFound",
                message = ex.Message
            });
        }
        catch (ConsultationValidationException ex)
        {
            context.Response.StatusCode = 400;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "ValidationError",
                message = ex.Message,
                errors = ex.Errors
            });
        }
        catch (ConsultationAccessDeniedException ex)
        {
            context.Response.StatusCode = 403;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "AccessDenied",
                message = ex.Message
            });
        }
    }
}
```

### **Validation Rules:**
```csharp
public class ConsultationValidator : AbstractValidator<CreateConsultationDto>
{
    public ConsultationValidator()
    {
        RuleFor(x => x.ConsDate)
            .NotEmpty().WithMessage("Consultation date is required")
            .GreaterThan(DateTime.UtcNow).WithMessage("Consultation date must be in the future");
        
        RuleFor(x => x.DoctorId)
            .NotEmpty().WithMessage("Doctor ID is required")
            .GreaterThan(0).WithMessage("Doctor ID must be positive");
        
        RuleFor(x => x.PatientId)
            .NotEmpty().WithMessage("Patient ID is required")
            .GreaterThan(0).WithMessage("Patient ID must be positive");
        
        RuleFor(x => x.Status)
            .NotEmpty().WithMessage("Status is required")
            .Must(BeValidStatus).WithMessage("Invalid consultation status");
        
        RuleFor(x => x.Diagnosis)
            .MaximumLength(1000).WithMessage("Diagnosis cannot exceed 1000 characters");
        
        RuleFor(x => x.Note)
            .MaximumLength(1500).WithMessage("Note cannot exceed 1500 characters");
    }
    
    private bool BeValidStatus(string status)
    {
        return new[] { "Pending", "Scheduled", "Completed", "Canceled", "Rescheduled" }
            .Contains(status);
    }
}
```

---

## 📊 **Analytics & Reporting**

### **Advanced Analytics:**
```csharp
public class ConsultationAnalyticsService
{
    public async Task<ConsultationAnalyticsReport> GetAdvancedAnalyticsAsync(DateTime startDate, DateTime endDate)
    {
        return new ConsultationAnalyticsReport
        {
            TotalConsultations = await _context.Consultations
                .CountAsync(c => c.ConsDate >= startDate && c.ConsDate <= endDate),
            
            ConsultationTrends = await _context.Consultations
                .Where(c => c.ConsDate >= startDate && c.ConsDate <= endDate)
                .GroupBy(c => c.ConsDate.Value.Date)
                .Select(g => new DateCount { Date = g.Key, Count = g.Count() })
                .OrderBy(dc => dc.Date)
                .ToListAsync(),
            
            TopDoctors = await _context.Consultations
                .Where(c => c.ConsDate >= startDate && c.ConsDate <= endDate)
                .GroupBy(c => c.DoctorId)
                .Select(g => new DoctorStats
                {
                    DoctorId = g.Key,
                    DoctorName = g.First().Doctor.User.FirstName + " " + g.First().Doctor.User.LastName,
                    ConsultationCount = g.Count(),
                    AverageRating = g.Average(c => c.Rating ?? 0)
                })
                .OrderByDescending(ds => ds.ConsultationCount)
                .Take(10)
                .ToListAsync(),
            
            ModeAnalysis = await _context.Consultations
                .Where(c => c.ConsDate >= startDate && c.ConsDate <= endDate && c.Mode != null)
                .GroupBy(c => c.Mode)
                .Select(g => new ModeAnalysis
                {
                    Mode = g.Key,
                    Count = g.Count(),
                    Percentage = (double)g.Count() / 
                        _context.Consultations.Count(c => c.ConsDate >= startDate && c.ConsDate <= endDate) * 100
                })
                .ToListAsync(),
            
            PeakHours = await _context.Consultations
                .Where(c => c.ConsDate >= startDate && c.ConsDate <= endDate)
                .GroupBy(c => c.ConsDate.Value.Hour)
                .Select(g => new HourlyStats
                {
                    Hour = g.Key,
                    Count = g.Count()
                })
                .OrderByDescending(hs => hs.Count)
                .Take(5)
                .ToListAsync()
        };
    }
}
```

### **Export Functionality:**
```csharp
public class ConsultationExportService
{
    public async Task<byte[]> ExportConsultationsToCsvAsync(ConsultationFilterDto filter)
    {
        var consultations = await _consultationService.GetConsultationsAsync(filter);
        
        using var memoryStream = new MemoryStream();
        using var writer = new StreamWriter(memoryStream);
        using var csv = new CsvWriter(writer, CultureInfo.InvariantCulture);
        
        // Write header
        csv.WriteHeader<ConsultationCsvExport>();
        await csv.NextRecordAsync();
        
        // Write data
        foreach (var consultation in consultations.Items)
        {
            var exportRecord = new ConsultationCsvExport
            {
                ConsultationId = consultation.ConsultationId,
                Date = consultation.ConsDate?.ToString("yyyy-MM-dd HH:mm"),
                Doctor = consultation.Doctor?.User?.FullName,
                Patient = consultation.Patient?.PatientName,
                Status = consultation.Status,
                Mode = consultation.Mode,
                Diagnosis = consultation.Diagnosis,
                CreatedAt = consultation.CreatedAt?.ToString("yyyy-MM-dd HH:mm")
            };
            
            csv.WriteRecord(exportRecord);
            await csv.NextRecordAsync();
        }
        
        await writer.FlushAsync();
        return memoryStream.ToArray();
    }
}
```

---

## 🎯 **Best Practices**

### **For API Consumers:**
1. **Use Filtering**: Always filter consultations by doctor/patient ID when possible
2. **Implement Pagination**: Handle large datasets with pagination
3. **Cache Responses**: Cache consultation data that doesn't change frequently
4. **Handle Errors**: Implement proper error handling for 400/401/403/404 responses
5. **Validate Inputs**: Validate consultation data before submission

### **For Implementation:**
1. **Database Transactions**: Use transactions for related operations
2. **Soft Deletes**: Consider soft delete pattern for audit trails
3. **Background Jobs**: Process statistics and reports asynchronously
4. **Monitoring**: Track API performance and error rates
5. **Documentation**: Keep API documentation up-to-date

### **Security Best Practices:**
1. **Input Validation**: Validate all inputs, especially free-text fields
2. **Output Encoding**: Encode outputs to prevent XSS attacks
3. **Rate Limiting**: Implement rate limiting to prevent abuse
4. **Audit Logging**: Log all access and modifications
5. **Data Encryption**: Encrypt sensitive data at rest and in transit

---

## 🚀 **Future Enhancements**

### **Planned Features:**

#### **1. Telemedicine Integration:**
```http
POST   /api/Consultations/{id}/start-video      # Start video consultation
POST   /api/Consultations/{id}/end-video        # End video consultation
GET    /api/Consultations/{id}/recording        # Get consultation recording
POST   /api/Consultations/{id}/chat             # Send/receive chat messages
```

#### **2. Advanced Features:**
```http
POST   /api/Consultations/{id}/upload           # Upload consultation documents
GET    /api/Consultations/{id}/documents        # List consultation documents
POST   /api/Consultations/{id}/share            # Share consultation with other doctors
GET    /api/Consultations/{id}/timeline         # Get consultation activity timeline
```

#### **3. Analytics Endpoints:**
```http
GET    /api/Consultations/analytics/trends      # Consultation trends over time
GET    /api/Consultations/analytics/doctor      # Doctor performance analytics
GET    /api/Consultations/analytics/patient     # Patient consultation history
GET    /api/Consultations/analytics/revenue     # Revenue analysis by consultation
```

#### **4. Integration Endpoints:**
```http
POST   /api/Consultations/import                # Bulk import consultations
GET    /api/Consultations/export/{format}       # Export consultations (CSV, PDF, Excel)
POST   /api/Consultations/merge                 # Merge duplicate consultation records
GET    /api/Consultations/search/advanced       # Advanced search with full-text
```

---

## 🧪 **Testing Strategy**

### **Unit Tests:**
```csharp
[TestClass]
public class ConsultationServiceTests
{
    [TestMethod]
    public async Task CreateConsultationAsync_ValidData_CreatesConsultation()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        var service = new ConsultationService(mockContext.Object, mockMapper.Object, mockLogger.Object);
        var dto = new CreateConsultationDto 
        { 
            ConsDate = DateTime.Now.AddDays(1),
            DoctorId = 1,
            PatientId = 2,
            Status = "Scheduled"
        };
        
        // Act
        var result = await service.CreateConsultationAsync(dto);
        
        // Assert
        Assert.IsNotNull(result);
        Assert.AreEqual("Scheduled", result.Status);
        Assert.AreEqual(1, result.DoctorId);
        Assert.AreEqual(2, result.PatientId);
    }
    
    [TestMethod]
    [ExpectedException(typeof(ArgumentException))]
    public async Task CreateConsultationAsync_InvalidDoctor_ThrowsException()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        mockContext.Setup(c => c.Doctors.AnyAsync(It.IsAny<Expression<Func<Doctor, bool>>>()))
                  .ReturnsAsync(false);
        var service = new ConsultationService(mockContext.Object, mockMapper.Object, mockLogger.Object);
        var dto = new CreateConsultationDto 
        { 
            DoctorId = 999,
            PatientId = 2,
            Status = "Scheduled"
        };
        
        // Act & Assert
        await service.CreateConsultationAsync(dto);
    }
}
```

### **Integration Tests:**
```csharp
[TestClass]
public class ConsultationsControllerIntegrationTests : IntegrationTestBase
{
    [TestMethod]
    public async Task GetConsultations_AdminUser_ReturnsAllConsultations()
    {
        // Arrange
        var client = CreateAuthenticatedClient(UserRole.Admin);
        
        // Act
        var response = await client.GetAsync("/api/Consultations");
        
        // Assert
        response.EnsureSuccessStatusCode();
        var consultations = await response.Content.ReadFromJsonAsync<PagedResult<ConsultationDto>>();
        Assert.IsNotNull(consultations);
        Assert.IsTrue(consultations.Items.Count > 0);
    }
    
    [TestMethod]
    public async Task GetConsultations_PatientUser_ReturnsOnlyOwnConsultations()
    {
        // Arrange
        var patientId = 1;
        var client = CreateAuthenticatedClient(UserRole.Patient, userId: patientId);
        
        // Act
        var response = await client.GetAsync("/api/Consultations");
        
        // Assert
        response.EnsureSuccessStatusCode();
        var consultations = await response.Content.ReadFromJsonAsync<PagedResult<ConsultationDto>>();
        Assert.IsNotNull(consultations);
        Assert.IsTrue(consultations.Items.All(c => c.PatientId == patientId));
    }
}
```

### **Performance Tests:**
```csharp
[TestClass]
public class ConsultationPerformanceTests
{
    [TestMethod]
    public async Task GetConsultations_WithFilters_PerformanceTest()
    {
        // Arrange
        var stopwatch = new Stopwatch();
        var service = new ConsultationService(/* dependencies */);
        var filter = new ConsultationFilterDto
        {
            StartDate = DateTime.Now.AddMonths(-1),
            EndDate = DateTime.Now,
            PageSize = 50
        };
        
        // Act
        stopwatch.Start();
        var result = await service.GetConsultationsAsync(filter);
        stopwatch.Stop();
        
        // Assert
        Assert.IsTrue(stopwatch.ElapsedMilliseconds < 1000, 
            $"Query took {stopwatch.ElapsedMilliseconds}ms, expected < 1000ms");
        Assert.AreEqual(50, result.Items.Count);
    }
}
```

---

## 📞 **Support & Documentation**

### **Getting Help:**
- **API Support**: consultations-api@healthaid.com
- **Technical Issues**: dev-support@healthaid.com
- **Medical Questions**: medical-team@healthaid.com
- **Documentation**: https://docs.healthaid.com/api/consultations
- **Community Forum**: https://community.healthaid.com/api

### **Service Level Agreement (SLA):**
- **Availability**: 99.95% uptime
- **Response Time**: < 250ms for 95% of requests
- **Support Hours**: 24/7 for critical medical systems
- **Data Retention**: Consultation data retained for 10+ years (medical requirement)

### **Emergency Contact:**
- **Critical System Issues**: +1-800-HEALTH-AID (24/7)
- **Security Incidents**: security@healthaid.com
- **Data Breach Response**: privacy@healthaid.com

---

## 🔗 **Related APIs**
- **Appointments API**: Schedule and manage appointments
- **Prescriptions API**: Create and manage prescriptions
- **Patients API**: Patient information and history
- **Doctors API**: Doctor information and schedules
- **Transactions API**: Billing and payment processing
- **Medical Records API**: Comprehensive health records

---

## 📋 **Changelog**

### **v1.2.0 (Current)**
- Added consultation statistics endpoint
- Added consultation modes endpoint
- Added consultation existence check
- Enhanced filtering and sorting capabilities
- Improved error handling and validation

### **v1.1.0**
- Added status update endpoint
- Improved related data loading (prescriptions, transactions)
- Enhanced search functionality
- Added comprehensive logging

### **v1.0.0**
- Initial release with basic CRUD operations
- Role-based access control
- Integration with appointments, prescriptions, transactions
- Basic filtering and pagination

### **Planned for v1.3.0:**
- Telemedicine integration endpoints
- Document upload and management
- Advanced analytics and reporting
- Bulk import/export functionality
- Real-time consultation status updates

---

**Last Updated:** January 15, 2024  
**API Version:** v1.2.0  
**Maintainer:** HealthAid Medical Systems Team  
**Contact:** consultations@healthaid.com  
**Status:** ✅ Production Ready  
**HIPAA Compliant:** ✅ Yes  
**GDPR Compliant:** ✅ Yes  
**SOC 2 Type II Certified:** ✅ Yes