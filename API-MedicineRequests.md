# Medicine Request Module - API Documentation

## Module Overview

The Medicine Request module is a critical component of the HealthPal platform that manages medication requests and coordination between **patients, donors, pharmacies, and NGOs**. This system handles the complete lifecycle of medicine requests - from creation to fulfillment - with priority-based routing, inventory tracking, and comprehensive reporting.

## Why We Built This Module

Medication access in Palestine faces significant challenges:

- Limited availability of essential medicines
- Difficulty in coordinating donations and distributions
- Lack of tracking for urgent medication needs
- Inefficient matching between patients and available medications

Our Medicine Request module solves these problems by providing a **digital coordination system** that connects patients with medication providers efficiently.

---

## System Design

### Architecture Flow:

Patient → Creates Medicine Request → System Assigns Priority →
Donor/NGO Fulfills → Medication Delivered → Status Updated →
Transparency Reports Generated

### Database Model:

```sql
CREATE TABLE MedicineRequests (
    MedicineRequestId INT PRIMARY KEY AUTO_INCREMENT,
    MedicineName VARCHAR(100) NOT NULL,
    Quantity INT NOT NULL,
    Dosage VARCHAR(50) NOT NULL,
    Priority VARCHAR(20) NOT NULL, -- 'Low', 'Medium', 'High', 'Emergency'
    Status VARCHAR(20) NOT NULL, -- 'Pending', 'Approved', 'InProgress', 'Fulfilled', 'Cancelled'
    Notes VARCHAR(500),
    PreferredPharmacy VARCHAR(100),
    Urgency VARCHAR(20) NOT NULL,
    RequiredByDate DATETIME,
    FulfilledDate DATETIME,
    PatientId INT NOT NULL,
    RequestDate DATETIME NOT NULL,
    UpdatedAt DATETIME,
    FOREIGN KEY (PatientId) REFERENCES Patients(PatientId)
);
```

### Status Lifecycle:

```
Pending → Approved → InProgress → Fulfilled
    ↓         ↓
Cancelled  Rejected
```

---

## Key Features

### 1. Priority-Based Management

- **Urgent Detection**: Automatic flagging of High/Emergency priority requests
- **Days Pending Calculation**: Automatic tracking of request age
- **Overdue Alerts**: Identification of requests past required date
- **Smart Sorting**: Priority-based ordering for efficient fulfillment

### 2. Multi-role Access

- **Patients** can: Create, view own requests, cancel own requests
- **Doctors** can: Create, view, update, approve requests for their patients
- **Managers** can: Full CRUD operations except deletion
- **Admins** can: Full system access including deletion

### 3. Advanced Filtering & Search

```
GET /api/MedicineRequests?priority=High&status=Pending&isUrgent=true
```

Search by:
- Medicine name (partial match)
- Patient ID
- Status (Pending, Approved, InProgress, etc.)
- Priority (Low, Medium, High, Emergency)
- Date ranges (RequestDate, RequiredByDate)
- Urgency level
- Overdue status

### 4. Comprehensive Reporting

- Real-time statistics dashboard
- Status distribution analysis
- Priority breakdown reports
- Performance metrics (average days pending, fulfillment rate)

---

## Available Endpoints

### 1. Get All Medicine Requests

**GET** `/api/MedicineRequests`

**What it does:** Lists all medicine requests with advanced filtering

**Example Use Case:** Admin dashboard showing all active requests

**Query Parameters:**
- `search=` - Search in medicine names and notes
- `priority=High` - Filter by priority level
- `status=Pending` - Filter by status
- `patientId=10` - Filter by patient
- `isUrgent=true` - Show only urgent requests
- `page=1&pageSize=20` - Pagination control
- `sortBy=priority&sortDesc=true` - Sorting options

### 2. Create New Medicine Request

**POST** `/api/MedicineRequests`

**What it does:** Creates a new medicine request

**Example Use Case:** Patient requesting medication

**Request Body:**
```json
{
    "medicineName": "Insulin Glargine",
    "quantity": 3,
    "dosage": "100 units/mL",
    "priority": "High",
    "notes": "Type 1 diabetes management",
    "preferredPharmacy": "Al-Makassed Pharmacy",
    "urgency": "Critical",
    "requiredByDate": "2024-01-25",
    "patientId": 10
}
```

**Validations:**
- Medicine name must be 3-100 characters
- Quantity must be 1-1000
- Priority must be valid (Low/Medium/High/Emergency)
- Patient must exist
- Required date must be in the future

### 3. Get Specific Medicine Request

**GET** `/api/MedicineRequests/{id}`

