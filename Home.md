# 🏥 HealthAid: Palestinian Digital Healthcare Platform

![Build Status](https://img.shields.io/badge/Build-Passing-success?style=for-the-badge&logo=github)
![Platform](https://img.shields.io/badge/Platform-.NET%208.0-purple?style=for-the-badge&logo=dotnet)
![Architecture](https://img.shields.io/badge/Architecture-N--Tier-blue?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-SQL%20Server-red?style=for-the-badge&logo=microsoftsqlserver)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 🌟 Executive Summary

**HealthAid** is a robust, enterprise-grade RESTful API designed to serve as the digital backbone for healthcare accessibility in Palestine. In response to the critical challenges facing the local healthcare infrastructure—including limited resources, mobility restrictions, and emergency crises—HealthAid leverages modern software engineering principles to bridge the gap between medical professionals, patients, humanitarian organizations, and donors.

This platform is not merely a scheduling tool; it is a **holistic ecosystem** managing the lifecycle of medical care, from emergency response and remote consultations to the logistical distribution of aid and equipment.

> **Academic Context:** This project was architected and developed as the Capstone Project for the **Advanced Software Engineering Course (Fall 2025)**, under the supervision of **Dr. Amjad AbuHassan**. It demonstrates the practical application of **SOLID principles**, **N-Tier Architecture**, and **Secure API Design**.

---

## 🎯 Problem Statement vs. Proposed Solution

| The Challenge (Problem) 📉 | The HealthAid Solution 🚀 |
| :--- | :--- |
| **Inaccessibility:** Patients in remote or besieged areas cannot reach hospitals physically. | **Telemedicine:** Secure, virtual consultation channels connecting patients with doctors globally. |
| **Resource Scarcity:** Lack of transparency in medicine and equipment availability. | **Digital Logistics:** Centralized tracking for medicine requests and medical equipment inventory. |
| **Emergency Response:** Delayed response times due to lack of location data. | **Geo-Spatial Alerts:** Real-time SOS alerts with precise geolocation to dispatch nearby responders. |
| **Funding Gaps:** Difficulty in tracking donations for specific medical cases. | **Sponsorship Management:** Transparent case-based sponsorship system with progress tracking. |

---

## 🌍 System Ecosystem Overview

The following diagram illustrates the high-level interaction between the system's stakeholders and the core API services.

```mermaid
graph TD
    subgraph Stakeholders
        P[Patient]
        D[Doctor]
        NGO[NGO / Aid Worker]
        Donor[Donor]
        Admin[System Admin]
    end

    subgraph "HealthAid API Core"
        Auth[Authentication & Security]
        
        subgraph "Clinical Services"
            Appt[Appointments]
            Cons[Consultations]
            Presc[Prescriptions]
        end
        
        subgraph "Emergency & Logistics"
            SOS[Emergency Alerts]
            Loc[Location Services]
            Equip[Equipment Mgmt]
        end
        
        subgraph "Humanitarian Aid"
            Spon[Sponsorships]
            Don[Donations]
            Fin[Transactions]
        end
    end

    P -->|Request Help| Auth
    D -->|Provide Care| Auth
    NGO -->|Manage Resources| Auth
    Donor -->|Fund Cases| Auth
    
    Auth --> Appt
    Auth --> SOS
    Auth --> Spon
```

---

## 👥 User Roles & Responsibilities

The system implements strict **Role-Based Access Control (RBAC)** to ensure data security and integrity.

| Role | Key Responsibilities | Access Level |
| :--- | :--- | :--- |
| **👨‍⚕️ Doctor** | Manage schedule, conduct consultations, issue prescriptions, write health guides. | `High` (Clinical Data) |
| **🤒 Patient** | Book appointments, request medicines, trigger emergency alerts, view medical history. | `Medium` (Personal Data) |
| **🏢 NGO** | Manage medical missions, track equipment, verify sponsorship cases. | `High` (Logistics Data) |
| **🤝 Donor** | Browse sponsorship cases, make donations, track transaction history. | `Low` (Financial Data) |
| **🛠️ Admin** | User management, system configuration, analytics dashboard oversight. | `Full Access` |

---

## 📚 Documentation Navigation

This Wiki is structured to provide a deep dive into every aspect of the engineering process. Please navigate through the following sections:

### 🏗️ [System Architecture](System-Architecture)
*   Detailed explanation of the **N-Tier Architecture**.
*   **Design Patterns** used (Repository Pattern, Dependency Injection).
*   **Technology Stack** justification (.NET 8, EF Core, SQL Server).

### 🗄️ [Database Design (ERD)](Database-Design-(ERD))
*   Full **Entity Relationship Diagram**.
*   Schema details for Users, Clinical, and Aid modules.
*   Relationships and constraints explanation.

### 🔌 [API Reference](API-Documentation)
*   Comprehensive list of **Endpoints**.
*   Request/Response examples.
*   Status codes and error handling standards.

### 🧠 [Key Features & Logic](Key-Features-&-Logic)
*   Deep dive into the **Business Logic**.
*   Algorithms for **Doctor Recommendations**.
*   Logic for **Geo-Spatial Emergency Response**.

### 🧪 [Testing Strategy](Testing-Strategy)
*   Overview of **Unit & Integration Testing**.
*   Validation scenarios using **Swagger** and **Postman**.
*   Security testing outcomes.

### 🚀 [Setup Guide](Setup-Guide)
*   Step-by-step instructions to clone, configure, and run the API locally.
*   Database migration and seeding instructions.

---

## 📞 Contact & Support

For technical inquiries regarding the API architecture or implementation details, please refer to the repository issues section or contact the development team.

*   **Lead Developer:** [Sara Samara](https://github.com/Sara-Samara)
*   **Repository:** [HealthAidProj](https://github.com/Sara-Samara/HealthAidProj)

---
*© 2025 HealthAid Project. All Rights Reserved.*