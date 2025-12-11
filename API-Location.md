# API Resource: Location Services

**Controller:** `LocationController`
**Base Route:** `/api/Location`

This resource is dedicated to managing and utilizing geographical data, including tracking user locations, defining service zones, and identifying nearby emergency services.

## 1. Authorization

| Constraint | Description |
| :--- | :--- |
| **Authentication** | **None Required.** All endpoints in this controller are accessible without authentication, based on the provided source code. |
| **Header** | **`Accept-Language`**: (Optional) Used to specify the preferred language for response messages (e.g., `en-US`, `ar-PS`). |

---

## 2. Data Transfer Objects (DTOs)

### 2.1. `UserLocationDto` (User Location Response)

Details of a user's recorded location point.

| Property | Type | Description |
| :--- | :--- | :--- |
| `Id` | `int` | Unique identifier for the location record. |
| `UserId` | `int` | The ID of the user whose location is recorded. |
| `Latitude` | `decimal` | Geographical latitude. |
| `Longitude` | `decimal` | Geographical longitude. |
| `Address` | `string` | Human-readable address string. |
| `City` | `string?` | City name. |
| `Region` | `string?` | Region or state name. |
| `LocationType` | `string` | Type of location (e.g., "Current," "Home," "Work"). |
| `IsPrimary` | `bool` | Flag indicating if this is the user's primary/default location. |
| `CreatedAt` | `DateTime` | Timestamp of the location record creation. |

### 2.2. `UpdateUserLocationDto` (User Location Request)

Used for submitting a user's new or updated location data.

| Property | Type | Description | Constraints |
| :--- | :--- | :--- | :--- |
| `UserId` | `int` | The user ID. | **Required**. |
| `Latitude` | `decimal` | Geographical latitude. | **Required**. |
| `Longitude` | `decimal` | Geographical longitude. | **Required**. |
| `Address` | `string` | Address string. | Optional. |
| `Accuracy` | `decimal?` | GPS accuracy in meters. | Optional. |
| `LocationType` | `string` | Type of location being saved. | Default: `"Current"`. |
| `IsPrimary` | `bool` | Set this location as primary. (Will deactivate all other primary locations for the user). | Default: `false`. |

### 2.3. `ServiceAreaDto` (Service Area Response)

Details of a defined operational or service zone.

| Property | Type | Description |
| :--- | :--- | :--- |
| `Id` | `int` | Unique identifier. |
| `AreaName` | `string` | Friendly name of the area. |
| `Latitude` | `decimal?` | Center latitude of the area. |
| `Longitude` | `decimal?` | Center longitude of the area. |
| `Radius` | `decimal` | Defines the size of the area in kilometers (km). |
| `IsActive` | `bool` | Indicates if the area is currently operational. |

### 2.4. `CreateServiceAreaDto` (Service Area Request)

Used to define a new operational zone for the organization.

| Property | Type | Description | Constraints |
| :--- | :--- | :--- | :--- |
| `AreaName` | `string` | Friendly name of the area. | **Required**. |
| `Latitude` | `decimal?` | Center latitude. | Optional. |
| `Longitude` | `decimal?` | Center longitude. | Optional. |
| `Radius` | `decimal` | The coverage radius in km. | Default: `10.00m`. |
| `Description` | `string` | Full description of the service area. | Optional. |

### 2.5. `EmergencyServicesResponseDto` (Emergency Services Aggregated Response)

A consolidated response containing nearby critical services.

| Property | Type | Description |
| :--- | :--- | :--- |
| `Hospitals` | `List<MedicalFacilityDto>` | A list of nearby hospital facilities. |
| `EmergencyResponders` | `List<EmergencyResponderDto>` | A list of available emergency personnel nearby. |

---

## 3. Endpoints Detail

### 3.1. Update User Location

*   **Endpoint:** `POST /api/Location/update`
*   **Purpose:** Records or updates a user's geographical coordinates and associated location details. If `IsPrimary` is true, previous primary locations for the user are demoted.
*   **Request Body:** **`UpdateUserLocationDto`** (JSON Payload).
*   **Success Response (200 OK):** `ApiResponse<UserLocationDto>`

### 3.2. Get User Location History

*   **Endpoint:** `GET /api/Location/user/{userId}`
*   **Purpose:** Retrieves all recorded locations for a specific user, ordered by creation date (newest first).
*   **Path Parameter:** `userId` (int).
*   **Success Response (200 OK):** `ApiResponse<List<UserLocationDto>>`

### 3.3. Find Emergency Services Near Me

*   **Endpoint:** `GET /api/Location/emergency-services`
*   **Purpose:** Identifies and retrieves a list of available hospitals and nearby emergency responders within a specified radius.
*   **Query Parameters:**
    *   `latitude` (Required, decimal)
    *   `longitude` (Required, decimal)
    *   `radius` (Optional, decimal, Default: 5.00m) - Search distance in km.
*   **Success Response (200 OK):** `ApiResponse<EmergencyServicesResponseDto>`

### 3.4. Get All Service Areas

*   **Endpoint:** `GET /api/Location/service-areas`
*   **Purpose:** Retrieves a list of all active geographical service zones defined by the organization.
*   **Success Response (200 OK):** `ApiResponse<List<ServiceAreaDto>>`

### 3.5. Create New Service Area

*   **Endpoint:** `POST /api/Location/service-areas`
*   **Purpose:** Adds a new geographical service area (or zone) to the system's operational definitions.
*   **Request Body:** **`CreateServiceAreaDto`** (JSON Payload).
*   **Success Response (201 Created):** `ApiResponse<ServiceAreaDto>` (Returns the newly created service area).

**Note on Security:** In a production environment, the `POST /api/Location/service-areas` endpoint should typically be restricted to `Admin` or `Manager` roles, though the current implementation allows anonymous access.