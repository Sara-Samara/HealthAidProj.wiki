<html>
<body>
<!--StartFragment--><h1 data-start="117" data-end="161">NGOs Management System – API Documentation</h1>
<h2 data-start="163" data-end="174">Overview</h2>
<p data-start="175" data-end="395">The NGOs Management System is a module of <strong data-start="217" data-end="233">HealthAidAPI</strong> for managing Non-Governmental Organizations. It provides CRUD operations, filtering, statistics, and verification workflows for NGOs and their related resources.</p>
<hr data-start="397" data-end="400">
<h2 data-start="402" data-end="417">Architecture</h2>
<h3 data-start="418" data-end="437">Main Components</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Component | Type | Description
-- | -- | --
NGOsController | API Controller | Handles HTTP requests
INgoService | Interface | Defines business logic
NgoService | Service | Implements workflows
DTOs | Models | Input/output data transfer objects
Entities | Database Models | Persistent storage

</div></div>
<hr data-start="776" data-end="779">
<h2 data-start="781" data-end="803">Key Database Models</h2>
<h3 data-start="805" data-end="812">NGO</h3>
<ul data-start="813" data-end="1038">
<li data-start="813" data-end="852">
<p data-start="815" data-end="852">NGOId, OrganizationName, AreaOfWork</p>
</li>
<li data-start="853" data-end="903">
<p data-start="855" data-end="903">VerifiedStatus (Verified / Pending / Rejected)</p>
</li>
<li data-start="904" data-end="968">
<p data-start="906" data-end="968">ContactedPerson, Email, Phone, Address, Website, Description</p>
</li>
<li data-start="969" data-end="993">
<p data-start="971" data-end="993">CreatedAt, UpdatedAt</p>
</li>
<li data-start="994" data-end="1038">
<p data-start="996" data-end="1038">Relations: Missions, Equipment, Patients</p>
</li>
</ul>
<hr data-start="1040" data-end="1043">
<h2 data-start="1045" data-end="1061">API Endpoints</h2>
<h3 data-start="1063" data-end="1081">Get All NGOs</h3>
<p data-start="1082" data-end="1167"><code data-start="1082" data-end="1097">GET /api/NGOs</code><br data-start="1097" data-end="1100">
Supports filtering (search, status, area), pagination, and sorting.</p>
<h3 data-start="1169" data-end="1188">Get NGO by ID</h3>
<p data-start="1189" data-end="1209"><code data-start="1189" data-end="1209">GET /api/NGOs/{id}</code></p>
<h3 data-start="1211" data-end="1227">Create NGO</h3>
<p data-start="1228" data-end="1325"><code data-start="1228" data-end="1244">POST /api/NGOs</code> (Admin, NGOManager)<br data-start="1264" data-end="1267">
Validates uniqueness, required fields, and initial counts.</p>
<h3 data-start="1327" data-end="1343">Update NGO</h3>
<p data-start="1344" data-end="1412"><code data-start="1344" data-end="1364">PUT /api/NGOs/{id}</code> (Admin, NGOManager)<br data-start="1384" data-end="1387">
Supports partial updates.</p>
<h3 data-start="1414" data-end="1430">Delete NGO</h3>
<p data-start="1431" data-end="1497"><code data-start="1431" data-end="1454">DELETE /api/NGOs/{id}</code> or <code data-start="1458" data-end="1484">/api/NGOs/by-name/{name}</code> (Admin only)</p>
<h3 data-start="1499" data-end="1523">Additional Endpoints</h3>
<ul data-start="1524" data-end="1786">
<li data-start="1524" data-end="1565">
<p data-start="1526" data-end="1565">Get NGOs by Status <code data-start="1545" data-end="1563">/status/{status}</code></p>
</li>
<li data-start="1566" data-end="1601">
<p data-start="1568" data-end="1601">Search NGOs <code data-start="1580" data-end="1599">/search/{keyword}</code></p>
</li>
<li data-start="1602" data-end="1637">
<p data-start="1604" data-end="1637">Get NGOs by Area <code data-start="1621" data-end="1635">/area/{area}</code></p>
</li>
<li data-start="1638" data-end="1692">
<p data-start="1640" data-end="1692">Get NGOs with Mission Counts <code data-start="1669" data-end="1690">/with-mission-count</code></p>
</li>
<li data-start="1693" data-end="1740">
<p data-start="1695" data-end="1740">Get Statistics <code data-start="1710" data-end="1718">/stats</code> (Admin, NGOManager)</p>
</li>
<li data-start="1741" data-end="1786">
<p data-start="1743" data-end="1786">Verify/Update Status <code data-start="1764" data-end="1773">/verify</code> (Admin only)</p>
</li>
</ul>
<hr data-start="1788" data-end="1791">
<h2 data-start="1793" data-end="1809">Service Layer</h2>
<p data-start="1810" data-end="1915"><strong data-start="1810" data-end="1825">INgoService</strong> exposes methods for CRUD, filtering, search, statistics, and verification. Key workflows:</p>
<ul data-start="1916" data-end="2220">
<li data-start="1916" data-end="2012">
<p data-start="1918" data-end="2012"><strong data-start="1918" data-end="1937">GetAllNgosAsync</strong>: Filtering, pagination, sorting, eager loading, performance optimization</p>
</li>
<li data-start="2013" data-end="2073">
<p data-start="2015" data-end="2073"><strong data-start="2015" data-end="2034">GetNgoByIdAsync</strong>: Detailed info with related entities</p>
</li>
<li data-start="2074" data-end="2141">
<p data-start="2076" data-end="2141"><strong data-start="2076" data-end="2094">CreateNgoAsync</strong>: Validation, timestamp, logs, initial counts</p>
</li>
<li data-start="2142" data-end="2220">
<p data-start="2144" data-end="2220"><strong data-start="2144" data-end="2164">GetNgoStatsAsync</strong>: Aggregates total NGOs, missions, equipment, patients</p>
</li>
</ul>
<hr data-start="2222" data-end="2225">
<h2 data-start="2227" data-end="2246">Validation Rules</h2>
<p data-start="2248" data-end="2262"><strong data-start="2248" data-end="2262">NGO Entity</strong></p>
<ul data-start="2263" data-end="2505">
<li data-start="2263" data-end="2306">
<p data-start="2265" data-end="2306">OrganizationName: 3-100 chars, required</p>
</li>
<li data-start="2307" data-end="2344">
<p data-start="2309" data-end="2344">AreaOfWork: 3-100 chars, required</p>
</li>
<li data-start="2345" data-end="2390">
<p data-start="2347" data-end="2390">VerifiedStatus: Verified/Pending/Rejected</p>
</li>
<li data-start="2391" data-end="2432">
<p data-start="2393" data-end="2432">ContactedPerson: 2-50 chars, required</p>
</li>
<li data-start="2433" data-end="2505">
<p data-start="2435" data-end="2505">Email, Phone, Address, Website, Description: optional, length limits</p>
</li>
</ul>
<p data-start="2507" data-end="2515"><strong data-start="2507" data-end="2515">DTOs</strong></p>
<ul data-start="2516" data-end="2612">
<li data-start="2516" data-end="2553">
<p data-start="2518" data-end="2553">CreateNgoDto: all fields required</p>
</li>
<li data-start="2554" data-end="2612">
<p data-start="2556" data-end="2612">UpdateNgoDto: partial updates, same length constraints</p>
</li>
</ul>
<hr data-start="2614" data-end="2617">
<h2 data-start="2619" data-end="2644">Pagination &amp; Filtering</h2>
<ul data-start="2645" data-end="2800">
<li data-start="2645" data-end="2714">
<p data-start="2647" data-end="2714"><strong data-start="2647" data-end="2665">PagedResult&lt;T&gt;</strong>: Items, TotalCount, Page, PageSize, TotalPages</p>
</li>
<li data-start="2715" data-end="2750">
<p data-start="2717" data-end="2750">Filtering: search, status, area</p>
</li>
<li data-start="2751" data-end="2800">
<p data-start="2753" data-end="2800">Sorting: name, area, status, default by NGOId</p>
</li>
</ul>
<hr data-start="2802" data-end="2805">
<h2 data-start="2807" data-end="2824">Business Logic</h2>
<ul data-start="2825" data-end="3034">
<li data-start="2825" data-end="2894">
<p data-start="2827" data-end="2894">Verification Workflow: Pending → Admin Review → Verified/Rejected</p>
</li>
<li data-start="2895" data-end="2956">
<p data-start="2897" data-end="2956">Duplication Prevention: Organization names must be unique</p>
</li>
<li data-start="2957" data-end="3034">
<p data-start="2959" data-end="3034">Soft Delete: Currently hard delete; consider <code data-start="3004" data-end="3015">IsDeleted</code> flag for archive</p>
</li>
</ul>
<hr data-start="3036" data-end="3039">
<h2 data-start="3041" data-end="3054">Statistics</h2>
<ul data-start="3055" data-end="3213">
<li data-start="3055" data-end="3079">
<p data-start="3057" data-end="3079">Total NGOs by status</p>
</li>
<li data-start="3080" data-end="3104">
<p data-start="3082" data-end="3104">Distribution by area</p>
</li>
<li data-start="3105" data-end="3155">
<p data-start="3107" data-end="3155">Resource counts: missions, equipment, patients</p>
</li>
<li data-start="3156" data-end="3213">
<p data-start="3158" data-end="3213">Supports dashboards, reporting, and resource planning</p>
</li>
</ul>
<hr data-start="3215" data-end="3218">
<h2 data-start="3220" data-end="3244">Setup &amp; Configuration</h2>
<ul data-start="3245" data-end="3349">
<li data-start="3245" data-end="3256">
<p data-start="3247" data-end="3256">.NET 6+</p>
</li>
<li data-start="3257" data-end="3282">
<p data-start="3259" data-end="3282">Entity Framework Core</p>
</li>
<li data-start="3283" data-end="3308">
<p data-start="3285" data-end="3308">AutoMapper (optional)</p>
</li>
<li data-start="3309" data-end="3349">
<p data-start="3311" data-end="3349">Logging and authorization configured</p>
</li>
</ul>
<hr data-start="3351" data-end="3354">
<h2 data-start="3356" data-end="3381">Testing Considerations</h2>
<ul data-start="3382" data-end="3519">
<li data-start="3382" data-end="3449">
<p data-start="3384" data-end="3449">Unit tests: validation, service logic, filtering, authorization</p>
</li>
<li data-start="3450" data-end="3519">
<p data-start="3452" data-end="3519">Integration tests: API responses, database operations, statistics</p>
</li>
</ul>
<hr data-start="3521" data-end="3524">
<h2 data-start="3526" data-end="3543">Best Practices</h2>
<ul data-start="3544" data-end="3800">
<li data-start="3544" data-end="3604">
<p data-start="3546" data-end="3604">Separation of concerns: Controller, Service, Data layers</p>
</li>
<li data-start="3605" data-end="3639">
<p data-start="3607" data-end="3639">DTOs for all API communication</p>
</li>
<li data-start="3640" data-end="3684">
<p data-start="3642" data-end="3684">Async methods with proper error handling</p>
</li>
<li data-start="3685" data-end="3713">
<p data-start="3687" data-end="3713">Role-based authorization</p>
</li>
<li data-start="3714" data-end="3751">
<p data-start="3716" data-end="3751">Input validation and sanitization</p>
</li>
<li data-start="3752" data-end="3800">
<p data-start="3754" data-end="3800">Eager loading and pagination for performance</p>
</li>
</ul>
<hr data-start="3802" data-end="3805">
<h2 data-start="3807" data-end="3829">Future Enhancements</h2>
<ul data-start="3830" data-end="4037">
<li data-start="3830" data-end="3858">
<p data-start="3832" data-end="3858">Soft delete and archival</p>
</li>
<li data-start="3859" data-end="3881">
<p data-start="3861" data-end="3881">Bulk import/export</p>
</li>
<li data-start="3882" data-end="3914">
<p data-start="3884" data-end="3914">Advanced search with ranking</p>
</li>
<li data-start="3915" data-end="3932">
<p data-start="3917" data-end="3932">Audit logging</p>
</li>
<li data-start="3933" data-end="3962">
<p data-start="3935" data-end="3962">File/document attachments</p>
</li>
<li data-start="3963" data-end="3992">
<p data-start="3965" data-end="3992">Geolocation and reporting</p>
</li>
<li data-start="3993" data-end="4037">
<p data-start="3995" data-end="4037">API versioning, caching, background jobs</p>
</li>
</ul>
<hr data-start="4039" data-end="4042">
<h2 data-start="4044" data-end="4061">Error Handling</h2>
<ul data-start="4062" data-end="4343">
<li data-start="4062" data-end="4182">
<p data-start="4064" data-end="4182">200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 500 Server Error</p>
</li>
<li data-start="4183" data-end="4259">
<p data-start="4185" data-end="4259">Structured response: <code data-start="4206" data-end="4257">{ success: false, message: "...", errors: [...] }</code></p>
</li>
<li data-start="4260" data-end="4343">
<p data-start="4262" data-end="4343">Handles duplicate names, invalid status, non-existent NGOs, unauthorized access</p>
</li>
</ul>
<hr data-start="4345" data-end="4348">
<h2 data-start="4350" data-end="4357">DTOs</h2>
<ul data-start="4358" data-end="4601">
<li data-start="4358" data-end="4393">
<p data-start="4360" data-end="4393"><strong data-start="4360" data-end="4370">NgoDto</strong>: Basic info + counts</p>
</li>
<li data-start="4394" data-end="4445">
<p data-start="4396" data-end="4445"><strong data-start="4396" data-end="4412">NgoDetailDto</strong>: Basic info + related entities</p>
</li>
<li data-start="4446" data-end="4486">
<p data-start="4448" data-end="4486"><strong data-start="4448" data-end="4464">CreateNgoDto</strong>: Input for creation</p>
</li>
<li data-start="4487" data-end="4526">
<p data-start="4489" data-end="4526"><strong data-start="4489" data-end="4505">UpdateNgoDto</strong>: Input for updates</p>
</li>
<li data-start="4527" data-end="4569">
<p data-start="4529" data-end="4569"><strong data-start="4529" data-end="4545">NgoFilterDto</strong>: Filtering parameters</p>
</li>
<li data-start="4570" data-end="4601">
<p data-start="4572" data-end="4601"><strong data-start="4572" data-end="4587">NgoStatsDto</strong>: Statistics</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>