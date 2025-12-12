# API BloodBank

## Overview

The Blood Bank API provides emergency blood request management within the HealthAid system. This API allows patients, hospitals, and healthcare providers to broadcast urgent blood needs and view active blood requests in real-time, facilitating life-saving donations and emergency response coordination.

### Base URL

```
https://api.healthaid.com/api/BloodBank
```

---

## Authentication & Authorization

Endpoints have varied authentication requirements from public access to authenticated user operations.

### Roles and Permissions:

- **Admin:** Full access to all endpoints
- **Manager:** Most access except sensitive operations
- **Doctor:** Create and view blood requests
- **Patient:** Create and view blood requests
- **Public:** Read-only access to active blood requests (anonymous access allowed)

```
Authorization: Bearer {your_jwt_token} # For authenticated endpoints
```

---

## 📋 Models

### BloodRequest Model (Models/Extras/BloodRequest.cs)

```csharp
public class BloodRequest
{
    public int Id { get; set; }

    [Required]
    public string BloodType { get; set; } = string.Empty; // A+, O-, etc.

    [Required]
    public string HospitalName { get; set; } = string.Empty;

    public string ContactNumber { get; set; } = string.Empty;

    [Required]
    public string UrgencyLevel { get; set; } = "High"; // Low, Medium, High, Critical

    public bool IsFulfilled { get; set; } = false;

    public int RequesterId { get; set; } // User ID
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}
```

### Key Properties:

- **BloodType:** Required blood type using ABO and Rh system (e.g., A+, O-, AB+)
- **HospitalName:** Healthcare facility where blood is needed
- **ContactNumber:** Emergency contact information
- **UrgencyLevel:** Criticality of request (Low, Medium, High, Critical)
- **IsFulfilled:** Status indicating if request has been fulfilled
- **RequesterId:** User ID of person/hospital making request
- **CreatedAt:** Timestamp when request was created

### Relationships:

- **Many-to-One with User:** Multiple blood requests can be created by one user
- **Independent Entity:** Blood requests operate independently for emergency response

---

## 🔌 API Endpoints

### 1. Create Blood Request `POST /api/BloodBank/request`

Creates a new emergency blood request and broadcasts it to potential donors. Requires authentication.

#### Request Body:

```json
{
  "bloodType": "O-",
  "hospitalName": "City General Hospital",
  "contactNumber": "+1-555-123-4567",
  "urgencyLevel": "Critical"
}
```

#### Validation Rules:

- **bloodType:** Required, valid ABO Rh format (e.g., A+, B-, AB+, O-)
- **hospitalName:** Required, 2-100 characters
- **contactNumber:** Required, valid phone number format
- **urgencyLevel:** Optional, must be "Low", "Medium", "High", or "Critical" (default: "High")

#### Response:

```json
{
  "id": 45,
  "bloodType": "O-",
  "hospitalName": "City General Hospital",
  "urgencyLevel": "Critical",
  "contactNumber": "+1-555-123-4567",
  "createdAt": "2025-12-12T10:30:00Z"
}
```

#### Business Logic:

1. Validates blood type format (ABO Rh system)
2. Associates request with authenticated user
3. Sets default urgency level if not provided
4. Marks request as unfulfilled
5. Logs creation timestamp
6. Triggers notification system for potential donors
7. Updates emergency response dashboard

#### HTTP Status Codes:

- **201 Created** - Blood request created successfully
- **400 Bad Request** - Invalid data or validation failed
- **401 Unauthorized** - Missing or invalid token
- **500 Internal Server Error** - Server error

---

### 2. Get Active Blood Requests `GET /api/BloodBank/active`

Retrieves all active (unfulfilled) blood requests, ordered by creation date (newest first). Public access allowed.

#### Request Parameters (Query String):

| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| bloodType | string | No | Filter by specific blood type | `?bloodType=O+` |
| urgencyLevel | string | No | Filter by urgency level | `?urgencyLevel=Critical` |
| hospitalName | string | No | Filter by hospital name | `?hospitalName=General` |
| limit | int | No | Limit number of results (default: all) | `?limit=10` |

#### Response:

```json
[
  {
    "id": 45,
    "bloodType": "O-",
    "hospitalName": "City General Hospital",
    "urgencyLevel": "Critical",
    "contactNumber": "+1-555-123-4567",
    "createdAt": "2025-12-12T10:30:00Z"
  },
  {
    "id": 44,
    "bloodType": "A+",
    "hospitalName": "Regional Medical Center",
    "urgencyLevel": "High",
    "contactNumber": "+1-555-987-6543",
    "createdAt": "2025-12-12T09:15:00Z"
  }
]
```

#### Public Access Features:

- No authentication required for viewing active requests
- Potential donors can browse urgent needs
- Filter by blood type for donor compatibility
- View hospital locations and contact information
- Real-time updates for emergency response

#### HTTP Status Codes:

