# Overview



The Equipment API provides a full suite of CRUD, maintenance, analytics, and search features for managing medical equipment inside NGOs and organizations.

This controller requires authorization, and many endpoints are restricted to Admin and NGOManager roles.



# Authorization



Most endpoints require a valid JWT.

Administrative operations (create, update, delete, maintenance, transfer, and stats) require:



* **Admin**
* **NGOManager (for some actions)**



## Base Route

```/api/equipment```



## Endpoints Overview

### 1\. Get All Equipment (with filtering + pagination)



**GET** `/api/equipment`



Returns paginated equipment with filters such as type, condition, location, NGO ID, etc.



#### Response



`200 OK` — `PagedResult<EquipmentDto>`




### 2\. Get Equipment by ID



GET `/api/equipment/{id}`



Returns the equipment with the specified ID.



**Response**



`200 OK` — Equipment found



`404 Not` Found — Not found



### 3\. Create Equipment



**POST** `/api/equipment`

**Roles**: Admin, NGOManager



Creates a new equipment item.



#### Response



`201 Created` — Returns the newly created equipment.



### 4\. Update Equipment



**PUT** `/api/equipment/{id}`

**Roles**: Admin, NGOManager



Updates equipment details.



**Response**



* `200 OK`
* `404 Not Found`



### 5\. Schedule Maintenance for Equipment



**PATCH** `/api/equipment/{id}/maintenance`

**Roles**: Admin, NGOManager



Sets or updates maintenance schedule.



### 6\. Transfer Equipment



**PATCH** `/api/equipment/{id}/transfer`

**Roles**: Admin, NGOManager



Moves equipment to another location or NGO.



### 7\. Delete Equipment



**DELETE** `/api/equipment/{id}`

Roles: Admin, NGOManager



Deletes a single equipment item.



### 8\. Delete All Equipment for an NGO



**DELETE** `/api/equipment/ngo/{ngoId}`

**Roles**: Admin



Deletes all equipment belonging to a specific NGO.



### 9\. Get Equipment by Type



**GET** `/api/equipment/type/{type}`



Returns equipment filtered by type (e.g., monitors, beds, ventilators).



### 10\. Get Equipment by Location



**GET** `/api/equipment/location/{location}`



Returns equipment located in the specified location.



### 11\. Get Critical Equipment



**GET** `/api/equipment/critical`

**Roles**: Admin, NGOManager



Returns equipment that is in poor condition or requires urgent action.



### 12\. Get Equipment Needing Maintenance



**GET** `/api/equipment/maintenance-needed`

**Roles**: Admin, NGOManager



Lists equipment currently due for maintenance.



### 13\. Equipment Statistics



**GET** `/api/equipment/stats`

**Roles**: Admin, NGOManager



Provides summary statistics such as:



* total equipment
* equipment by type
* equipment under maintenance
* critical equipment



### 14\. Count Equipment for NGO



**GET** `/api/equipment/count/ngo/{ngoId}`



Returns an integer count of all equipment belonging to a specific NGO.



### 15\. Bulk Update



**PATCH** `/api/equipment/bulk-update`

**Roles**: Admin, NGOManager



Updates multiple equipment items in one request (condition, location, etc.).



### 16\. Search Equipment



**GET** `/api/equipment/search/{searchTerm}`



Performs keyword search on equipment name, type, NGO, and location.



# DTO Models Used



The controller relies on:

* `EquipmentDto`
* `CreateEquipmentDto`
* `UpdateEquipmentDto`
* `MaintenanceScheduleDto`
* `EquipmentTransferDto`
* `BulkEquipmentUpdateDto`
* `PagedResult<>`
* `ApiResponse<>`





# Logging \& Error Handling



All actions use dependency-injected `ILogger<EquipmentController>` for structured logging.



The controller always returns a structured `ApiResponse<T>` object with:



* `Success`
* `Message`
* `Data`



# Example Request (Create Equipment)

```
POST /api/equipment
Content-Type: application/json
Authorization: Bearer <token>

{
"name": "Ultrasound Machine",
"type": "Diagnostic",
"condition": "Good",
"location": "Clinic A",
"ngoId": 12
}
```



