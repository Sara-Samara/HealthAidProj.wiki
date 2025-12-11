# 📍 Location Services & Geo-Intelligence

![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![Tech](https://img.shields.io/badge/Tech-Geo--Spatial%20Calculations-blue?style=for-the-badge)
![Utility](https://img.shields.io/badge/Utility-Core%20Infrastructure-gray?style=for-the-badge)

---

## 🌟 Overview
The **Location Services Module** is the navigational backbone of HealthAid. In a fragmented environment like Palestine, where movement can be restricted, knowing the precise location of resources and emergencies is not a luxury—it's a necessity.

This module handles all geospatial operations, including user tracking, service area definitions, and proximity-based searches for emergency response.

### 🎯 Key Objectives
1.  **Proximity Search:** Instantly finding the nearest hospitals and responders within a specific radius.
2.  **Live Tracking:** Updating user locations in real-time to ensure accurate service delivery.
3.  **Service Coverage:** Defining operational zones ("Service Areas") for NGOs and clinics.

---

## 🏗️ Technical Implementation

The system uses **Latitude/Longitude** coordinates to perform distance calculations using the [Haversine Formula](https://en.wikipedia.org/wiki/Haversine_formula) (or simplified spherical math for performance).

```mermaid
graph TD
    User([User App]) -->|GPS Data| API[Location Controller]
    API -->|Update Location| Service[Location Service]
    Service -->|Save Coords| DB[(Database)]
    
    Emergency([Emergency System]) -->|Request Nearby| Service
    Service -->|Calculate Distance| DB
    DB -->|Return Results < 5km| Emergency
```

---

## 🔌 Endpoint Reference

### 1. 📡 Update User Location
> **POST** `/api/Location/update`

Updates the current geolocation of a user (Patient, Doctor, or Responder). This is typically called periodically by the mobile app or when a critical action is performed.

#### 🛡️ Authorization
Requires a valid **Bearer Token**.

#### 📥 Request Body
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `UserId` | `int` | **Yes** | The ID of the user. |
| `Latitude` | `decimal` | **Yes** | GPS Latitude (e.g., 31.5000). |
| `Longitude` | `decimal` | **Yes** | GPS Longitude (e.g., 34.4667). |
| `IsPrimary` | `bool` | No | Set to `true` if this is the user's home address. |

#### 📤 Response (200 OK)
```json
{
  "Success": true,
  "Message": "Location updated successfully",
  "Data": {
    "Id": 101,
    "UserId": 5,
    "Latitude": 31.5204,
    "Longitude": 34.4560,
    "Address": "Al-Remal, Gaza",
    "LocationType": "Current",
    "IsPrimary": true,
    "CreatedAt": "2025-12-11T17:20:00Z"
  }
}
```

---

### 2. 🚑 Find Emergency Services
> **GET** `/api/Location/emergency-services`

A critical endpoint used by the SOS system to find nearby help. It scans both **Hospitals** (`MedicalFacilities`) and active **Responders** (`EmergencyResponders`).

#### 🛡️ Authorization
Requires a valid **Bearer Token**.

#### 📥 Query Parameters
| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `latitude` | `decimal` | - | Center point latitude. |
| `longitude` | `decimal` | - | Center point longitude. |
| `radius` | `decimal` | 5 | Search radius in Kilometers (km). |

#### 📤 Response (200 OK)
```json
{
  "Success": true,
  "Message": "Emergency services retrieved successfully",
  "Data": {
    "Hospitals": [
      {
        "Id": 1,
        "Name": "Al-Shifa Hospital",
        "Type": "Hospital",
        "Latitude": 31.5220,
        "Longitude": 34.4480,
        "Distance": "1.2 km" // Calculated on client or server
      }
    ],
    "EmergencyResponders": [
      {
        "Id": 55,
        "Name": "Dr. Ahmed (Mobile Unit)",
        "Type": "Paramedic",
        "Latitude": 31.5210,
        "Longitude": 34.4500,
        "IsAvailable": true
      }
    ]
  }
}
```

---

### 3. 🗺️ Manage Service Areas
> **POST** `/api/Location/service-areas`

(Admin/NGO) Defines a geographic zone where specific services are available (e.g., "Mobile Clinic Zone A").

#### 🛡️ Authorization
Requires `Admin` or `Manager` role.

#### 📥 Request Body
```json
{
  "AreaName": "North Gaza Relief Zone",
  "City": "Jabalia",
  "Latitude": 31.5300,
  "Longitude": 34.5000,
  "Radius": 10.0,
  "Description": "Zone covered by MSF teams this week."
}
```

---

## 💻 Logic Deep Dive: Distance Calculation

The core logic resides in `LocationService.cs`. To ensure performance without heavy database load, we filter active entities first, then calculate distances in memory (or via SQL Spatial types in production).

### The Math (Simplified Haversine)
```csharp
private static double CalculateDistance(decimal lat1, decimal lon1, decimal lat2, decimal lon2)
{
    double rLat1 = (double)lat1;
    double rLon1 = (double)lon1;
    // ... Math conversions ...
    
    // 6371 is Earth's radius in km
    return 6371 * Math.Asin(Math.Sqrt(a)); 
}
```

---

## 🔙 Navigation

<div align="center">

 **[🏠 Return to Home](Home)** 

</div>

*© 2025 HealthAid Project. All Rights Reserved.*
