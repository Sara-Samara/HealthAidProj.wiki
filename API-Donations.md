# API Resource: Donations Management

**Controller:** `DonationsController`
**Base Route:** `/api/Donations`

This resource manages all donation-related operations, including contribution creation, retrieval, filtering, status updates, and statistical analysis. It adheres to RESTful conventions and leverages Role-Based Access Control (RBAC) for securing sensitive operations.

## 1. Data Transfer Objects (DTOs)

### 1.1. `DonationDto` (Response Model)

The standard model returned for donation details.

| Property | Type | Description |
| :--- | :--- | :--- |
| `DonationId` | `int` | Unique identifier for the donation. |
| `Amount` | `decimal` | The monetary value of the contribution. |
| `DonorName` | `string` | Computed name (displays "Anonymous" if `IsAnonymous` is true). |
| `DonorEmail` | `string?` | The donor's email address. |
| `DonorId` | `int?` | Foreign key to the Donor profile (optional). |
| `SponsorshipId` | `int` | ID of the target Sponsorship/Campaign. |
| `SponsorshipTitle` | `string` | The title/description of the sponsored item. |
| `DonationDate` | `DateTime` | Timestamp of the donation. |
| `PaymentMethod` | `string` | Method used for payment (e.g., `CreditCard`, `BankTransfer`). |
| `Status` | `string` | Current state of the donation (`Pending`, `Completed`, `Failed`, `Refunded`). |
| `DonationType` | `string` | Recurrence type (`OneTime`, `Monthly`, `Quarterly`, `Annual`). |
| `IsAnonymous` | `bool` | Indicates if the donor requested anonymity. |
| `TransactionId` | `string?` | External payment gateway transaction ID. |
| `Message` | `string?` | An optional message from the donor. |

### 1.2. `CreateDonationDto` (Request Payload)

Used for submitting a new donation via the `POST` endpoint.

| Property | Type | Description | Constraints |
| :--- | :--- | :--- | :--- |
| `Amount` | `decimal` | The donation amount. | **Required**, Must be > 0.01. |
| `PaymentMethod` | `string` | Payment channel. | **Required**, Must be one of: `CreditCard`, `BankTransfer`, `Cash`, `MobilePayment`, `Other`. |
| `DonationType` | `string` | Frequency of the donation. | **Required**, Must be one of: `OneTime`, `Monthly`, `Quarterly`, `Annual`. |
| `SponsorshipId` | `int` | The ID of the targeted sponsorship. | **Required**. |
| `DonorId` | `int?` | Optional ID for registered donors. | Optional. |
| `IsAnonymous` | `bool` | Flag for anonymous contribution. | Default: `false`. |
| `ReceiveUpdates` | `bool` | Donor consent for updates. | Default: `true`. |
| `Notes` | `string?` | Internal notes for the organization. | Optional. |
| `Message` | `string?` | A public-facing message. | Optional. |

### 1.3. `DonationFilterDto` (Query Parameters)

Used to filter, paginate, and sort the list of donations.

| Property | Type | Description | Defaults / Constraints |
| :--- | :--- | :--- | :--- |
| `SponsorshipId` | `int?` | Filter by Sponsorship ID. | Optional. |
| `Status` | `string?` | Filter by donation state. | Optional. |
| `FromDate` | `DateTime?` | Start date for the donation period. | Optional. |
| `MaxAmount` | `decimal?` | Upper limit for the donation amount. | Optional. |
| **`Page`** | `int` | Page number for pagination. | Default: **1**. |
| **`PageSize`** | `int` | Number of items per page. | Default: **10**. |
| **`SortBy`** | `string?` | Field to sort by (`amount`, `date`). | Default sorting is by `DonationId`. |
| **`SortDesc`** | `bool` | Sort direction. | Default: **true** (Descending). |

### 1.4. `DonationStatsDto` (Statistics Model)

Aggregated data for operational overview.

