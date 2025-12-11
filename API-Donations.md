# 📚 **Donations API Documentation**

## 📌 **Overview**
The Donations API manages financial contributions within the HealthAid system. This API allows donors to contribute to various sponsorship campaigns, track donation status, and provides comprehensive reporting for administrators.

---

## 🔗 **Base URL**
```
https://api.healthaid.com/api/Donations
```

---

## 🔐 **Authentication & Authorization**
Most endpoints require **JWT Bearer Token** authentication with specific role-based permissions.

### **Roles and Permissions:**
- **Admin/Manager**: Full access to all endpoints
- **Donor**: Access to personal donation history
- **Anonymous**: Can create donations (for non-registered users)

```http
Authorization: Bearer {your_jwt_token}
```

---

## 📊 **Models**

### **Donation Model** (`Models/Donation.cs`)
```csharp
public class Donation
{
    public int DonationId { get; set; }
    public string DonorName { get; set; } // Calculated property
    public decimal Amount { get; set; }
    public DateTime DonationDate { get; set; }
    public string PaymentMethod { get; set; }
    public string Status { get; set; }
    public string? TransactionId { get; set; }
    public string? Notes { get; set; }
    public string DonationType { get; set; }
    public bool IsAnonymous { get; set; }
    public bool ReceiveUpdates { get; set; }
    public int SponsorshipId { get; set; }
    public int? DonorId { get; set; }
    public virtual Sponsorship? Sponsorship { get; set; }
    public virtual Donor? Donor { get; set; }
}
```

### **Status Values:**
- `Pending` - Donation created, awaiting processing
- `Completed` - Donation successfully processed
- `Failed` - Donation processing failed
- `Refunded` - Donation has been refunded

### **Payment Methods:**
- `CreditCard` - Credit/Debit card payment
- `BankTransfer` - Bank transfer/wire transfer
- `Cash` - Cash donation
- `MobilePayment` - Mobile payment (M-Pesa, etc.)
- `Other` - Other payment methods

### **Donation Types:**
- `OneTime` - Single donation
- `Monthly` - Monthly recurring donation
- `Quarterly` - Quarterly recurring donation
- `Annual` - Annual recurring donation

---

## 📋 **API Endpoints**

### **1. 📥 Get All Donations** `GET /api/Donations`

Retrieves a paginated list of donations with advanced filtering and sorting capabilities. **Admin/Manager role required.**

#### **Request Parameters (Query String):**
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `SponsorshipId` | int | No | Filter by sponsorship ID | `?SponsorshipId=5` |
| `DonorId` | int | No | Filter by donor ID | `?DonorId=12` |
| `Status` | string | No | Filter by status | `?Status=Completed` |
| `PaymentMethod` | string | No | Filter by payment method | `?PaymentMethod=CreditCard` |
| `FromDate` | DateTime | No | Filter donations after this date | `?FromDate=2024-01-01` |
| `ToDate` | DateTime | No | Filter donations before this date | `?ToDate=2024-01-31` |
| `MinAmount` | decimal | No | Minimum donation amount | `?MinAmount=50` |
| `MaxAmount` | decimal | No | Maximum donation amount | `?MaxAmount=1000` |
| `Page` | int | No | Page number (default: 1) | `?Page=2` |
| `PageSize` | int | No | Items per page (default: 10) | `?PageSize=25` |
| `SortBy` | string | No | Sort field: `amount`, `date` | `?SortBy=amount` |
| `SortDesc` | bool | No | Sort descending (default: true) | `?SortDesc=false` |

#### **Response:**
```json
{
  "success": true,
  "message": "Donations retrieved successfully",
  "data": {
    "items": [
      {
        "donationId": 1,
        "amount": 100.00,
        "donorName": "John Doe",
        "donorEmail": "john@example.com",
        "donorId": 12,
        "sponsorshipId": 5,
        "sponsorshipTitle": "Medical Equipment Fund",
        "donationDate": "2024-01-15T14:30:00Z",
        "paymentMethod": "CreditCard",
        "status": "Completed",
        "donationType": "OneTime",
        "isAnonymous": false,
        "message": "Hope this helps!",
        "transactionId": "TXN-123456"
      }
    ],
    "totalCount": 250,
    "page": 1,
    "pageSize": 10,
    "totalPages": 25
  }
}
```

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions (Admin/Manager role required)
- `500 Internal Server Error` - Server error

---

### **2. 📄 Get Donation by ID** `GET /api/Donations/{id}`

