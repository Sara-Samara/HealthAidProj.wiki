# HealthAidAPI - Donors Management Module Documentation

## Overview

The Donors Management module is a comprehensive system for managing individual and organizational donors within the HealthAidAPI ecosystem. This module provides full CRUD operations for donor profiles, tracks donation history, and supports donor recognition through leaderboards and analytics. The system integrates seamlessly with the Users and Donations modules to provide a complete donor management solution.

### Key Features
- **Complete Donor Profile Management**: Create, read, update, and delete donor profiles
- **User Integration**: Links donors to existing user accounts
- **Donation Tracking**: Automatic tracking of total donations and donation counts
- **Advanced Filtering & Sorting**: Search donors by name, organization, or donation amounts
- **Top Donors Leaderboard**: Publicly accessible donor recognition
- **Role-Based Access Control**: Different permissions for donors, managers, and admins
- **Pagination Support**: Efficient handling of large donor datasets
- **Audit Trail**: Track donor activities and changes

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Data Models](#data-models)
   - [Donor Entity](#donor-entity)
3. [Data Transfer Objects (DTOs)](#data-transfer-objects-dtos)
   - [CreateDonorDto](#createdonordto)
   - [DonorDto](#donordto)
   - [DonorFilterDto](#donorfilterdto)
   - [UpdateDonorDto](#updatedonordto)
4. [API Endpoints](#api-endpoints)
   - [GET /api/donors](#get-apidonors)
   - [GET /api/donors/{id}](#get-apidonorsid)
   - [GET /api/donors/top](#get-apidonorstop)
   - [POST /api/donors](#post-apidonors)
   - [PUT /api/donors/{id}](#put-apidonorsid)
   - [DELETE /api/donors/{id}](#delete-apidonorsid)
5. [Business Logic Layer](#business-logic-layer)
   - [IDonorService Interface](#idonorservice-interface)
   - [DonorService Implementation](#donorservice-implementation)
6. [Database Schema](#database-schema)
7. [Validation Rules](#validation-rules)
8. [Authorization & Security](#authorization--security)
9. [Error Handling](#error-handling)
10. [Performance Considerations](#performance-considerations)
11. [Testing Guidelines](#testing-guidelines)
12. [Integration Patterns](#integration-patterns)
13. [Deployment Configuration](#deployment-configuration)
14. [Monitoring & Analytics](#monitoring--analytics)
15. [Future Enhancements](#future-enhancements)

---

## Architecture Overview

The Donors module follows a layered architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
│                    ┌─────────────────┐                       │
│                    │ DonorsController│                       │
│                    │   (API Layer)   │                       │
│                    └─────────────────┘                       │
│                             │                                 │
└─────────────────────────────┼─────────────────────────────────┘
                              │
┌─────────────────────────────┼─────────────────────────────────┐
│                    Business Logic Layer                       │
│                    ┌─────────────────┐                       │
│                    │   DonorService  │                       │
│                    │  (Business      │                       │
│                    │    Logic)       │                       │
│                    └─────────────────┘                       │
│                             │                                 │
└─────────────────────────────┼─────────────────────────────────┘
                              │
┌─────────────────────────────┼─────────────────────────────────┐
│                     Data Access Layer                         │
│                    ┌─────────────────┐                       │
│                    │ ApplicationDB   │                       │
│                    │   Context       │                       │
│                    │ (Entity Framework)│                     │
│                    └─────────────────┘                       │
│                             │                                 │
└─────────────────────────────┼─────────────────────────────────┘
                              │
┌─────────────────────────────┼─────────────────────────────────┐
│                      Database Layer                           │
│                    ┌─────────────────┐                       │
│                    │  SQL Server     │                       │
│                    │     (Donors,    │                       │
│                    │   Users,        │                       │
│                    │  Donations)     │                       │
│                    └─────────────────┘                       │
└───────────────────────────────────────────────────────────────┘
```

### Key Components:
1. **DonorsController**: Handles HTTP requests and responses
2. **IDonorService Interface**: Defines business operations contract
3. **DonorService Implementation**: Contains business logic and data access
4. **ApplicationDbContext**: Entity Framework database context
5. **DTOs**: Data transfer objects for API communication
6. **Models**: Entity classes representing database tables

---

## Data Models

### Donor Entity

The `Donor` entity represents a donor profile in the system, linking user accounts with donation activities.

```csharp
using System.ComponentModel.DataAnnotations;

namespace HealthAidAPI.Models
{
    public class Donor
    {
        [Key]
        public int DonorId { get; set; }

        [Required]
        [StringLength(100, MinimumLength = 2)]
        public string Organization { get; set; } = string.Empty;

        [Range(0, double.MaxValue)]
        public decimal TotalDonated { get; set; }

        [ForeignKey("User")]
        public int? UserId { get; set; }

        // Navigation Properties
        public virtual User? User { get; set; }
        public virtual ICollection<Donation> Donations { get; set; } = new List<Donation>();
    }
}
```

#### Entity Properties Explained:

| Property | Type | Description | Constraints | Database Mapping |
|----------|------|-------------|-------------|------------------|
| `DonorId` | `int` | Primary key, auto-incremented | Required, Unique | `INT IDENTITY(1,1) PRIMARY KEY` |
| `Organization` | `string` | Donor organization or name | Required, Length: 2-100 | `NVARCHAR(100) NOT NULL` |
| `TotalDonated` | `decimal` | Cumulative donation amount | ≥ 0 | `DECIMAL(18,2) DEFAULT 0` |
| `UserId` | `int?` | Reference to User entity | Optional, Foreign Key | `INT NULL FOREIGN KEY REFERENCES Users(Id)` |
| `User` | `User` | Navigation to User entity | Optional | N/A |
| `Donations` | `ICollection<Donation>` | Donations made by donor | Collection | N/A |

#### Relationships:
1. **One-to-One with User**: Each donor can be linked to one user account (optional)
2. **One-to-Many with Donations**: Each donor can have multiple donations

#### Computed Properties (Business Logic):
```csharp
public class Donor
{
    // ... existing properties
    
    // Computed property for donor name
    public string DisplayName => 
        User != null ? $"{User.FirstName} {User.LastName}" : 
        !string.IsNullOrEmpty(Organization) ? Organization : "Anonymous Donor";
    
    // Computed property for donation frequency
    public decimal AverageDonation => 
        Donations?.Any() == true ? TotalDonated / Donations.Count : 0;
    
    // Computed property for donor tier
    public string DonorTier =>
        TotalDonated >= 10000 ? "Platinum" :
        TotalDonated >= 5000 ? "Gold" :
        TotalDonated >= 1000 ? "Silver" :
        TotalDonated >= 100 ? "Bronze" : "Supporter";
}
```

---

## Data Transfer Objects (DTOs)

### CreateDonorDto
Used for creating new donor profiles through the API.

```csharp
using System.ComponentModel.DataAnnotations;

namespace HealthAidAPI.DTOs.Donors
{
    public class CreateDonorDto
    {
        [Required(ErrorMessage = "Organization or Donor Name is required")]
        [StringLength(100, MinimumLength = 2, 
            ErrorMessage = "Organization name must be between 2 and 100 characters")]
        public string Organization { get; set; } = string.Empty;

        [Required(ErrorMessage = "User ID is required")]
        [Range(1, int.MaxValue, ErrorMessage = "Valid User ID is required")]
        public int UserId { get; set; }
    }
}
```

### DonorDto
Used for returning donor data from the API, includes computed properties.

```csharp
namespace HealthAidAPI.DTOs.Donors
{
    public class DonorDto
    {
        public int DonorId { get; set; }
        public string Organization { get; set; } = string.Empty;
        public decimal TotalDonated { get; set; }
        public int? UserId { get; set; }
        public string DonorName { get; set; } = string.Empty; // Computed from User table
        public string Email { get; set; } = string.Empty;
        public int DonationCount { get; set; }
        public DateTime JoinedAt { get; set; }
        
        // Additional computed properties for display
        public string DonorTier { get; set; } = string.Empty;
        public decimal AverageDonation { get; set; }
        public DateTime? LastDonationDate { get; set; }
    }
}
```

### DonorFilterDto
Used for filtering donors in search operations with pagination and sorting.

```csharp
namespace HealthAidAPI.DTOs.Donors
{
    public class DonorFilterDto
    {
        public string? Search { get; set; } // Search by name or organization
        
        [Range(0, double.MaxValue)]
        public decimal? MinTotalDonated { get; set; }
        
        [Range(0, double.MaxValue)]
        public decimal? MaxTotalDonated { get; set; }
        
        // Pagination
        [Range(1, int.MaxValue)]
        public int Page { get; set; } = 1;
        
        [Range(1, 100)]
        public int PageSize { get; set; } = 10;
        
        // Sorting
        public string? SortBy { get; set; } // "total", "organization", "name", "date"
        public bool SortDesc { get; set; } = false;
        
        // Additional filters
        public string? DonorTier { get; set; }
        public DateTime? JoinedAfter { get; set; }
        public DateTime? JoinedBefore { get; set; }
        public int? MinDonationCount { get; set; }
    }
}
```

### UpdateDonorDto
Used for updating donor profile information.

```csharp
using System.ComponentModel.DataAnnotations;

namespace HealthAidAPI.DTOs.Donors
{
    public class UpdateDonorDto
    {
        [StringLength(100, MinimumLength = 2, 
            ErrorMessage = "Organization name must be between 2 and 100 characters")]
        public string? Organization { get; set; }
        
        // Additional update-able fields
        public bool? ReceiveNewsletter { get; set; }
        public string? PhoneNumber { get; set; }
        public string? Address { get; set; }
        public string? TaxId { get; set; } // For tax-deductible donations
    }
}
```

---

## API Endpoints

### GET /api/donors
Retrieves a paginated list of donors with advanced filtering and sorting capabilities.

**Authorization**: Admin, Manager only

**Parameters**: `DonorFilterDto` as query parameters

**Response**: `ApiResponse<PagedResult<DonorDto>>`

**Example Request**:
```http
GET /api/donors?search=health&minTotalDonated=1000&sortBy=total&sortDesc=true&page=1&pageSize=20
```

**Example Response**:
```json
{
    "success": true,
    "message": "Donors retrieved successfully",
    "data": {
        "items": [
            {
                "donorId": 101,
                "organization": "HealthCorp Foundation",
                "totalDonated": 25000.00,
                "userId": 45,
                "donorName": "John Smith",
                "email": "john.smith@healthcorp.com",
                "donationCount": 15,
                "joinedAt": "2023-01-15T10:30:00Z",
                "donorTier": "Platinum",
                "averageDonation": 1666.67,
                "lastDonationDate": "2024-01-20T14:30:00Z"
            },
            {
                "donorId": 102,
                "organization": "Medical Aid International",
                "totalDonated": 12000.00,
                "userId": 67,
                "donorName": "Sarah Johnson",
                "email": "sarah@medicalaid.org",
                "donationCount": 8,
                "joinedAt": "2023-03-20T09:15:00Z",
                "donorTier": "Gold",
                "averageDonation": 1500.00,
                "lastDonationDate": "2024-01-15T11:20:00Z"
            }
        ],
        "totalCount": 125,
        "page": 1,
        "pageSize": 20,
        "totalPages": 7
    }
}
```

### GET /api/donors/{id}
Retrieves a specific donor by their ID.

**Authorization**: Authenticated users (donors can view their own profile)

**Response**: `ApiResponse<DonorDto>`

**Example Request**:
```http
GET /api/donors/101
Authorization: Bearer {jwt_token}
```

**Example Response**:
```json
{
    "success": true,
    "data": {
        "donorId": 101,
        "organization": "HealthCorp Foundation",
        "totalDonated": 25000.00,
        "userId": 45,
        "donorName": "John Smith",
        "email": "john.smith@healthcorp.com",
        "donationCount": 15,
        "joinedAt": "2023-01-15T10:30:00Z",
        "donorTier": "Platinum",
        "averageDonation": 1666.67,
        "lastDonationDate": "2024-01-20T14:30:00Z",
        "donationHistory": [
            {
                "donationId": 5001,
                "amount": 2000.00,
                "date": "2024-01-20T14:30:00Z",
                "status": "Completed",
                "sponsorshipTitle": "Pediatric Ward Equipment"
            }
            // ... more donations
        ]
    }
}
```

### GET /api/donors/top
Retrieves the top donors by total donation amount (publicly accessible).

**Authorization**: AllowAnonymous (public endpoint)

**Parameters**: `count` (default: 5, max: 100)

**Response**: `ApiResponse<List<DonorDto>>`

**Example Request**:
```http
GET /api/donors/top?count=10
```

**Example Response**:
```json
{
    "success": true,
    "data": [
        {
            "donorId": 101,
            "organization": "HealthCorp Foundation",
            "totalDonated": 25000.00,
            "donorName": "John Smith",
            "donationCount": 15,
            "donorTier": "Platinum",
            "rank": 1
        },
        {
            "donorId": 102,
            "organization": "Medical Aid International",
            "totalDonated": 12000.00,
            "donorName": "Sarah Johnson",
            "donationCount": 8,
            "donorTier": "Gold",
            "rank": 2
        }
        // ... more top donors
    ]
}
```

### POST /api/donors
Creates a new donor profile.

**Authorization**: Admin, Donor (for self-registration)

**Request Body**: `CreateDonorDto`

**Response**: `ApiResponse<DonorDto>` (201 Created)

**Example Request**:
```http
POST /api/donors
Authorization: Bearer {jwt_token}
Content-Type: application/json

{
    "organization": "Smith Family Foundation",
    "userId": 78
}
```

**Example Response**:
```json
{
    "success": true,
    "message": "Donor profile created",
    "data": {
        "donorId": 156,
        "organization": "Smith Family Foundation",
        "totalDonated": 0.00,
        "userId": 78,
        "donorName": "Robert Smith",
        "email": "robert@smithfamily.org",
        "donationCount": 0,
        "joinedAt": "2024-01-25T09:00:00Z",
        "donorTier": "Supporter"
    }
}
```

### PUT /api/donors/{id}
Updates an existing donor profile.

**Authorization**: Admin, Donor (can update own profile)

**Request Body**: `UpdateDonorDto`

**Response**: `ApiResponse<DonorDto>`

**Example Request**:
```http
PUT /api/donors/101
Authorization: Bearer {jwt_token}
Content-Type: application/json

{
    "organization": "HealthCorp Global Foundation",
    "receiveNewsletter": true,
    "phoneNumber": "+1-555-0123"
}
```

### DELETE /api/donors/{id}
Deletes a donor profile (soft or hard delete based on configuration).

**Authorization**: Admin only

**Response**: `ApiResponse<object>`

**Example Request**:
```http
DELETE /api/donors/101
Authorization: Bearer {admin_token}
```

---

## Business Logic Layer

### IDonorService Interface

Defines the contract for all donor-related business operations.

```csharp
using HealthAidAPI.DTOs;
using HealthAidAPI.DTOs.Donors;
using HealthAidAPI.Helpers;

namespace HealthAidAPI.Services.Interfaces
{
    public interface IDonorService
    {
        // Core CRUD Operations
        Task<PagedResult<DonorDto>> GetDonorsAsync(DonorFilterDto filter);
        Task<DonorDto?> GetDonorByIdAsync(int id);
        Task<DonorDto?> GetDonorByUserIdAsync(int userId);
        Task<DonorDto> CreateDonorAsync(CreateDonorDto dto);
        Task<DonorDto?> UpdateDonorAsync(int id, UpdateDonorDto dto);
        Task<bool> DeleteDonorAsync(int id);
        
        // Query Operations
        Task<List<DonorDto>> GetTopDonorsAsync(int count = 5);
        Task<List<DonorDto>> GetDonorsByTierAsync(string tier);
        Task<DonorStatsDto> GetDonorStatsAsync();
        
        // Business Operations
        Task<DonorDto> RegisterDonorAsync(int userId, string organization);
        Task UpdateDonorTotalAsync(int donorId, decimal donationAmount);
        Task<bool> IsEligibleForTaxReceiptAsync(int donorId);
        
        // Validation Operations
        Task<bool> UserHasDonorProfileAsync(int userId);
        Task<bool> IsDonorActiveAsync(int donorId);
    }
}
```

### DonorService Implementation

The main service class implementing donor business logic.

```csharp
using HealthAidAPI.Data;
using HealthAidAPI.DTOs.Donors;
using HealthAidAPI.Helpers;
using HealthAidAPI.Models;
using HealthAidAPI.Services.Interfaces;
using Microsoft.EntityFrameworkCore;

namespace HealthAidAPI.Services.Implementations
{
    public class DonorService : IDonorService
    {
        private readonly ApplicationDbContext _context;
        private readonly ILogger<DonorService> _logger;
        
        public DonorService(ApplicationDbContext context, ILogger<DonorService> logger)
        {
            _context = context;
            _logger = logger;
        }
        
        public async Task<PagedResult<DonorDto>> GetDonorsAsync(DonorFilterDto filter)
        {
            try
            {
                // Build query with includes
                var query = _context.Donors
                    .Include(d => d.User)
                    .Include(d => d.Donations)
                    .AsQueryable();
                
                // Apply filters
                query = ApplyFilters(query, filter);
                
                // Apply sorting
                query = ApplySorting(query, filter);
                
                // Get total count before pagination
                var totalCount = await query.CountAsync();
                
                // Apply pagination
                var donors = await query
                    .Skip((filter.Page - 1) * filter.PageSize)
                    .Take(filter.PageSize)
                    .Select(d => MapToDto(d))
                    .ToListAsync();
                
                return new PagedResult<DonorDto>(donors, totalCount, filter.Page, filter.PageSize);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error retrieving donors with filter");
                throw;
            }
        }
        
        private IQueryable<Donor> ApplyFilters(IQueryable<Donor> query, DonorFilterDto filter)
        {
            // Search filter
            if (!string.IsNullOrWhiteSpace(filter.Search))
            {
                var search = filter.Search.ToLower();
                query = query.Where(d =>
                    d.Organization.ToLower().Contains(search) ||
                    (d.User != null && 
                     (d.User.FirstName.ToLower().Contains(search) || 
                      d.User.LastName.ToLower().Contains(search) ||
                      d.User.Email.ToLower().Contains(search)))
                );
            }
            
            // Total donated range filter
            if (filter.MinTotalDonated.HasValue)
                query = query.Where(d => d.TotalDonated >= filter.MinTotalDonated.Value);
            
            if (filter.MaxTotalDonated.HasValue)
                query = query.Where(d => d.TotalDonated <= filter.MaxTotalDonated.Value);
            
            // Additional filters
            if (!string.IsNullOrEmpty(filter.DonorTier))
                query = query.Where(d => CalculateDonorTier(d.TotalDonated) == filter.DonorTier);
            
            if (filter.JoinedAfter.HasValue && d.User != null)
                query = query.Where(d => d.User.CreatedAt >= filter.JoinedAfter.Value);
            
            if (filter.JoinedBefore.HasValue && d.User != null)
                query = query.Where(d => d.User.CreatedAt <= filter.JoinedBefore.Value);
            
            if (filter.MinDonationCount.HasValue)
                query = query.Where(d => d.Donations.Count >= filter.MinDonationCount.Value);
            
            return query;
        }
        
        private IQueryable<Donor> ApplySorting(IQueryable<Donor> query, DonorFilterDto filter)
        {
            return filter.SortBy?.ToLower() switch
            {
                "total" => filter.SortDesc ? 
                    query.OrderByDescending(d => d.TotalDonated) : 
                    query.OrderBy(d => d.TotalDonated),
                "organization" => filter.SortDesc ? 
                    query.OrderByDescending(d => d.Organization) : 
                    query.OrderBy(d => d.Organization),
                "name" when d.User != null => filter.SortDesc ? 
                    query.OrderByDescending(d => d.User.LastName).ThenByDescending(d => d.User.FirstName) : 
                    query.OrderBy(d => d.User.LastName).ThenBy(d => d.User.FirstName),
                "date" when d.User != null => filter.SortDesc ? 
                    query.OrderByDescending(d => d.User.CreatedAt) : 
                    query.OrderBy(d => d.User.CreatedAt),
                "count" => filter.SortDesc ? 
                    query.OrderByDescending(d => d.Donations.Count) : 
                    query.OrderBy(d => d.Donations.Count),
                _ => filter.SortDesc ? 
                    query.OrderByDescending(d => d.DonorId) : 
                    query.OrderBy(d => d.DonorId)
            };
        }
        
        public async Task<DonorDto?> GetDonorByIdAsync(int id)
        {
            var donor = await _context.Donors
                .Include(d => d.User)
                .Include(d => d.Donations)
                    .ThenInclude(don => don.Sponsorship)
                .FirstOrDefaultAsync(d => d.DonorId == id);
            
            if (donor == null)
            {
                _logger.LogWarning("Donor with ID {DonorId} not found", id);
                return null;
            }
            
            return MapToDto(donor);
        }
        
        public async Task<DonorDto?> GetDonorByUserIdAsync(int userId)
        {
            var donor = await _context.Donors
                .Include(d => d.User)
                .Include(d => d.Donations)
                .FirstOrDefaultAsync(d => d.UserId == userId);
            
            return donor == null ? null : MapToDto(donor);
        }
        
        public async Task<DonorDto> CreateDonorAsync(CreateDonorDto dto)
        {
            // Validate user exists
            var user = await _context.Users.FindAsync(dto.UserId);
            if (user == null)
            {
                _logger.LogWarning("User with ID {UserId} not found", dto.UserId);
                throw new ArgumentException($"User with ID {dto.UserId} not found");
            }
            
            // Check if user already has a donor profile
            var existingDonor = await _context.Donors
                .FirstOrDefaultAsync(d => d.UserId == dto.UserId);
            
            if (existingDonor != null)
            {
                _logger.LogWarning("User {UserId} already has donor profile {DonorId}", 
                    dto.UserId, existingDonor.DonorId);
                throw new InvalidOperationException(
                    "This user is already registered as a donor.");
            }
            
            // Create new donor
            var donor = new Donor
            {
                UserId = dto.UserId,
                Organization = dto.Organization.Trim(),
                TotalDonated = 0,
                // Set additional default values if needed
            };
            
            _context.Donors.Add(donor);
            await _context.SaveChangesAsync();
            
            _logger.LogInformation("Created new donor profile {DonorId} for user {UserId}", 
                donor.DonorId, donor.UserId);
            
            // Return enriched DTO
            return await GetDonorByIdAsync(donor.DonorId);
        }
        
        public async Task<DonorDto?> UpdateDonorAsync(int id, UpdateDonorDto dto)
        {
            var donor = await _context.Donors
                .Include(d => d.User)
                .FirstOrDefaultAsync(d => d.DonorId == id);
            
            if (donor == null)
            {
                _logger.LogWarning("Donor with ID {DonorId} not found for update", id);
                return null;
            }
            
            // Update only provided fields
            if (!string.IsNullOrEmpty(dto.Organization))
                donor.Organization = dto.Organization.Trim();
            
            // Update other fields if present in DTO
            // ...
            
            await _context.SaveChangesAsync();
            
            _logger.LogInformation("Updated donor profile {DonorId}", id);
            
            return MapToDto(donor);
        }
        
        public async Task<bool> DeleteDonorAsync(int id)
        {
            var donor = await _context.Donors
                .Include(d => d.Donations)
                .FirstOrDefaultAsync(d => d.DonorId == id);
            
            if (donor == null)
            {
                _logger.LogWarning("Donor with ID {DonorId} not found for deletion", id);
                return false;
            }
            
            // Check if donor has active donations
            var hasActiveDonations = donor.Donations.Any(d => 
                d.Status == "Pending" || d.Status == "Processing");
            
            if (hasActiveDonations)
            {
                _logger.LogWarning("Cannot delete donor {DonorId} with active donations", id);
                throw new InvalidOperationException(
                    "Cannot delete donor with active donations. " +
                    "Please cancel or complete all donations first.");
            }
            
            // Soft delete (mark as inactive) or hard delete based on configuration
            // For hard delete:
            _context.Donors.Remove(donor);
            await _context.SaveChangesAsync();
            
            _logger.LogInformation("Deleted donor profile {DonorId}", id);
            return true;
        }
        
        public async Task<List<DonorDto>> GetTopDonorsAsync(int count = 5)
        {
            // Validate count parameter
            count = Math.Clamp(count, 1, 100);
            
            var donors = await _context.Donors
                .Include(d => d.User)
                .Include(d => d.Donations)
                .OrderByDescending(d => d.TotalDonated)
                .Take(count)
                .Select(d => MapToDto(d))
                .ToListAsync();
            
            // Add ranking information
            for (int i = 0; i < donors.Count; i++)
            {
                donors[i].Rank = i + 1;
            }
            
            return donors;
        }
        
        // Helper method to map entity to DTO
        private DonorDto MapToDto(Donor entity)
        {
            var dto = new DonorDto
            {
                DonorId = entity.DonorId,
                Organization = entity.Organization,
                TotalDonated = entity.TotalDonated,
                UserId = entity.UserId,
                DonorName = entity.User != null ? 
                    $"{entity.User.FirstName} {entity.User.LastName}" : 
                    "Unknown",
                Email = entity.User?.Email ?? string.Empty,
                DonationCount = entity.Donations?.Count ?? 0,
                JoinedAt = entity.User?.CreatedAt ?? DateTime.MinValue,
                DonorTier = CalculateDonorTier(entity.TotalDonated),
                AverageDonation = entity.Donations?.Any() == true ? 
                    entity.TotalDonated / entity.Donations.Count : 0,
                LastDonationDate = entity.Donations?
                    .Where(d => d.Status == "Completed")
                    .OrderByDescending(d => d.DonationDate)
                    .Select(d => d.DonationDate)
                    .FirstOrDefault()
            };
            
            return dto;
        }
        
        private string CalculateDonorTier(decimal totalDonated)
        {
            return totalDonated switch
            {
                >= 10000 => "Platinum",
                >= 5000 => "Gold",
                >= 1000 => "Silver",
                >= 100 => "Bronze",
                _ => "Supporter"
            };
        }
        
        // Business operation: Update donor total when donation is completed
        public async Task UpdateDonorTotalAsync(int donorId, decimal donationAmount)
        {
            var donor = await _context.Donors.FindAsync(donorId);
            if (donor == null)
            {
                _logger.LogError("Donor with ID {DonorId} not found for total update", donorId);
                throw new ArgumentException($"Donor with ID {donorId} not found");
            }
            
            donor.TotalDonated += donationAmount;
            await _context.SaveChangesAsync();
            
            _logger.LogInformation("Updated total for donor {DonorId}: +{Amount}", 
                donorId, donationAmount);
        }
        
        // Business operation: Check if donor is eligible for tax receipt
        public async Task<bool> IsEligibleForTaxReceiptAsync(int donorId)
        {
            var donor = await _context.Donors
                .Include(d => d.User)
                .Include(d => d.Donations)
                .FirstOrDefaultAsync(d => d.DonorId == donorId);
            
            if (donor == null || donor.User == null)
                return false;
            
            // Eligibility criteria:
            // 1. Has valid contact information
            // 2. Has completed donations in current fiscal year
            // 3. Total donations exceed minimum threshold
            var currentYear = DateTime.UtcNow.Year;
            var currentYearDonations = donor.Donations
                .Where(d => d.Status == "Completed" && 
                           d.DonationDate.Year == currentYear)
                .Sum(d => d.Amount);
            
            return currentYearDonations >= 100; // Example threshold
        }
    }
}
```

---

## Database Schema

### Donors Table
```sql
CREATE TABLE Donors (
    DonorId INT IDENTITY(1,1) PRIMARY KEY,
    Organization NVARCHAR(100) NOT NULL,
    TotalDonated DECIMAL(18,2) DEFAULT 0 CHECK (TotalDonated >= 0),
    UserId INT NULL,
    CreatedAt DATETIME2 DEFAULT GETUTCDATE(),
    UpdatedAt DATETIME2 DEFAULT GETUTCDATE(),
    IsActive BIT DEFAULT 1,
    ReceiveNewsletter BIT DEFAULT 1,
    PhoneNumber NVARCHAR(20) NULL,
    Address NVARCHAR(500) NULL,
    TaxId NVARCHAR(50) NULL,
    
    -- Foreign Key to Users table
    CONSTRAINT FK_Donors_Users FOREIGN KEY (UserId) 
        REFERENCES Users(Id) ON DELETE SET NULL,
    
    -- Indexes for performance
    INDEX IX_Donors_UserId (UserId),
    INDEX IX_Donors_TotalDonated (TotalDonated DESC),
    INDEX IX_Donors_Organization (Organization),
    INDEX IX_Donors_CreatedAt (CreatedAt DESC),
    
    -- Constraint: Ensure organization uniqueness per user (optional)
    CONSTRAINT UQ_Donors_UserId_Organization UNIQUE (UserId, Organization)
);
```

### Donations Table (Related)
```sql
CREATE TABLE Donations (
    DonationId INT IDENTITY(1,1) PRIMARY KEY,
    DonorId INT NOT NULL,
    Amount DECIMAL(18,2) NOT NULL CHECK (Amount > 0),
    Status NVARCHAR(20) NOT NULL,
    DonationDate DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    -- ... other columns
    
    CONSTRAINT FK_Donations_Donors FOREIGN KEY (DonorId) 
        REFERENCES Donors(DonorId) ON DELETE CASCADE,
    
    INDEX IX_Donations_DonorId (DonorId),
    INDEX IX_Donations_Status_DonationDate (Status, DonationDate DESC)
);
```

### Indexing Strategy for Performance:

1. **Primary Indexes**:
   - `IX_Donors_UserId`: For user-donor relationship queries
   - `IX_Donors_TotalDonated`: For top donors and sorting by total
   - `IX_Donors_Organization`: For organization name searches
   - `IX_Donors_CreatedAt`: For date-based filtering

2. **Composite Indexes**:
   ```sql
   -- For common filtering patterns
   CREATE INDEX IX_Donors_Active_Tier 
   ON Donors(IsActive, TotalDonated DESC)
   INCLUDE (Organization, UserId);
   
   -- For search queries
   CREATE INDEX IX_Donors_Search 
   ON Donors(Organization, IsActive)
   INCLUDE (TotalDonated, UserId);
   ```

3. **Covering Indexes**:
   ```sql
   -- For donor listing queries
   CREATE INDEX IX_Donors_List 
   ON Donors(IsActive, TotalDonated DESC)
   INCLUDE (Organization, UserId, CreatedAt);
   ```

---

## Validation Rules

### 1. DTO Validation
```csharp
public class CreateDonorDto
{
    [Required(ErrorMessage = "Organization or Donor Name is required")]
    [StringLength(100, MinimumLength = 2, 
        ErrorMessage = "Organization name must be between 2 and 100 characters")]
    [RegularExpression(@"^[a-zA-Z0-9\s\-\&\.\(\)]+$", 
        ErrorMessage = "Organization name contains invalid characters")]
    public string Organization { get; set; } = string.Empty;
    
    [Required(ErrorMessage = "User ID is required")]
    [Range(1, int.MaxValue, ErrorMessage = "Valid User ID is required")]
    public int UserId { get; set; }
    
    // Additional validation for specific donor types
    [RequiredIf("DonorType", "Corporate", ErrorMessage = "Tax ID is required for corporate donors")]
    [StringLength(50)]
    public string? TaxId { get; set; }
    
    [EmailAddress(ErrorMessage = "Invalid email address")]
    public string? ContactEmail { get; set; }
    
    [Phone(ErrorMessage = "Invalid phone number")]
    public string? ContactPhone { get; set; }
}
```

### 2. Business Rule Validation
```csharp
public class DonorValidator
{
    public ValidationResult ValidateCreate(CreateDonorDto dto)
    {
        var errors = new List<ValidationError>();
        
        // Organization validation
        if (string.IsNullOrWhiteSpace(dto.Organization))
            errors.Add(new ValidationError("Organization", "Organization name is required"));
        
        if (dto.Organization.Length < 2 || dto.Organization.Length > 100)
            errors.Add(new ValidationError