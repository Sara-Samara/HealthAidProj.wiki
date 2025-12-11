# 💊 Pharmacy & Medicine Inventory

![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![Context](https://img.shields.io/badge/Context-Supply%20Chain-blue?style=for-the-badge)
![Access](https://img.shields.io/badge/Access-Public%20%26%20Admin-orange?style=for-the-badge)

---

## 🌟 Overview
The **Pharmacy Inventory Module** addresses one of the most critical challenges in the healthcare sector: **Drug Availability Transparency**.

In crisis situations, patients often struggle to find specific medications, visiting multiple pharmacies in vain. This module provides a centralized, real-time search engine that connects the physical stock of medical facilities with the digital platform.

### 🎯 Key Objectives
1.  **Reduce Search Time:** Patients can instantly locate the nearest pharmacy that has their required medicine in stock.
2.  **Inventory Visibility:** Enabling hospitals and aid organizations to track medication distribution and shortages.
3.  **Price Transparency:** Displaying prices to prevent exploitation during crises.

---

## 🏗️ Architectural Workflow

The system bridges the gap between **Pharmacists** (Supply) and **Patients** (Demand) using a relational database design that links inventory items to verified medical facilities.

```mermaid
graph LR
    Pharmacist([Pharmacist / Admin]) -->|Secure POST| API[Pharmacy Controller]
    API -->|Update Stock| Service[Pharmacy Service]
    Service -->|Upsert Record| DB[(Database)]
    
    Patient([Patient]) -->|Public GET| API
    API -->|Search Query| Service
    Service -->|Join Inventory & Facilities| DB
    DB -->|Return Available Locations| Patient
```

---

## 🔌 Endpoint Reference

### 1. 🔍 Search for Medicine
> **GET** `/api/Pharmacy/search`

Allows patients to search for a specific medication by name. The system returns a list of pharmacies that currently have the item in stock (`Stock > 0`).

#### 🛡️ Authorization
**Public Access** (No token required). Accessibility is the priority here.

#### 📥 Query Parameters
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `name` | `string` | **Yes** | The generic or trade name of the medicine (e.g., "Insulin", "Panadol"). |
| `Accept-Language`| `string` | No | `en-US` or `ar-PS` for localized facility names. |

#### 📤 Response (200 OK)
```json
{
  "Success": true,
  "Message": null,
  "Data": [
    {
      "MedicineName": "Insulin Glargine",
      "PharmacyName": "Al-Amal Pharmacy",
      "PharmacyAddress": "Rafah, Main St.",
      "Stock": 15,
      "Price": 25.50
    },
    {
      "MedicineName": "Insulin Aspart",
      "PharmacyName": "Central Hospital Pharmacy",
      "PharmacyAddress": "Khan Yunis",
      "Stock": 4,
      "Price": 0.00
    }
  ]
}
```

---

### 2. 📦 Update Inventory Stock
> **POST** `/api/Pharmacy/update-stock`

Allows facility managers (Doctors/Pharmacists) to update the quantity and price of a medicine. This endpoint implements an **Upsert Logic** (Update if exists, Insert if new).

#### 🛡️ Authorization
Requires `Admin` or `Doctor` role (Staff at the medical facility).

#### 📥 Request Body
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `FacilityId` | `int` | **Yes** | ID of the Medical Facility owning the stock. |
| `MedicineName` | `string` | **Yes** | Name of the medication. |
| `NewQuantity` | `int` | **Yes** | Current physical count. |
| `Price` | `decimal` | **Yes** | Unit price (set to 0 for free aid). |

#### 📤 Response (200 OK)
```json
{
  "Success": true,
  "Message": "Stock updated successfully",
  "Data": null
}
```

---

## 💻 Code Implementation (LINQ & Joins)

To provide meaningful search results, the `PharmacyService` performs a **LINQ Join** between the `PharmacyInventories` table and the `MedicalFacilities` table. This ensures the user sees the *Pharmacy Name* and *Address*, not just IDs.

### Service Logic Snippet (`PharmacyService.cs`)
```csharp
public async Task<List<MedicineSearchDto>> SearchMedicineAsync(string name)
{
    // Efficient querying: Fetch only available items (Stock > 0)
    // Join Inventory with Facility to get location details
    var query = from inv in _context.PharmacyInventories
                join fac in _context.MedicalFacilities on inv.MedicalFacilityId equals fac.Id
                where inv.MedicineName.Contains(name) && inv.StockQuantity > 0
                select new MedicineSearchDto
                {
                    MedicineName = inv.MedicineName,
                    PharmacyName = fac.Name,
                    PharmacyAddress = fac.Address,
                    Stock = inv.StockQuantity,
                    Price = inv.Price
                };

    return await query.ToListAsync();
}
```

---

## 🔮 Future Roadmap

1.  **Batch Upload:** Allowing pharmacies to upload an Excel sheet of their full inventory.
2.  **Expiry Tracking:** Adding an `ExpiryDate` field to prioritize distributing medicines nearing expiration.
3.  **Prescription Integration:** Automatically deducting stock when a doctor issues a digital prescription via the platform.

---

## 🔙 Navigation

<div align="center">

 **[🏠 Return to Home](Home)** 
</div>

*© 2025 HealthAid Project. All Rights Reserved.*
