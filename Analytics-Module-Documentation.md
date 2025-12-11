# Overview



The Analytics module provides aggregated platform statistics, consultation insights, and user-activity logging.
It enables admins or system operators to monitor usage trends, track system performance, and analyze user interactions.

This module follows a clean Service + Controller + DTO architecture using ASP.NET Core and Entity Framework Core for database access.

# Models

### SystemAnalytic

Stores daily aggregated system-level insights such as total users, consultations, donations, emergency cases, and average response time.
Useful for cron-based or scheduled analytics tracking.



Key fields:


* **AnalyticsDate** (daily snapshot)
* Totals: users, patients, doctors, consultations, donations
* Revenue and top service/region indicators
* **CreatedAt** timestamp



### UserActivity


Logs interactions performed by users—e.g., login, logout, submission, updates, etc.


Important fields:



* **UserId**
* **ActivityType**
* **Description**
* **IpAddress**
* **UserAgent**
* **CreatedAt**

Contains a navigation property to the **User**.


# DTOs

### DashboardStatsDto



Contains system-wide statistics for dashboards:


* Total users/patients/doctors
* Total consultations
* Total donations
* Total emergency cases
* Total medical facilities
* Recent donations (via **DonationDto**)


### ConsultationAnalyticsDto


Summaries for consultations within an optional date range:


* Total consultations
* Completed / Cancelled / Pending counts
* Average rating
* Total revenue (sum of fees)


### LogUserActivityDto


Payload for creating a new user-activity log:


* UserId
* ActivityType
* Description
* IpAddress
* UserAgent


### UserActivityDto


Returned when fetching logged activities:


* Id
* UserId
* UserName
* ActivityType
* Description
* IpAddress
* CreatedAt


# Services

### IAnalyticsService

#### Methods:


* **GetDashboardStatsAsync()** – returns overall stats for dashboards
* **GetConsultationAnalyticsAsync(startDate, endDate)** – filters consultations and returns analytics
* **LogUserActivityAsync()** – logs user actions
* **GetUserActivitiesAsync(userId, activityType)** – query user activity logs


# AnalyticsService Implementation

#### GetDashboardStatsAsync


Queries totals from Users, Patients, Doctors, Consultations, Donations, EmergencyCases and MedicalFacilities.
Retrieves the 5 most recent donations including donor names.


#### GetConsultationAnalyticsAsync


Filters consultations by date, groups, and counts:


* Completed
* Cancelled
* Pending

 	Also calculates total revenue.



#### LogUserActivityAsync


Creates and saves a user-activity record, returning the created DTO.


#### GetUserActivitiesAsync


Supports:


* Filtering by userId
* Filtering by activityType
* Returns latest 100 activities including user names


# Controller Endpoints


Base route:


 	/api/analytics


1\. GET /dashboard


 	Returns DashboardStatsDto.


2\. GET /consultations?startDate=\&endDate=


 	Returns consultation analytics with optional date filtering.


3\. POST /activities


 	Logs user activity.


 	Payload example:


 	{

 	  "userId": 12,

 	  "activityType": "Login",

 	  "description": "User logged in",

 	  "ipAddress": "192.168.1.10",

 	  "userAgent": "Mozilla/5.0"

 	}


4\. GET /activities?userId=\&activityType=


 	Returns filtered user-activity logs.


# System Flow Summary


1. Controllers accept requests and forward them to the service layer.
2. AnalyticsService interacts with the database through EF Core queries.
3. DTOs shape the responses into clean, frontend-friendly structures.
4. UserActivity records provide auditing, monitoring, and security-analysis capabilities.
5. DashboardStats and ConsultationAnalytics enable platform insight and reporting.
