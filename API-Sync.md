Overview

The Sync API handles offline data synchronization for authenticated users.
It allows mobile or offline clients to push queued operations to the server once connectivity is restored.

The API processes all queued items securely and returns a consolidated sync result.

Authentication

All endpoints require authentication.

User identity is extracted from JWT claims (NameIdentifier).

Each sync operation is strictly scoped to the authenticated user.

Base Route
/api/sync

Endpoints
Push Offline Queue
POST /api/sync/push


Description:
Processes a list of offline actions queued on the client and synchronizes them with the server.

Access:
Authenticated users only

Request Body
[
  {
    "entityType": "string",
    "operation": "string",
    "payload": { }
  }
]


Uses SyncRequestDto
Each item represents a single offline operation (create, update, delete, etc.).

Success Response
{
  "success": true,
  "message": "Sync processing completed",
  "data": {
    "processed": 10,
    "failed": 0,
    "details": [ ]
  }
}


Response type: SyncResultDto

Error Response
{
  "success": false,
  "message": "Sync failed: error details"
}

Behavior & Notes

All queue items are processed in the context of the logged-in user

Partial failures are reported inside the sync result

Designed to support offline-first mobile applications

Ensures data consistency after reconnecting to the server

Security Considerations

No cross-user data access

Server-side validation for all queued operations

Atomic processing handled by the Sync Service layer