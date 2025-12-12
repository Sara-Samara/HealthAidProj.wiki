# Mental Support Sessions - API Documentation

## Overview
Mental Support Sessions is a comprehensive API module for managing therapy and counseling sessions within the HealthAid system. This module handles scheduling, tracking, and managing mental health support sessions between patients and doctors.

---

## Table of Contents
1. [Models](#models)
2. [Data Transfer Objects (DTOs)](#data-transfer-objects-dtos)
3. [API Endpoints](#api-endpoints)
4. [Service Layer](#service-layer)
5. [Business Logic](#business-logic)
6. [Validation Rules](#validation-rules)
7. [Authorization Rules](#authorization-rules)
8. [Error Handling](#error-handling)
9. [Database Schema](#database-schema)
10. [Usage Examples](#usage-examples)

---

## Models

### MentalSupportSession Entity
Represents a therapy/counseling session in the database.

#### Properties:
| Property | Type | Required | Validation | Default | Description |
|----------|------|----------|------------|---------|-------------|
| MentalSupportSessionId | int | Yes | Primary Key | Auto | Unique session identifier |
| SessionType | string | Yes | 5-50 characters | - | Type of therapy session |
| Date | DateTime | Yes | DateTime format | - | Scheduled date and time |
| Notes | string | No | Max 1500 chars | null | Session notes/comments |
| PatientId | int? | No | Foreign Key | null | Reference to Patient |
| Patient | Patient | No | Navigation | null | Patient entity |
| DoctorId | int? | No | Foreign Key | null | Reference to Doctor |
| Doctor | Doctor | No | Navigation | null | Doctor entity |
| Status | string | No | - | "Scheduled" | Session status |
| Duration | TimeSpan | No | - | 1 hour | Session duration |
| IsCompleted | bool | No | - | false | Completion flag |
| CreatedAt | DateTime | No | - | DateTime.UtcNow | Creation timestamp |
| UpdatedAt | DateTime? | No | - | null | Last update timestamp |

#### Status Values:
- `Scheduled`: Session is booked and pending
- `Completed`: Session has been conducted
- `Cancelled`: Session was cancelled
- `No-show`: Patient didn't attend

---

## Data Transfer Objects (DTOs)

### 1. CreateMentalSupportSessionDto
Used for creating new sessions.

#### Properties:
```csharp
public string SessionType { get; set; }        // Required, 5-50 chars
public DateTime Date { get; set; }             // Required
public string? Notes { get; set; }             // Optional, max 1500 chars
public int PatientId { get; set; }             // Required
public int DoctorId { get; set; }              // Required
public int DurationMinutes { get; set; }       // Required, 15-240 minutes
```

### 2. MentalSupportSessionDto
Returned when fetching session data.

#### Properties:
```csharp
public int MentalSupportSessionId { get; set; }
public string SessionType { get; set; }
public DateTime Date { get; set; }
public string? Notes { get; set; }
public int? PatientId { get; set; }
public int? DoctorId { get; set; }
public string? PatientName { get; set; }       // Formatted "FirstName LastName"
public string? DoctorName { get; set; }        // Formatted "FirstName LastName"
public string? PatientEmail { get; set; }
public string? DoctorEmail { get; set; }
public string Status { get; set; }
public TimeSpan Duration { get; set; }
public bool IsCompleted { get; set; }
public DateTime CreatedAt { get; set; }
public DateTime? UpdatedAt { get; set; }
```

### 3. MentalSupportSessionFilterDto
Used for filtering and pagination.

#### Properties:
```csharp
// Filtering
public string? SessionType { get; set; }
public int? PatientId { get; set; }
public int? DoctorId { get; set; }
public string? Status { get; set; }
public bool? IsCompleted { get; set; }
public DateTime? DateFrom { get; set; }
public DateTime? DateTo { get; set; }
public DateTime? CreatedFrom { get; set; }
public DateTime? CreatedTo { get; set; }

// Pagination
public int Page { get; set; } = 1;
public int PageSize { get; set; } = 10;

// Sorting
public string? SortBy { get; set; }            // "date", "patient", "doctor", "type", "status"
public bool SortDesc { get; set; } = false;
```

### 4. UpdateMentalSupportSessionDto
Used for partial updates.

#### Properties:
```csharp
public string? SessionType { get; set; }       // Optional, 5-50 chars
public DateTime? Date { get; set; }            // Optional
public string? Notes { get; set; }             // Optional, max 1500 chars
public int? DurationMinutes { get; set; }      // Optional, 15-240 minutes
public string? Status { get; set; }            // Optional
public bool? IsCompleted { get; set; }         // Optional
```

### 5. MentalSupportSessionStatsDto
Contains statistical data.

#### Properties:
```csharp
public int TotalSessions { get; set; }
public int CompletedSessions { get; set; }
public int UpcomingSessions { get; set; }
public Dictionary<string, int> SessionTypesCount { get; set; }
public Dictionary<string, int> StatusCount { get; set; }
public int TotalPatients { get; set; }
public int TotalDoctors { get; set; }
public List<RecentSessionDto> RecentSessions { get; set; }
```

### 6. SessionAvailabilityDto
Shows doctor's available time slots.

#### Properties:
```csharp
public int DoctorId { get; set; }              // Required
public DateTime Date { get; set; }             // Required
public List<TimeSlotDto> AvailableSlots { get; set; }
```

### 7. TimeSlotDto
Represents a time slot.

#### Properties:
```csharp
public DateTime StartTime { get; set; }
public DateTime EndTime { get; set; }
public bool IsAvailable { get; set; }
```

---

## API Endpoints

### Base URL: `/api/MentalSupportSessions`

### 1. GET `/`
**Description:** Retrieve all mental support sessions with filtering and pagination.

**Authorization:** Any authenticated user

**Query Parameters:** MentalSupportSessionFilterDto

**Response:** `200 OK` with `PagedResult<MentalSupportSessionDto>`

**Example Request:**
```http
GET /api/MentalSupportSessions?Page=1&PageSize=10&SortBy=date&SortDesc=true&Status=Scheduled
```

### 2. GET `/{id}`
**Description:** Get a specific session by ID.

**Authorization:** Any authenticated user

**Response:** `200 OK` with `MentalSupportSessionDto` or `404 Not Found`

### 3. POST `/`
**Description:** Create a new mental support session.

**Authorization:** Admin, Doctor, Patient

**Request Body:** `CreateMentalSupportSessionDto`

**Response:** `201 Created` with `MentalSupportSessionDto`

### 4. PUT `/{id}`
**Description:** Update an existing session.

**Authorization:** Admin, Doctor

**Request Body:** `UpdateMentalSupportSessionDto`

**Response:** `200 OK` with updated `MentalSupportSessionDto`

### 5. DELETE `/{id}`
**Description:** Delete a session.

**Authorization:** Admin only

**Response:** `200 OK` or `404 Not Found`

### 6. POST `/{id}/complete`
**Description:** Mark a session as completed.

**Authorization:** Admin, Doctor

**Request Body:** Optional notes string

**Response:** `200 OK` or `404 Not Found`

### 7. POST `/{id}/cancel`
**Description:** Cancel a session.

**Authorization:** Admin, Doctor, Patient

**Request Body:** Optional reason string

**Response:** `200 OK` or `404 Not Found`

### 8. GET `/stats`
**Description:** Get session statistics.

**Authorization:** Admin, Doctor

**Response:** `200 OK` with `MentalSupportSessionStatsDto`

### 9. GET `/upcoming`
**Description:** Get upcoming sessions.

**Authorization:** Any authenticated user

**Query Parameters:** `days` (default: 7)

**Response:** `200 OK` with `IEnumerable<MentalSupportSessionDto>`

### 10. GET `/patient/{patientId}`
**Description:** Get all sessions for a specific patient.

**Authorization:** Admin, Doctor, Patient

**Response:** `200 OK` with `IEnumerable<MentalSupportSessionDto>`

### 11. GET `/doctor/{doctorId}`
**Description:** Get all sessions for a specific doctor.

**Authorization:** Admin, Doctor

**Response:** `200 OK` with `IEnumerable<MentalSupportSessionDto>`

### 12. GET `/availability/{doctorId}`
**Description:** Get doctor's availability for scheduling.

**Authorization:** Admin, Doctor, Patient

**Query Parameters:** `date` (required)

**Response:** `200 OK` with `SessionAvailabilityDto`

### 13. POST `/{id}/reschedule`
**Description:** Reschedule a session to a new date/time.

**Authorization:** Admin, Doctor, Patient

**Request Body:** `DateTime newDate`

**Response:** `200 OK` or `404 Not Found`

### 14. GET `/types`
**Description:** Get all available session types.

**Authorization:** Anonymous (public)

**Response:** `200 OK` with `IEnumerable<string>`

---

## Service Layer

### IMentalSupportSessionService Interface

#### Methods:
```csharp
Task<PagedResult<MentalSupportSessionDto>> GetSessionsAsync(MentalSupportSessionFilterDto filter);
Task<MentalSupportSessionDto?> GetSessionByIdAsync(int id);
Task<MentalSupportSessionDto> CreateSessionAsync(CreateMentalSupportSessionDto sessionDto);
Task<MentalSupportSessionDto?> UpdateSessionAsync(int id, UpdateMentalSupportSessionDto sessionDto);
Task<bool> DeleteSessionAsync(int id);
Task<bool> CompleteSessionAsync(int id, string? notes = null);
Task<bool> CancelSessionAsync(int id, string? reason = null);
Task<MentalSupportSessionStatsDto> GetSessionStatsAsync();
Task<IEnumerable<MentalSupportSessionDto>> GetUpcomingSessionsAsync(int days = 7);
Task<IEnumerable<MentalSupportSessionDto>> GetPatientSessionsAsync(int patientId);
Task<IEnumerable<MentalSupportSessionDto>> GetDoctorSessionsAsync(int doctorId);
Task<SessionAvailabilityDto> GetDoctorAvailabilityAsync(int doctorId, DateTime date);
Task<bool> RescheduleSessionAsync(int sessionId, DateTime newDate);
Task<IEnumerable<string>> GetSessionTypesAsync();
```

### MentalSupportSessionService Implementation

#### Key Features:
1. **Data Access**: Uses Entity Framework Core with eager loading for related entities
2. **Filtering**: Comprehensive query filtering with multiple criteria
3. **Pagination**: Efficient pagination with total count
4. **Sorting**: Multi-field sorting with ascending/descending options
5. **Validation**: Business rule validation before operations
6. **Conflict Detection**: Prevents double-booking and scheduling conflicts
7. **Audit Logging**: Comprehensive logging for all operations

#### Business Logic:
1. **Session Creation**:
   - Validates patient and doctor existence
   - Checks for scheduling conflicts
   - Sets default status to "Scheduled"
   - Logs creation timestamp

2. **Session Update**:
   - Partial update support
   - Updates `UpdatedAt` timestamp
   - Maintains audit trail

3. **Availability Calculation**:
   - Generates time slots from 9 AM to 5 PM
   - Checks against existing sessions
   - Considers session durations

4. **Statistics**:
   - Aggregates session data
   - Counts by type and status
   - Tracks unique patients and doctors

---

## Validation Rules

### Session Creation:
1. **SessionType**: Required, 5-50 characters
2. **Date**: Required, must be future date
3. **PatientId**: Required, must exist in database
4. **DoctorId**: Required, must exist in database
5. **DurationMinutes**: Required, 15-240 minutes
6. **No Conflicts**: Doctor must be available at requested time

### Session Update:
1. **SessionType**: Optional, 5-50 characters if provided
2. **Date**: Optional, must not conflict with other sessions
3. **DurationMinutes**: Optional, 15-240 minutes if provided

### Business Rules:
1. Cannot complete a cancelled session
2. Cannot schedule sessions in the past
3. Rescheduling requires doctor availability
4. Only admins can delete sessions
5. Patients can only cancel their own sessions

---

## Authorization Rules

| Endpoint | Admin | Doctor | Patient | Anonymous |
|----------|-------|--------|---------|-----------|
| GET / | ✓ | ✓ | ✓ | ✗ |
| GET /{id} | ✓ | ✓ | ✓ | ✗ |
| POST / | ✓ | ✓ | ✓ | ✗ |
| PUT /{id} | ✓ | ✓ | ✗ | ✗ |
| DELETE /{id} | ✓ | ✗ | ✗ | ✗ |
| POST /{id}/complete | ✓ | ✓ | ✗ | ✗ |
| POST /{id}/cancel | ✓ | ✓ | ✓ | ✗ |
| GET /stats | ✓ | ✓ | ✗ | ✗ |
| GET /upcoming | ✓ | ✓ | ✓ | ✗ |
| GET /patient/{id} | ✓ | ✓ | ✓ | ✗ |
| GET /doctor/{id} | ✓ | ✓ | ✗ | ✗ |
| GET /availability/{id} | ✓ | ✓ | ✓ | ✗ |
| POST /{id}/reschedule | ✓ | ✓ | ✓ | ✗ |
| GET /types | ✓ | ✓ | ✓ | ✓ |

---

## Error Handling

### Response Format:
```json
{
  "success": false,
  "message": "Error description",
  "data": null
}
```

### Common Errors:
1. **400 Bad Request**: Invalid input, validation errors
2. **404 Not Found**: Resource doesn't exist
3. **409 Conflict**: Scheduling conflict
4. **403 Forbidden**: Insufficient permissions
5. **500 Internal Server Error**: Unexpected server error

### Exception Handling:
- `ArgumentException`: Invalid parameters
- `InvalidOperationException`: Business rule violations
- `DbUpdateException`: Database errors
- Generic exceptions logged and returned as 400

---

## Database Schema

### Relationships:
```
MentalSupportSession (1) → (1) Patient
MentalSupportSession (1) → (1) Doctor
```

### Indexes (Recommended):
1. `IX_MentalSupportSessions_Date`
2. `IX_MentalSupportSessions_PatientId`
3. `IX_MentalSupportSessions_DoctorId`
4. `IX_MentalSupportSessions_Status`
5. `IX_MentalSupportSessions_IsCompleted`

### Migration Considerations:
1. Add indexes for frequently queried fields
2. Consider partitioning by date for large datasets
3. Implement soft delete if needed
4. Add audit triggers for compliance

---

## Usage Examples

### Example 1: Create a Session
```http
POST /api/MentalSupportSessions
Authorization: Bearer {token}
Content-Type: application/json

{
  "sessionType": "Cognitive Behavioral Therapy",
  "date": "2024-01-20T14:00:00Z",
  "notes": "Initial consultation for anxiety management",
  "patientId": 123,
  "doctorId": 456,
  "durationMinutes": 60
}
```

### Example 2: Get Upcoming Sessions
```http
GET /api/MentalSupportSessions/upcoming?days=14
Authorization: Bearer {token}
```

### Example 3: Check Doctor Availability
```http
GET /api/MentalSupportSessions/availability/456?date=2024-01-20
Authorization: Bearer {token}
```

### Example 4: Filter Sessions
```http
GET /api/MentalSupportSessions?Status=Scheduled&DoctorId=456&SortBy=date&Page=1&PageSize=20
Authorization: Bearer {token}
```

### Example 5: Complete a Session
```http
POST /api/MentalSupportSessions/789/complete
Authorization: Bearer {token}
Content-Type: application/json

"Patient showed good progress with relaxation techniques."
```

---

## Performance Considerations

### 1. **Query Optimization**:
- Eager loading of related entities
- Selective field projection in DTOs
- Proper indexing on filtered columns
- Pagination to limit result sets

### 2. **Caching Strategies**:
- Cache session types (rarely changes)
- Consider caching availability for popular doctors
- Implement response caching for statistics

### 3. **Concurrency Handling**:
- Optimistic concurrency for updates
- Transaction scope for critical operations
- Deadlock prevention in scheduling

### 4. **Scalability**:
- Database read replicas for reporting
- Queue-based processing for notifications
- Partitioned tables by date range

---

## Security Considerations

### 1. **Data Privacy**:
- Patient data only accessible to authorized users
- Session notes encrypted at rest
- Audit logging for all access

### 2. **Input Validation**:
- Model validation attributes
- Business rule validation in service layer
- SQL injection prevention via EF Core

### 3. **Rate Limiting**:
- Implement on scheduling endpoints
- Prevent brute force attacks
- Protect availability checking

### 4. **Compliance**:
- HIPAA considerations for health data
- GDPR compliance for EU patients
- Data retention policies

---

## Integration Points

### 1. **Notification System**:
- Email/SMS reminders for upcoming sessions
- Cancellation notifications
- Rescheduling confirmations

### 2. **Calendar Integration**:
- Sync with Google Calendar/Outlook
- ICal feed for patient appointments
- Doctor schedule integration

### 3. **Billing System**:
- Session completion triggers billing
- Insurance claim generation
- Payment processing integration

### 4. **Reporting Module**:
- Export session data for analytics
- Compliance reporting
- Performance metrics

---

## Testing Scenarios

### Unit Tests:
1. Session creation with valid data
2. Conflict detection logic
3. Filter and sort functionality
4. Statistical calculations

### Integration Tests:
1. End-to-end scheduling flow
2. Authorization and permission tests
3. Database constraint validation
4. Error handling scenarios

### Load Tests:
1. Concurrent scheduling requests
2. Availability checking under load
3. Bulk session queries
4. Statistical endpoint performance

---

## Future Enhancements

### Planned Features:
1. **Recurring Sessions**: Support for weekly/monthly recurring appointments
2. **Waitlist Management**: Automatic filling of cancelled slots
3. **Video Conferencing**: Integration with telehealth platforms
4. **Session Templates**: Pre-defined session structures
5. **Outcome Tracking**: Patient progress monitoring
6. **Resource Allocation**: Room/equipment scheduling
7. **Mobile App**: Native mobile scheduling experience
8. **AI Scheduling**: Intelligent slot recommendations
9. **Multi-language Support**: Internationalization
10. **Advanced Analytics**: Predictive insights and trends

### Technical Improvements:
1. **GraphQL API**: Alternative to REST for complex queries
2. **Event Sourcing**: Complete audit trail of all changes
3. **Microservices**: Split into specialized services
4. **Real-time Updates**: WebSocket notifications
5. **Offline Support**: Mobile app synchronization

---

## Best Practices

### Code Organization:
1. Keep controllers thin, delegate logic to services
2. Use AutoMapper for entity-DTO conversions
3. Implement repository pattern if complexity increases
4. Separate query and command responsibilities

### Error Management:
1. Use custom exception types for business errors
2. Implement global exception handling middleware
3. Log exceptions with sufficient context
4. Return user-friendly error messages

### Documentation:
1. Keep Swagger/OpenAPI documentation updated
2. Document business rules and constraints
3. Provide code examples for common scenarios
4. Maintain changelog for API updates

### Monitoring:
1. Track key metrics: session volume, cancellation rate
2. Monitor performance: response times, error rates
3. Set up alerts for critical failures
4. Regular security audits and penetration testing

---

## Support and Maintenance

### Support Channels:
1. API Documentation: This document
2. Developer Portal: Interactive API testing
3. Support Email: api-support@healthaid.com
4. Issue Tracking: GitHub/GitLab repository

### Versioning Strategy:
- Semantic versioning (Major.Minor.Patch)
- Backward compatibility for minor versions
- Deprecation notice for breaking changes
- Version in URL: `/api/v1/MentalSupportSessions`

### Maintenance Windows:
- Weekly: Security updates and patches
- Monthly: Performance optimizations
- Quarterly: Feature updates and enhancements
- Annually: Major version releases
