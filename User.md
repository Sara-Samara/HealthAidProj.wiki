# Users API – Documentation

This module provides full management for system users within **HealthAidAPI**, including creation, updating, deleting, filtering, status control, password management, and dashboard statistics.  
All endpoints are secured using role-based authorization.

---

## ## 1. GET /api/Users  
### Description  
Retrieves a paginated list of users with support for:  
- Search  
- Filtering  
- Sorting  
- Pagination  

### Query Parameters
- `page`, `pageSize`
- `search`
- `role`, `status`, `country`, `city`
- `createdFrom`, `createdTo`
- `sortBy`, `sortDesc`

### Response Example
```json
{
  "items": [...],
  "totalCount": 120,
  "page": 1,
  "pageSize": 10
}
************************************************************
2. POST /api/Users
Description
Creates a new user.
Allows anonymous access.

Request Body
json
Copy code
{
  "firstName": "Tala",
  "lastName": "Dowiekat",
  "email": "example@test.com",
  "password": "123456",
  "phone": "059xxxxxx",
  "country": "Palestine",
  "city": "Nablus",
  "role": "Patient"
}
Response
201 Created + the created user.
************************************************************

3. GET /api/Users/{id}
Description
Retrieves a single user by their ID.

Returns
200 OK with user data

404 Not Found if the user does not exist
************************************************************

4. PUT /api/Users/{id}
Description
Updates a user’s information.
Only fields provided in the request body will be updated (partial update).
************************************************************

5. DELETE /api/Users/{id}
Description
Deletes a user by ID.
Requires Admin role.

Success Response
json
Copy code
{
  "success": true,
  "message": "User deleted successfully",
  "deletedUserId": 12
}
************************************************************

6. POST /api/Users/change-password
Description
Changes a user’s password using their email.

Query
email=user@example.com

Request Body
json
Copy code
{
  "currentPassword": "old123",
  "newPassword": "new123"
}
Success Response
json
Copy code
{
  "success": true,
  "message": "Password changed successfully",
  "updatedUser": { ... }
}
************************************************************

7. POST /api/Users/{id}/deactivate
Description
Deactivates a user account (sets status to Inactive).
************************************************************

8. POST /api/Users/{id}/activate
Description
Reactivates a previously deactivated user account (sets status to Active).
************************************************************

9. GET /api/Users/role/{role}
Description
Returns all users with a specific role (e.g., Doctor, Patient, Donor).
************************************************************

10. GET /api/Users/check-email/{email}
Description
Checks whether the email exists and returns the user's information.

Response Example
json
Copy code
{
  "success": true,
  "data": {
     "id": 5,
     "firstName": "Tala",
     "email": "example@test.com"
  }
}
************************************************************

11. GET /api/Users/dashboard/stats
Description
Returns system-wide user statistics:

Total users

Active users

Number of patients

Number of doctors

Number of donors

Registrations during the last 30 days
************************************************************

12. DELETE /api/Users/delete-by-email
Description
Deletes a user using their email instead of their ID.
Useful for automation workflows or external integrations.

Success Response
json
Copy code
{
  "success": true,
  "message": "User deleted successfully",
  "deletedEmail": "example@test.com"
}
************************************************************

Summary
Implemented full Users API module

Added search, filtering, sorting, and pagination

Implemented password change by email

Added activate/deactivate functionality

Added delete-by-email endpoint

Implemented dashboard statistics endpoint

Improved API responses for consistency and clarity