# 📘 HealthAid API Documentation

## 🏠 Home

**HealthAid API** is a comprehensive digital healthcare platform API built specifically for the Palestinian community. It is developed using **OpenAPI Specification (OAS) 3.0** and provides a wide range of healthcare management features aimed at improving accessibility, efficiency, and patient care.

### ✅ Key Features:

- **Appointment Management** – Schedule and manage patient and doctor appointments.
- **Medical Consultations** – Virtual and in-person consultations with status tracking.
- **Patient Management** – Register, update, and maintain patient records and medical summaries.
- **Medicines & Prescriptions** – Request medicines and manage prescriptions.
- **Mental Health Support** – Therapy and counseling sessions with specialists.
- **Emergency Services** – Alert system and responder tracking for urgent cases.
- **Medical Equipment** – Track, maintain, and transfer equipment between NGOs.
- **Sponsorships & Donations** – Fundraising campaigns for patients in need.
- **Analytics & Reports** – Detailed dashboards and statistical insights.
- **Notifications & Messaging** – Internal communication system between users.
- **Health Guides** – Multilingual health articles and guidance.

---

## 🔗 List of Endpoints

### 📊 [Analytics](./endpoints/analytics.md)
- `GET /api/Analytics/dashboard`
- `GET /api/Analytics/consultations`
- `POST /api/Analytics/activities`
- `GET /api/Analytics/activities`

### 📅 [Appointments](./endpoints/appointments.md)
- `GET /api/appointments`
- `POST /api/appointments`
- `GET /api/appointments/{id}`
- `PUT /api/appointments/{id}`
- `DELETE /api/appointments/{id}`
- `PATCH /api/appointments/{id}/reschedule`
- `PATCH /api/appointments/{id}/cancel`
- `PATCH /api/appointments/{id}/confirm`
- `PATCH /api/appointments/{id}/complete`
- `GET /api/appointments/stats`
- `GET /api/appointments/upcoming`
- `GET /api/appointments/doctor/{doctorId}`
- `GET /api/appointments/patient/{patientId}`
- `GET /api/Appointments/availability`

### 🔐 [Auth](./endpoints/auth.md)
- `POST /api/Auth/login`
- `POST /api/Auth/register`
- `POST /api/Auth/refresh-token`
- `POST /api/Auth/change-password`
- `POST /api/Auth/forgot-password`
- `POST /api/Auth/reset-password`
- `POST /api/Auth/verify-email`
- `POST /api/Auth/logout`

### 🩺 [Consultations](./endpoints/consultations.md)
- `GET /api/Consultations`
- `POST /api/Consultations`
- `GET /api/Consultations/{id}`
- `PUT /api/Consultations/{id}`
- `DELETE /api/Consultations/{id}`
- `PATCH /api/Consultations/{id}/status`
- `GET /api/Consultations/stats`
- `GET /api/Consultations/modes`
- `GET /api/Consultations/exists/{id}`

### 👨‍⚕️ [Doctors](./endpoints/doctors.md)
- `GET /api/Doctors`
- `POST /api/Doctors`
- `GET /api/Doctors/{id}`
- `PUT /api/Doctors/{id}`
- `DELETE /api/Doctors/{id}`
- `GET /api/Doctors/user/{userId}`
- `POST /api/Doctors/{id}/toggle-availability`
- `GET /api/Doctors/specializations`
- `GET /api/Doctors/stats`
- `GET /api/Doctors/available`
- `GET /api/Doctors/specialization/{specialization}`
- `GET /api/Doctors/check-license/{licenseNumber}`

### 🚨 [Emergency](./endpoints/emergency.md)
- `GET /api/Emergency`
- `GET /api/Emergency/{id}`
- `POST /api/Emergency/alert`
- `PUT /api/Emergency/{id}/assign-responder`
- `GET /api/Emergency/nearby-responders`
- `POST /api/Emergency/responders`

