Overview

The Location feature allows authenticated users to store, update, and retrieve their geographical locations.
All location actions automatically use the UserId extracted from the JWT token, ensuring secure and reliable user-specific location tracking without exposing or accepting UserId from the client.

Key Security Principle
UserId is NEVER sent by the client.

Instead:

The API extracts the UserId from the JWT token (CurrentUserId).

Every location update or retrieval belongs strictly to the logged-in user.

Unauthorized users receive a clear and consistent error message:

{ "Message": "You must be logged in to perform this action." }


This prevents spoofing, protects user identity, and enforces secure access.

Main Functionalities
1. Update User Location

Accepts latitude, longitude, accuracy, and address information.

The server injects the real UserId from the token.

Saves new location data and marks primary locations when needed.

2. Get User Location History

Users can retrieve all their previously saved locations.

Access is restricted:
Users cannot access another user's location history.

3. Emergency Services Lookup

Retrieves nearby emergency services (hospitals, responders).

Requires authentication for personalized and secure access.

4. Service Area Management

Returns predefined service coverage zones.

Admin-level features allow the creation of new service areas.

Benefits
 High Security

UserId cannot be forged because it is never accepted from the request body.

Cleaner API

Swagger no longer displays or requires UserId.

Improved Developer Experience

Frontend teams send only location data — not user identity.

Consistent Error Handling

All unauthorized access returns a unified and readable message.

Scalable Design

Easily extendable to tracking user movement, geofencing, or real-time alerts.

Summary

The Location Feature provides a secure and user-friendly system for managing user locations by fully relying on the JWT token for authentication and identity. It enhances both safety and simplicity, ensuring that all location-related actions belong strictly to the authenticated user.