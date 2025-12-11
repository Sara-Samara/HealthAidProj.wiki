# Overview



The Medical Info Module allows the HealthAid system to retrieve official, verified drug information using the OpenFDA API, a publicly available U.S. Food \& Drug Administration database.



This module is designed to:



* Provide drug safety information
* Enhance clinical decision-support
* Offer reliable data directly from an authoritative source



The system communicates with OpenFDA through an internal integration layer (`IExternalMedicalService`), ensuring clean separation between controllers and external API logic.



### Architecture

Controller → Service → External API



MedicalInfoController

&nbsp;       ↓

IExternalMedicalService

&nbsp;       ↓

OpenFDA REST API (https://api.fda.gov)



#### Why this structure?



* Allows multiple external API providers in the future
* Follows SOLID principles and separation of concerns
* Makes the system easier to test and maintain



### Controller: MedicalInfoController



Base route:



```/api/medicalinfo```





This controller exposes endpoints for searching drug information via OpenFDA.

It produces outputs using a consistent `ApiResponse<T>` wrapper.



#### Endpoint: Search for Drug Information

###### ```GET /api/medicalinfo/drug-search?drugName={name}```



###### Purpose



Retrieves official drug information from OpenFDA Drug Labeling API, including:



* Active ingredients
* Brand names
* Manufacturer
* Safety warnings
* Dosage information
* Purposes and indications





### Query Parameters

| Parameter|Required|Description|
| :--- | :--- | :--- |
|drugName|Yes|Name of the drug, e.g., Aspirin, Panadol, Ibuprofen|



### Responses

#### 200 OK – Success

```
{
"success": true,
"message": "Drug information retrieved successfully from OpenFDA",
"data": {
"brandName": "Aspirin",
"activeIngredients": \["Aspirin 500mg"],
"manufacturer": "Bayer",
"warnings": "...",
"purpose": "...",
"dosageAndAdministration": "..."
 }
}
```



#### 400 Bad Request



If the user does not supply a drug name:



```
{
"success": false,
"message": "Drug name is required"
}
```



#### 404 Not Found



OpenFDA returned no matching results:



```
{
"success": false,
"message": "Drug information not found in external database"
}
```



### DTO: DrugInfoDto



Returned by the endpoint.

Typical fields include:



|Field	|Description|
|:--- | :--- |
|`BrandName`	|Commercial drug name|
|`GenericName`	|Active chemical ingredient|
|`ActiveIngredients`	|List of active components|
|`Manufacturer`	|Company name|
|`Warnings`	|FDA-provided warnings|
|`Purpose`	|Indication / treatment purpose|
|`DosageAndAdministration`	|Recommended usage|





### Error Handling \& Validations



The controller enforces:



* Input validation
* API existence checks
* Consistent error responses



Bad requests and missing results are handled gracefully using ApiResponse, promoting a stable client experience.



### Example Request

```GET /api/medicalinfo/drug-search?drugName=Ibuprofen```



### Example Integration Workflow



1. User types “Ibuprofen” in search UI
2. API calls OpenFDA endpoint:
   ```https://api.fda.gov/drug/label.json?search=generic\_name:Ibuprofen```
3. External service maps FDA response into DrugInfoDto
4. Controller returns a structured ApiResponse
5. Frontend displays drug safety details to user