- **200 OK** - Success
- **400 Bad Request** - Invalid parameters
- **500 Internal Server Error** - Server error

---

## 📦 Data Transfer Objects (DTOs)

### BloodRequestDto

```csharp
public class BloodRequestDto
{
    public int Id { get; set; }
    public string BloodType { get; set; } = string.Empty;
    public string HospitalName { get; set; } = string.Empty;
    public string UrgencyLevel { get; set; } = string.Empty;
    public string ContactNumber { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
}
```

### CreateBloodRequestDto

```csharp
public class CreateBloodRequestDto
{
    [Required]
    [RegularExpression("^(A|B|AB|O)[+-]$", 
     ErrorMessage = "Invalid blood type (e.g., A+, O-)")]
    public string BloodType { get; set; } = string.Empty;

    [Required]
    [StringLength(100, MinimumLength = 2)]
    public string HospitalName { get; set; } = string.Empty;

    [Required]
    [Phone]
    public string ContactNumber { get; set; } = string.Empty;

    [RegularExpression("^(Low|Medium|High|Critical)$")]
    public string UrgencyLevel { get; set; } = "High";
}
```

---

## 🔧 Service Layer

### IBloodBankService Interface

```csharp
public interface IBloodBankService
{
    Task<BloodRequestDto> CreateRequestAsync(CreateBloodRequestDto dto, int userId);
    Task<List<BloodRequestDto>> GetActiveRequestsAsync();
}
```

### Key Service Methods

#### CreateRequestAsync

```csharp
public async Task<BloodRequestDto> CreateRequestAsync(CreateBloodRequestDto dto, int userId)
{
    // Create blood request entity
    var request = new BloodRequest
    {
        BloodType = dto.BloodType,
        HospitalName = dto.HospitalName,
        ContactNumber = dto.ContactNumber,
        UrgencyLevel = dto.UrgencyLevel,
        RequesterId = userId,
        CreatedAt = DateTime.UtcNow,
        IsFulfilled = false
    };

    _context.BloodRequests.Add(request);
    await _context.SaveChangesAsync();

    // Log emergency request
    _logger.LogInformation(
        "Emergency blood request created: {BloodType} at {HospitalName} by user {UserId}",
        dto.BloodType, dto.HospitalName, userId);

    // Trigger notifications to potential donors
    await TriggerDonorNotificationsAsync(request);

    // Return DTO
    return new BloodRequestDto
    {
        Id = request.Id,
        BloodType = request.BloodType,
        HospitalName = request.HospitalName,
        ContactNumber = request.ContactNumber,
        UrgencyLevel = request.UrgencyLevel,
        CreatedAt = request.CreatedAt
    };
}
```

#### GetActiveRequestsAsync

```csharp
public async Task<List<BloodRequestDto>> GetActiveRequestsAsync()
{
    var activeRequests = await _context.BloodRequests
        .Where(b => !b.IsFulfilled)
        .OrderByDescending(b => b.CreatedAt)
        .Select(b => new BloodRequestDto
        {
            Id = b.Id,
            BloodType = b.BloodType,
            HospitalName = b.HospitalName,
            ContactNumber = b.ContactNumber,
            UrgencyLevel = b.UrgencyLevel,
            CreatedAt = b.CreatedAt
        })
        .ToListAsync();

    // Add urgency-based sorting (Critical first)
    return activeRequests
        .OrderByDescending(r => GetUrgencyPriority(r.UrgencyLevel))
        .ThenByDescending(r => r.CreatedAt)
        .ToList();
}

private int GetUrgencyPriority(string urgencyLevel)
{
    return urgencyLevel switch
    {
        "Critical" => 4,
        "High" => 3,
        "Medium" => 2,
        "Low" => 1,
        _ => 0
    };
}
```

---

## 🏗️ Architecture Patterns

### Emergency Response Pattern