| Property | Type | Description |
| :--- | :--- | :--- |
| `TotalDonations` | `int` | Total number of all donations recorded. |
| `TotalAmountRaised` | `decimal` | Cumulative amount from *Completed* donations. |
| `CompletedDonationsCount` | `int` | Count of donations with a `Completed` status. |
| `PendingDonationsCount` | `int` | Count of donations with a `Pending` status. |
| `DonationsByMethod` | `Dictionary<string, decimal>` | Total amounts grouped by `PaymentMethod`. |
| `AverageDonationAmount` | `decimal` | Average amount of *Completed* donations. |

---

## 2. API Endpoints

### Summary of Operations

| Method | Path | Description | Authorization |
| :--- | :--- | :--- | :--- |
| **GET** | `/api/Donations` | Retrieve a filtered and paginated list of all donations. | `Admin`, `Manager` |
| **GET** | `/api/Donations/{id}` | Retrieve details for a specific donation. | `Authorized` |
| **POST** | `/api/Donations` | Create a new donation record. | `AllowAnonymous` |
| **PATCH** | `/api/Donations/{id}/status` | Update the status (state transition) of a donation. | `Admin`, `Manager` |
| **GET** | `/api/Donations/donor/{donorId}` | Retrieve all donations made by a specific donor. | `Admin`, `Donor` |
| **GET** | `/api/Donations/stats` | Retrieve aggregated donation statistics. | `Admin`, `Manager` |

### 2.1. List Donations

*   **Endpoint:** `GET /api/Donations`
*   **Purpose:** To support comprehensive reporting and analysis of all contributions.
*   **Query Parameters:** Leverages all fields from **`DonationFilterDto`**.
*   **Success Response (200 OK):**
    ```json
    {
      "Success": true,
      "Message": "Donations retrieved successfully",
      "Data": {
        "Items": [ { ...DonationDto... }, ... ],
        "TotalCount": 150,
        "Page": 1,
        "PageSize": 10
      }
    }
    ```

### 2.2. Create Donation

*   **Endpoint:** `POST /api/Donations`
*   **Purpose:** To process the submission of a new contribution.
*   **Authorization:** **`AllowAnonymous`** (Permits public use, often integrated with a payment gateway).
*   **Request Body:** **`CreateDonationDto`** (JSON Payload).
*   **Success Response (201 Created):**
    ```json
    {
      "Success": true,
      "Message": "Donation created successfully",
      "Data": { ...DonationDto... }
    }
    ```

### 2.3. Get Donation Details

*   **Endpoint:** `GET /api/Donations/{id}`
*   **Purpose:** To fetch the specific details of a single donation record.
*   **Path Parameter:** `id` (int).
*   **Success Response (200 OK):** `ApiResponse<DonationDto>`
*   **Failure Response (404 Not Found):** If the ID does not correspond to an existing donation.

### 2.4. Update Donation Status (State Transition)

*   **Endpoint:** `PATCH /api/Donations/{id}/status`
*   **Purpose:** Critical administrative function to confirm payment status, mark as complete, or handle refunds/failures. **This function triggers updates to the `Sponsorship` goal and `Donor` history when the status transitions to `Completed`.**
*   **Authorization:** **`Admin`, `Manager`**
*   **Path Parameter:** `id` (int).
*   **Request Body:** **`UpdateDonationStatusDto`** (JSON Payload).
*   **Success Response (200 OK):** `ApiResponse<DonationDto>`

### 2.5. Get Donor History

*   **Endpoint:** `GET /api/Donations/donor/{donorId}`
*   **Purpose:** To retrieve a list of all donations associated with a specific Donor profile.
*   **Authorization:** **`Admin`, `Donor`** (Donor typically checks their own history).
*   **Path Parameter:** `donorId` (int).
*   **Success Response (200 OK):** `ApiResponse<List<DonationDto>>`

### 2.6. Get Donation Statistics

*   **Endpoint:** `GET /api/Donations/stats`
*   **Purpose:** To provide a high-level summary of the contribution ecosystem.
*   **Authorization:** **`Admin`, `Manager`**
*   **Success Response (200 OK):** `ApiResponse<DonationStatsDto>`