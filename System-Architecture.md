<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="10" class="" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">2. Technical Stack and Architectural Justification</h2><p data-path-to-node="11" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The technical choices were made to ensure high performance,</span><span class="" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"> maintainability,</span><span class="" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"> and security,</span><span class="" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"> directly addressing the project's complex requirements and mandatory constraints (as noted in the project PDF).</span></p>
Component | Technology Used | Justification (Why?)
-- | -- | --
Backend Framework | C# with ASP.NET Core Web API | Chosen for its high performance, cross-platform capability, and enterprise-level features. Its Strong Typing greatly improves maintainability and reduces runtime errors, crucial for a medical application.
Database | MySQL | (Mandatory Requirement) A reliable, open-source RDBMS suitable for handling the complex relational data of patients, appointments, and financial transactions.
ORM | Entity Framework Core (EF Core) | Streamlines database interaction using object-oriented principles, increasing developer productivity and facilitating easy migration and schema management.
Data Mapping | AutoMapper | Enforces the separation between Database Entities (Models) and Data Transfer Objects (DTOs), enhancing security by preventing over-posting and limiting sensitive data exposure.
API Documentation | Swagger (OpenAPI 3.0) | Provides an interactive and live documentation interface (Swagger UI) for front-end developers to easily understand and test the endpoints.

</body></html><!--EndFragment-->
</body>
</html>