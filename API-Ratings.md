Overview

The Ratings System allows users to rate different entities in the HealthAid platform such as NGOs, Doctors, Services, and Equipment.
All rating actions are secured using the UserId extracted from the JWT token, ensuring that users cannot spoof or modify the identity manually.

Key Features
Secure User Identification

The system automatically reads the UserId from the JWT token.
This prevents clients from sending a fake or modified user ID in the request body.

One Rating Per Target

Each user can submit only one rating for a specific target (e.g., one rating per doctor or NGO).
If the user tries again, the system returns a clear message.

Ownership-Based Update & Delete

Only the user who created the rating can update or delete it.
If another user attempts this, the system denies the action.

Public Read Access

Reading data does not require authentication.
Anyone can view ratings, averages, and recent activity.

Authorization Behavior
Create Rating

Requires login

UserId is taken from the JWT token automatically

Client cannot provide or override the UserId

Update Rating

Requires login

Only the rating owner can update

Unauthorized attempts return a friendly error message

Delete Rating

Requires login

Only the rating owner can delete

 Public Endpoints

These endpoints do not require authentication:

Get rating by ID

Get all ratings

Get ratings for a specific target

Get average rating

Get recent ratings

This allows transparency while keeping write operations protected.

Error Handling & Messaging

The system returns clear, easy-to-understand responses:

Unauthorized → "You must be logged in to perform this action."

Forbidden → "You do not have permission to update or delete this rating."

Target not found → The system guarantees validation before creating a rating.

Duplicate rating → "User has already rated this target."

Summary

This feature ensures a secure, reliable, and user-friendly rating experience by enforcing:

Secure JWT-based identity binding

Owner-controlled modification

Validation of targets and duplicates

Simple and clear error messages

The result is a robust rating module that integrates smoothly with the rest of the HealthAid platform.