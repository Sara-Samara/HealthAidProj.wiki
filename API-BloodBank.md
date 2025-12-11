# API Resource: Blood Bank Requests

**Controller:** `BloodBankController`
**Base Route:** `/api/BloodBank`

This resource facilitates the broadcasting and retrieval of urgent blood donation requests within the healthcare network. It connects hospitals or authorized personnel with potential blood donors.

## 1. Authorization

| Endpoint | Authorization Policy | Description |
| :--- | :--- | :--- |
| `POST /request` | **`[Authorize]` (Authenticated User)** | Only authenticated users (e.g., hospital staff, authorized managers) can create a new blood request. |
| `GET /active` | **None Required** | Public access to view active blood requests to maximize visibility for potential donors. |

---

## 2. Data Transfer Objects (DTOs)

### 2.1. `BloodRequestDto` (Response Model)

The model used to represent an active or newly created blood request.

| Property | Type | Description |
| :--- | :--- | :--- |
| `Id` | `int` | Unique identifier for the blood request. |
| `BloodType` | `string` | The required blood type (e.g., `A+`, `O-`, `AB+`). |
| `HospitalName` | `string` | The name of the hospital or facility requiring the blood. |
| `UrgencyLevel` | `string` | The severity of the need (e.g., `High`, `Critical`). |
| `ContactNumber` | `string` | The direct contact number for the requesting party. |
| `CreatedAt` | `DateTime` | Timestamp of when the request was posted. |

### 2.2. `CreateBloodRequestDto` (Request Payload)

The data required to submit a new blood request.

| Property | Type | Description | Constraints |
| :--- | :--- | :--- | :--- |
| `BloodType` | `string` | The required blood type. | **Required**. Must follow the format: (A, B, AB, O) followed by (+ or -). |
| `HospitalName` | `string` | The hospital making the request. | **Required**. |
| `ContactNumber` | `string` | The primary contact number for coordination. | **Required**. Must be a valid phone format. |
| `UrgencyLevel` | `string` | The priority of the request. | Default: `"High"`. (Expected values: `Low`, `Medium`, `High`, `Critical`). |

---

## 3. Endpoints Detail

### 3.1. Create New Blood Request

*   **Endpoint:** `POST /api/BloodBank/request`
*   **Purpose:** To submit and broadcast a new urgent need for a specific blood type. The request is automatically linked to the authenticated user's ID as the `RequesterId`.
*   **Authorization:** **`[Authorize]`**
*   **Request Body:** **`CreateBloodRequestDto`** (JSON Payload).
*   **Request Body Example:**
    ```json
    {
      "BloodType": "O+",
      "HospitalName": "City General Hospital",
      "ContactNumber": "+972590001111",
      "UrgencyLevel": "Critical"
    }
    ```
*   **Success Response (200 OK):**
    ```json
    {
      "Success": true,
      "Message": "Blood request broadcasted",
      "Data": { ...BloodRequestDto... }
    }
    ```

### 3.2. Get Active Blood Requests

*   **Endpoint:** `GET /api/BloodBank/active`
*   **Purpose:** To retrieve a list of all current blood requests that have not yet been fulfilled (`IsFulfilled = false`). This list is crucial for donors.
*   **Authorization:** **None Required (`AllowAnonymous`)**
*   **Success Response (200 OK):**
    ```json
    {
      "Success": true,
      "Message": "string",
      "Data": [ { ...BloodRequestDto... }, { ...BloodRequestDto... }, ... ]
    }
    ```
*   **Sorting:** Requests are sorted by `CreatedAt` date in descending order (newest first).

---

## 4. Internal Business Logic

*   **Request Status:** A request starts with `IsFulfilled = false`. The system assumes an external or administrative process will eventually mark the request as fulfilled.
*   **Requester Tracking:** The `RequesterId` (the `UserId` of the person who posted the request) is captured internally for accountability and auditing.
*   **Validation:** Strict validation is applied to `BloodType` to ensure accuracy (e.g., only valid types like `A+` or `O-` are accepted).