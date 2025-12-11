Overview

The Notifications feature enables the system to send, store, and manage alerts for users. It allows authenticated users to receive notifications, while also providing administrative control for managing all user notifications.

Key Functionalities

Create Notification

Authenticated users can create notifications.

The sender is automatically detected from the JWT token.

If the user is not logged in, a clear message is returned:
“You must be logged in to perform this action.”

Retrieve Notifications

Users can fetch all their notifications.

Admins can retrieve notifications for any user.

View Single Notification

Shows full details of a specific notification.

Includes permission checks to ensure users can only view notifications addressed to them.

Update Notification

Allows editing notification content (admin or receiver only).

Mark Notification as Read

Updates the notification status to "read".

Ensures the user has permission before marking it.

Delete Notification

Users can delete their own notifications.

Admins can delete notifications for any user.

Admin Tools

Delete all notifications for a specific receiver.

View global notification statistics.

Authorization Logic

The controller manually checks authentication using the JWT claims.

If no valid token is found, the API returns a unified response instead of a generic 401:

{ "Message": "You must be logged in to perform this action." }


This ensures consistent and user-friendly error messages.

Benefits

Clear and consistent permission handling.

Custom unauthorized responses improve client-side usability.

Flexible design allowing admin-level operations without exposing sensitive data.

Easy to extend (e.g., adding push notifications, email alerts, or real-time updates).