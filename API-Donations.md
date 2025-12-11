# 💸 Donation Processing & Tracking

![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![Finance](https://img.shields.io/badge/Domain-Finance-green?style=for-the-badge)
![Security](https://img.shields.io/badge/Audit-Transaction%20Logged-blue?style=for-the-badge)

---

## 🌟 Overview
The **Donations Module** handles the financial contributions made by donors to support specific medical cases (Sponsorships). It is designed to be transparent, secure, and traceable.

Every donation is linked to a `Sponsorship` case, ensuring that funds are directed exactly where the donor intended. The system also supports **Anonymous Donations** for privacy.

### 🎯 Key Objectives
1.  **Fund Allocation:** Directly linking contributions to verified medical needs.
2.  **Audit Trail:** Maintaining a complete history of transactions for transparency.
3.  **Real-Time Updates:** Automatically updating the `AmountRaised` for sponsorships upon successful payment.

---

## 🏗️ Workflow & Logic

The donation process involves multiple steps to ensure financial accuracy.

```mermaid
graph TD
    Donor([Donor]) -- "Initiate Donation" --> API[Donation Controller]
    API -- "Create Record (Pending)" --> DB[(Database)]
    API -- "Redirect to Payment" --> Stripe[Payment Gateway]
    
    Stripe -- "Payment Success" --> Webhook
    Webhook -- "Update Status (Completed)" --> Service
    Service -- "Increase Sponsorship Fund" --> DB
    Service -- "Log Transaction" --> DB
```

## 🔌 Endpoint Reference

### 1. ➕ Create New Donation
> **POST** `/api/Donations`

Initiates a donation record. This is typically called before redirecting the user to the payment gateway.

#### 🛡️ Authorization
**Public Access** (AllowAnonymous) to encourage widespread contributions.

#### 📥 Request Body
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `SponsorshipId` | `int` | **Yes** | The ID of the medical case being funded. |
| `Amount` | `decimal` | **Yes** | Contribution value (must be > 0). |
| `PaymentMethod` | `string` | **Yes** | `CreditCard`, `BankTransfer`, `Cash`, etc. |
| `DonationType` | `string` | **Yes** | `OneTime`, `Monthly`, `Annual`. |
| `IsAnonymous` | `bool` | No | If true, donor name will be hidden from public lists. |

#### 📤 Response (201 Created)
```json
{
  "Success": true,
  "Message": "Donation created successfully",
  "Data": {
    "DonationId": 205,
    "Amount": 100.00,
    "Status": "Pending",
    "SponsorshipTitle": "Urgent Surgery for Child A",
    "DonationDate": "2025-12-11T18:00:00Z"
  }
}
```

---

### 2. 📋 Get All Donations
> **GET** `/api/Donations`

Retrieves a list of donations with powerful filtering capabilities for admins and financial reporting.

#### 🛡️ Authorization
Requires `Admin` or `Manager` role.

#### 📥 Query Parameters
*   `SponsorshipId`: Filter by specific case.
*   `DonorId`: Filter by specific donor.
*   `Status`: `Pending`, `Completed`, `Failed`.
*   `FromDate` / `ToDate`: Date range filtering.
*   `SortBy`: `amount`, `date`.

---

### 3. 🔄 Update Donation Status
> **PATCH** `/api/Donations/{id}/status`

Updates the status of a donation (e.g., from `Pending` to `Completed`).
**Crucial Logic:** When status becomes `Completed`, the system automatically triggers the `SponsorshipService` to update the total funds raised for the case.

#### 🛡️ Authorization
Requires `Admin` or `Manager` role (or System Webhook).

---

### 4. 📊 Get Donation Statistics
> **GET** `/api/Donations/stats`

Returns aggregated financial data for the dashboard.

#### 📤 Response Example
```json
{
  "TotalDonations": 150,
  "TotalAmountRaised": 75000.50,
  "CompletedDonationsCount": 142,
  "PendingDonationsCount": 8,
  "AverageDonationAmount": 500.00
}
```

---

## 💻 Service Logic (Financial Integrity)

The `DonationService` ensures that money is tracked correctly.

```csharp
public async Task<DonationDto?> UpdateDonationStatusAsync(int id, UpdateDonationStatusDto dto)
{
    // ... Fetch Donation ...

    // Trigger Logic only if status changes to Completed
    if (donation.Status != "Completed" && dto.Status == "Completed")
    {
        donation.ProcessedDate = DateTime.UtcNow;

        // 1. Update Sponsorship Progress
        if (donation.Sponsorship != null)
        {
            donation.Sponsorship.AmountRaised += donation.Amount;
        }

        // 2. Update Donor's Total Contribution
        if (donation.Donor != null)
        {
            donation.Donor.TotalDonated += donation.Amount;
        }
    }
    
    await _context.SaveChangesAsync();
    // ...
}
```

---

## 🔙 Navigation

<div align="center">

**[🏠 Return to Home](Home)** 
</div>


*© 2025 HealthAid Project. All Rights Reserved.*
