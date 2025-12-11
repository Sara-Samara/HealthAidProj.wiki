# 🤖 AI Services & Symptom Checker

![Status](https://img.shields.io/badge/Status-Active-success)
![Auth](https://img.shields.io/badge/Auth-Bearer%20Token-blue)
![Logic](https://img.shields.io/badge/Logic-Rule--Based%20Inference-orange)

---

## 🌟 Overview
The **AI Services Module** acts as the first line of defense in the HealthAid ecosystem. It provides an intelligent **Symptom Checker** designed to triage patients before they book a consultation.

In a crisis context (like Gaza), medical resources are scarce. This service helps reduce the load on doctors by:
1.  **Identifying Critical Emergencies:** Immediately directing patients with severe symptoms (e.g., chest pain) to the Emergency API.
2.  **Providing Self-Care Advice:** Offering preliminary guidance for common ailments (flu, headaches).
3.  **Routing:** Suggesting the appropriate specialist for ambiguous symptoms.

---

## 🏗️ Architectural Design

The AI module is built using the **Strategy Pattern** via Dependency Injection.

*   **Interface (`IAiService`):** Defines the contract for symptom analysis.
*   **Implementation (`AiService`):** Currently implements a **Rule-Based Inference Engine** (Keyword Analysis) to simulate AI responses with low latency and zero cost.
*   **Scalability:** Thanks to this architecture, the current logic can be swapped for a Live LLM (e.g., OpenAI/ChatGPT) implementation in the future by simply creating a new class `OpenAiService` that implements `IAiService`, without changing a single line in the Controller.

### 🧠 Logic Flowchart
The following diagram illustrates how the current engine processes patient inputs:

```mermaid
graph TD
    Start([User Input: Symptoms]) --> Process[Normalize & Tokenize String]
    Process --> CheckCritical{Contains 'Chest Pain' or 'Heart'?}
    
    CheckCritical -- Yes --> CriticalAlert[🔴 Return CRITICAL ALERT: Trigger SOS]
    CheckCritical -- No --> CheckViral{Contains 'Fever' or 'Headache'?}
    
    CheckViral -- Yes --> ViralAdvice[🟠 Return Viral/Flu Advice]
    CheckViral -- No --> CheckStomach{Contains 'Stomach' or 'Pain'?}
    
    CheckStomach -- Yes --> StomachAdvice[🟡 Return Gastro Advice]
    CheckStomach -- No --> GeneralAdvice[🔵 Return General Consultation Recommendation]
```

---

## 🔌 Endpoint Reference

### 🩺 Analyze Symptoms
**`POST /api/Ai/check-symptoms`**

Analyzes the raw text description of symptoms provided by the patient and returns actionable medical advice.

#### 🛡️ Authorization
Requires a valid Bearer Token (Any authenticated user can use this).

#### 📥 Request Body
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `body` | `string` | **Yes** | A raw string describing the patient's condition (e.g., "I have a high fever and headache"). |

#### 📤 Responses

**1. ✅ 200 OK - Successful Analysis**
Returns the medical advice wrapped in the standard `ApiResponse`.

```json
{
  "Success": true,
  "Message": null,
  "Data": "Based on your symptoms (Headache/Fever), you might be experiencing a viral infection or flu. Recommendation: Rest, stay hydrated, and consult a General Practitioner if temperature exceeds 39°C."
}
```

**2. 🚨 200 OK - Critical Warning**
If keywords like "Heart" or "Chest Pain" are detected.

```json
{
  "Success": true,
  "Message": null,
  "Data": "CRITICAL ALERT: Chest pain can be serious. Please trigger an EMERGENCY ALERT immediately using the SOS feature in the app."
}
```

---

## 💻 Code Implementation

The system adheres to **SOLID Principles**:

*   **SRP (Single Responsibility):** The `AiController` only handles HTTP requests, while `AiService` contains the analysis logic.
*   **DIP (Dependency Inversion):** The Controller depends on the abstraction `IAiService`, not the concrete class.

### Service Logic Snippet (`AiService.cs`)
```csharp
public async Task<string> AnalyzeSymptomsAsync(string symptoms)
{
    // Simulating AI Processing Latency
    await Task.Delay(1000);

    var input = symptoms.ToLower();

    // Critical Path
    if (input.Contains("chest pain") || input.Contains("heart"))
        return "CRITICAL ALERT: Chest pain can be serious...";

    // Viral Path
    if (input.Contains("headache") || input.Contains("fever"))
        return "Based on your symptoms...";

    // Default Path
    return "Your symptoms have been noted. It is recommended to book a consultation...";
}
```

---

## 🔮 Future Roadmap
To enhance this module in Phase 2, we plan to integration **Azure OpenAI Service**:

1.  **Context Awareness:** Understanding "I don't have a headache" (current keyword search might flag this incorrectly).
2.  **Multi-turn Conversation:** Allowing the AI to ask follow-up questions.
3.  **Medical Entity Linking:** Mapping symptoms to SNOMED CT codes for better record-keeping.


هذا توثيق احترافي وشامل لصفحة **Donors Module** في الـ Wiki.

ركزت هنا على كيفية إدارة بيانات المتبرعين وربطها بالتبرعات، موضحاً أن هذا المودل هو "العمود الفقري المالي" للنظام، وهو ما يعزز الشفافية والمصداقية.

انسخي الكود التالي وأنشئي صفحة جديدة في الـ Wiki بعنوان: **`API-Donors`**

***

```markdown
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

 **[🏠 Return to Home](Home)** 
</div>

---
*Documentation for HealthAid API v1.0*
```