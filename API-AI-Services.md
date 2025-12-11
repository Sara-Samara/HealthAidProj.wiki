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

---
*Documentation for HealthAid API v1.0*
```