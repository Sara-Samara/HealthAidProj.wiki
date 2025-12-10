# Security & Authentication

Security is paramount for HealthAid as it handles sensitive medical and personal data.

## 🛡️ Authentication Mechanism
The API uses **JWT (JSON Web Tokens)** for stateless authentication.

1.  **Login Process**:
    * User sends credentials to `/api/Auth/login`.
    * Server validates credentials and issues an `AccessToken` (short-lived) and a `RefreshToken` (long-lived).
2.  **Authorization Header**:
    * Clients must send the token in the header: `Authorization: Bearer <token>`.

## 👤 Role-Based Access Control (RBAC)
[cite_start]We implemented specific roles to restrict access to endpoints[cite: 72]:
* **Admin**: Full system access.
* **Doctor**: Can manage appointments, prescriptions, and medical notes.
* **Patient**: Can book appointments, request medicine, and view own records.
* **NGO**: Can manage missions and equipment.
* **Donor**: Can view sponsorships and donate.

## 🔒 Data Protection Measures
* **Password Hashing**: Passwords are never stored in plain text. We use strong hashing algorithms (e.g., BCrypt).
* **Input Validation**: All incoming DTOs are validated using Data Annotations to prevent SQL Injection and XSS.
* **HTTPS**: Enforcement of SSL/TLS for all data in transit.