```csharp
public class BloodRequestEmergencyHandler
{
    public async Task<EmergencyResponse> HandleBloodRequestAsync(BloodRequest request)
    {
        var response = new EmergencyResponse();
        
        // Step 1: Validate urgency
        if (request.UrgencyLevel == "Critical")
        {
            response.EscalationLevel = EmergencyEscalation.Immediate;
            
            // Notify hospital emergency team
            await NotifyEmergencyTeamAsync(request);
            
            // Alert nearby blood banks
            await AlertBloodBanksAsync(request);
            
            // Update emergency dashboard
            await UpdateEmergencyDashboardAsync(request);
        }
        
        // Step 2: Find potential donors
        var potentialDonors = await FindCompatibleDonorsAsync(request.BloodType);
        
        // Step 3: Send notifications
        foreach (var donor in potentialDonors)
        {
            await SendDonorNotificationAsync(donor, request);
        }
        
        // Step 4: Log emergency action
        await LogEmergencyActionAsync(request, potentialDonors.Count);
        
        return response;
    }
    
    private async Task<List<User>> FindCompatibleDonorsAsync(string requiredBloodType)
    {
        // Find users with compatible blood types
        var compatibleTypes = GetCompatibleBloodTypes(requiredBloodType);
        
        return await _context.Users
            .Where(u => u.BloodType != null && compatibleTypes.Contains(u.BloodType))
            .Where(u => u.IsDonorEligible)
            .Where(u => u.LastDonationDate < DateTime.UtcNow.AddMonths(-3) || 
                       u.LastDonationDate == null)
            .OrderByDescending(u => u.DonationWillingnessScore)
            .Take(50) // Limit to top 50 potential donors
            .ToListAsync();
    }
    
    private List<string> GetCompatibleBloodTypes(string requiredType)
    {
        // Blood type compatibility logic
        var compatibilityMap = new Dictionary<string, List<string>>
        {
            ["O-"] = new List<string> { "O-" },
            ["O+"] = new List<string> { "O-", "O+" },
            ["A-"] = new List<string> { "O-", "A-" },
            ["A+"] = new List<string> { "O-", "O+", "A-", "A+" },
            ["B-"] = new List<string> { "O-", "B-" },
            ["B+"] = new List<string> { "O-", "O+", "B-", "B+" },
            ["AB-"] = new List<string> { "O-", "A-", "B-", "AB-" },
            ["AB+"] = new List<string> { "O-", "O+", "A-", "A+", "B-", "B+", "AB-", "AB+" }
        };
        
        return compatibilityMap.TryGetValue(requiredType, out var compatibleTypes) 
            ? compatibleTypes 
            : new List<string>();
    }
}
```

---

## 🔒 Security & Privacy

### Emergency Data Protection

```csharp
public class BloodRequestSecurityService
{
    public string SanitizeContactInfo(string contactNumber)
    {
        // For public display, show limited contact info
        if (string.IsNullOrEmpty(contactNumber) || contactNumber.Length < 4)
            return "***-***-****";
        
        // Keep last 4 digits visible for verification
        var lastFour = contactNumber.Length >= 4 
            ? contactNumber.Substring(contactNumber.Length - 4) 
            : contactNumber;
        
        return $"***-***-{lastFour}";
    }
    
    public string MaskRequesterInfo(int requesterId)
    {
        // For privacy, don't expose requester identity publicly
        return $"Emergency Request #{requesterId % 10000:0000}";
    }
    
    public bool CanAccessRequesterDetails(int userId, BloodRequest request)
    {
        // Only allow access to requester details for:
        // 1. The requester themselves
        // 2. System administrators
        // 3. Emergency response team members
        // 4. Verified healthcare providers
        
        if (userId == request.RequesterId)
            return true;
        
        if (_userService.IsAdmin(userId))
            return true;
        
        if (_userService.IsEmergencyTeamMember(userId))
            return true;
        
        if (_userService.IsVerifiedHealthcareProvider(userId))
            return true;
        
        return false;
    }
}
```

### Role-Based Access Control

```csharp
public class BloodBankAuthorizationHandler 
    : AuthorizationHandler<BloodBankAccessRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        BloodBankAccessRequirement requirement)
    {
        var user = context.User;
        var operation = requirement.Operation;
        
        // Public can view active requests
        if (operation == "ViewActive" && user.Identity?.IsAuthenticated != true)
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }
        
        // Authenticated users can create requests
        if (operation == "Create" && user.Identity?.IsAuthenticated == true)
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }
        
        // Admin/Manager/Doctor have full access
        if (user.IsInRole("Admin") || user.IsInRole("Manager") || user.IsInRole("Doctor"))
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }
        
        // Patients can create and view their own requests
        if (user.IsInRole("Patient") && operation != "Delete")
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }
        
        return Task.CompletedTask;
    }
}
```

---

## ⚡ Performance Optimization

### Real-Time Notification System

```csharp
public class BloodRequestNotificationService
{
    private readonly IHubContext<EmergencyHub> _hubContext;
    private readonly IPushNotificationService _pushService;
    
    public async Task BroadcastBloodRequestAsync(BloodRequestDto request)
    {
        // 1. WebSocket broadcast for real-time dashboards
        await _hubContext.Clients.All.SendAsync("NewBloodRequest", request);
        
        // 2. Push notifications to mobile apps
        var emergencyMessage = new PushNotification
        {
            Title = $"URGENT: {request.BloodType} Blood Needed",
            Body = $"{request.HospitalName} needs {request.BloodType} blood immediately",
            Data = new { RequestId = request.Id, BloodType = request.BloodType },
            Priority = request.UrgencyLevel == "Critical" ? "high" : "normal",
            Ttl = 3600 // 1 hour time-to-live
        };
        
        // Send to all users with compatible blood types
        var compatibleUsers = await GetCompatibleUsersAsync(request.BloodType);
        await _pushService.SendToUsersAsync(emergencyMessage, compatibleUsers);
        
        // 3. SMS alerts for critical cases
        if (request.UrgencyLevel == "Critical")
        {
            await SendEmergencySmsAlertsAsync(request);
        }
        
        // 4. Email notifications
        await SendEmailNotificationsAsync(request);
    }
    
    private async Task SendEmergencySmsAlertsAsync(BloodRequestDto request)
    {
        var nearbyDonors = await GetNearbyDonorsAsync(request.HospitalName, 50); // 50km radius
        
        foreach (var donor in nearbyDonors)
        {
            var sms = new SmsMessage
            {
                To = donor.PhoneNumber,
                Message = $"EMERGENCY: {request.HospitalName} needs {request.BloodType} blood. " +
                         $"Urgency: {request.UrgencyLevel}. " +
                         $"Contact: {request.ContactNumber}"
            };
            
            await _smsService.SendAsync(sms);
        }
    }
}
```

