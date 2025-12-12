# 📚 **Donors API Documentation**

## 📌 **Overview**
The Donors API manages donor profiles within the HealthAid system. This API allows creating, updating, and retrieving donor information, tracking donation history, and recognizing top contributors to healthcare initiatives.

---

## 🔗 **Base URL**
```
https://api.healthaid.com/api/Donors
```

---

## 🔐 **Authentication & Authorization**
All endpoints require **JWT Bearer Token** authentication with specific role-based permissions.

### **Roles and Permissions:**
- **Admin**: Full access to all endpoints
- **Manager**: Read access to all donors, limited write access
- **Donor**: Access to own profile, create/update personal info
- **Anonymous**: Only access to public leaderboards

```http
Authorization: Bearer {your_jwt_token}
```

---

## 📊 **Models**

### **Donor Model** (`Models/Donor.cs`)
```csharp
public class Donor
{
    public int DonorId { get; set; }
    public string Organization { get; set; } = string.Empty;
    public decimal TotalDonated { get; set; }
    public int? UserId { get; set; }
    public virtual User? User { get; set; }
    public virtual ICollection<Donation> Donations { get; set; }
}
```

### **Relationships:**
- **One-to-One** with `User` (optional)
- **One-to-Many** with `Donations`
- **Calculated Properties**: Total donation amount aggregated from donations

---

## 📋 **API Endpoints**

### **1. 📥 Get All Donors** `GET /api/Donors`

Retrieves a paginated list of donors with advanced filtering and sorting capabilities. **Admin/Manager role required.**

#### **Request Parameters (Query String):**
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `Search` | string | No | Search by organization or donor name | `?Search=Health` |
| `MinTotalDonated` | decimal | No | Minimum total donation amount | `?MinTotalDonated=1000` |
| `MaxTotalDonated` | decimal | No | Maximum total donation amount | `?MaxTotalDonated=10000` |
| `Page` | int | No | Page number (default: 1) | `?Page=2` |
| `PageSize` | int | No | Items per page (default: 10) | `?PageSize=25` |
| `SortBy` | string | No | Sort field: `total`, `organization` | `?SortBy=total` |
| `SortDesc` | bool | No | Sort descending (default: false) | `?SortDesc=true` |