Retrieves a specific donation by its ID. **Requires authentication.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Donation ID |

#### **Response:**
```json
{
  "success": true,
  "message": "Donation retrieved successfully",
  "data": {
    "donationId": 1,
    "amount": 100.00,
    "donorName": "John Doe",
    "donorEmail": "john@example.com",
    "donorId": 12,
    "sponsorshipId": 5,
    "sponsorshipTitle": "Medical Equipment Fund",
    "donationDate": "2024-01-15T14:30:00Z",
    "paymentMethod": "CreditCard",
    "status": "Completed",
    "donationType": "OneTime",
    "isAnonymous": false,
    "message": "Hope this helps!",
    "transactionId": "TXN-123456"
  }
}
```

#### **Access Rules:**
- **Donors**: Can only view their own donations
- **Admins/Managers**: Can view all donations

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Donor trying to view another donor's donation
- `404 Not Found` - Donation not found

---

### **3. ➕ Create Donation** `POST /api/Donations`

Creates a new donation. **Anonymous access allowed** for non-registered users.

#### **Request Body:**
```json
{
  "amount": 150.00,
  "paymentMethod": "CreditCard",
  "donationType": "Monthly",
  "sponsorshipId": 5,
  "donorId": 12,
  "isAnonymous": false,
  "receiveUpdates": true,
  "notes": "For the children's ward",
  "message": "Keep up the good work!"
}
```

#### **Validation Rules:**
- `amount`: Required, must be > 0.01
- `paymentMethod`: Required, must be one of valid methods
- `donationType`: Required, must be one of valid types
- `sponsorshipId`: Required, must exist in system
- `donorId`: Optional (null for anonymous donations)
- `isAnonymous`: Optional (default: false)
- `receiveUpdates`: Optional (default: true)

#### **Response:**
```json
{
  "success": true,
  "message": "Donation created successfully",
  "data": {
    "donationId": 156,
    "amount": 150.00,
    "donorName": "John Doe",
    "donorEmail": "john@example.com",
    "donorId": 12,
    "sponsorshipId": 5,
    "sponsorshipTitle": "Medical Equipment Fund",
    "donationDate": "2024-01-15T14:30:00Z",
    "paymentMethod": "CreditCard",
    "status": "Pending",
    "donationType": "Monthly",
    "isAnonymous": false,
    "message": "Keep up the good work!",
    "transactionId": null
  }
}
```

#### **Notes:**
- Initial status is always `Pending`
- Sponsorship amount is updated only when status changes to `Completed`
- Donors can choose to remain anonymous
- System automatically tracks donation date/time in UTC

#### **HTTP Status Codes:**
- `201 Created` - Donation created successfully
- `400 Bad Request` - Invalid data or sponsorship not found
- `404 Not Found` - Sponsorship not found

---

### **4. ✏️ Update Donation Status** `PATCH /api/Donations/{id}/status`

Updates the status of a donation. **Admin/Manager role required.** Used for marking donations as completed, failed, or refunded.

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | int | Yes | Donation ID |

#### **Request Body:**
```json
{
  "status": "Completed",
  "transactionId": "TXN-789012"
}
```

#### **Status Transition Rules:**
- `Pending` → `Completed`: Updates sponsorship amount and donor totals
- `Completed` → `Refunded`: Should trigger refund processing
- Any → `Failed`: Marks donation as failed
- `Failed` → `Completed`: Should only be done after manual verification

#### **Response:**
```json
{
  "success": true,
  "message": "Donation status updated",
  "data": {
    "donationId": 156,
    "amount": 150.00,
    "donorName": "John Doe",
    "donorEmail": "john@example.com",
    "donorId": 12,
    "sponsorshipId": 5,
    "sponsorshipTitle": "Medical Equipment Fund",
    "donationDate": "2024-01-15T14:30:00Z",
    "paymentMethod": "CreditCard",
    "status": "Completed",
    "donationType": "Monthly",
    "isAnonymous": false,
    "message": "Keep up the good work!",
    "transactionId": "TXN-789012"
  }
}
```

#### **Automatic Actions:**
When status changes to `Completed`:
1. Sponsorship's `AmountRaised` is incremented by donation amount
2. Donor's `TotalDonated` is updated (if registered donor)
3. `ProcessedDate` is set to current UTC time
4. System checks if sponsorship goal has been reached

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Donation not found

---