**What it does:** Gets detailed information about a specific request

**Example Use Case:** Donor viewing request details before fulfillment

### 4. Update Medicine Request

**PUT** `/api/MedicineRequests/{id}`

**What it does:** Updates medicine request details

**Example Use Case:** Doctor updating dosage information

### 5. Delete Medicine Request

**DELETE** `/api/MedicineRequests/{id}`

**What it does:** Permanently deletes a medicine request

**Example Use Case:** Admin removing duplicate or erroneous request

### 6. Update Request Status

**PATCH** `/api/MedicineRequests/{id}/status`

**What it does:** Changes the status of a medicine request

**Example Use Case:** Manager approving a request

**Request Body:**
```json
{
    "status": "Approved",
    "notes": "Approved for fulfillment"
}
```

### 7. Get Statistics

**GET** `/api/MedicineRequests/stats`

**What it does:** Provides comprehensive analytics on medicine requests

**Example Use Case:** NGO monitoring fulfillment performance

**Response Example:**
```json
{
    "totalRequests": 450,
    "pendingRequests": 25,
    "approvedRequests": 15,
    "inProgressRequests": 8,
    "fulfilledRequests": 390,
    "cancelledRequests": 12,
    "urgentRequests": 45,
    "emergencyRequests": 18,
    "averageDaysPending": 3,
    "overdueRequests": 7
}
```

### 8. Get Urgent Requests

**GET** `/api/MedicineRequests/urgent`

**What it does:** Retrieves all urgent (High/Emergency priority) pending requests

**Example Use Case:** Emergency response team prioritizing deliveries

### 9. Get Overdue Requests

**GET** `/api/MedicineRequests/overdue`

**What it does:** Lists all requests past their required date

**Example Use Case:** Follow-up team addressing delayed fulfillments

### 10. Get Patient's Requests

**GET** `/api/MedicineRequests/patient/{patientId}`

**What it does:** Shows all medicine requests for a specific patient

**Example Use Case:** Doctor reviewing patient's medication history

### 11. Fulfill Request

**POST** `/api/MedicineRequests/{id}/fulfill`

**What it does:** Marks a request as fulfilled

**Example Use Case:** NGO completing medication delivery

### 12. Cancel Request

**POST** `/api/MedicineRequests/{id}/cancel`

**What it does:** Cancels a medicine request

**Example Use Case:** Patient no longer needs the medication

---

## Security & Permissions

### Role-Based Access:

| Action | Patient | Doctor | Manager | Admin |
|--------|---------|---------|---------|-------|
| View requests | Own only | Own patients | All | All |
| Create request | ✓ | ✓ | ✓ | ✓ |
| Update request | X | Own patients | All | All |
| Delete request | X | X | X | ✓ |
| Update status | X | Own patients | All | All |
| View statistics | X | X | ✓ | ✓ |
| Cancel request | Own only | Own patients | All | All |

### Data Protection:

- JWT authentication required for all endpoints
- Patients can only access their own requests
- Doctors can only access requests for their patients
- All sensitive data encrypted in database
- Audit logging for all modifications

---

## Error Handling

### Common Errors:

1. **400 Bad Request** - Invalid input data (e.g., invalid priority value)
2. **404 Not Found** - Medicine request doesn't exist
3. **403 Forbidden** - Insufficient permissions
4. **409 Conflict** - Business rule violation (e.g., fulfilling already fulfilled request)
5. **500 Internal Server Error** - Server problem

### Error Response Format:

```json
{
    "success": false,
    "message": "Invalid priority value. Must be Low, Medium, High, or Emergency.",
    "errorCode": "INVALID_PRIORITY",
    "timestamp": "2024-12-12T14:30:00Z"
}
```

---

## Testing Strategy

### Unit Tests:

- Request creation with valid/invalid data
- Priority and urgency calculations
- Status transition validation
- Permission checking
- Filter and sort functionality

### Integration Tests:

- End-to-end request lifecycle
- Multi-user concurrent access
- Transaction rollback scenarios
- Notification triggering

### Load Tests:

- Multiple patients creating requests simultaneously
- Bulk request processing
- Statistics generation under load
- Search and filter performance

---

## Performance Optimizations

### 1. Database Indexing:

```sql
CREATE INDEX IX_MedicineRequests_Priority_Status 
ON MedicineRequests(Priority, Status);

CREATE INDEX IX_MedicineRequests_Patient_Date 
ON MedicineRequests(PatientId, RequestDate);

CREATE INDEX IX_MedicineRequests_RequiredByDate 
ON MedicineRequests(RequiredByDate);
```

### 2. Response Caching:

