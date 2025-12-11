1. Overview

The Message API provides a classic internal messaging system that allows users to send, receive, read, update, and delete messages within the application.
All endpoints are fully protected by JWT Authentication, ensuring secure communication and strict permission handling.
*************************************************************
2. Authentication & Permission Model
Regular User Can:

Send messages to other users

View messages they sent or received

Open a chat between themselves and another user

Mark received messages as read

Update messages they sent

Delete messages they sent or received

Admin Can:

Perform all actions available to regular users

Delete all messages in the system

Delete messages for any specific user

Unauthorized Access Responses

If a non-admin attempts to use admin-only endpoints, the response is:

You are not authorized. Admin only.
************************************************************************
3. Message Object Structure
Field	Description
MessageId	Unique ID of the message
SenderId	ID of the sender (extracted from JWT)
ReceiverId	ID of the receiver
Content	Message content
SentAt	Timestamp of when the message was sent
IsRead	Indicates whether the message was read

Important:
SenderId is never sent by the client.
The backend extracts the SenderId directly from the JWT token to prevent manipulation.
***************************************************************************************
4. Endpoints
4.1 GET /api/messages

Returns messages visible to the authenticated user.

Regular user → only their own messages

Admin → all messages in the system

4.2 GET /api/messages/{id}

Returns a single message.
Access allowed only if the user is Sender, Receiver, or Admin.

4.3 POST /api/messages

Creates a new message.

Request Body:
{
  "content": "Hello!",
  "receiverId": 7
}

Rules:

SenderId is ignored and replaced with CurrentUserId from the token.

If the user is not logged in:

You must be logged in to send messages.

4.4 GET /api/messages/chat

Retrieves the full conversation between the authenticated user and another user.

Access allowed only if:

the user is one of the two participants, or

the user is admin

4.5 PATCH /api/messages/mark-read

Marks all messages between two users as read.

Only the receiver of the messages is allowed to perform this action.

4.6 PUT /api/messages/{id}

Updates a message’s content.
Only the sender or admin is authorized.

4.7 DELETE /api/messages/{id}

Deletes a single message.
Allowed only if the current user is:

the sender

the receiver

or admin

4.8 DELETE /api/messages — Admin Only

Deletes all messages in the system.

Unauthorized users receive:

You are not authorized. Admin only.

4.9 DELETE /api/messages/user/{userId} — Admin Only

Deletes all messages belonging to a specific user.
*******************************************************************
5. Security Highlights

JWT-based identity extraction ensures message ownership integrity.

SenderId cannot be faked since it never comes from the client side.

Role-based authorization separates normal users and admin abilities.

Strict access validation ensures users only see and manage their own messages.
***********************************************************************
6. Summary

The Messaging API is designed to be:

Secure

Stable

Easy to integrate

Fully permission-aware

Suitable for traditional chat systems (1-to-1 messaging)

It ensures that users can only interact with messages they own, while administrators retain full control over system-wide data.