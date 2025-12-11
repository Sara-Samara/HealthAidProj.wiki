هذا توثيق احترافي وشامل لصفحة **Blood Bank Module** في الـ Wiki.

لقد ركزت في هذا التوثيق على الجانب الإنساني والتقني، موضحاً أن هذه الميزة ليست مجرد "تخزين بيانات" بل هي **نظام استجابة للأزمات (Crisis Response System)**، وهو ما سيعجب الدكتور جداً لأنه يلامس الواقع الفلسطيني.

انسخي الكود التالي وأنشئي صفحة جديدة في الـ Wiki بعنوان: **`API-BloodBank`**

***

```markdown
# 🩸 Blood Bank & Life-Saving Alerts

![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![Impact](https://img.shields.io/badge/Impact-High%20Priority-red?style=for-the-badge)
![Context](https://img.shields.io/badge/Context-Crisis%20Management-orange?style=for-the-badge)

---

## 🌟 Overview
The **Blood Bank Module** is a critical component of HealthAid designed to address acute shortages of blood supplies during emergencies and conflict escalations.

Unlike traditional inventory systems, this module operates on a **Demand-Driven Model**. It acts as a real-time broadcasting channel connecting hospitals (requesters) directly with potential donors in the community.

### 🎯 Key Objectives
1.  **Rapid Mobilization:** Reducing the time to find donors for rare blood types.
2.  **Centralized Feed:** A single source of truth for all urgent blood needs in the region.
3.  **Direct Connection:** Connecting donors directly with the hospital/family in need via contact numbers.

---

## 🏗️ Architectural Workflow

The system separates the **Request Creation** (secure, authenticated) from the **Feed Consumption** (public access) to ensure maximum reachability while preventing spam.

```mermaid
graph LR
    User([User / Hospital]) -->|Authenticated POST| API[Blood Bank Controller]
    API -->|Validate DTO| Service[Blood Bank Service]
    Service -->|Save Request| DB[(Database)]
    
    Donor([Potential Donor]) -->|Public GET| API
    API -->|Fetch Active Requests| Service
    Service -->|Query Unfulfilled| DB
    DB -->|Return List| Donor
```


---

## 🔌 Endpoint Reference

### 1. 📣 Broadcast Blood Request
> **POST** `/api/BloodBank/request`

Allows verified users (doctors, patients, or hospital admins) to submit an urgent appeal for blood donation.

#### 🛡️ Authorization
Requires a valid **Bearer Token**.

#### 📥 Request Body
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `BloodType` | `string` | **Yes** | The required blood type (e.g., `A+`, `O-`, `AB+`). |
| `HospitalName` | `string` | **Yes** | Name of the medical facility where the patient is located. |
| `ContactNumber` | `string` | **Yes** | Direct phone number for coordination. |
| `UrgencyLevel` | `string` | No | Default: `High`. Options: `Low`, `Medium`, `High`, `Critical`. |

#### 📤 Response (200 OK)
```json
{
  "Success": true,
  "Message": "Blood request broadcasted",
  "Data": {
    "Id": 15,
    "BloodType": "O-",
    "HospitalName": "Al-Shifa Hospital",
    "UrgencyLevel": "Critical",
    "ContactNumber": "0599123456",
    "CreatedAt": "2025-12-11T16:30:00Z"
  }
}
```

---

### 2. 📋 Get Active Requests
> **GET** `/api/BloodBank/active`

Retrieves a real-time feed of all unfulfilled blood requests, sorted by urgency and creation date.

#### 🛡️ Authorization
**Public Access** (No token required). This design choice ensures that anyone can check for needs without barriers to entry.

#### 📥 Parameters
*   `Accept-Language` (Header): `en-US` or `ar-PS` (Optional).

#### 📤 Response (200 OK)
```json
{
  "Success": true,
  "Message": null,
  "Data": [
    {
      "Id": 15,
      "BloodType": "O-",
      "HospitalName": "Al-Shifa Hospital",
      "UrgencyLevel": "Critical",
      "ContactNumber": "0599123456",
      "CreatedAt": "2025-12-11T16:30:00Z"
    },
    {
      "Id": 14,
      "BloodType": "A+",
      "HospitalName": "Nasser Medical Complex",
      "UrgencyLevel": "High",
      "ContactNumber": "0599000000",
      "CreatedAt": "2025-12-11T15:45:00Z"
    }
  ]
}
```

---

## 💻 Code Implementation (SOLID)

We utilized the **Interface Segregation Principle (ISP)** by creating a specific contract `IBloodBankService` rather than stuffing these methods into a general `ServiceService`.

### DTO Validation (`CreateBloodRequestDto`)
We enforce strict data integrity using Data Annotations before the data hits the service layer.

```csharp
public class CreateBloodRequestDto
{
    [Required]
    [RegularExpression("^(A|B|AB|O)[+-]$", ErrorMessage = "Invalid blood type (e.g., A+, O-)")]
    public string BloodType { get; set; } = string.Empty;

    [Required]
    public string HospitalName { get; set; } = string.Empty;

    [Required]
    [Phone]
    public string ContactNumber { get; set; } = string.Empty;

    public string UrgencyLevel { get; set; } = "High";
}
```

---

## 🔮 Future Roadmap

1.  **Geo-Fencing Notifications:** Using the `LocationService`, we plan to send Push Notifications via SignalR only to donors within a 5km radius of the hospital.
2.  **Donor Matching Algorithm:** Automatically match requests with the `PatientHealthProfile` (Blood Type field) of registered users.
3.  **Verification Layer:** Adding a step for NGO admin verification to prevent spam requests.

---
*Documentation for HealthAid API v1.0*
```