#### **Response:**
```json
{
  "success": true,
  "message": "Donors retrieved successfully",
  "data": {
    "items": [
      {
        "donorId": 1,
        "organization": "HealthCorp Inc.",
        "totalDonated": 15000.50,
        "userId": 12,
        "donorName": "John Doe",
        "email": "john@healthcorp.com",
        "donationCount": 25,
        "joinedAt": "2023-06-15T10:30:00Z"
      }
    ],
    "totalCount": 150,
    "page": 1,
    "pageSize": 10,
    "totalPages": 15
  }
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions
- `500 Internal Server Error` - Server error

---

### **2. 📄 Get Donor by ID** `GET /api/Donors/{id}`

Retrieves a specific donor by their ID. **Requires authentication.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Donor ID |

#### **Response:**
```json
{
  "success": true,
  "message": "Donor retrieved successfully",
  "data": {
    "donorId": 1,
    "organization": "HealthCorp Inc.",
    "totalDonated": 15000.50,
    "userId": 12,
    "donorName": "John Doe",
    "email": "john@healthcorp.com",
    "donationCount": 25,
    "joinedAt": "2023-06-15T10:30:00Z"
  }
}
```

#### **Access Control:**
- **Donors**: Can only view their own profile
- **Admins/Managers**: Can view any donor profile

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Donor trying to access another donor's profile
- `404 Not Found` - Donor not found

---

### **3. ➕ Create Donor Profile** `POST /api/Donors`

Creates a new donor profile. **Admin or Donor role required.**

#### **Request Body:**
```json
{
  "organization": "HealthCorp Inc.",
  "userId": 12
}
```

#### **Validation Rules:**
- `organization`: Required, 2-100 characters
- `userId`: Required, must exist in Users table
- User cannot be registered as donor more than once

#### **Response:**
```json
{
  "success": true,
  "message": "Donor profile created",
  "data": {
    "donorId": 156,
    "organization": "HealthCorp Inc.",
    "totalDonated": 0.00,
    "userId": 12,
    "donorName": "John Doe",
    "email": "john@healthcorp.com",
    "donationCount": 0,
    "joinedAt": "2024-01-15T14:30:00Z"
  }
}
```

#### **Business Logic:**
1. Validates user exists
2. Checks user isn't already registered as donor
3. Creates donor with `TotalDonated = 0`
4. Links to existing user account

#### **HTTP Status Codes:**
- `201 Created` - Donor created successfully
- `400 Bad Request` - Invalid data or user already donor
- `404 Not Found` - User not found
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions

---

### **4. ✏️ Update Donor Profile** `PUT /api/Donors/{id}`

Updates an existing donor profile. **Admin or the donor themselves can update.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Donor ID |

#### **Request Body:**
```json
{
  "organization": "HealthCorp Foundation"
}
```

#### **Response:**
```json
{
  "success": true,
  "message": "Donor updated successfully",
  "data": {
    "donorId": 1,
    "organization": "HealthCorp Foundation",
    "totalDonated": 15000.50,
    "userId": 12,
    "donorName": "John Doe",
    "email": "john@healthcorp.com",
    "donationCount": 25,
    "joinedAt": "2023-06-15T10:30:00Z"
  }
}
```

#### **Notes:**
- Only `organization` field can be updated
- `TotalDonated` is auto-calculated from donations
- User association cannot be changed

#### **HTTP Status Codes:**
- `200 OK` - Success
- `400 Bad Request` - Invalid data
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Donor not found

---

### **5. 🗑️ Delete Donor Profile** `DELETE /api/Donors/{id}`

Permanently deletes a donor profile. **Admin role only.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Donor ID |

#### **Response:**
```json
{
  "success": true,
  "message": "Donor deleted successfully"
}
```

#### **Important Considerations:**
- Donor deletion does NOT delete associated user account
- Donation history may be retained for reporting (depends on business rules)
- Consider soft deletion for audit purposes

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions (Admin only)
- `404 Not Found` - Donor not found

---

### **6. 🏆 Get Top Donors** `GET /api/Donors/top`

Retrieves a leaderboard of top donors by total donation amount. **Public access allowed.**

#### **Query Parameters:**
| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| `count` | int | No | Number of top donors to return | 5 |

#### **Response:**
```json
{
  "success": true,
  "message": "Top donors retrieved successfully",
  "data": [
    {
      "donorId": 5,
      "organization": "Hope Foundation",
      "totalDonated": 45000.00,
      "userId": 45,
      "donorName": "Robert Johnson",
      "email": "robert@hopefoundation.org",
      "donationCount": 42,
      "joinedAt": "2022-03-10T09:15:00Z"
    },
    {
      "donorId": 1,
      "organization": "HealthCorp Inc.",
      "totalDonated": 15000.50,
      "userId": 12,
      "donorName": "John Doe",
      "email": "john@healthcorp.com",
      "donationCount": 25,
      "joinedAt": "2023-06-15T10:30:00Z"
    }
  ]
}
```

#### **Features:**
- **Public Access**: No authentication required
- **Recognition**: Motivates donors through public recognition
- **Configurable**: Can return 5, 10, or custom number of top donors
- **Anonymous Options**: Respects donor privacy preferences

#### **HTTP Status Codes:**
- `200 OK` - Success

---

## 📝 **Data Transfer Objects (DTOs)**

### **CreateDonorDto**
```csharp
public class CreateDonorDto
{
    [Required] [StringLength(100, MinimumLength = 2)]
    public string Organization { get; set; } = string.Empty;
    