---

## 🔗 Integration Points

### With Hospital Emergency Systems

```csharp
public class HospitalIntegrationService
{
    public async Task<HospitalResponse> IntegrateWithHospitalAsync(BloodRequest request)
    {
        // Get hospital details
        var hospital = await _hospitalService
            .GetHospitalByNameAsync(request.HospitalName);
        
        if (hospital == null)
            return new HospitalResponse { Success = false, Error = "Hospital not found" };
        
        // Create emergency ticket in hospital system
        var emergencyTicket = new EmergencyTicket
        {
            TicketId = $"BLOOD-{request.Id:000000}",
            BloodType = request.BloodType,
            Urgency = request.UrgencyLevel,
            Requester = await _userService.GetUserByIdAsync(request.RequesterId),
            Hospital = hospital,
            CreatedAt = DateTime.UtcNow
        };
        
        // Submit to hospital emergency system
        var hospitalResponse = await _hospitalClient
            .CreateEmergencyTicketAsync(emergencyTicket);
        
        if (hospitalResponse.Success)
        {
            // Update blood request with hospital reference
            await UpdateBloodRequestWithHospitalRefAsync(
                request.Id, hospitalResponse.TicketNumber);
            
            // Notify hospital emergency department
            await NotifyHospitalEmergencyDepartmentAsync(
                hospital, request, hospitalResponse.TicketNumber);
        }
        
        return hospitalResponse;
    }
}
```

### With Blood Donor Registry

```csharp
public class DonorRegistryIntegrationService
{
    public async Task<DonorMatchResult> FindPotentialDonorsAsync(BloodRequest request)
    {
        // Query donor registry for compatible donors
        var registryQuery = new DonorRegistryQuery
        {
            BloodType = request.BloodType,
            Location = request.HospitalName,
            RadiusKm = 100, // Search within 100km radius
            MinDonorScore = 50,
            LastDonationBefore = DateTime.UtcNow.AddMonths(-3),
            EmergencyPriority = request.UrgencyLevel == "Critical"
        };
        
        var registryResponse = await _donorRegistryClient
            .SearchDonorsAsync(registryQuery);
        
        // Process and rank donors
        var rankedDonors = registryResponse.Donors
            .OrderByDescending(d => d.CompatibilityScore)
            .ThenBy(d => d.DistanceKm)
            .ThenByDescending(d => d.AvailabilityScore)
            .Take(20) // Top 20 potential donors
            .ToList();
        
        // Create donor matches
        var matches = rankedDonors.Select(donor => new DonorMatch
        {
            DonorId = donor.Id,
            BloodType = donor.BloodType,
            CompatibilityScore = donor.CompatibilityScore,
            DistanceKm = donor.DistanceKm,
            EstimatedTravelTime = CalculateTravelTime(donor.DistanceKm),
            ContactInfo = await GetDonorContactInfoAsync(donor.Id),
            WillingToDonate = await CheckDonorWillingnessAsync(donor.Id)
        }).ToList();
        
        return new DonorMatchResult
        {
            RequestId = request.Id,
            TotalMatches = matches.Count,
            TopMatches = matches.Take(5).ToList(),
            AllMatches = matches,
            SearchRadiusKm = registryQuery.RadiusKm,
            SearchTimestamp = DateTime.UtcNow
        };
    }
}
```

---

## 🚨 Error Handling & Validation

### Custom Exceptions

```csharp
public class BloodBankException : Exception
{
    public BloodBankException(string message) : base(message) { }
}

public class InvalidBloodTypeException : BloodBankException
{
    public InvalidBloodTypeException(string bloodType)
        : base($"Invalid blood type: {bloodType}. Must be in format: A+, B-, O+, AB-, etc.") { }
}

public class EmergencyRequestLimitException : BloodBankException
{
    public EmergencyRequestLimitException(int userId)
        : base($"User {userId} has reached the maximum number of emergency requests (3 per day)") { }
}

public class HospitalNotFoundException : BloodBankException
{
    public HospitalNotFoundException(string hospitalName)
        : base($"Hospital '{hospitalName}' not found in the system") { }
}

public class DonorNotificationFailedException : BloodBankException
{
    public DonorNotificationFailedException(int requestId)
        : base($"Failed to notify donors for blood request {requestId}") { }
}
```

