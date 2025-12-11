# 🏢 Donors Management Module

![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![Role](https://img.shields.io/badge/Role-Admin%20%26%20Donor-blue?style=for-the-badge)
![Security](https://img.shields.io/badge/Access-Restricted-red?style=for-the-badge)

---

## 🌟 Overview
The **Donors Module** is responsible for managing the profiles of individuals or organizations contributing financially to the HealthAid platform. It serves as a central registry that links `User` accounts with their `Donation` history, ensuring transparency and accountability.

### 🎯 Key Features
1.  **Profile Management:** Create and update donor details (Organization Name, Contact Info).
2.  **Tracking Contributions:** Automatic calculation of `TotalDonated` amounts.
3.  **Top Contributors:** Algorithms to identify and display top donors for recognition.

---

## 🏗️ Data Structure & Relationships

The `Donor` entity is a specialized profile linked 1-to-1 with the core `User` entity but maintains a 1-to-Many relationship with `Donations`.

```mermaid
erDiagram
    User ||--o| Donor : "has profile"
    Donor ||--|{ Donation : "makes"
    Donor {
        int DonorId
        string Organization
        decimal TotalDonated
        int UserId
    }
```

---

## 🔌 Endpoint Reference

### 1. 📋 Get All Donors
> **GET** `/api/Donors`

Retrieves a paginated list of donors with advanced filtering options.

#### 🛡️ Authorization
Requires `Admin` or `Manager` role.

#### 📥 Query Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `Search` | `string` | Search by organization name or donor name. |
| `MinTotalDonated` | `decimal` | Filter donors who donated above a certain amount. |
| `MaxTotalDonated` | `decimal` | Filter donors who donated below a certain amount. |
| `Page` | `int` | Page number (default: 1). |
| `PageSize` | `int` | Items per page (default: 10). |

#### 📤 Response (200 OK)
```json
{
  "Success": true,
  "Data": {
    "Items": [
      {
        "DonorId": 5,
        "Organization": "Save The Children",
        "TotalDonated": 15000.00,
        "DonorName": "John Doe",
        "DonationCount": 12
      }
    ],
    "TotalCount": 1,
    "TotalPages": 1
  }
}
```

---

### 2. ➕ Create Donor Profile
> **POST** `/api/Donors`

Registers a user as a donor. This is usually the second step after User Registration.

#### 🛡️ Authorization
Requires `Admin` role or self-registration by the user.

#### 📥 Request Body
```json
{
  "organization": "Red Cross",
  "userId": 10
}
```

---

### 3. 🏆 Get Top Donors
> **GET** `/api/Donors/top`

Returns a list of the highest contributing donors based on `TotalDonated` amount. Useful for the public "Hall of Fame" or transparency dashboard.

#### 🛡️ Authorization
**Public Access** (AllowAnonymous).

#### 📥 Parameters
*   `count` (int): Number of top donors to retrieve (default: 5).

#### 📤 Response (200 OK)
```json
{
  "Success": true,
  "Data": [
    {
      "Organization": "Charity Foundation",
      "TotalDonated": 50000.00,
      "DonorName": "Alice Smith"
    },
    {
      "Organization": "Tech Corp",
      "TotalDonated": 25000.00,
      "DonorName": "Bob Jones"
    }
  ]
}
```

---

## 💻 Service Logic (Business Rules)

The `DonorService` enforces specific business rules to maintain data integrity:

1.  **Duplicate Check:** Before creating a profile, the system checks if the `UserId` is already linked to an existing donor profile to prevent duplicates.
2.  **Auto-Calculation:** The `TotalDonated` field is not manually editable; it is automatically updated by the `DonationService` whenever a donation transaction is completed.
3.  **Secure Deletion:** Deleting a donor profile is restricted if there are active donations linked to it (Referential Integrity).

### Logic Snippet (`DonorService.cs`)
```csharp
public async Task<DonorDto> CreateDonorAsync(CreateDonorDto dto)
{
    // Rule: User must exist
    var userExists = await _context.Users.AnyAsync(u => u.Id == dto.UserId);
    if (!userExists) throw new ArgumentException("User not found");

    // Rule: One profile per user
    var exists = await _context.Donors.AnyAsync(d => d.UserId == dto.UserId);
    if (exists) throw new InvalidOperationException("This user is already registered as a donor.");

    // ... Creation Logic
}
```

---

## 🔙 Navigation

<div align="center">

| **[🏠 Return to Home](Home)** | **[🗺️ API Reference Index](Home#🗺️-api-reference-index)** |
| :---: | :---: |

</div>

---
*© 2025 HealthAid Project. All Rights Reserved.*
```