    [Required]
    public int UserId { get; set; }
}
```

### **DonorDto**
```csharp
public class DonorDto
{
    public int DonorId { get; set; }
    public string Organization { get; set; } = string.Empty;
    public decimal TotalDonated { get; set; }
    public int? UserId { get; set; }
    public string DonorName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int DonationCount { get; set; }
    public DateTime JoinedAt { get; set; }
}
```

### **DonorFilterDto**
```csharp
public class DonorFilterDto
{
    public string? Search { get; set; }
    public decimal? MinTotalDonated { get; set; }
    public decimal? MaxTotalDonated { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = false;
}
```

### **UpdateDonorDto**
```csharp
public class UpdateDonorDto
{
    [StringLength(100, MinimumLength = 2)]
    public string? Organization { get; set; }
}
```

---

## 🔧 **Service Layer**

### **IDonorService Interface**
```csharp
public interface IDonorService
{
    Task<PagedResult<DonorDto>> GetDonorsAsync(DonorFilterDto filter);
    Task<DonorDto?> GetDonorByIdAsync(int id);
    Task<DonorDto?> GetDonorByUserIdAsync(int userId);
    Task<DonorDto> CreateDonorAsync(CreateDonorDto dto);
    Task<DonorDto?> UpdateDonorAsync(int id, UpdateDonorDto dto);
    Task<bool> DeleteDonorAsync(int id);
    Task<List<DonorDto>> GetTopDonorsAsync(int count = 5);
}
```

### **Key Service Methods:**

#### **CreateDonorAsync**
```csharp
public async Task<DonorDto> CreateDonorAsync(CreateDonorDto dto)
{
    // 1. Validate user exists
    var userExists = await _context.Users.AnyAsync(u => u.Id == dto.UserId);
    if (!userExists) throw new ArgumentException("User not found");
    
    // 2. Check if user already registered as donor
    var exists = await _context.Donors.AnyAsync(d => d.UserId == dto.UserId);
    if (exists) throw new InvalidOperationException("User already registered as donor");
    
    // 3. Create donor record
    var donor = new Donor
    {
        UserId = dto.UserId,
        Organization = dto.Organization,
        TotalDonated = 0
    };
    
    // 4. Save and return
    _context.Donors.Add(donor);
    await _context.SaveChangesAsync();
    
    return MapToDto(donor);
}
```

#### **GetTopDonorsAsync**
```csharp
public async Task<List<DonorDto>> GetTopDonorsAsync(int count = 5)
{
    return await _context.Donors
        .Include(d => d.User)
        .OrderByDescending(d => d.TotalDonated)
        .Take(count)
        .Select(d => MapToDto(d))
        .ToListAsync();
}
```

---

## 🏗️ **Architecture Patterns**

### **Repository Pattern Implementation:**
```csharp
public interface IDonorRepository
{
    Task<Donor?> GetByIdAsync(int id);
    Task<Donor?> GetByUserIdAsync(int userId);
    Task<IEnumerable<Donor>> GetAllAsync(DonorSpecification spec);
    Task<Donor> AddAsync(Donor donor);
    Task UpdateAsync(Donor donor);
    Task DeleteAsync(int id);
}

public class DonorSpecification
{
    public string? SearchTerm { get; set; }
    public decimal? MinTotalDonated { get; set; }
    public decimal? MaxTotalDonated { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = false;
}
```

---

## 🔒 **Security & Privacy**

### **Data Protection:**
1. **Personal Information**: Email and names protected
2. **Financial Data**: Donation amounts visible based on role
3. **GDPR Compliance**: Right to erasure implemented
4. **Audit Logging**: All modifications tracked

### **Privacy Considerations:**
```csharp
public class DonorPrivacyService
{
    public DonorDto ApplyPrivacyRules(DonorDto donor, UserRole viewerRole)
    {
        if (viewerRole == UserRole.Public && donor.IsAnonymous)
        {
            return new DonorDto
            {
                DonorId = 0,
                Organization = "Anonymous",
                TotalDonated = donor.TotalDonated,
                DonorName = "Anonymous",
                Email = "",
                DonationCount = 0,
                JoinedAt = DateTime.MinValue
            };
        }
        
        return donor;
    }
}
```

---

## 📈 **Performance Optimization**

### **Database Indexing Strategy:**
```sql
-- Essential indexes for Donors table
CREATE INDEX IX_Donors_UserId ON Donors(UserId);
CREATE INDEX IX_Donors_TotalDonated ON Donors(TotalDonated);
CREATE INDEX IX_Donors_Organization ON Donors(Organization);
```

### **Caching Strategy:**
```csharp
[ResponseCache(Duration = 300)] // Cache for 5 minutes
[HttpGet("top")]
public async Task<ActionResult> GetTopDonors([FromQuery] int count = 5)
{
    var cacheKey = $"top_donors_{count}";
    var cachedResult = await _cache.GetAsync<List<DonorDto>>(cacheKey);
    
    if (cachedResult != null)
        return Ok(cachedResult);
    
    var result = await _donorService.GetTopDonorsAsync(count);
    await _cache.SetAsync(cacheKey, result, TimeSpan.FromMinutes(5));
    
    return Ok(result);
}
```

---

## 🔄 **Integration Points**

### **With Users API:**
```csharp
public class DonorRegistrationWorkflow
{
    public async Task<DonorDto> RegisterDonor(int userId, string organization)
    {
        // 1. Validate user exists and is active
        var user = await _userService.GetUserByIdAsync(userId);
        if (user == null || !user.IsActive)
            throw new InvalidOperationException("Invalid user");
        
        // 2. Check if already donor
        var existingDonor = await _donorService.GetDonorByUserIdAsync(userId);
        if (existingDonor != null)
            throw new InvalidOperationException("Already registered");
        
        // 3. Create donor profile
        var donorDto = new CreateDonorDto
        {
            UserId = userId,
            Organization = organization
        };
        
        return await _donorService.CreateDonorAsync(donorDto);
    }
}
```

### **With Donations API:**
```csharp
public class DonationImpactService
{
    public async Task UpdateDonorTotals(int donationId)
    {
        var donation = await _donationService.GetDonationByIdAsync(donationId);
        if (donation == null || donation.DonorId == null) return;
        
        var donor = await _donorService.GetDonorByIdAsync(donation.DonorId.Value);
        if (donor != null)
        {
            // Update total donated (usually handled by database trigger)
            await _donorService.RecalculateTotalAsync(donor.DonorId);
        }
    }
}
```

---

## ⚠️ **Error Handling**

### **Custom Exceptions:**
```csharp
public class DonorException : Exception
{
    public DonorException(string message) : base(message) { }
}

public class DuplicateDonorException : DonorException
{
    public DuplicateDonorException(int userId) 
        : base($"User {userId} is already registered as a donor") { }
}

public class InvalidUserException : DonorException
{
    public InvalidUserException(int userId) 
        : base($"User {userId} does not exist or is inactive") { }
}
```

### **Global Exception Handling:**
```csharp
public class GlobalExceptionMiddleware
{
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (DuplicateDonorException ex)
        {
            context.Response.StatusCode = 409; // Conflict
            await context.Response.WriteAsJsonAsync(new
            {
                error = "DuplicateDonor",
                message = ex.Message
            });
        }
        catch (InvalidUserException ex)
        {
            context.Response.StatusCode = 400; // Bad Request
            await context.Response.WriteAsJsonAsync(new
            {
                error = "InvalidUser",
                message = ex.Message
            });
        }
    }
}
```

---

## 📊 **Analytics & Reporting**

### **Donor Metrics:**
```csharp
public class DonorAnalyticsService
{
    public async Task<DonorAnalytics> GetAnalyticsAsync()
    {
        return new DonorAnalytics
        {
            TotalDonors = await _context.Donors.CountAsync(),
            NewDonorsThisMonth = await _context.Donors
                .CountAsync(d => d.JoinedAt >= DateTime.UtcNow.AddMonths(-1)),
            AverageDonationPerDonor = await _context.Donors
                .AverageAsync(d => d.TotalDonated),
            TopDonorAmount = await _context.Donors
                .MaxAsync(d => d.TotalDonated)
        };
    }
}

public class DonorAnalytics
{
    public int TotalDonors { get; set; }
    public int NewDonorsThisMonth { get; set; }
    public decimal AverageDonationPerDonor { get; set; }
    public decimal TopDonorAmount { get; set; }
    public Dictionary<string, int> DonorsByRegion { get; set; } = new();
}
```

---

## 🎯 **Best Practices**

### **For API Consumers:**
1. **Use Pagination**: Always paginate when listing donors
2. **Implement Caching**: Cache top donors and frequent queries
3. **Handle Rate Limiting**: Implement retry logic with exponential backoff
4. **Validate Inputs**: Validate organization names before submission
5. **Secure Tokens**: Rotate API tokens regularly

### **For Implementation:**
1. **Database Transactions**: Use transactions for donor creation
2. **Soft Deletes**: Consider soft delete for audit trails
3. **Background Jobs**: Recalculate totals asynchronously
4. **Monitoring**: Track API usage and performance metrics
5. **Documentation**: Keep API documentation up to date

---

## 🚀 **Future Enhancements**

### **Planned Features:**

#### **1. Enhanced Donor Profiles:**
```csharp
public class EnhancedDonorDto : DonorDto
{
    public DonationTier Tier { get; set; }
    public List<DonationMilestone> Milestones { get; set; }
    public RecognitionBadge[] Badges { get; set; }
    public string? ProfileImageUrl { get; set; }
    public string? Biography { get; set; }
}

public enum DonationTier
{
    Bronze,     // 0-1,000
    Silver,     // 1,001-5,000
    Gold,       // 5,001-20,000
    Platinum,   // 20,001-100,000
    Diamond     // 100,001+
}
```

#### **2. Social Features:**
```http
GET    /api/Donors/{id}/badges          # Get donor recognition badges
POST   /api/Donors/{id}/testimonial     # Add donor testimonial
GET    /api/Donors/recognition-wall     # Public recognition display
```

#### **3. Advanced Analytics:**
```http
GET    /api/Donors/analytics/trends     # Donor growth trends
GET    /api/Donors/analytics/retention  # Donor retention rates
GET    /api/Donors/analytics/segments   # Donor segmentation
```

#### **4. Integration Endpoints:**
```http
POST   /api/Donors/import               # Bulk import donors
GET    /api/Donors/export/csv           # Export donors to CSV
POST   /api/Donors/merge                # Merge duplicate donor records
```

---

## 🧪 **Testing Strategy**

### **Unit Tests:**
```csharp
[TestClass]
public class DonorServiceTests
{
    [TestMethod]
    public async Task CreateDonorAsync_ValidUser_CreatesDonor()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        var service = new DonorService(mockContext.Object);
        var dto = new CreateDonorDto { UserId = 1, Organization = "Test" };
        
