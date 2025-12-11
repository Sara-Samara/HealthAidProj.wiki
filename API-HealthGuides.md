# Health Guides Module

# Overview



The Health Guides feature provides a flexible, searchable, and paginated content hub for health-related articles.
It supports structured filtering, view counting, likes, categories, languages, publishing control, and statistics.



This module follows a clean architecture using ASP.NET Core, Entity Framework Core, and follows standard DTO → Service → Controller patterns.



# Model

## HealthGuide



Defines an educational or informational guide with the following key characteristics:



|`Property`	|Description|
| :--- | :--- |
|`HealthGuideId`	|Primary key|
|`Title`	|Title of the guide|
|`Category`	|Predefined categories (e.g., Nutrition, Exercise)|
|`Content`	|Main body text|
|`Language`	|Supported language code (`en`, `ar`, `fr`, etc.)|
|`IsPublished`	|Whether the guide is visible|
|`ViewCount`	|Number of times the guide has been viewed|
|`LikeCount`	|Number of likes|
|`ReadingTime`	|Estimated minutes to read (computed)|
|`TruncatedContent`	|Short preview (computed)|
|`CreatedAt` / `UpdatedAt`	|Timestamps|
|`UserId` / `User`	|Optional author reference|


Computed properties like `ReadingTime` are derived without being mapped to database columns (`\[NotMapped]`). These improve frontend experience without polluting the database.



# DTOs

### 1\. CreateHealthGuideDto



Used when creating a guide.

Includes required fields: title, category, content, language. All validated via data annotations.



### 2\. HealthGuideDto



Returned when fetching guides.

Includes full fields plus computed values and author display name.



### 3\. UpdateHealthGuideDto



Used when updating a guide.

All fields are optional since only provided values should be updated.



### 4\. HealthGuideFilterDto



Supports:



* Search term (title, content, summary)
* Category
* Language
* Publish status
* User filter
* Created date range
* Pagination (page, pageSize)
* Sorting (sortBy + sort direction)



### 5\. HealthGuideStatsDto



Aggregated metrics:



* Total guides
* Published count
* Total views and likes
* Counts by category and language
* List of popular guides (`PopularGuideDto`)



### 6\. PopularGuideDto



Minimal fields representing featured guides.



# Service Layer

### IHealthGuideService



Defines all business logic operations, including:



|Method	|Purpose|
| :--- | :--- |
|`GetHealthGuidesAsync`	|Fetch list with filter \& pagination|
|`GetHealthGuideByIdAsync`	|Fetch single guide \& increment view count|
|`CreateHealthGuideAsync`	|Create new guide|
|`UpdateHealthGuideAsync`	|Update existing guide|
|`DeleteHealthGuideAsync`	|Delete guide|
|`IncrementViewCountAsync`	|Increase view count|
|`IncrementLikeCountAsync`	|Increase like count|
|`TogglePublishStatusAsync`	|Toggle published/unpublished|
|`GetCategoriesAsync`	|Distinct list of categories|
|`GetLanguagesAsync`	|Distinct list of languages|
|`GetHealthGuideStatsAsync`	|Aggregated statistics|
|`GetPopularGuidesAsync`	|Top guides by views + likes|
|`GetRelatedGuidesAsync`	|Guides from same category|

# Controller Endpoints



All routes are under:



```/api/healthguides```



##### Public Endpoints

|Method	|Route	|Description|
| :--- | :--- | :--- |
|`GET`|	`/`|	Get paginated health guides|
|`GET`|	`/{id}`|	Get specific health guide|
|`POST`|	`/{id}/like`|	Like a guide|
|`GET`|	`/categories`|	Get all categories|
|`GET`|	`/languages`|	Get all languages|
|`GET`|	`/popular`|	Get popular guides|
|`GET`|	`/{id}/related`|	Get related guides|



##### Authenticated Endpoints



|Method	|Route	|Roles	|Description|
| :--- | :--- | :--- | :--- |
|`POST`	|`/`	|Admin,Doctor,ContentCreator	|Create a health guide|
|`PUT`	|`/{id}`	|Admin,Doctor,ContentCreator	|Update a guide|
|`DELETE`	|`/{id}`	|Admin	|Delete a guide|
|`PATCH`	|`/{id}/toggle-publish`	|Admin,ContentCreator	|Toggle publish state|
|`GET`	|`/stats`	|Admin,ContentCreator	|Get aggregated statistics|



#### Filtering, Sorting \& Pagination

##### Paging Behavior

```page=1\&pageSize=10```





Returns paged results using skip/take on the query.



##### Sorting



You can sort by:



* `title`
* `category`
* `views`
* `likes`
* `createdAt`



Example:



```?sortBy=views\&sortDesc=true```



##### Search



Searches title, content, or summary using `.Contains` on applicable fields.



#### Statistics \& Popularity

##### HealthGuideStatsDto



Returned by:


```GET /api/healthguides/stats```





Includes:



* Total guides
* Published count
* Total views
* Total likes
* Category distribution
* Language distribution
* Popular guides list



Popular guides are ordered by highest view count and then like count.



##### View Count \& Likes



* View count is automatically incremented when a guide is fetched via `GetHealthGuideByIdAsync`.
* Likes are incremented via:



```POST /api/healthguides/{id}/like```



##### Security \& Validation



* Input validation is enforced via Data Annotations in DTOs such as `\[Required]`, `\[StringLength]`, and regex patterns, improving API robustness.
* Role-based access control is applied using `\[Authorize(Roles = "...")]` attributes.



##### Usage Examples

###### Create a Health Guide



```POST /api/healthguides```



```{
"title": "Healthy Eating Tips",
"category": "Nutrition",
"content": "Eating healthy involves...",
"language": "en",
"summary": "Tips for everyday healthy eating",
"userId": 3,
"isPublished": true
}```



###### Filter and Sort Guides
`GET /api/healthguides?search=health\&category=Nutrition\&page=1\&sortBy=views`