### Global Exception Handler

```csharp
public class BloodBankExceptionMiddleware
{
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (InvalidBloodTypeException ex)
        {
            context.Response.StatusCode = 400;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "InvalidBloodType",
                message = ex.Message,
                validFormats = new[] { "A+", "A-", "B+", "B-", "AB+", "AB-", "O+", "O-" },
                timestamp = DateTime.UtcNow
            });
        }
        catch (EmergencyRequestLimitException ex)
        {
            context.Response.StatusCode = 429; // Too Many Requests
            await context.Response.WriteAsJsonAsync(new
            {
                error = "RequestLimitExceeded",
                message = ex.Message,
                limit = 3,
                period = "24 hours",
                timestamp = DateTime.UtcNow
            });
        }
        catch (HospitalNotFoundException ex)
        {
            context.Response.StatusCode = 404;
            await context.Response.WriteAsJsonAsync(new
            {
                error = "HospitalNotFound",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            });
        }
    }
}
```

### Validation Rules

```csharp
public class BloodRequestValidator : AbstractValidator<CreateBloodRequestDto>
{
    public BloodRequestValidator()
    {
        RuleFor(x => x.BloodType)
            .NotEmpty().WithMessage("Blood type is required")
            .Matches(@"^(A|B|AB|O)[+-]$")
            .WithMessage("Blood type must be in format: A+, B-, AB+, O-, etc.");
        
        RuleFor(x => x.HospitalName)
            .NotEmpty().WithMessage("Hospital name is required")
            .Length(2, 100).WithMessage("Hospital name must be 2-100 characters")
            .Must(BeValidHospitalName).WithMessage("Invalid hospital name format");
        
        RuleFor(x => x.ContactNumber)
            .NotEmpty().WithMessage("Contact number is required")
            .Matches(@"^\+?[\d\s\-\(\)]+$")
            .WithMessage("Invalid phone number format")
            .Length(5, 20).WithMessage("Contact number must be 5-20 characters");
        
        RuleFor(x => x.UrgencyLevel)
            .Must(BeValidUrgencyLevel).WithMessage(
                "Urgency level must be: Low, Medium, High, or Critical");
        
        RuleFor(x => x)
            .MustAsync(async (dto, cancellation) => 
                await IsValidEmergencyRequest(dto))
            .WithMessage("Emergency request validation failed");
    }
    
    private bool BeValidHospitalName(string hospitalName)
    {
        // Basic hospital name validation
        return !string.IsNullOrWhiteSpace(hospitalName) &&
               hospitalName.All(c => char.IsLetterOrDigit(c) || 
                                     c == ' ' || c == '-' || c == '.' ||
                                     c == ',' || c == '&');
    }
    
    private bool BeValidUrgencyLevel(string urgencyLevel)
    {
        var validLevels = new[] { "Low", "Medium", "High", "Critical" };
        return validLevels.Contains(urgencyLevel);
    }
    
    private async Task<bool> IsValidEmergencyRequest(CreateBloodRequestDto dto)
    {
        // Check if this is a duplicate emergency request
        var recentRequests = await GetRecentBloodRequestsAsync(dto.BloodType, 
                                                              dto.HospitalName);
        
        // Don't allow identical requests within 1 hour
        return !recentRequests.Any(r => 
            (DateTime.UtcNow - r.CreatedAt).TotalHours < 1);
    }
}
```

---

## 📊 Analytics & Reporting

### Blood Request Analytics