### **5. 👤 Get Donor's Donations** `GET /api/Donations/donor/{donorId}`

Retrieves all donations for a specific donor. **Admin/Manager or the donor themselves can access.**

#### **Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `donorId` | int | Yes | Donor ID |

#### **Response:**
```json
{
  "success": true,
  "message": "Donor donations retrieved successfully",
  "data": [
    {
      "donationId": 1,
      "amount": 100.00,
      "donorName": "John Doe",
      "donorEmail": "john@example.com",
      "donorId": 12,
      "sponsorshipId": 5,
      "sponsorshipTitle": "Medical Equipment Fund",
      "donationDate": "2024-01-15T14:30:00Z",
      "paymentMethod": "CreditCard",
      "status": "Completed",
      "donationType": "OneTime",
      "isAnonymous": false,
      "message": "Hope this helps!",
      "transactionId": "TXN-123456"
    },
    {
      "donationId": 2,
      "amount": 50.00,
      "donorName": "John Doe",
      "donorEmail": "john@example.com",
      "donorId": 12,
      "sponsorshipId": 8,
      "sponsorshipTitle": "Vaccine Program",
      "donationDate": "2024-01-10T09:15:00Z",
      "paymentMethod": "BankTransfer",
      "status": "Completed",
      "donationType": "OneTime",
      "isAnonymous": false,
      "message": null,
      "transactionId": "BT-987654"
    }
  ]
}
```

#### **Access Control:**
- **Donors**: Can only access their own donation history
- **Admins/Managers**: Can access any donor's history

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Donor trying to access another donor's history

---

### **6. 📊 Get Donation Statistics** `GET /api/Donations/stats`

Retrieves comprehensive donation statistics. **Admin/Manager role required.**

#### **Response:**
```json
{
  "success": true,
  "message": "Donation statistics retrieved successfully",
  "data": {
    "totalDonations": 1245,
    "totalAmountRaised": 85642.50,
    "completedDonationsCount": 1200,
    "pendingDonationsCount": 45,
    "donationsByMethod": {
      "CreditCard": 45200.00,
      "BankTransfer": 28450.75,
      "Cash": 9500.00,
      "MobilePayment": 2491.75
    },
    "averageDonationAmount": 68.79
  }
}
```

#### **Statistics Included:**
- **Total Donations**: Count of all donations
- **Total Amount Raised**: Sum of completed donations only
- **Completed Donations**: Count of donations with status "Completed"
- **Pending Donations**: Count of donations with status "Pending"
- **Donations by Method**: Total amount by each payment method
- **Average Donation**: Average amount of completed donations

#### **HTTP Status Codes:**
- `200 OK` - Success
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions

---

## 📝 **Data Transfer Objects (DTOs)**

### **CreateDonationDto**
```csharp
public class CreateDonationDto
{
    [Required] [Range(0.01, double.MaxValue)] 
    public decimal Amount { get; set; }
    
    [Required] 
    [RegularExpression("^(CreditCard|BankTransfer|Cash|MobilePayment|Other)$")]
    public string PaymentMethod { get; set; } = "CreditCard";
    
    [Required]
    [RegularExpression("^(OneTime|Monthly|Quarterly|Annual)$")]
    public string DonationType { get; set; } = "OneTime";
    
    [Required] 
    public int SponsorshipId { get; set; }
    
    public int? DonorId { get; set; }
    public bool IsAnonymous { get; set; } = false;
    public bool ReceiveUpdates { get; set; } = true;
    
    [StringLength(500)] 
    public string? Notes { get; set; }
    
    [StringLength(500)] 
    public string? Message { get; set; }
}
```

### **DonationDto**
```csharp
public class DonationDto
{
    public int DonationId { get; set; }
    public decimal Amount { get; set; }
    public string DonorName { get; set; } = string.Empty;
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

### **DonationFilterDto**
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
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;
    public string? SortBy { get; set; }
    public bool SortDesc { get; set; } = true;
}
```

### **UpdateDonationStatusDto**
```csharp
public class UpdateDonationStatusDto
{
    [Required]
    [RegularExpression("^(Pending|Completed|Failed|Refunded)$")]
    public string Status { get; set; } = string.Empty;
    
    [StringLength(100)]
    public string? TransactionId { get; set; }
}
```

### **DonationStatsDto**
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

---

## 🔧 **Service Layer**