### 🏥 [Equipment](./endpoints/equipment.md)
- `GET /api/Equipment`
- `POST /api/Equipment`
- `GET /api/Equipment/{id}`
- `PUT /api/Equipment/{id}`
- `DELETE /api/Equipment/{id}`
- `PATCH /api/Equipment/{id}/maintenance`
- `PATCH /api/Equipment/{id}/transfer`
- `DELETE /api/Equipment/ngo/{ngoId}`
- `GET /api/Equipment/type/{type}`
- `GET /api/Equipment/location/{location}`
- `GET /api/Equipment/critical`
- `GET /api/Equipment/maintenance-needed`
- `GET /api/Equipment/stats`
- `GET /api/Equipment/count/ngo/{ngoId}`

### 📖 [HealthGuides](./endpoints/healthguides.md)
- `GET /api/HealthGuides`
- `POST /api/HealthGuides`
- `GET /api/HealthGuides/{id}`
- `PUT /api/HealthGuides/{id}`
- `DELETE /api/HealthGuides/{id}`
- `POST /api/HealthGuides/{id}/like`
- `PATCH /api/HealthGuides/{id}/toggle-publish`
- `GET /api/HealthGuides/categories`
- `GET /api/HealthGuides/languages`
- `GET /api/HealthGuides/stats`
- `GET /api/HealthGuides/popular`
- `GET /api/HealthGuides/{id}/related`

### 📍 [Location](./endpoints/location.md)
- `POST /api/Location/update`
- `GET /api/Location/user/{userId}`
- `GET /api/Location/emergency-services`
- `GET /api/Location/service-areas`
- `POST /api/Location/service-areas`

### 🏢 [MedicalFacility](./endpoints/medicalfacility.md)
- `GET /api/MedicalFacility`
- `POST /api/MedicalFacility`
- `GET /api/MedicalFacility/{id}`

### 💊 [MedicineRequests](./endpoints/medicinerequests.md)
- `GET /api/MedicineRequests`
- `POST /api/MedicineRequests`
- `GET /api/MedicineRequests/{id}`
- `PUT /api/MedicineRequests/{id}`
- `DELETE /api/MedicineRequests/{id}`
- `PATCH /api/MedicineRequests/{id}/status`
- `GET /api/MedicineRequests/stats`
- `GET /api/MedicineRequests/urgent`
- `GET /api/MedicineRequests/overdue`
- `GET /api/MedicineRequests/patient/{patientId}`
- `POST /api/MedicineRequests/{id}/fulfill`
- `POST /api/MedicineRequests/{id}/cancel`

### 🧠 [MentalSupportSessions](./endpoints/mentalsupportsessions.md)
- `GET /api/MentalSupportSessions`
- `POST /api/MentalSupportSessions`
- `GET /api/MentalSupportSessions/{id}`
- `PUT /api/MentalSupportSessions/{id}`
- `DELETE /api/MentalSupportSessions/{id}`
- `POST /api/MentalSupportSessions/{id}/complete`
- `POST /api/MentalSupportSessions/{id}/cancel`
- `GET /api/MentalSupportSessions/stats`
- `GET /api/mentalSupportsessions/upcoming`
- `GET /api/mentalSupportsessions/patient/{patientId}`
- `GET /api/mentalSupportsessions/doctor/{doctorId}`
- `GET /api/mentalSupportsessions/availability/{doctorId}`
- `POST /api/mentalSupportsessions/{id}/reschedule`
- `GET /api/mentalSupportsessions/types`

### 💬 [Messages](./endpoints/messages.md)
- `GET /api/Messages`
- `POST /api/Messages`
- `DELETE /api/Messages`
- `GET /api/Messages/{id}`
- `PUT /api/Messages/{id}`
- `DELETE /api/Messages/{id}`
- `POST /api/Messages/by-name`
- `GET /api/Messages/chat`
- `PATCH /api/Messages/mark-read`
- `GET /api/Messages/unread-count/{receiverName}`
- `DELETE /api/Messages/user/{userId}`

### 🌍 [NgoMissions](./endpoints/ngomissions.md)
- `GET /api/NgoMissions`
- `POST /api/NgoMissions`
- `GET /api/NgoMissions/{id}`
- `PUT /api/NgoMissions/{id}`
- `DELETE /api/NgoMissions/{id}`
- `DELETE /api/NgoMissions/ngo/{ngoId}`
- `GET /api/NgoMissions/search/{location}`
- `GET /api/NgoMissions/date-range`
- `GET /api/NgoMissions/count/ngo/{ngoId}`
- `GET /api/NgoMissions/Stats`
- `GET /api/NgoMissions/upcoming`

