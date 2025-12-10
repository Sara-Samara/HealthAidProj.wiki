# Database Design

The database is designed using the **Code-First** approach with Entity Framework Core. The schema is normalized to 3NF to ensure data integrity.

## 🧩 Core Entities

### User Management
* **Users**: The base table for all system users (stores Email, PasswordHash, Role).
* **Doctors**: Extends Users. Stores `Specialization`, `LicenseNumber`, `YearsExperience`.
* **Patients**: Extends Users. Stores `MedicalHistory`, `BloodType`.
* **NGOs**: Extends Users. Stores `OrganizationName`, `VerifiedStatus`.

### Medical Operations
* **Appointments**: Links `Doctor` and `Patient`. Tracks status (Scheduled, Completed).
* **Consultations**: Detailed record of a visit, linked to an Appointment.
* **Prescriptions**: Linked to Consultations. Tracks medicines and dosages.
* **MentalSupportSessions**: Specialized sessions for trauma support.

### Humanitarian Aid
* **Sponsorships**: Cases requiring financial aid. Tracks `GoalAmount` and `AmountRaised`.
* **Donations**: Records financial contributions linked to `Donor` and `Sponsorship`.
* **Transactions**: An immutable ledger of all financial movements.

### Emergency & Resources
* **EmergencyCases**: Real-time tracking of emergencies, linked to `Patient` and `Responder`.
* **Equipment**: Inventory of medical devices managed by NGOs.
* **PublicAlerts**: Broadcast messages for specific regions.

## 📐 Key Relationships
* **1-to-1**: User <-> Doctor / Patient / NGO.
* **1-to-Many**: Doctor -> Appointments.
* **1-to-Many**: Patient -> MedicineRequests.
* **Many-to-Many**: Managed via join entities where necessary.