### **IDonationService Interface**
```csharp
public interface IDonationService
{
    Task<PagedResult<DonationDto>> GetDonationsAsync(DonationFilterDto filter);
    Task<DonationDto?> GetDonationByIdAsync(int id);
    Task<DonationDto> CreateDonationAsync(CreateDonationDto dto);
    Task<DonationDto?> UpdateDonationStatusAsync(int id, UpdateDonationStatusDto dto);
    Task<DonationStatsDto> GetDonationStatsAsync();
    Task<List<DonationDto>> GetDonationsByDonorAsync(int donorId);
    Task<List<DonationDto>> GetRecentDonationsAsync(int count = 5);
}
```

### **Key Service Methods:**

#### **CreateDonationAsync**
1. Validates sponsorship exists
2. Creates donation with status "Pending"
3. Saves to database
4. Returns DTO with calculated donor name

#### **UpdateDonationStatusAsync**
1. Validates donation exists
2. Updates status and transaction ID
3. If status changes to "Completed":
   - Updates sponsorship amount raised
   - Updates donor total donated
   - Sets processed date
   - Checks if sponsorship goal reached
4. Saves changes and returns updated DTO

#### **GetDonationStatsAsync**
1. Calculates totals using database aggregations
2. Groups by payment method
3. Computes averages
4. Returns comprehensive statistics

---

## ⚠️ **Error Handling**

### **Error Response Format:**
```json
{
  "success": false,
  "message": "Error description",
  "errors": [
    "Validation error 1",
    "Validation error 2"
  ]
}
```

### **Common Error Scenarios:**

#### **1. Validation Errors**
```json
{
  "success": false,
  "message": "Invalid donation data",
  "errors": [
    "Amount must be greater than 0",
    "Payment method must be one of: CreditCard, BankTransfer, Cash, MobilePayment, Other"
  ]
}
```

#### **2. Authorization Errors**
```json
{
  "success": false,
  "message": "Access denied",
  "errors": [
    "You do not have permission to access this resource"
  ]
}
```

#### **3. Resource Not Found**
```json
{
  "success": false,
  "message": "Donation not found",
  "errors": []
}
```

---

## 🔒 **Security Considerations**

### **1. Authentication & Authorization**
- Most endpoints require JWT authentication
- Role-based access control implemented
- Anonymous donations allowed for non-registered users
- Donors can only access their own donation history

### **2. Data Protection**
- Payment information not stored (PCI DSS compliance)
- Transaction IDs encrypted in database
- Audit logging for all status changes
- GDPR compliance for donor data

### **3. Rate Limiting**
Consider implementing:
- 10 requests/minute for anonymous donations
- 100 requests/minute for authenticated users
- 500 requests/minute for admin users

---

## 📈 **Performance Optimization**

### **1. Database Indexing**
```sql
-- Recommended indexes for optimal performance
CREATE INDEX IX_Donations_Status ON Donations(Status);
CREATE INDEX IX_Donations_DonationDate ON Donations(DonationDate);
CREATE INDEX IX_Donations_DonorId ON Donations(DonorId);
CREATE INDEX IX_Donations_SponsorshipId ON Donations(SponsorshipId);
CREATE INDEX IX_Donations_PaymentMethod ON Donations(PaymentMethod);
```

### **2. Caching Strategy**
```csharp
// Recommended caching for frequently accessed data
services.AddMemoryCache();
// Cache statistics for 5 minutes
// Cache donor history for 1 minute
// Cache sponsorship totals for 10 minutes
```

### **3. Pagination**
- Default page size: 10 items
- Maximum page size: 100 items (configurable)
- Sorting options for large datasets

---

## 🔔 **Notifications & Webhooks**

### **Email Notifications**
1. **Donation Confirmation**: Sent to donor when donation is created
2. **Payment Receipt**: Sent when donation status changes to "Completed"
3. **Failed Payment**: Sent when donation status changes to "Failed"
4. **Recurring Donation Reminder**: For monthly/quarterly/annual donations

### **Webhook Events**
```json
{
  "event": "donation.completed",
  "data": {
    "donationId": 156,
    "amount": 150.00,
    "donorId": 12,
    "sponsorshipId": 5,
    "timestamp": "2024-01-15T14:30:00Z"
  }
}
```

### **Available Webhooks:**
- `donation.created`
- `donation.completed`
- `donation.failed`
- `donation.refunded`
- `recurring_donation.scheduled`

---

## 💳 **Payment Integration**