### 🏛️ [NGOs](./endpoints/ngos.md)
- `GET /api/NGOs`
- `POST /api/NGOs`
- `GET /api/NGOs/{id}`
- `PUT /api/NGOs/{id}`
- `DELETE /api/NGOs/{id}`
- `DELETE /api/NGOs/by-name/{name}`
- `GET /api/NGOs/status/{status}`
- `GET /api/NGOs/search/{keyword}`
- `GET /api/NGOs/area/{area}`
- `GET /api/NGOs/with-mission-count`
- `GET /api/NGOs/stats`
- `PATCH /api/NGOs/{id}/verify`

### 🔔 [Notifications](./endpoints/notifications.md)
- `GET /api/Notifications`
- `POST /api/Notifications`
- `GET /api/Notifications/{id}`
- `PUT /api/Notifications/{id}`
- `DELETE /api/Notifications/{id}`
- `GET /api/Notifications/receiver/{receiverId}`
- `DELETE /api/Notifications/receiver/{receiverId}`
- `GET /api/Notifications/receiver/{receiverId}/unread`
- `POST /api/Notifications/by-name`
- `PATCH /api/Notifications/{id}/mark-read`
- `PATCH /api/Notifications/mark-read-multiple`

### 👤 [Patients](./endpoints/patients.md)
- `GET /api/Patients`
- `POST /api/Patients`
- `GET /api/Patients/{id}`
- `PUT /api/Patients/{id}`
- `DELETE /api/Patients/{id}`
- `GET /api/Patients/user/{userId}`
- `POST /api/Patients/{id}/toggle-status`
- `GET /api/Patients/blood-types`
- `GET /api/Patients/stats`
- `GET /api/Patients/ngo/{ngoId}`
- `GET /api/Patients/blood-type/{bloodType}`
- `GET /api/Patients/medical-summary`
- `GET /api/Patients/exists/{id}`
- `GET /api/Patients/count`

### 📝 [Prescriptions](./endpoints/prescriptions.md)
- `GET /api/Prescriptions`
- `POST /api/Prescriptions`
- `GET /api/Prescriptions/{id}`
- `PUT /api/Prescriptions/{id}`
- `DELETE /api/Prescriptions/{id}`
- `POST /api/Prescriptions/{id}/complete`
- `POST /api/Prescriptions/refill-request`
- `POST /api/Prescriptions/{id}/approve-refill`
- `GET /api/Prescriptions/stats`
- `GET /api/Prescriptions/patient/{patientId}`
- `GET /api/Prescriptions/doctor/{doctorId}`
- `GET /api/Prescriptions/patient/{patientId}/summary`
- `GET /api/Prescriptions/expiring`
- `GET /api/Prescriptions/{id}/validate`

### 📢 [PublicAlerts](./endpoints/publicalerts.md)
- `GET /api/PublicAlerts`
- `POST /api/PublicAlerts`
- `DELETE /api/PublicAlerts`
- `GET /api/PublicAlerts/{id}`
- `PUT /api/PublicAlerts/{id}`
- `DELETE /api/PublicAlerts/{id}`
- `GET /api/PublicAlerts/recent`
- `GET /api/PublicAlerts/user/{userId}`
- `GET /api/PublicAlerts/active`
- `GET /api/PublicAlerts/stats`
- `PATCH /api/PublicAlerts/{id}/status`

### ⭐ [Ratings](./endpoints/ratings.md)
- `GET /api/Ratings`
- `POST /api/Ratings`
- `GET /api/Ratings/{id}`
- `PUT /api/Ratings/{id}`
- `DELETE /api/Ratings/{id}`
- `GET /api/Ratings/target/{targetType}/{targetId}`
- `GET /api/Ratings/average/{targetType}/{targetId}`
- `GET /api/Ratings/stats`
- `GET /api/Ratings/has-rated/{userId}/{targetType}/{targetId}`
- `GET /api/Ratings/recent`
- `DELETE /api/Ratings/user/{userId}`

