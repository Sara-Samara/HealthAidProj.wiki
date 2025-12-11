# API Resource: AI Symptom Analysis

**Controller:** `AiController`
**Base Route:** `/api/Ai`

This resource provides preliminary diagnostic support by analyzing user-submitted symptoms using an internal AI service. It is designed to offer immediate, advisory health guidance.

## 1. Authorization

| Constraint | Description |
| :--- | :--- |
| **Authentication** | **Required (`[Authorize]`)**. Only authenticated (logged-in) users can access this endpoint. |

---

## 2. Endpoint: Check Symptoms

The primary function of the AI controller is to process a descriptive string of symptoms and return an immediate analysis and recommendation.

| Method | Path | Description |
| :--- | :--- | :--- |
| **POST** | `/api/Ai/check-symptoms` | Analyzes a string of user-reported symptoms to provide a preliminary health recommendation. |

### 2.1. Request Parameters

| Name | Location | Type | Description | Default Value | Constraints |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Accept-Language** | Header | `string` | Specifies the preferred language for the response message (e.g., `en-US`, `ar-PS`). | `en-US` | Optional. |
| **symptoms** | Body | `string` | A raw string containing the user's symptoms (e.g., `"persistent headache, mild fever, and nausea"`). | N/A | **Required.** Must be sent as a raw string in the request body (`application/json`). |

### 2.2. Request Body Example

The body is a direct string, encapsulated within the JSON payload type:

**Media Type:** `application/json`

```json
"I have a terrible headache, a high fever, and I feel dizzy."
```

### 2.3. Response Schema

The endpoint returns an `ApiResponse<string>` model, where the `Data` field contains the AI-generated health advice.

| HTTP Code | Description | Response Model | Schema |
| :--- | :--- | :--- | :--- |
| **200** | Success | `ApiResponse<string>` | Analysis successful; advice provided in the `Data` field. |

**Example Success Response (200 OK)**

```json
{
  "Success": true,
  "Message": "AI analysis complete.",
  "Data": "Based on your symptoms (Headache/Fever), you might be experiencing a viral infection or flu. Recommendation: Rest, stay hydrated, and consult a General Practitioner if temperature exceeds 39°C."
}
```

---

## 3. Business Logic Notes

The underlying `AiService.AnalyzeSymptomsAsync` function currently operates based on a preliminary, keyword-driven rule set.

1.  **Symptom Matching:** The service scans the input string for specific keywords.
    *   **High Priority:** Keywords like `chest pain` or `heart` trigger a **CRITICAL ALERT** message, urging the user to seek immediate emergency assistance.
    *   **Common Conditions:** Keywords like `headache` and `fever` lead to basic advice for viral infections/flu.
    *   **General Conditions:** Keywords like `stomach` or general `pain` lead to a general recommendation (e.g., see a Gastroenterologist).
2.  **Disclaimer:** If no specific keywords are matched, a generic recommendation to consult a General Practitioner is provided.

**⚠️ Disclaimer:** The results provided by this endpoint are **advisory only** and **not a substitute for professional medical diagnosis**. Users are always advised to consult a certified healthcare professional.