# API Resource: Donors Management

**Controller:** `DonorsController`
**Base Route:** `/api/Donors`

This resource facilitates the management, retrieval, and analysis of all donor profiles, including associated metrics like total donated amount and contribution history.

## 1. Data Transfer Objects (DTOs)

### 1.1. `DonorDto` (Response Model)

The detailed profile returned for a donor record.

| Property | Type | Description |
| :--- | :--- | :--- |
| `DonorId` | `int` | Unique identifier for the donor profile. |
| `Organization` | `string` | The organization or formal name of the donor. |
| `TotalDonated` | `decimal` | Cumulative sum of all completed donations from this donor. |
| `UserId` | `int?` | Foreign key to the associated user account (if registered). |
| `DonorName` | `string` | The full name of the user (`FirstName LastName`) linked via `UserId`. |
| `Email` | `string` | The email address of the linked user. |
| `DonationCount` | `int` | The total number of donations made by this donor. |
| `JoinedAt` | `DateTime` | Timestamp indicating when the linked user account was created. |

### 1.2. `CreateDonorDto` (Request Payload - Creation)

Used to register a new donor profile, linking it to an existing user account.

| Property | Type | Description | Constraints |
| :--- | :--- | :--- | :--- |
| `Organization` | `string` | The name under which the donor will be registered. | **Required**, Length: 2-100 characters. |
| `UserId` | `int` | The ID of the authenticated user to link the donor profile to. | **Required**. (Must be a valid, unlinked User ID). |

### 1.3. `UpdateDonorDto` (Request Payload - Update)

Used for modifying existing donor profile information.

| Property | Type | Description | Constraints |
| :--- | :--- | :--- | :--- |
| `Organization` | `string?` | The new organization/name for the donor. | Optional, Length: 2-100 characters. |

### 1.4. `DonorFilterDto` (Query Parameters)

Used for searching, filtering, and paginating the list of donor profiles.

| Property | Type | Description | Defaults / Sorting Options |
| :--- | :--- | :--- | :--- |
| `Search` | `string?` | Text search against `Organization` name or `DonorName`. | Optional. |
| `MinTotalDonated` | `decimal?` | Filters for donors who have donated at least this amount. | Optional. |
| `MaxTotalDonated` | `decimal?` | Filters for donors who have donated no more than this amount. | Optional. |
| **`Page`** | `int` | Page number for pagination. | Default: **1**. |
| **`PageSize`** | `int` | Number of records per page. | Default: **10**. |
| **`SortBy`** | `string?` | Field to sort results by. | Options: `total`, `organization`. Default sort is by `DonorId`. |
| **`SortDesc`** | `bool` | Sort direction. | Default: **false** (Ascending). |

---

## 2. API Endpoints

### Summary of Operations and Access Control

| Method | Path | Description | Required Roles |
| :--- | :--- | :--- | :--- |
| **GET** | `/api/Donors` | Retrieve a filtered and paginated list of all donors. | `Admin`, `Manager` |
| **GET** | `/api/Donors/{id}` | Retrieve details for a specific donor profile. | `Authorized` |
| **POST** | `/api/Donors` | Create a new donor profile linked to a user. | `Admin`, `Donor` |
| **PUT** | `/api/Donors/{id}` | Update an existing donor profile's details. | `Admin`, `Donor` |
| **DELETE** | `/api/Donors/{id}` | Permanently delete a donor profile. | `Admin` |
| **GET** | `/api/Donors/top` | Retrieve a list of the top donors by total amount donated. | `AllowAnonymous` |

### 2.1. List and Filter Donors

*   **Endpoint:** `GET /api/Donors`
*   **Purpose:** Comprehensive list retrieval with powerful search and filtering capabilities.
*   **Query Parameters:** All fields from **`DonorFilterDto`**.
*   **Success Response (200 OK):** `ApiResponse<PagedResult<DonorDto>>`

### 2.2. Get Donor Profile by ID

*   **Endpoint:** `GET /api/Donors/{id}`
*   **Purpose:** Fetch the full profile details for a single donor.
*   **Path Parameter:** `id` (int, `DonorId`).
*   **Success Response (200 OK):** `ApiResponse<DonorDto>`
*   **Failure Response (404 Not Found):** If the `DonorId` does not exist.

### 2.3. Create Donor Profile

*   **Endpoint:** `POST /api/Donors`
*   **Purpose:** Register a user as a formal donor, enabling tracking of their contributions.
*   **Request Body:** **`CreateDonorDto`** (JSON Payload).
*   **Success Response (201 Created):** `ApiResponse<DonorDto>` (Returns the newly created profile).
*   **Failure Responses (400 Bad Request):**
    *   If `UserId` is not found.
    *   If the user associated with `UserId` is already registered as a donor.

### 2.4. Update Donor Profile

*   **Endpoint:** `PUT /api/Donors/{id}`
*   **Purpose:** Modify editable fields (e.g., Organization name) on a donor profile.
*   **Path Parameter:** `id` (int, `DonorId`).
*   **Request Body:** **`UpdateDonorDto`** (JSON Payload).
*   **Success Response (200 OK):** `ApiResponse<DonorDto>` (Returns the updated profile).
*   **Failure Response (404 Not Found):** If the `DonorId` does not exist.

### 2.5. Delete Donor Profile

*   **Endpoint:** `DELETE /api/Donors/{id}`
*   **Purpose:** Remove a donor profile from the system.
*   **Path Parameter:** `id` (int, `DonorId`).
*   **Success Response (200 OK):** `ApiResponse<object>` with a success message.
*   **Failure Response (404 Not Found):** If the `DonorId` does not exist.

### 2.6. Get Top Donors

*   **Endpoint:** `GET /api/Donors/top`
*   **Purpose:** Retrieve a list of the highest contributors, ranked by `TotalDonated` amount.
*   **Authorization:** **`AllowAnonymous`** (Publicly visible leaderboard).
*   **Query Parameter:** `count` (int, optional, Default: 5). Specifies the number of top donors to retrieve.
*   **Success Response (200 OK):** `ApiResponse<List<DonorDto>>`