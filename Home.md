# 🏥 HealthAid: Digital Healthcare Platform Documentation

![Version](https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Production%20Ready-success?style=for-the-badge)
![Platform](https://img.shields.io/badge/Tech-.NET%208%20Web%20API-purple?style=for-the-badge)
![Secure](https://img.shields.io/badge/Security-JWT%20%26%20RBAC-red?style=for-the-badge)

---

## 🌟 Overview
**HealthAid** is an advanced, enterprise-grade backend system designed to provide a digital lifeline for the healthcare sector in Palestine. Amidst infrastructure challenges and limited accessibility, HealthAid bridges the gap between **Patients**, **Medical Professionals**, **Humanitarian NGOs**, and **Donors**.

This documentation serves as the comprehensive guide for developers, integrators, and stakeholders to understand the system's architecture, capabilities, and API usage.

> **Project Context:** Advanced Software Engineering Capstone Project | **Dr. Amjad AbuHassan**

---

## 🗺️ API Reference Index

Explore the detailed documentation for each module by clicking the links below. Each section represents a specific domain within the HealthAid ecosystem.

### 🔐 Identity & Security Module
*Core authentication and user profile management.*
| API Group | Description |
| :--- | :--- |
| **[🔐 Authentication](API-Authentication)** | Login, Register, Refresh Tokens, Password Management. |
| **[👤 User Management](API-Users)** | Admin controls, User listing, Account activation/deactivation. |
| **[🩺 Doctor Profiles](API-Doctors)** | Professional details, Licensing, Bio, Availability toggles. |
| **[🤒 Patient Profiles](API-Patients)** | Medical history, Blood types, Insurance details. |
| **[🏢 Donors](API-Donors)** | Donor profiles and contribution tracking. |

### 🏥 Clinical Operations Module
*The heart of the medical process, connecting doctors with patients.*
| API Group | Description |
| :--- | :--- |
| **[📅 Appointments](API-Appointments)** | Booking, Rescheduling, Confirming, and Canceling visits. |
| **[📝 Consultations](API-Consultations)** | Medical session records, Diagnosis notes, Duration tracking. |
| **[💊 Prescriptions](API-Prescriptions)** | Issuing digital prescriptions and tracking refills. |
| **[🧪 Medicine Requests](API-MedicineRequests)** | Patient requests for specific unavailable medications. |
| **[🧠 Mental Support](API-MentalSupport)** | Specialized sessions for trauma and psychological support. |
| **[🏨 Medical Facilities](API-MedicalFacilities)** | Hospitals/Clinics management, Reviews, and Geo-search. |

### 🚨 Emergency & IoT Module
*Real-time response systems for critical situations.*
| API Group | Description |
| :--- | :--- |
| **[🆘 Emergency System](API-Emergency)** | Triggering SOS, Dispatching Responders, Case logging. |
| **[📍 Location Services](API-Location)** | GPS Tracking, Service Areas, Distance calculations. |
| **[📢 Public Alerts](API-PublicAlerts)** | Broadcasting health warnings to specific regions. |
| **[⌚ IoT Vitals](API-Vitals)** | Syncing data from wearable devices (Heart rate, Oxygen). |
| **[🩸 Blood Bank](API-BloodBank)** | Urgent blood requests and donor matching. |

### 🤝 Humanitarian Aid & Logistics
*Managing funds, resources, and field missions.*
| API Group | Description |
| :--- | :--- |
| **[🎗️ Sponsorships](API-Sponsorships)** | Medical cases requiring financial adoption. |
| **[💸 Donations](API-Donations)** | Processing contributions and linking them to cases. |
| **[💳 Payment Gateway](API-Payments)** | Stripe integration for real-time payments. |
| **[🧾 Transactions](API-Transactions)** | Financial audit trails and history. |
| **[📦 Equipment](API-Equipment)** | Medical device inventory and loaning status. |
| **[🕊️ NGOs](API-NGOs)** | NGO profiles and verification status. |
| **[🚚 NGO Missions](API-NGOMissions)** | Field missions, volunteering, and aid distribution. |

### 🧠 Intelligence & Core Utilities
*Advanced features powering the platform.*
| API Group | Description |
| :--- | :--- |
| **[🤖 AI Services](API-AI-Services)** | Symptom Checker (OpenAI integration) & smart analysis. |
| **[📊 Analytics](API-Analytics)** | System-wide dashboards, User activity logs. |
| **[💡 Recommendations](API-Recommendations)** | Doctor-Patient matching algorithm. |
| **[💊 Pharmacy Inventory](API-Pharmacy)** | Stock tracking and medicine search. |
| **[💬 Communication](API-Communication)** | Secure Chat (Messages) and System Notifications. |
| **[📂 File Management](API-Files)** | Uploading Medical Reports, X-Rays, and Images. |
| **[⭐ Ratings](API-Ratings)** | Feedback system for doctors and services. |
| **[🔄 Offline Sync](API-Synchronization)** | Handling data synchronization for low-connectivity areas. |
| **[🔧 General Services](API-GeneralServices)** | Miscellaneous platform services lookup. |

---

## 🚀 Getting Started for Developers

### Base URL
All API endpoints are prefixed with `/api`.
```http
Development: https://localhost:7068/api
Production:  https://api.healthaid.ps/api (Example)