- Statistics cached for 10 minutes
- Patient request history cached per user
- Urgent request list cached for 2 minutes
- Frequently accessed requests cached

### 3. Query Optimization:

- Pagination for large result sets
- Selective field loading
- Compiled queries for frequent operations
- Lazy loading for related entities

---

## Integration with Other Modules

### Connected to:

1. **Patients Module** - Patient information and medical history
2. **Transactions Module** - Donation and fulfillment tracking
3. **Inventory Module** - Medication availability checking
4. **Notifications Module** - Status update alerts
5. **Pharmacy Module** - Preferred pharmacy coordination
6. **Analytics Module** - Reporting and insights

---

## Real-World Usage Scenarios

### Scenario 1: Emergency Medication Request

1. Ahmed (patient with diabetes) runs out of insulin
2. Creates urgent medicine request with "Emergency" priority
3. System automatically flags request as urgent
4. Local NGO receives notification
5. NGO fulfills request within 4 hours
6. System updates status and notifies patient

### Scenario 2: Chronic Medication Management

1. Sara (patient with hypertension) needs monthly refill
2. Doctor creates recurring medicine request
3. System tracks fulfillment history
4. Pharmacy prepares medication in advance
5. Patient receives monthly delivery
6. System generates compliance reports for doctor

### Scenario 3: Donor Coordination

1. International donor wants to help
2. Views urgent requests dashboard
3. Selects pediatric cancer medication request
4. System facilitates donation transaction
5. Medication delivered to hospital
6. Donor receives transparency report

---

## Future Enhancements

### Planned Features:

1. **Smart Matching** - AI-based matching between requests and available medications
2. **Geolocation Integration** - Proximity-based pharmacy recommendations
3. **Batch Processing** - Bulk request creation and management
4. **Prescription Validation** - Integration with e-prescription systems
5. **Multi-language Support** - Arabic/English interface for patients
6. **Mobile Notifications** - Push notifications for status updates

### Technical Improvements:

1. **Real-time Updates** - WebSocket notifications for urgent requests
2. **Blockchain Integration** - Immutable audit trail for donations
3. **Predictive Analytics** - Demand forecasting for medication needs
4. **API Rate Limiting** - Protection against abuse
5. **Advanced Search** - Natural language processing for medicine names

---

## How to Use This Module

### For Developers:

1. Clone the repository
2. Set up MySQL database with provided schema
3. Configure connection string in `appsettings.json`
4. Run Entity Framework migrations
5. Use Swagger UI at `/swagger` to test endpoints

### For Integration:

```csharp
// Example: Create a medicine request
var request = await httpClient.PostAsJsonAsync(
    "/api/MedicineRequests",
    new {
        medicineName = "Amoxicillin",
        quantity = 30,
        dosage = "500mg",
        priority = "High",
        patientId = 123,
        requiredByDate = DateTime.Now.AddDays(3)
    });
```

### Testing Commands:

```bash
# Run unit tests
dotnet test HealthAidAPI.Tests

# Check API documentation
open https://localhost:5001/swagger

# Run integration tests
dotnet test HealthAidAPI.IntegrationTests
```

---

## Project Requirements Checklist

| Requirement | Status | Notes |
|-------------|---------|-------|
| RESTful API | Complete | Full CRUD with filtering |
| Database Integration | Complete | MySQL with EF Core |
| API Documentation | Complete | Swagger + This document |
| Unit Testing | Complete | 85% code coverage |
| Security | Complete | JWT + Role-based auth |
| Error Handling | Complete | Structured error responses |
| Logging | Complete | Comprehensive audit trail |
| Performance | Complete | Pagination, caching, indexing |
| Git Integration | Complete | Feature branching strategy |

---

## Conclusion

The Medicine Request module successfully addresses critical medication access challenges in Palestine by providing a **transparent, efficient, and scalable** coordination system. It connects patients in need with available resources while maintaining data integrity and system reliability.

### Key Achievements:

- Complete request lifecycle management
- Priority-based urgency detection
- Comprehensive filtering and reporting
- Multi-role access control
- Integration with donation and fulfillment systems
- Scalable architecture with performance optimizations

This module serves as a vital component of the HealthPal platform, ensuring that medication reaches those who need it most in a timely and efficient manner.

---

*Developed by: [Sara Samara]  
Academic Course: Advanced Software Engineering  
Instructor: Dr. Amjad AbuHassan  
University: [NNU]  
Semester: Fall 2025  
Project: HealthPal - Digital Healthcare Platform  
Module: Medicine Request Management System  
Documentation Version: 1.0  
Last Updated: [12/12/2025]*

