# HealthAidAPI - Donations Module Documentation

## Overview

The Donations module is a critical component of the HealthAidAPI system that manages donation processing, tracking, and reporting for medical sponsorships. This module enables users to make donations to specific medical sponsorship campaigns, track their donation history, and allows administrators to manage donation statuses and generate comprehensive reports.

### Key Features
- **Flexible Donation Types**: Support for one-time and recurring donations
- **Multiple Payment Methods**: Credit card, bank transfer, cash, mobile payment options
- **Anonymous Donations**: Option for donors to remain anonymous
- **Sponsorship Integration**: Direct linking to medical sponsorship campaigns
- **Comprehensive Reporting**: Detailed statistics and analytics
- **Secure Processing**: Status tracking and transaction management
- **Donor Management**: Individual and organizational donor support

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Data Models](#data-models)
   - [Donation Entity](#donation-entity)
3. [Data Transfer Objects (DTOs)](#data-transfer-objects-dtos)
   - [CreateDonationDto](#createdonationdto)
   - [DonationDto](#donationdto)
   - [DonationFilterDto](#donationfilterdto)
   - [DonationStatsDto](#donationstatsdto)
   - [UpdateDonationStatusDto](#updatedonationstatusdto)
4. [API Endpoints](#api-endpoints)
   - [GET /api/donations](#get-apidonations)
   - [GET /api/donations/{id}](#get-apidonationsid)
   - [POST /api/donations](#post-apidonations)
   - [PATCH /api/donations/{id}/status](#patch-apidonationsidstatus)
   - [GET /api/donations/donor/{donorId}](#get-apidonationsdonordonorid)
   - [GET /api/donations/stats](#get-apidonationsstats)
5. [Business Logic Layer](#business-logic-layer)
   - [DonationService](#donationservice)
6. [Database Schema](#database-schema)
7. [Validation Rules](#validation-rules)
8. [Usage Examples](#usage-examples)
9. [Security Considerations](#security-considerations)
10. [Error Handling](#error-handling)
11. [Testing Guidelines](#testing-guidelines)
12. [Deployment Notes](#deployment-notes)

---

## Architecture Overview

The Donations module follows a clean architecture pattern with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
│                    ┌─────────────────┐                       │
│                    │   Controllers   │                       │
│                    │   (API Layer)   │                       │
│                    └─────────────────┘                       │
│                             │                                 │
└─────────────────────────────┼─────────────────────────────────┘
                              │
┌─────────────────────────────┼─────────────────────────────────┐
│                    Business Logic Layer                       │
│                    ┌─────────────────┐                       │
│                    │    Services     │                       │
│                    │  (Business      │                       │
│                    │    Logic)       │                       │
│                    └─────────────────┘                       │
│                             │                                 │
└─────────────────────────────┼─────────────────────────────────┘
                              │
┌─────────────────────────────┼─────────────────────────────────┐
│                     Data Access Layer                         │
│                    ┌─────────────────┐                       │
│                    │   Repositories  │                       │
│                    │  (Data Access)  │                       │
│                    └─────────────────┘                       │
│                             │                                 │
└─────────────────────────────┼─────────────────────────────────┘
                              │
┌─────────────────────────────┼─────────────────────────────────┐
│                      Database Layer                           │
│                    ┌─────────────────┐                       │
│                    │    Database     │                       │
│                    │   (SQL Server)  │                       │
│                    └─────────────────┘                       │
└───────────────────────────────────────────────────────────────┘
```

### Key Components:
1. **DonationsController**: Handles HTTP requests and responses
2. **IDonationService Interface**: Defines business operations
3. **DonationService Implementation**: Contains business logic
4. **ApplicationDbContext**: Database context for Entity Framework
5. **DTOs**: Data transfer objects for API communication
6. **Models**: Entity classes representing database tables

---

## Data Models

### Donation Entity

The `Donation` entity is the core model representing a donation in the system. It tracks all donation-related information and maintains relationships with donors and sponsorships.

```csharp
public class Donation
{
    [Key]
    public int DonationId { get; set; }

    // Computed property for donor name
    [NotMapped]
    public string DonorName => IsAnonymous ? "Anonymous" :
                             Donor?.User != null ?
                             $"{Donor.User.FirstName} {Donor.User.LastName}" :
                             Donor?.Organization ?? "Unknown Donor";

    [Required(ErrorMessage = "Donation amount is required")]
    [Range(0.01, double.MaxValue, ErrorMessage = "Amount must be greater than 0")]
    public decimal Amount { get; set; }

    [Required]
    public DateTime DonationDate { get; set; } = DateTime.UtcNow;

    [Required(ErrorMessage = "Payment method is required")]
    [StringLength(50, ErrorMessage = "Payment method cannot exceed 50 characters")]
    [RegularExpression("^(CreditCard|BankTransfer|Cash|MobilePayment|Other)$", 
        ErrorMessage = "Invalid payment method")]
    public string PaymentMethod { get; set; } = "Other";

    [Required(ErrorMessage = "Donation status is required")]
    [StringLength(20, ErrorMessage = "Status cannot exceed 20 characters")]
    [RegularExpression("^(Pending|Completed|Failed|Refunded)$", 
        ErrorMessage = "Invalid status")]
    public string Status { get; set; } = "Pending";

    [StringLength(100, ErrorMessage = "Transaction ID cannot exceed 100 characters")]
    public string? TransactionId { get; set; }

    [StringLength(500, ErrorMessage = "Notes cannot exceed 500 characters")]
    public string? Notes { get; set; }

    [Required(ErrorMessage = "Donation type is required")]
    [StringLength(50, ErrorMessage = "Donation type cannot exceed 50 characters")]
    [RegularExpression("^(OneTime|Monthly|Quarterly|Annual)$", 
        ErrorMessage = "Invalid donation type")]
    public string DonationType { get; set; } = "OneTime";

    public bool IsAnonymous { get; set; } = false;
    public bool ReceiveUpdates { get; set; } = true;

    [Required(ErrorMessage = "Sponsorship ID is required")]
    [ForeignKey("Sponsorship")]
    public int SponsorshipId { get; set; }

    [JsonIgnore]
    public virtual Sponsorship? Sponsorship { get; set; }

    [ForeignKey("Donor")]
    public int? DonorId { get; set; }

    [JsonIgnore]
    public virtual Donor? Donor { get; set; }

    public virtual ICollection<Transaction> Transactions { get; set; } 
        = new List<Transaction>();

    public DateTime DateDonated { get; set; } = DateTime.UtcNow;
    public DateTime? ProcessedDate { get; set; }

    // Computed properties
    public bool IsProcessed => Status == "Completed" && ProcessedDate.HasValue;
    public bool IsRecent => DateDonated >= DateTime.UtcNow.AddDays(-7);
}
```

#### Entity Properties Explained:

| Property | Type | Description | Constraints |
|----------|------|-------------|-------------|
| `DonationId` | `int` | Primary key, auto-incremented | Required, Unique |
| `DonorName` | `string` | Computed donor name | Not stored in DB |
| `Amount` | `decimal` | Donation amount | > 0.01, Required |
| `DonationDate` | `DateTime` | When donation was made | Default: UtcNow |
| `PaymentMethod` | `string` | Payment method used | Enum: CreditCard/BankTransfer/Cash/MobilePayment/Other |
| `Status` | `string` | Current donation status | Enum: Pending/Completed/Failed/Refunded |
| `TransactionId` | `string` | External transaction ID | Optional, Max 100 chars |
| `Notes` | `string` | Internal notes | Optional, Max 500 chars |
| `DonationType` | `string` | Type of donation | Enum: OneTime/Monthly/Quarterly/Annual |
| `IsAnonymous` | `bool` | Whether donor is anonymous | Default: false |
| `ReceiveUpdates` | `bool` | Consent for updates | Default: true |
| `SponsorshipId` | `int` | Reference to sponsorship | Required |
| `DonorId` | `int?` | Reference to donor | Optional |
| `DateDonated` | `DateTime` | Original donation date | Default: UtcNow |
| `ProcessedDate` | `DateTime?` | When donation was processed | Nullable |
| `IsProcessed` | `bool` | Computed: Is donation processed? | Read-only |
| `IsRecent` | `bool` | Computed: Is donation recent? | Read-only |

#### Relationships:
1. **One-to-Many with Sponsorship**: Each donation is linked to one sponsorship
2. **One-to-Many with Donor**: Each donation can be linked to one donor (optional)
3. **One-to-Many with Transactions**: Each donation can have multiple transaction records

---

## Data Transfer Objects (DTOs)

### CreateDonationDto
Used for creating new donations through the API.

```csharp
public class CreateDonationDto
{
    [Required(ErrorMessage = "Donation amount is required")]
    [Range(0.01, double.MaxValue, ErrorMessage = "Amount must be greater than 0")]
    public decimal Amount { get; set; }

    [Required(ErrorMessage = "Payment method is required")]
    [StringLength(50)]
    [RegularExpression("^(CreditCard|BankTransfer|Cash|MobilePayment|Other)$", 
        ErrorMessage = "Invalid payment method")]
    public string PaymentMethod { get; set; } = "CreditCard";

    [Required(ErrorMessage = "Donation type is required")]
    [StringLength(50)]
    [RegularExpression("^(OneTime|Monthly|Quarterly|Annual)$")]
    public string DonationType { get; set; } = "OneTime";

    [Required(ErrorMessage = "Sponsorship ID is required")]
    public int SponsorshipId { get; set; }

    public int? DonorId { get; set; } // Can be null for non-registered users

    public bool IsAnonymous { get; set; } = false;
    public bool ReceiveUpdates { get; set; } = true;

    [StringLength(500)]
    public string? Notes { get; set; }

    [StringLength(500)]
    public string? Message { get; set; }
}
```

### DonationDto
Used for returning donation data from the API.

```csharp
public class DonationDto
{
    public int DonationId { get; set; }
    public decimal Amount { get; set; }
    public string DonorName { get; set; } = string.Empty; // Computed name
    public string? DonorEmail { get; set; }
    public int? DonorId { get; set; }
    public int SponsorshipId { get; set; }
    public string SponsorshipTitle { get; set; } = string.Empty;
    public DateTime DonationDate { get; set; }
    public string PaymentMethod { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public string DonationType { get; set; } = string.Empty;
    public bool IsAnonymous { get; set; }
    public string? Message { get; set; }
    public string? TransactionId { get; set; }
}
```

### DonationFilterDto
Used for filtering donations in search operations.

```csharp
public class DonationFilterDto
{
    public int? SponsorshipId { get; set; }
    public int? DonorId { get; set; }
    public string? Status { get; set; }
    public string? PaymentMethod { get; set; }
    public DateTime? FromDate { get; set; }
    public DateTime? ToDate { get; set; }
    public decimal? MinAmount { get; set; }
    public decimal? MaxAmount { get; set; }

    // Pagination
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;

    // Sorting
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = true;
}
```

### DonationStatsDto
Used for returning donation statistics.

```csharp
public class DonationStatsDto
{
    public int TotalDonations { get; set; }
    public decimal TotalAmountRaised { get; set; }
    public int CompletedDonationsCount { get; set; }
    public int PendingDonationsCount { get; set; }
    public Dictionary<string, decimal> DonationsByMethod { get; set; } = new();
    public decimal AverageDonationAmount { get; set; }
}
```

### UpdateDonationStatusDto
Used for updating donation status.

```csharp
public class UpdateDonationStatusDto
{
    [Required]
    [RegularExpression("^(Pending|Completed|Failed|Refunded)$", 
        ErrorMessage = "Invalid status")]
    public string Status { get; set; } = string.Empty;

    [StringLength(100)]
    public string? TransactionId { get; set; }
}
```

---

## API Endpoints

### GET /api/donations
Retrieves a paginated list of donations with filtering and sorting capabilities.

**Authorization**: Admin, Manager only

**Parameters**: `DonationFilterDto` as query parameters

**Response**: `ApiResponse<PagedResult<DonationDto>>`

**Example Request**:
```http
GET /api/donations?sponsorshipId=5&status=Completed&fromDate=2024-01-01&page=1&pageSize=10
```

**Example Response**:
```json
{
    "success": true,
    "message": "Donations retrieved successfully",
    "data": {
        "items": [
            {
                "donationId": 101,
                "amount": 500.00,
                "donorName": "John Doe",
                "donorEmail": "john@example.com",
                "donorId": 25,
                "sponsorshipId": 5,
                "sponsorshipTitle": "Medical Equipment for Children's Ward",
                "donationDate": "2024-01-15T10:30:00Z",
                "paymentMethod": "CreditCard",
                "status": "Completed",
                "donationType": "OneTime",
                "isAnonymous": false,
                "message": "Hope this helps!",
                "transactionId": "TXN_123456789"
            }
        ],
        "totalCount": 45,
        "page": 1,
        "pageSize": 10,
        "totalPages": 5
    }
}
```

### GET /api/donations/{id}
Retrieves a specific donation by its ID.

**Authorization**: Authenticated users

**Response**: `ApiResponse<DonationDto>`

**Example Request**:
```http
GET /api/donations/101
```

### POST /api/donations
Creates a new donation record.

**Authorization**: Anonymous allowed (can be restricted)

**Request Body**: `CreateDonationDto`

**Response**: `ApiResponse<DonationDto>` (201 Created)

**Example Request**:
```http
POST /api/donations
Content-Type: application/json

{
    "amount": 250.00,
    "paymentMethod": "BankTransfer",
    "donationType": "Monthly",
    "sponsorshipId": 7,
    "donorId": 30,
    "isAnonymous": false,
    "receiveUpdates": true,
    "notes": "Monthly donation for pediatric care",
    "message": "Happy to help children in need"
}
```

### PATCH /api/donations/{id}/status
Updates the status of a donation (Admin only).

**Authorization**: Admin, Manager only

**Request Body**: `UpdateDonationStatusDto`

**Response**: `ApiResponse<DonationDto>`

**Example Request**:
```http
PATCH /api/donations/101/status
Content-Type: application/json

{
    "status": "Completed",
    "transactionId": "PAYMENT_987654321"
}
```

### GET /api/donations/donor/{donorId}
Retrieves all donations for a specific donor.

**Authorization**: Admin, Donor (own data only)

**Response**: `ApiResponse<List<DonationDto>>`

**Example Request**:
```http
GET /api/donations/donor/25
```

### GET /api/donations/stats
Retrieves donation statistics.

**Authorization**: Admin, Manager only

**Response**: `ApiResponse<DonationStatsDto>`

**Example Response**:
```json
{
    "success": true,
    "data": {
        "totalDonations": 150,
        "totalAmountRaised": 50000.00,
        "completedDonationsCount": 130,
        "pendingDonationsCount": 20,
        "donationsByMethod": {
            "CreditCard": 30000.00,
            "BankTransfer": 15000.00,
            "MobilePayment": 5000.00
        },
        "averageDonationAmount": 333.33
    }
}
```

---

## Business Logic Layer

### DonationService

The `DonationService` class implements the `IDonationService` interface and contains all business logic for donation operations.

#### Key Methods:

##### 1. GetDonationsAsync
Retrieves donations with filtering, sorting, and pagination.

```csharp
public async Task<PagedResult<DonationDto>> GetDonationsAsync(DonationFilterDto filter)
{
    var query = _context.Donations
        .Include(d => d.Donor).ThenInclude(dor => dor!.User)
        .Include(d => d.Sponsorship)
        .AsQueryable();

    // Apply filters
    if (filter.SponsorshipId.HasValue)
        query = query.Where(d => d.SponsorshipId == filter.SponsorshipId);
    
    if (filter.DonorId.HasValue)
        query = query.Where(d => d.DonorId == filter.DonorId);
    
    // Apply sorting
    query = filter.SortBy?.ToLower() switch
    {
        "amount" => filter.SortDesc ? 
            query.OrderByDescending(d => d.Amount) : 
            query.OrderBy(d => d.Amount),
        "date" => filter.SortDesc ? 
            query.OrderByDescending(d => d.DonationDate) : 
            query.OrderBy(d => d.DonationDate),
        _ => filter.SortDesc ? 
            query.OrderByDescending(d => d.DonationId) : 
            query.OrderBy(d => d.DonationId)
    };

    // Apply pagination
    var totalCount = await query.CountAsync();
    var items = await query
        .Skip((filter.Page - 1) * filter.PageSize)
        .Take(filter.PageSize)
        .Select(d => MapToDto(d))
        .ToListAsync();

    return new PagedResult<DonationDto>(items, totalCount, filter.Page, filter.PageSize);
}
```

##### 2. CreateDonationAsync
Creates a new donation with validation.

```csharp
public async Task<DonationDto> CreateDonationAsync(CreateDonationDto dto)
{
    // Validate sponsorship exists
    var sponsorship = await _context.Sponsorships.FindAsync(dto.SponsorshipId);
    if (sponsorship == null)
        throw new ArgumentException("Sponsorship not found");

    var donation = new Donation
    {
        Amount = dto.Amount,
        PaymentMethod = dto.PaymentMethod,
        DonationType = dto.DonationType,
        SponsorshipId = dto.SponsorshipId,
        DonorId = dto.DonorId,
        IsAnonymous = dto.IsAnonymous,
        ReceiveUpdates = dto.ReceiveUpdates,
        Notes = dto.Notes,
        Message = dto.Message,
        Status = "Pending",
        DonationDate = DateTime.UtcNow,
        DateDonated = DateTime.UtcNow
    };

    _context.Donations.Add(donation);
    await _context.SaveChangesAsync();

    // Note: Sponsorship amount update happens when status becomes "Completed"
    // This is handled in the update method

    return MapToDto(donation);
}
```

##### 3. UpdateDonationStatusAsync
Updates donation status and triggers related business logic.

```csharp
public async Task<DonationDto?> UpdateDonationStatusAsync(int id, UpdateDonationStatusDto dto)
{
    var donation = await _context.Donations
        .Include(d => d.Sponsorship)
        .Include(d => d.Donor)
        .FirstOrDefaultAsync(d => d.DonationId == id);

    if (donation == null) return null;

    // Check if status is changing to Completed for the first time
    bool justCompleted = donation.Status != "Completed" && dto.Status == "Completed";

    donation.Status = dto.Status;
    if (!string.IsNullOrEmpty(dto.TransactionId))
        donation.TransactionId = dto.TransactionId;

    if (justCompleted)
    {
        donation.ProcessedDate = DateTime.UtcNow;

        // Update sponsorship raised amount
        if (donation.Sponsorship != null)
        {
            donation.Sponsorship.AmountRaised += donation.Amount;
            // Check if sponsorship goal is reached
            if (donation.Sponsorship.AmountRaised >= donation.Sponsorship.GoalAmount)
            {
                // Update sponsorship status if needed
            }
        }

        // Update donor's total donated amount
        if (donation.Donor != null)
        {
            donation.Donor.TotalDonated += donation.Amount;
        }
    }

    await _context.SaveChangesAsync();
    return MapToDto(donation);
}
```

##### 4. GetDonationStatsAsync
Generates comprehensive donation statistics.

```csharp
public async Task<DonationStatsDto> GetDonationStatsAsync()
{
    var stats = new DonationStatsDto
    {
        TotalDonations = await _context.Donations.CountAsync(),
        TotalAmountRaised = await _context.Donations
            .Where(d => d.Status == "Completed")
            .SumAsync(d => d.Amount),
        CompletedDonationsCount = await _context.Donations
            .CountAsync(d => d.Status == "Completed"),
        PendingDonationsCount = await _context.Donations
            .CountAsync(d => d.Status == "Pending"),
        AverageDonationAmount = await _context.Donations
            .Where(d => d.Status == "Completed")
            .AverageAsync(d => (decimal?)d.Amount) ?? 0,
        DonationsByMethod = await _context.Donations
            .GroupBy(d => d.PaymentMethod)
            .Select(g => new { Method = g.Key, Total = g.Sum(d => d.Amount) })
            .ToDictionaryAsync(x => x.Method, x => x.Total)
    };

    return stats;
}
```

#### Helper Methods:

##### MapToDto
Maps a Donation entity to a DonationDto.

```csharp
private static DonationDto MapToDto(Donation entity)
{
    return new DonationDto
    {
        DonationId = entity.DonationId,
        Amount = entity.Amount,
        DonorName = entity.DonorName, // Computed property from entity
        DonorEmail = entity.Donor?.User?.Email,
        DonorId = entity.DonorId,
        SponsorshipId = entity.SponsorshipId,
        SponsorshipTitle = entity.Sponsorship?.GoalDescription ?? "Unknown",
        DonationDate = entity.DonationDate,
        PaymentMethod = entity.PaymentMethod,
        Status = entity.Status,
        DonationType = entity.DonationType,
        IsAnonymous = entity.IsAnonymous,
        Message = entity.Message,
        TransactionId = entity.TransactionId
    };
}
```

---

## Database Schema

### Donations Table

```sql
CREATE TABLE Donations (
    DonationId INT IDENTITY(1,1) PRIMARY KEY,
    Amount DECIMAL(18,2) NOT NULL CHECK (Amount > 0),
    DonationDate DATETIME NOT NULL DEFAULT GETUTCDATE(),
    PaymentMethod NVARCHAR(50) NOT NULL,
    Status NVARCHAR(20) NOT NULL,
    TransactionId NVARCHAR(100) NULL,
    Notes NVARCHAR(500) NULL,
    DonationType NVARCHAR(50) NOT NULL,
    IsAnonymous BIT NOT NULL DEFAULT 0,
    ReceiveUpdates BIT NOT NULL DEFAULT 1,
    SponsorshipId INT NOT NULL,
    DonorId INT NULL,
    DateDonated DATETIME NOT NULL DEFAULT GETUTCDATE(),
    ProcessedDate DATETIME NULL,
    Message NVARCHAR(500) NULL,
    
    -- Foreign Keys
    CONSTRAINT FK_Donations_Sponsorships FOREIGN KEY (SponsorshipId) 
        REFERENCES Sponsorships(SponsorshipId),
    CONSTRAINT FK_Donations_Donors FOREIGN KEY (DonorId) 
        REFERENCES Donors(DonorId),
    
    -- Indexes
    INDEX IX_Donations_SponsorshipId (SponsorshipId),
    INDEX IX_Donations_DonorId (DonorId),
    INDEX IX_Donations_Status (Status),
    INDEX IX_Donations_DonationDate (DonationDate DESC)
);
```

### Indexes for Performance:
1. **IX_Donations_SponsorshipId**: For filtering donations by sponsorship
2. **IX_Donations_DonorId**: For retrieving donor's donation history
3. **IX_Donations_Status**: For filtering by status
4. **IX_Donations_DonationDate**: For date-based queries and sorting

---

## Validation Rules

### Amount Validation
```csharp
[Range(0.01, double.MaxValue, ErrorMessage = "Amount must be greater than 0")]
public decimal Amount { get; set; }
```

### Payment Method Validation
```csharp
[RegularExpression("^(CreditCard|BankTransfer|Cash|MobilePayment|Other)$", 
    ErrorMessage = "Invalid payment method")]
public string PaymentMethod { get; set; } = "CreditCard";
```

### Donation Type Validation
```csharp
[RegularExpression("^(OneTime|Monthly|Quarterly|Annual)$")]
public string DonationType { get; set; } = "OneTime";
```

### Status Validation
```csharp
[RegularExpression("^(Pending|Completed|Failed|Refunded)$", 
    ErrorMessage = "Invalid status")]
public string Status { get; set; } = "Pending";
```

### String Length Validations:
- `PaymentMethod`: Max 50 characters
- `Status`: Max 20 characters
- `TransactionId`: Max 100 characters
- `Notes`: Max 500 characters
- `DonationType`: Max 50 characters
- `Message`: Max 500 characters

---

## Usage Examples

### Complete Donation Flow

#### 1. Creating a Donation (Anonymous Donor)
```csharp
// Example in a client application
public async Task<DonationDto> MakeDonationAsync(CreateDonationDto donation)
{
    var response = await _httpClient.PostAsJsonAsync("/api/donations", donation);
    
    if (response.IsSuccessStatusCode)
    {
        var result = await response.Content.ReadFromJsonAsync<ApiResponse<DonationDto>>();
        return result.Data;
    }
    
    throw new Exception("Failed to create donation");
}

// Usage
var donation = new CreateDonationDto
{
    Amount = 100.00m,
    PaymentMethod = "CreditCard",
    DonationType = "OneTime",
    SponsorshipId = 5,
    IsAnonymous = true,
    ReceiveUpdates = false,
    Message = "For the children"
};

var createdDonation = await MakeDonationAsync(donation);
```

#### 2. Admin Processing a Donation
```csharp
public async Task<DonationDto> ProcessDonationAsync(int donationId, string transactionId)
{
    var updateDto = new UpdateDonationStatusDto
    {
        Status = "Completed",
        TransactionId = transactionId
    };
    
    var response = await _httpClient.PatchAsJsonAsync(
        $"/api/donations/{donationId}/status", 
        updateDto);
    
    if (response.IsSuccessStatusCode)
    {
        var result = await response.Content.ReadFromJsonAsync<ApiResponse<DonationDto>>();
        return result.Data;
    }
    
    throw new Exception("Failed to update donation status");
}
```

#### 3. Generating a Donation Report
```csharp
public async Task GenerateDonationReportAsync(DateTime fromDate, DateTime toDate)
{
    var filter = new DonationFilterDto
    {
        FromDate = fromDate,
        ToDate = toDate,
        Status = "Completed",
        SortBy = "date",
        SortDesc = true,
        PageSize = 1000 // Get all donations in the period
    };
    
    var donations = await _donationService.GetDonationsAsync(filter);
    
    // Generate report logic here
    Console.WriteLine($"Total donations: {donations.TotalCount}");
    Console.WriteLine($"Total amount: {donations.Items.Sum(d => d.Amount):C}");
}
```

### Integration with Payment Gateway

```csharp
public class PaymentService
{
    private readonly IDonationService _donationService;
    
    public async Task ProcessPaymentAsync(int donationId, PaymentInfo paymentInfo)
    {
        // 1. Process payment with external gateway
        var paymentResult = await _paymentGateway.ProcessPaymentAsync(paymentInfo);
        
        if (paymentResult.Success)
        {
            // 2. Update donation status
            await _donationService.UpdateDonationStatusAsync(
                donationId, 
                new UpdateDonationStatusDto
                {
                    Status = "Completed",
                    TransactionId = paymentResult.TransactionId
                });
            
            // 3. Send confirmation email
            await SendDonationConfirmationAsync(donationId);
        }
        else
        {
            // Update as failed
            await _donationService.UpdateDonationStatusAsync(
                donationId, 
                new UpdateDonationStatusDto
                {
                    Status = "Failed"
                });
        }
    }
}
```

---

## Security Considerations

### 1. Authorization Levels
- **Anonymous Users**: Can create donations (configurable)
- **Authenticated Donors**: Can view their own donation history
- **Managers/Admins**: Can view all donations, update statuses, view statistics

### 2. Data Protection
```csharp
// In DonationsController
[HttpGet("{id}")]
public async Task<ActionResult<ApiResponse<DonationDto>>> GetDonation(int id)
{
    var donation = await _donationService.GetDonationByIdAsync(id);
    if (donation == null)
        return NotFound(new ApiResponse<object> { Success = false, Message = "Donation not found" });

    // Additional authorization check for donor privacy
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    var userRole = User.FindFirst(ClaimTypes.Role)?.Value;
    
    if (userRole != "Admin" && userRole != "Manager" && donation.DonorId?.ToString() != userId)
        return Forbid();
    
    return Ok(new ApiResponse<DonationDto> { Success = true, Data = donation });
}
```

### 3. Input Validation
- All DTOs have data annotations for validation
- Regular expressions restrict input to allowed values
- Range validation prevents invalid amounts

### 4. SQL Injection Prevention
- Uses Entity Framework with parameterized queries
- No raw SQL queries in the service layer

### 5. Data Sanitization
```csharp
// Example of sanitizing user input
public string SanitizeDonationMessage(string message)
{
    if (string.IsNullOrEmpty(message))
        return message;
    
    // Remove potential HTML/script tags
    return System.Net.WebUtility.HtmlEncode(message);
}
```

---

## Error Handling

### Standard Error Response Format
```json
{
    "success": false,
    "message": "Error message here",
    "data": null,
    "errors": [
        {
            "field": "propertyName",
            "message": "Validation error message"
        }
    ]
}
```

### Custom Exception Handling
```csharp
// In DonationsController
[HttpPost]
[AllowAnonymous]
public async Task<ActionResult<ApiResponse<DonationDto>>> CreateDonation(CreateDonationDto dto)
{
    try
    {
        var donation = await _donationService.CreateDonationAsync(dto);
        return CreatedAtAction(nameof(GetDonation), new { id = donation.DonationId },
            new ApiResponse<DonationDto> { 
                Success = true, 
                Message = "Donation created successfully", 
                Data = donation 
            });
    }
    catch (ArgumentException ex)
    {
        // Business logic validation errors
        return BadRequest(new ApiResponse<object> { 
            Success = false, 
            Message = ex.Message 
        });
    }
    catch (Exception ex)
    {
        // System errors
        _logger.LogError(ex, "Error creating donation");
        return StatusCode(500, new ApiResponse<object> { 
            Success = false, 
            Message = "Internal server error" 
        });
    }
}
```

### Common Error Scenarios:
1. **400 Bad Request**: Invalid input data
2. **404 Not Found**: Donation doesn't exist
3. **403 Forbidden**: Insufficient permissions
4. **409 Conflict**: Business rule violation (e.g., sponsorship not found)
5. **500 Internal Server Error**: Unexpected system error

---

## Testing Guidelines

### Unit Tests

#### 1. Service Layer Tests
```csharp
[TestFixture]
public class DonationServiceTests
{
    private Mock<ApplicationDbContext> _mockContext;
    private DonationService _service;
    
    [SetUp]
    public void Setup()
    {
        _mockContext = new Mock<ApplicationDbContext>();
        _service = new DonationService(_mockContext.Object);
    }
    
    [Test]
    public async Task CreateDonationAsync_ValidData_ReturnsDonationDto()
    {
        // Arrange
        var sponsorship = new Sponsorship { SponsorshipId = 1 };
        var createDto = new CreateDonationDto
        {
            Amount = 100.00m,
            PaymentMethod = "CreditCard",
            SponsorshipId = 1
        };
        
        // Setup mock
        _mockContext.Setup(c => c.Sponsorships.FindAsync(1))
            .ReturnsAsync(sponsorship);
        
        // Act
        var result = await _service.CreateDonationAsync(createDto);
        
        // Assert
        Assert.NotNull(result);
        Assert.AreEqual(100.00m, result.Amount);
        Assert.AreEqual("Pending", result.Status);
    }
    
    [Test]
    public void CreateDonationAsync_InvalidSponsorship_ThrowsArgumentException()
    {
        // Arrange
        var createDto = new CreateDonationDto { SponsorshipId = 999 };
        
        // Setup mock to return null
        _mockContext.Setup(c => c.Sponsorships.FindAsync(999))
            .ReturnsAsync((Sponsorship)null);
        
        // Act & Assert
        Assert.ThrowsAsync<ArgumentException>(() => 
            _service.CreateDonationAsync(createDto));
    }
}
```

#### 2. Controller Tests
```csharp
[TestFixture]
public class DonationsControllerTests
{
    private Mock<IDonationService> _mockService;
    private DonationsController _controller;
    
    [SetUp]
    public void Setup()
    {
        _mockService = new Mock<IDonationService>();
        _controller = new DonationsController(_mockService.Object, Mock.Of<ILogger<DonationsController>>());
    }
    
    [Test]
    public async Task GetDonation_ValidId_ReturnsOk()
    {
        // Arrange
        var donationDto = new DonationDto { DonationId = 1, Amount = 100.00m };
        _mockService.Setup(s => s.GetDonationByIdAsync(1))
            .ReturnsAsync(donationDto);
        
        // Act
        var result = await _controller.GetDonation(1);
        
        // Assert
        Assert.IsInstanceOf<OkObjectResult>(result.Result);
        var okResult = result.Result as OkObjectResult;
        Assert.IsNotNull(okResult);
    }
}
```

### Integration Tests

```csharp
[TestFixture]
public class DonationsIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    
    [Test]
    public async Task PostDonation_ValidData_ReturnsCreated()
    {
        // Arrange
        var client = _factory.CreateClient();
        var donation = new CreateDonationDto
        {
            Amount = 150.00m,
            PaymentMethod = "BankTransfer",
            SponsorshipId = 1
        };
        
        // Act
        var response = await client.PostAsJsonAsync("/api/donations", donation);
        
        // Assert
        response.EnsureSuccessStatusCode();
        Assert.AreEqual(HttpStatusCode.Created, response.StatusCode);
    }
}
```

### Performance Tests

```csharp
[TestFixture]
public class DonationPerformanceTests
{
    [Test]
    public async Task GetDonationsAsync_LargeDataset_PerformsWell()
    {
        // Arrange - create 10,000 donations in test database
        var filter = new DonationFilterDto
        {
            PageSize = 100,
            SortDesc = true
        };
        
        // Act
        var stopwatch = Stopwatch.StartNew();
        var result = await _service.GetDonationsAsync(filter);
        stopwatch.Stop();
        
        // Assert
        Assert.Less(stopwatch.ElapsedMilliseconds, 500); // Should complete in under 500ms
        Assert.AreEqual(100, result.Items.Count);
    }
}
```

---

## Deployment Notes

### Configuration Settings
```json
{
  "DonationSettings": {
    "DefaultCurrency": "USD",
    "MinimumDonationAmount": 1.00,
    "MaximumDonationAmount": 100000.00,
    "AnonymousDonationAllowed": true,
    "RequireDonorVerification": false,
    "AutoConfirmDonations": false,
    "DefaultPaymentMethods": [
      "CreditCard",
      "BankTransfer",
      "MobilePayment"
    ],
    "TaxDeductibleEnabled": true,
    "ReceiptAutoGeneration": true,
    "ReceiptValidityDays": 365
  },
  "PaymentGateway": {
    "Provider": "Stripe",
    "ApiKey": "${PAYMENT_API_KEY}",
    "WebhookSecret": "${WEBHOOK_SECRET}",
    "SuccessUrl": "https://example.com/donation/success",
    "CancelUrl": "https://example.com/donation/cancel"
  }
}
```

### Database Migration Script
```sql
-- Add new column for tax receipt number
ALTER TABLE Donations 
ADD TaxReceiptNumber NVARCHAR(50) NULL;

-- Create index for faster receipt lookup
CREATE INDEX IX_Donations_TaxReceiptNumber 
ON Donations(TaxReceiptNumber);

-- Add audit trail table
CREATE TABLE DonationAuditTrail (
    AuditId INT IDENTITY(1,1) PRIMARY KEY,
    DonationId INT NOT NULL,
    Action NVARCHAR(50) NOT NULL,
    OldStatus NVARCHAR(20) NULL,
    NewStatus NVARCHAR(20) NULL,
    ChangedBy NVARCHAR(100) NOT NULL,
    ChangedAt DATETIME NOT NULL DEFAULT GETUTCDATE(),
    Notes NVARCHAR(500) NULL,
    
    CONSTRAINT FK_DonationAudit_Donations FOREIGN KEY (DonationId) 
        REFERENCES Donations(DonationId)
);
```

### Monitoring and Logging
```csharp
// Configure structured logging
builder.Services.AddLogging(logging =>
{
    logging.ClearProviders();
    logging.AddConsole();
    logging.AddApplicationInsights();
    
    // Log donation-specific events
    logging.AddFilter("HealthAidAPI.Services.DonationService", LogLevel.Information);
});

// Health checks
builder.Services.AddHealthChecks()
    .AddDbContextCheck<ApplicationDbContext>()
    .AddCheck<DonationServiceHealthCheck>("donation-service");
```

### Backup Strategy
```sql
-- Daily donation data backup
BACKUP DATABASE HealthAidDB 
TO DISK = 'D:\Backups\Donations\Donations_$(date).bak'
WITH COMPRESSION, CHECKSUM;

-- Monthly archiving of completed donations older than 2 years
INSERT INTO DonationsArchive
SELECT * FROM Donations 
WHERE Status = 'Completed' 
AND DonationDate < DATEADD(YEAR, -2, GETDATE());

DELETE FROM Donations 
WHERE Status = 'Completed' 
AND DonationDate < DATEADD(YEAR, -2, GETDATE());
```

### Scaling Considerations

#### 1. Database Indexing Strategy
```sql
-- Composite index for common query patterns
CREATE INDEX IX_Donations_Status_Date 
ON Donations(Status, DonationDate DESC)
INCLUDE (Amount, PaymentMethod, SponsorshipId);

-- Index for donor-based queries
CREATE INDEX IX_Donations_Donor_Status 
ON Donations(DonorId, Status)
WHERE DonorId IS NOT NULL;
```

#### 2. Caching Strategy
```csharp
// In Startup.cs or Program.cs
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
});

// Cache donation statistics for 5 minutes
services.AddScoped<IDonationService>(provider =>
{
    var context = provider.GetRequiredService<ApplicationDbContext>();
    var cache = provider.GetRequiredService<IDistributedCache>();
    return new CachedDonationService(
        new DonationService(context), 
        cache, 
        TimeSpan.FromMinutes(5));
});
```

#### 3. Rate Limiting
```csharp
// Configure rate limiting for donation endpoints
builder.Services.AddRateLimiter(options =>
{
    options.AddPolicy("DonationCreation", context =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: context.User.Identity?.Name ?? context.Connection.RemoteIpAddress?.ToString(),
            factory: _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 10, // 10 donations per hour
                Window = TimeSpan.FromHours(1),
                QueueProcessingOrder = QueueProcessingOrder.OldestFirst
            }));
});

// Apply to controller
[ApiController]
[Route("api/[controller]")]
[EnableRateLimiting("DonationCreation")]
public class DonationsController : ControllerBase
{
    // Controller actions
}
```

---

## Conclusion

The Donations module provides a robust, secure, and scalable solution for managing donations in a healthcare sponsorship system. Key features include:

1. **Comprehensive Functionality**: Full CRUD operations with advanced filtering
2. **Flexible Configuration**: Support for various donation types and payment methods
3. **Strong Security**: Role-based authorization and input validation
4. **Performance Optimized**: Efficient database queries with proper indexing
5. **Scalable Architecture**: Designed to handle high volumes of donations
6. **Extensive Reporting**: Detailed statistics and analytics capabilities

The system is production-ready and can be extended with additional features such as:
- Recurring donation management
- Email/SMS notifications
- Tax receipt generation
- Multi-currency support
- Integration with popular payment gateways
- Advanced donor analytics