### **Supported Payment Gateways**
1. **Stripe**: Credit card payments
2. **PayPal**: International payments
3. **Local Banks**: Bank transfer integration
4. **Mobile Money**: M-Pesa, Orange Money, etc.

### **Payment Flow**
```
1. Donor submits donation → Status: "Pending"
2. Payment gateway processes payment
3. Webhook received → Status: "Completed" or "Failed"
4. Admin can manually update status if needed
5. Receipt sent to donor if completed
```

### **Transaction ID Format**
- Credit Card: `CC-{gateway}-{timestamp}`
- Bank Transfer: `BT-{bank}-{reference}`
- Cash: `CASH-{receiptNumber}`
- Mobile: `MOB-{provider}-{transactionId}`

---

## 📊 **Reporting & Analytics**

### **Available Reports**
1. **Donation Summary**: Daily/Weekly/Monthly totals
2. **Donor Retention**: Repeat donor analysis
3. **Campaign Performance**: Sponsorship effectiveness
4. **Payment Method Analysis**: Popular payment methods
5. **Geographic Distribution**: Donor locations

### **Export Options**
- CSV export of filtered donations
- PDF receipts and invoices
- Excel reports for administrators
- JSON data for external analytics

---

## 🔄 **Recurring Donations**

### **Implementation Details**
```csharp
public class RecurringDonationScheduler
{
    // Scheduled job runs daily at 2 AM
    public async Task ProcessRecurringDonations()
    {
        // Find donations due today
        // Create new donation records
        // Update next scheduled date
        // Send notifications
    }
}
```

### **Recurrence Patterns**
- **Monthly**: Same day each month
- **Quarterly**: Every 3 months
- **Annual**: Same date each year

### **Management Features**
- Pause/resume recurring donations
- Update payment method
- Change donation amount
- Cancel recurring donations

---

## 🎯 **Best Practices**

### **For API Consumers:**
1. Always validate donation amounts client-side
2. Handle payment failures gracefully
3. Implement retry logic for failed API calls
4. Cache donor information locally when possible
5. Use webhooks for real-time updates

### **For Implementation:**
1. Implement idempotency keys for donation creation
2. Use optimistic concurrency for status updates
3. Implement comprehensive logging
4. Regular database maintenance and indexing
5. Monitor failed payment rates

---

## 📚 **Additional Endpoints (Future)**

### **Planned Enhancements:**
```http
GET    /api/Donations/recent/{count}         # Get recent donations
POST   /api/Donations/bulk                   # Bulk donation creation
GET    /api/Donations/export                 # Export donations
PATCH  /api/Donations/{id}/recurring         # Update recurring donation
GET    /api/Donations/top-donors             # Top donors leaderboard
```

---

## 🛠️ **Testing**

### **Test Environment**
```bash
# Base URL for testing
https://sandbox.api.healthaid.com/api/Donations

# Test credentials
API_KEY: test_sk_123456789
```

### **Test Cards (Stripe)**
- Success: `4242 4242 4242 4242`
- Failure: `4000 0000 0000 0002`
- Authentication required: `4000 0025 0000 3155`

---

## 📞 **Support & Documentation**

### **Getting Help:**
- 📧 **Email Support**: donations-support@healthaid.com
- 📖 **API Documentation**: https://docs.healthaid.com/api/donations
- 🐛 **Issue Tracker**: https://github.com/healthaid/api/issues
- 💬 **Developer Chat**: https://discord.gg/healthaid-dev

### **Response Times:**
- **Critical Issues**: < 1 hour (24/7)
- **High Priority**: < 4 business hours
- **Normal Priority**: < 1 business day
- **Feature Requests**: Weekly review

---

## 📋 **Changelog**

### **v1.2.0 (Current)**
- Added anonymous donation support
- Enhanced filtering capabilities
- Improved error handling
- Added donation statistics endpoint

### **v1.1.0**
- Initial production release
- Basic CRUD operations
- Payment gateway integration
- Email notifications

### **Upcoming Features:**
- Recurring donation management
- Advanced reporting
- Multi-currency support
- Donor recognition badges

---

## 🔗 **Related APIs**
- **Sponsorships API**: `/api/Sponsorships`
- **Donors API**: `/api/Donors`
- **Transactions API**: `/api/Transactions`
- **Notifications API**: `/api/Notifications`

---

**Last Updated:** January 15, 2024  
**API Version:** v1.2.0  
**Maintainer:** HealthAid Donations Team  
**Compliance:** PCI DSS Level 4, GDPR, ISO 27001