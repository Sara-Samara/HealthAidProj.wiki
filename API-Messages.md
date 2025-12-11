1. Overview

The Messaging feature provides a secure, user-to-user communication system.
Users can send, receive, read, update, and delete messages. All operations are protected using JWT authentication, ensuring that each action is performed only by authorized users.
*************************************************
2. Roles & Permissions
Regular User

Send a message to another user

View messages they sent or received

View a chat between themselves and another user

Mark received messages as read

Edit messages they sent

Delete messages they sent or received

Admin

All user permissions

Delete all messages in the system

Delete all messages belonging to a specific user

Unauthorized admin-only access returns:

You are not authorized. Admin only.
*********************************************
3. Message Structure
{
  "messageId": 1,
  "content": "Hello!",
  "sentAt": "2025-01-12T10:00:00Z",
  "editedAt": null,
  "isRead": false,
  "senderId": 10,
  "receiverId": 7,
  "senderName": "Tala Dowiekat",
  "receiverName": "Osama Dwiekat"
}


⚠️ Note:
SenderId is not provided by the client.
It is always extracted from the JWT token to prevent tampering.

4. Key Endpoints
POST /api/messages

Send a new message.
SenderId is automatically taken from the JWT.

GET /api/messages

Retrieve messages:

Users see only their own messages

Admin sees all messages

GET /api/messages/{id}

Get a single message.
Allowed only if the user is the sender, receiver, or admin.

GET /api/messages/chat

Returns the conversation between two users.
Normal users can access chats involving themselves only.

PATCH /api/messages/mark-read

Mark messages as read.
Only the receiver of the messages can perform this action.

PUT /api/messages/{id}

Edit a message.
Only the original sender or admin can update a message.

DELETE /api/messages/{id}

Delete a specific message.
Allowed for sender, receiver, or admin.

DELETE /api/messages (Admin Only)

Delete all messages in the system.

DELETE /api/messages/user/{userId} (Admin Only)

Delete all messages for a specific user.
**********************************************************
5. Security Model

JWT authentication required for all messaging operations

CurrentUserId is always extracted from the token

Role-based authorization protects admin functions

Ownership checks ensure users can only access their own messages
***********************************************************************
6. Summary

The Messaging API provides a secure and well-structured communication system, relying on JWT identity and role-based permissions. It prevents any user from impersonating others by automatically using the user ID stored in the token, ensuring message privacy and system integrity.