        // Act
        var result = await service.CreateDonorAsync(dto);
        
        // Assert
        Assert.IsNotNull(result);
        Assert.AreEqual("Test", result.Organization);
        Assert.AreEqual(0, result.TotalDonated);
    }
    
    [TestMethod]
    [ExpectedException(typeof(ArgumentException))]
    public async Task CreateDonorAsync_InvalidUser_ThrowsException()
    {
        // Arrange
        var mockContext = new Mock<ApplicationDbContext>();
        mockContext.Setup(c => c.Users.AnyAsync(It.IsAny<Expression<Func<User, bool>>>()))
                  .ReturnsAsync(false);
        var service = new DonorService(mockContext.Object);
        var dto = new CreateDonorDto { UserId = 999, Organization = "Test" };
        
        // Act & Assert
        await service.CreateDonorAsync(dto);
    }
}
```

### **Integration Tests:**
```csharp
[TestClass]
public class DonorsControllerIntegrationTests
{
    [TestMethod]
    public async Task GetTopDonors_ReturnsTop5Donors()
    {
        // Arrange
        var client = _factory.CreateClient();
        
        // Act
        var response = await client.GetAsync("/api/Donors/top?count=5");
        
        // Assert
        response.EnsureSuccessStatusCode();
        var donors = await response.Content.ReadFromJsonAsync<List<DonorDto>>();
        Assert.AreEqual(5, donors.Count);
        Assert.IsTrue(donors[0].TotalDonated >= donors[1].TotalDonated);
    }
}
```

---

## 📞 **Support & Documentation**

### **Getting Help:**
- **API Support**: donors-api@healthaid.com
- **Technical Issues**: dev-support@healthaid.com
- **Documentation**: https://docs.healthaid.com/api/donors
- **Community Forum**: https://community.healthaid.com/api

### **Service Level Agreement (SLA):**
- **Availability**: 99.9% uptime
- **Response Time**: < 200ms for 95% of requests
- **Support Hours**: 24/7 for critical issues
- **Deprecation Policy**: 6 months notice for breaking changes

---

## 🔗 **Related APIs**
- **Users API**: User management and authentication
- **Donations API**: Donation tracking and processing
- **Sponsorships API**: Campaign and sponsorship management
- **Notifications API**: Donor communication and recognition

---

## 📋 **Changelog**

### **v1.1.0 (Current)**
- Added top donors leaderboard endpoint
- Enhanced filtering and sorting capabilities
- Improved error handling and validation
- Added comprehensive documentation

### **v1.0.0**
- Initial release with basic CRUD operations
- Role-based access control
- Integration with Users and Donations APIs

### **Planned for v1.2.0:**
- Donor recognition badges system
- Advanced analytics endpoints
- Bulk import/export functionality
- Social sharing features

---

**Last Updated:** January 15, 2024  
**API Version:** v1.1.0  
**Maintainer:** HealthAid Donor Relations Team  
**Contact:** donors@healthaid.com  
**Status:** ✅ Production Ready