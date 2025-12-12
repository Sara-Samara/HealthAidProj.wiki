Overview

The Transactions API manages financial transactions within the HealthAid system.
It supports creating, reading, updating, deleting, and analyzing transactions, with role-based access control and user isolation to ensure data security.

All endpoints return JSON responses and follow a unified response structure.

Authentication & Authorization

All endpoints require a valid authenticated user.

User identity is resolved from JWT claims.

Role-based access is enforced for sensitive endpoints.

Users can only access their own transactions, unless they have Admin privileges.
********************************************************************
Base Route
/api/transactions

Endpoints:

1. Get All Transactions
GET /api/transactions


Description:
Retrieve a filtered list of transactions.

Access: Authenticated users
Query Params: TransactionFilterDto
*************************************************
2. Get Transaction by ID
GET /api/transactions/{id}


Description:
Retrieve a single transaction by its ID.

Access Rules:

Owner of the transaction

Admin only (for other users’ transactions)
***************************************************************
3. Create Transaction
POST /api/transactions


Description:
Create a new transaction.
The authenticated user is automatically assigned as the transaction owner.

Request Body: CreateTransactionDto
*********************************************************
4. Update Transaction
PUT /api/transactions/{id}


Description:
Update an existing transaction.

Access Rules:

Transaction owner

Admin only

Request Body: UpdateTransactionDto
*************************************************
5. Delete Transaction
DELETE /api/transactions/{id}


Description:
Delete a transaction.

Access Rules:

Transaction owner

Admin only
*********************************************************
6. Get My Transactions
GET /api/transactions/my


Description:
Retrieve all transactions belonging to the currently logged-in user.

Access: Authenticated users
**********************************************
7. Get Transaction Statistics
GET /api/transactions/stats


Description:
Retrieve aggregated transaction statistics.

Access Roles:

Admin

Manager

Finance
*********************************************
8. Get Financial Summary
GET /api/transactions/financial-summary


Description:
Retrieve a financial overview and summary metrics.

Access Roles:

Admin

Manager

Finance

Response Format

Successful responses follow this structure:

{
  "success": true,
  "message": "Operation message",
  "data": { }
}


Error responses:

{
  "success": false,
  "message": "Error description"
}

Security Highlights

Prevents users from accessing or modifying other users’ transactions

Role-based authorization for sensitive financial endpoints

Centralized error handling with proper HTTP status codes

Notes

Admin users bypass ownership restrictions

All unexpected errors return HTTP 500 with a generic message

Designed for scalability and auditing