```csharp
public class BloodBankAnalyticsService
{
    public async Task<BloodRequestAnalytics> GetBloodRequestAnalyticsAsync(
        DateTime startDate, DateTime endDate)
    {
        var requests = await _context.BloodRequests
            .Where(r => r.CreatedAt >= startDate && r.CreatedAt <= endDate)
            .ToListAsync();
        
        // Calculate metrics
        var totalRequests = requests.Count;
        var fulfilledRequests = requests.Count(r => r.IsFulfilled);
        var avgResponseTime = requests
            .Where(r => r.IsFulfilled)
            .Select(r => (r.FulfilledAt - r.CreatedAt)?.TotalHours)
            .Where(time => time.HasValue)
            .DefaultIfEmpty(0)
            .Average();
        
        var bloodTypeDistribution = requests
            .GroupBy(r => r.BloodType)
            .ToDictionary(g => g.Key, g => g.Count());
        
        var urgencyDistribution = requests
            .GroupBy(r => r.UrgencyLevel)
            .ToDictionary(g => g.Key, g => g.Count());
        
        var hospitalDistribution = requests
            .GroupBy(r => r.HospitalName)
            .OrderByDescending(g => g.Count())
            .Take(10)
            .ToDictionary(g => g.Key, g => g.Count());
        
        // Calculate fulfillment rates by blood type
        var fulfillmentByBloodType = requests
            .GroupBy(r => r.BloodType)
            .ToDictionary(
                g => g.Key,
                g => g.Count(r => r.IsFulfilled) > 0 
                    ? (double)g.Count(r => r.IsFulfilled) / g.Count() * 100 
                    : 0);
        
        return new BloodRequestAnalytics
        {
            Period = $"{startDate:yyyy-MM-dd} to {endDate:yyyy-MM-dd}",
            TotalRequests = totalRequests,
            FulfilledRequests = fulfilledRequests,
            FulfillmentRate = totalRequests > 0 
                ? (double)fulfilledRequests / totalRequests * 100 
                : 0,
            AverageResponseTimeHours = Math.Round(avgResponseTime, 1),
            BloodTypeDistribution = bloodTypeDistribution,
            UrgencyDistribution = urgencyDistribution,
            TopHospitals = hospitalDistribution,
            FulfillmentByBloodType = fulfillmentByBloodType,
            MostRequestedBloodType = bloodTypeDistribution
                .OrderByDescending(kv => kv.Value)
                .FirstOrDefault(),
            CriticalRequestCount = requests.Count(r => r.UrgencyLevel == "Critical"),
            
            // Recommendations
            Recommendations = GenerateRecommendations(
                totalRequests, fulfillmentByBloodType, avgResponseTime)
        };
    }
    
    private List<string> GenerateRecommendations(
        int totalRequests, 
        Dictionary<string, double> fulfillmentByBloodType,
        double avgResponseTime)
    {
        var recommendations = new List<string>();
        
        // Check for low-fulfillment blood types
        var lowFulfillmentTypes = fulfillmentByBloodType
            .Where(kv => kv.Value < 50 && kv.Value > 0)
            .Select(kv => kv.Key)
            .ToList();
        
        if (lowFulfillmentTypes.Any())
        {
            recommendations.Add(
                $"Increase donor recruitment for blood types: {string.Join(", ", lowFulfillmentTypes)}");
        }
        
        // Check response time
        if (avgResponseTime > 24)
        {
            recommendations.Add(
                "Optimize emergency response system to reduce average fulfillment time");
        }
        
        // Check rare blood type availability
        var rareTypes = new[] { "AB-", "B-", "O-" };
        var missingRareTypes = rareTypes
            .Where(t => !fulfillmentByBloodType.ContainsKey(t) || 
                       fulfillmentByBloodType[t] == 0)
            .ToList();
        
        if (missingRareTypes.Any())
        {
            recommendations.Add(
                $"Establish emergency donor network for rare blood types: {string.Join(", ", missingRareTypes)}");
        }
        
        return recommendations;
    }
}
```

---

## 📱 Emergency Response Features

### Real-Time Emergency Dashboard

```csharp
public class EmergencyDashboardService
{
    public async Task<EmergencyDashboard> GetEmergencyDashboardAsync()
    {
        var activeRequests = await _context.BloodRequests
            .Where(r => !r.IsFulfilled)
            .OrderByDescending(r => r.CreatedAt)
            .Take(50)
            .ToListAsync();
        
        // Categorize by urgency
        var criticalRequests = activeRequests
            .Where(r => r.UrgencyLevel == "Critical")
            .ToList();
        
        var highPriorityRequests = activeRequests
            .Where(r => r.UrgencyLevel == "High")
            .ToList();
        
        // Get donor availability
        var availableDonors = await GetAvailableDonorsAsync();
        
        // Get hospital status
        var hospitalStatus = await GetHospitalEmergencyStatusAsync();
        
        // Calculate response metrics
        var avgResponseTime = await CalculateAverageResponseTimeAsync();
        var fulfillmentRate = await CalculateFulfillmentRateAsync();
        
        return new EmergencyDashboard
        {
            Timestamp = DateTime.UtcNow,
            ActiveRequestCount = activeRequests.Count,
            CriticalRequestCount = criticalRequests.Count,
            HighPriorityCount = highPriorityRequests.Count,
            AvailableDonors = availableDonors.Count,
            HospitalStatus = hospitalStatus,
            AverageResponseTimeMinutes = avgResponseTime,
            FulfillmentRate = fulfillmentRate,
            ActiveRequestsByBloodType = activeRequests
                .GroupBy(r => r.BloodType)
                .ToDictionary(g => g.Key, g => g.Count()),
            
            // Critical alerts
            CriticalAlerts = criticalRequests.Select(r => new CriticalAlert
            {
                RequestId = r.Id,
                BloodType = r.BloodType,
                Hospital = r.HospitalName,
                AgeHours = (DateTime.UtcNow - r.CreatedAt).TotalHours,
                Contact = r.ContactNumber,
                DonorMatches = await FindDonorMatchesAsync(r)
            }).ToList(),
            
            // Regional coverage
            RegionalCoverage = await CalculateRegionalCoverageAsync(),
            
            // System status
            SystemStatus = new EmergencySystemStatus
            {
                NotificationSystem = await CheckNotificationSystemAsync(),
                DonorRegistry = await CheckDonorRegistryAsync(),
                HospitalIntegration = await CheckHospitalIntegrationAsync(),
                SmsGateway = await CheckSmsGatewayAsync()
            }
        };
    }
}
```

