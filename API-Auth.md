Overview

The Authentication system provides secure login, registration, password management, token refreshing, and email verification for all users in the HealthAid platform.
All protected actions rely on extracting the UserId from the JWT token, ensuring all operations are tied to the authenticated user without allowing clients to modify the user identity manually.

Key Capabilities
JWT-Based Authentication

The API issues a JWT token upon successful login or registration.
All authenticated endpoints automatically extract UserId from the token using a unified helper inside the controller.

Secure Password Management

Users can:

Change their password (requires login)

Request a reset link if they forgot their password

Reset the password using a token sent to their email

All operations include validation, clear error handling, and secure workflow.

Refresh Token Flow

When the access token expires, users can request a new one using a valid refresh token.
The API handles invalid or expired refresh tokens by returning meaningful error messages.

Email Verification

New users must verify their email address through a verification code before receiving full access.
The API validates the code and updates the user’s verification status.

Logout & Token Invalidation

Authenticated users can log out, causing their refresh token to be invalidated.
This prevents reuse of old tokens and enhances security.

Authentication Behavior
Login

Accepts email + password

Returns access token + refresh token

Invalid credentials return a clean Unauthorized message

Registration

Creates a new user

Sends verification email

Returns a token only after successful registration

Change Password

Requires the user to be logged in

UserId is extracted from the JWT automatically

Old password is validated before allowing change

Forgot / Reset Password

No login required for requesting reset

Reset requires a valid reset token sent to email

Refresh Token

Requires valid refresh token

Issues new JWT and refresh token pair

Logout

Requires login

Invalidates the user’s refresh token

Error Handling & User Messages

The system provides meaningful and safe messages for each scenario:

Unauthorized access → "You must be logged in to perform this action."

Invalid login → "Invalid email or password."

Invalid refresh token → "Refresh token is invalid or expired."

Invalid email verification → Meaningful error explaining the failure.

Password mismatch → "Current password is incorrect."

Reset token errors → Clear and safe error messages.

This ensures the client receives consistent, readable responses.

Security Highlights
No UserId is ever accepted from the client

All sensitive operations (change password, logout, etc.) depend strictly on:

CurrentUserId → extracted from JWT


This prevents spoofing or impersonation.

Strong Token Validation

Access tokens authenticate requests

Refresh tokens are stored securely and invalidated on logout

Centralized Exception Handling

Every endpoint catches expected and unexpected exceptions, returning safe messages that reveal no internal details.

Summary

The AuthController implements a complete and secure authentication lifecycle, including:

Login & Registration

Email Verification

Token Refresh

Password Reset

Change Password

Logout

JWT-based user identification

The overall design ensures strong security, clear user experience, strict token-based identity, and predictable API behavior.