### 🤖 [Recommendation](./endpoints/recommendation.md)
- `GET /api/Recommendation/doctors/{patientId}`
- `GET /api/Recommendation/recommendations/{patientId}`
- `POST /api/Recommendation/health-profile`
- `GET /api/Recommendation/health-profile/{patientId}`
- `PUT /api/Recommendation/health-profile/{patientId}`

### 🛠️ [Services](./endpoints/services.md)
- `GET /api/Services`
- `POST /api/Services`
- `GET /api/Services/{id}`
- `PUT /api/Services/{id}`
- `DELETE /api/Services/{id}`
- `POST /api/Services/{id}/assign-provider`
- `POST /api/Services/{id}/remove-provider`
- `GET /api/Services/stats`
- `GET /api/Services/provider/{providerId}/{providerType}`
- `GET /api/Services/free`
- `GET /api/Services/category/{category}`
- `PATCH /api/Services/{id}/toggle-status`

### 🤝 [Sponsorships](./endpoints/sponsorships.md)
- `GET /api/Sponsorships`
- `POST /api/Sponsorships`
- `GET /api/Sponsorships/{id}`
- `PUT /api/Sponsorships/{id}`
- `DELETE /api/Sponsorships/{id}`
- `POST /api/Sponsorships/{id}/donate`
- `PATCH /api/Sponsorships/{id}/status`
- `GET /api/Sponsorships/status`
- `GET /api/Sponsorships/urgent`
- `GET /api/Sponsorships/featured`
- `GET /api/Sponsorships/patient/{patientId}/total-raised`
- `POST /api/Sponsorships/{id}/close`

### 🔄 [Sync](./endpoints/sync.md)
- `POST /api/Sync/push`

### 💳 [Transactions](./endpoints/transactions.md)
- `GET /api/Transactions`
- `POST /api/Transactions`
- `GET /api/Transactions/{id}`
- `PUT /api/Transactions/{id}`
- `DELETE /api/Transactions/{id}`
- `PATCH /api/Transactions/{id}/status`
- `GET /api/Transactions/user/{userId}`
- `GET /api/Transactions/consultation/{consultationId}`
- `GET /api/Transactions/date-range`
- `GET /api/Transactions/status`
- `GET /api/Transactions/financial-summary`
- `GET /api/Transactions/total-revenue`
- `GET /api/Transactions/pending`

### 👥 [Users](./endpoints/users.md)
- `GET /api/Users`
- `POST /api/Users`
- `GET /api/Users/{id}`
- `DELETE /api/Users/{id}`
- `POST /api/Users/{id}/change-password`
- `POST /api/Users/{id}/deactivate`
- `POST /api/Users/{id}/activate`
- `GET /api/Users/role/{role}`
- `GET /api/Users/check-email/{email}`
- `GET /api/Users/dashboard/stats`
- `DELETE /api/Users/delete-by-email`

---

## 📁 Suggested Documentation File Structure:
```
docs/
├── index.md           (Home Page)
├── endpoints/
│   ├── analytics.md
│   ├── appointments.md
│   ├── auth.md
│   ├── consultations.md
│   ├── doctors.md
│   ├── emergency.md
│   ├── equipment.md
│   ├── healthguides.md
│   ├── location.md
│   ├── medicalfacility.md
│   ├── medicinerequests.md
│   ├── mentalsupportsessions.md
│   ├── messages.md
│   ├── ngomissions.md
│   ├── ngos.md
│   ├── notifications.md
│   ├── patients.md
│   ├── prescriptions.md
│   ├── publicalerts.md
│   ├── ratings.md
│   ├── recommendation.md
│   ├── services.md
│   ├── sponsorships.md
│   ├── sync.md
│   ├── transactions.md
│   └── users.md
```

You can now send me each group of endpoints, and I will create a detailed documentation page for each one containing:
- Feature overview
- List of endpoints with HTTP methods
- Description for each endpoint
- Parameters
- Request body
- Response format
- Examples
- Use cases