---

## ✅ Best Practices

### For API Consumers:

1. **Verify Blood Type:** Always validate blood type format before submission
2. **Provide Accurate Contact:** Ensure contact information is current and reachable
3. **Specify Urgency:** Use appropriate urgency levels (don't abuse Critical status)
4. **Check Active Requests:** Review existing requests before creating duplicates
5. **Respect Privacy:** Don't share sensitive requester information publicly

### For Implementation:

1. **Emergency Protocols:** Implement escalation procedures for Critical requests
2. **Donor Privacy:** Protect donor information and contact details
3. **Hospital Verification:** Validate hospital names against verified database
4. **Rate Limiting:** Implement limits to prevent request abuse
5. **Audit Trail:** Log all emergency actions for compliance and review

### Security Best Practices:

1. **Contact Obfuscation:** Display partial contact info for public requests
2. **Requester Anonymity:** Protect requester identity in public listings
3. **Input Sanitization:** Validate and sanitize all user inputs
4. **Emergency Access:** Implement override procedures for life-critical situations
5. **Compliance:** Follow medical emergency and data protection regulations

---

## 🔮 Future Enhancements

### Planned Features:

#### 1. Advanced Donor Matching:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/BloodBank/{id}/match-donors` | Find compatible donors |
| GET | `/api/BloodBank/{id}/donor-matches` | Get matched donors |
| POST | `/api/BloodBank/{id}/notify-donors` | Notify specific donors |
| GET | `/api/BloodBank/donors/nearby` | Find nearby available donors |
| POST | `/api/BloodBank/{id}/schedule-donation` | Schedule donation appointment |

#### 2. Hospital Integration:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/BloodBank/hospitals` | List verified hospitals |
| POST | `/api/BloodBank/hospitals/verify` | Verify hospital credentials |
| GET | `/api/BloodBank/{id}/hospital-status` | Get hospital emergency status |
| POST | `/api/BloodBank/{id}/update-hospital` | Update hospital information |
| GET | `/api/BloodBank/hospitals/coverage` | Get regional hospital coverage |

#### 3. Emergency Management:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/BloodBank/{id}/escalate` | Escalate request urgency |
| GET | `/api/BloodBank/emergency/dashboard` | Get emergency dashboard |
| POST | `/api/BloodBank/{id}/fulfill` | Mark request as fulfilled |
| GET | `/api/BloodBank/emergency/stats` | Get emergency statistics |
| POST | `/api/BloodBank/{id}/cancel` | Cancel emergency request |

#### 4. Donor Features:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/BloodBank/donors/register` | Register as blood donor |
| GET | `/api/BloodBank/donors/profile` | Get donor profile |
| POST | `/api/BloodBank/donors/availability` | Update donation availability |
| GET | `/api/BloodBank/donors/history` | Get donation history |
| POST | `/api/BloodBank/donors/notifications` | Manage notification preferences |

---

## 🧪 Testing Strategy

### Unit Tests:

```csharp
[TestClass]
public class BloodBankServiceTests
{
    [TestMethod]
    public async Task CreateRequestAsync_ValidData_CreatesRequest()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        var service = new BloodBankService(mockContext.Object);
        
        var dto = new CreateBloodRequestDto
        {
            BloodType = "O+",
            HospitalName = "Test Hospital",
            ContactNumber = "+1234567890",
            UrgencyLevel = "High"
        };
        
        var userId = 1;
        
        // Act
        var result = await service.CreateRequestAsync(dto, userId);
        
        // Assert
        Assert.IsNotNull(result);
        Assert.AreEqual("O+", result.BloodType);
        Assert.AreEqual("Test Hospital", result.HospitalName);
        Assert.AreEqual("High", result.UrgencyLevel);
    }
    
    [TestMethod]
    [ExpectedException(typeof(ArgumentException))]
    public async Task CreateRequestAsync_InvalidBloodType_ThrowsException()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        var service = new BloodBankService(mockContext.Object);
        
        var dto = new CreateBloodRequestDto
        {
            BloodType = "InvalidType", // Invalid format
            HospitalName = "Test Hospital",
            ContactNumber = "+1234567890",
            UrgencyLevel = "High"
        };
        
        var userId = 1;
        
        // Act & Assert
        await service.CreateRequestAsync(dto, userId);
    }
}
```

### Integration Tests:

```csharp
[TestClass]
public class BloodBankControllerIntegrationTests : IntegrationTestBase
{
    [TestMethod]
    public async Task GetActiveRequests_PublicAccess_ReturnsRequests()
    {
        // Arrange
        var client = _factory.CreateClient();
        
        // Act
        var response = await client.GetAsync("/api/BloodBank/active");
        
        // Assert
        response.EnsureSuccessStatusCode();
        var requests = await response.Content.ReadFromJsonAsync<List<BloodRequestDto>>();
        Assert.IsNotNull(requests);
    }
    
    [TestMethod]
    public async Task CreateRequest_AuthenticatedUser_CreatesRequest()
    {
        // Arrange
        var client = CreateAuthenticatedClient();
        
        var createDto = new CreateBloodRequestDto
        {
            BloodType = "A+",
            HospitalName = "Integration Test Hospital",
            ContactNumber = "+1-555-INT-TEST",
            UrgencyLevel = "Medium"
        };
        
        // Act
        var response = await client.PostAsJsonAsync("/api/BloodBank/request", createDto);
        
        // Assert
        response.EnsureSuccessStatusCode();
        var request = await response.Content.ReadFromJsonAsync<BloodRequestDto>();
        Assert.IsNotNull(request);
        Assert.AreEqual("A+", request.BloodType);
        Assert.AreEqual("Integration Test Hospital", request.HospitalName);
    }
}
```

### Emergency Scenario Tests:

```csharp
[TestClass]
public class BloodBankEmergencyTests
{
    [TestMethod]
    public async Task CriticalRequest_TriggersEmergencyProtocols()
    {
        // Arrange
        var mockNotificationService = new Mock<IEmergencyNotificationService>();
        var mockHospitalIntegration = new Mock<IHospitalIntegrationService>();
        
        var service = new BloodBankEmergencyService(
            mockNotificationService.Object,
            mockHospitalIntegration.Object);
        
        var criticalRequest = new BloodRequestDto
        {
            Id = 1,
            BloodType = "O-",
            HospitalName = "Emergency General Hospital",
            UrgencyLevel = "Critical",
            ContactNumber = "+1-555-EMERGENCY",
            CreatedAt = DateTime.UtcNow
        };
        
        // Act
        await service.HandleCriticalRequestAsync(criticalRequest);
        
        // Assert
        mockNotificationService.Verify(
            ns => ns.SendEmergencyAlertsAsync(It.IsAny<BloodRequestDto>()),
            Times.Once);
        
        mockHospitalIntegration.Verify(
            hi => hi.NotifyEmergencyDepartmentAsync(It.IsAny<BloodRequestDto>()),
            Times.Once);
    }
}
```

---

## 📞 Support & Documentation

### Getting Help:

- **Emergency Support:** `emergency-blood@healthaid.com` (24/7)
- **API Support:** `bloodbank-api@healthaid.com`
- **Hospital Integration:** `hospital-integration@healthaid.com`
- **Donor Support:** `donor-support@healthaid.com`
- **Documentation:** `https://docs.healthaid.com/api/blood-bank`
- **Emergency Hotline:** `+1-800-BLOOD-AID`

### Service Level Agreement (SLA):

- **Availability:** 99.99% uptime for emergency endpoints
- **Response Time:** < 100ms for critical request broadcasting
- **Support Response:** < 5 minutes for emergency situations
- **Notification Delivery:** < 30 seconds for critical alerts

### Emergency Protocols:

1. **Critical Request Escalation:** 
   - Immediate notification to on-call emergency team
   - Automated alerts to nearby registered donors
   - Hospital emergency department notification
   - Regional blood bank coordination

2. **System Failover:**
   - Redundant servers in multiple geographic regions
   - SMS fallback for notification delivery
   - Manual override procedures for system outages
   - 24/7 technical support for emergency situations

---

## 🔗 Related APIs

- **Emergency API:** General emergency response management
- **Hospital API:** Hospital information and verification
- **Donor API:** Blood donor registration and management
- **Notification API:** Emergency notification delivery
- **Location API:** Geographic and proximity services
- **User API:** User authentication and profile management

---

## 📝 Changelog

### v1.2.0 (Current)

- Added blood type validation and compatibility checking
- Enhanced emergency notification system
- Added hospital verification integration
- Improved security and privacy controls
- Added analytics and reporting endpoints

### v1.1.0

- Added urgency level prioritization
- Enhanced donor matching algorithms
- Added real-time WebSocket notifications
- Improved error handling and validation
- Added public API documentation

### v1.0.0

- Initial release with basic blood request creation
- Public access to active requests
- Authentication for request creation
- Basic filtering and sorting
- Emergency contact information handling

### Planned for v1.3.0:

- Advanced donor compatibility matching
- Real-time donor location tracking
- Hospital emergency system integration
- Bulk emergency notification system
- Advanced analytics and predictive modeling
- Mobile app push notification support


⚠️ **Emergency Notice:** This API is part of a life-critical emergency response system. Use responsibly and only for legitimate medical emergencies. Abuse of this system may result in legal action and permanent suspension of access.