<html>
<body>
<!--StartFragment--><h1 data-start="116" data-end="168">NGO Missions Management System – API Documentation</h1>
<h2 data-start="170" data-end="181">Overview</h2>
<p data-start="182" data-end="355">The NGO Missions Management System manages humanitarian missions organized by NGOs within <strong data-start="272" data-end="288">HealthAidAPI</strong>. It handles mission planning, tracking, reporting, and statistics.</p>
<hr data-start="357" data-end="360">
<h2 data-start="362" data-end="377">Architecture</h2>
<h3 data-start="378" data-end="397">Main Components</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Component | Type | Description
-- | -- | --
NgoMissionsController | API Controller | Handles HTTP requests
INgoMissionService | Interface | Defines business logic
NgoMissionService | Service | Implements workflows
DTOs | Models | Input/output data transfer objects
Entities | Database Models | Mission records

</div></div>
<hr data-start="754" data-end="757">
<h2 data-start="759" data-end="781">Key Database Models</h2>
<h3 data-start="783" data-end="797">NgoMission</h3>
<ul data-start="798" data-end="1143">
<li data-start="798" data-end="850">
<p data-start="800" data-end="850">NgoMissionId, Description, Location, MissionType</p>
</li>
<li data-start="851" data-end="922">
<p data-start="853" data-end="922">StartDate, EndDate, Status (Planned, Ongoing, Completed, Cancelled)</p>
</li>
<li data-start="923" data-end="960">
<p data-start="925" data-end="960">RequiredVolunteers, Budget, Notes</p>
</li>
<li data-start="961" data-end="1006">
<p data-start="963" data-end="1006">NGOId (foreign key), CreatedAt, UpdatedAt</p>
</li>
<li data-start="1007" data-end="1039">
<p data-start="1009" data-end="1039">Relations: Many-to-One → NGO</p>
</li>
<li data-start="1040" data-end="1084">
<p data-start="1042" data-end="1084">Computed Fields: IsActive, DaysRemaining</p>
</li>
<li data-start="1085" data-end="1143">
<p data-start="1087" data-end="1143">Status Flow: Planned → Ongoing → Completed / Cancelled</p>
</li>
</ul>
<hr data-start="1145" data-end="1148">
<h2 data-start="1150" data-end="1166">API Endpoints</h2>
<h3 data-start="1168" data-end="1190">Get All Missions</h3>
<p data-start="1191" data-end="1295"><code data-start="1191" data-end="1213">GET /api/NgoMissions</code><br data-start="1213" data-end="1216">
Supports filtering (search, location, NGO, status, dates), pagination, sorting.</p>
<h3 data-start="1297" data-end="1320">Get Mission by ID</h3>
<p data-start="1321" data-end="1348"><code data-start="1321" data-end="1348">GET /api/NgoMissions/{id}</code></p>
<h3 data-start="1350" data-end="1370">Create Mission</h3>
<p data-start="1371" data-end="1416"><code data-start="1371" data-end="1394">POST /api/NgoMissions</code> (Admin, NGOManager)</p>
<ul data-start="1417" data-end="1526">
<li data-start="1417" data-end="1469">
<p data-start="1419" data-end="1469">Validates future start date and logical end date</p>
</li>
<li data-start="1470" data-end="1526">
<p data-start="1472" data-end="1526">Requires description, start/end dates, location, NGOId</p>
</li>
</ul>
<h3 data-start="1528" data-end="1548">Update Mission</h3>
<p data-start="1549" data-end="1598"><code data-start="1549" data-end="1576">PUT /api/NgoMissions/{id}</code> (Admin, NGOManager)</p>
<ul data-start="1599" data-end="1625">
<li data-start="1599" data-end="1625">
<p data-start="1601" data-end="1625">Supports partial updates</p>
</li>
</ul>
<h3 data-start="1627" data-end="1647">Delete Mission</h3>
<p data-start="1648" data-end="1751"><code data-start="1648" data-end="1678">DELETE /api/NgoMissions/{id}</code><br data-start="1678" data-end="1681">
<code data-start="1681" data-end="1718">DELETE /api/NgoMissions/ngo/{ngoId}</code> (Delete all missions for an NGO)</p>
<h3 data-start="1753" data-end="1777">Additional Endpoints</h3>
<ul data-start="1778" data-end="1978">
<li data-start="1778" data-end="1821">
<p data-start="1780" data-end="1821">Search by location <code data-start="1799" data-end="1819">/search/{location}</code></p>
</li>
<li data-start="1822" data-end="1857">
<p data-start="1824" data-end="1857">Get by date range <code data-start="1842" data-end="1855">/date-range</code></p>
</li>
<li data-start="1858" data-end="1904">
<p data-start="1860" data-end="1904">Mission count per NGO <code data-start="1882" data-end="1902">/count/ngo/{ngoId}</code></p>
</li>
<li data-start="1905" data-end="1936">
<p data-start="1907" data-end="1936">Mission statistics <code data-start="1926" data-end="1934">/stats</code></p>
</li>
<li data-start="1937" data-end="1978">
<p data-start="1939" data-end="1978">Upcoming missions <code data-start="1957" data-end="1976">/upcoming?days=30</code></p>
</li>
</ul>
<hr data-start="1980" data-end="1983">
<h2 data-start="1985" data-end="2001">Service Layer</h2>
<p data-start="2002" data-end="2039"><strong data-start="2002" data-end="2024">INgoMissionService</strong> methods cover:</p>
<ul data-start="2040" data-end="2249">
<li data-start="2040" data-end="2072">
<p data-start="2042" data-end="2072">CRUD operations for missions</p>
</li>
<li data-start="2073" data-end="2121">
<p data-start="2075" data-end="2121">Filtering, searching, and date range queries</p>
</li>
<li data-start="2122" data-end="2173">
<p data-start="2124" data-end="2173">Status calculation (Upcoming/Ongoing/Completed)</p>
</li>
<li data-start="2174" data-end="2204">
<p data-start="2176" data-end="2204">Days remaining calculation</p>
</li>
<li data-start="2205" data-end="2249">
<p data-start="2207" data-end="2249">Mission statistics and upcoming missions</p>
</li>
</ul>
<hr data-start="2251" data-end="2254">
<h2 data-start="2256" data-end="2275">Validation Rules</h2>
<p data-start="2277" data-end="2295"><strong data-start="2277" data-end="2295">Mission Entity</strong></p>
<ul data-start="2296" data-end="2644">
<li data-start="2296" data-end="2335">
<p data-start="2298" data-end="2335">Description: 10-500 chars, required</p>
</li>
<li data-start="2336" data-end="2372">
<p data-start="2338" data-end="2372">StartDate: future date, required</p>
</li>
<li data-start="2373" data-end="2412">
<p data-start="2375" data-end="2412">EndDate: after start date, required</p>
</li>
<li data-start="2413" data-end="2448">
<p data-start="2415" data-end="2448">Location: 3-100 chars, required</p>
</li>
<li data-start="2449" data-end="2488">
<p data-start="2451" data-end="2488">MissionType: max 50 chars, required</p>
</li>
<li data-start="2489" data-end="2536">
<p data-start="2491" data-end="2536">Status: Planned/Ongoing/Completed/Cancelled</p>
</li>
<li data-start="2537" data-end="2567">
<p data-start="2539" data-end="2567">RequiredVolunteers: 0-1000</p>
</li>
<li data-start="2568" data-end="2588">
<p data-start="2570" data-end="2588">Budget: positive</p>
</li>
<li data-start="2589" data-end="2624">
<p data-start="2591" data-end="2624">Notes: optional, max 1000 chars</p>
</li>
<li data-start="2625" data-end="2644">
<p data-start="2627" data-end="2644">NGOId: required</p>
</li>
</ul>
<p data-start="2646" data-end="2664"><strong data-start="2646" data-end="2664">DTO Validation</strong></p>
<ul data-start="2665" data-end="2824">
<li data-start="2665" data-end="2733">
<p data-start="2667" data-end="2733">Create: all required, custom FutureDate and DateAfter attributes</p>
</li>
<li data-start="2734" data-end="2773">
<p data-start="2736" data-end="2773">Update: partial updates, same rules</p>
</li>
<li data-start="2774" data-end="2824">
<p data-start="2776" data-end="2824">DateRange: start and end required, end &gt; start</p>
</li>
</ul>
<hr data-start="2826" data-end="2829">
<h2 data-start="2831" data-end="2848">Business Logic</h2>
<ul data-start="2849" data-end="3083">
<li data-start="2849" data-end="2913">
<p data-start="2851" data-end="2913">Mission Lifecycle: Planned → Ongoing → Completed / Cancelled</p>
</li>
<li data-start="2914" data-end="2962">
<p data-start="2916" data-end="2962">Status dynamically calculated based on dates</p>
</li>
<li data-start="2963" data-end="3006">
<p data-start="2965" data-end="3006">NGO existence validated before creation</p>
</li>
<li data-start="3007" data-end="3039">
<p data-start="3009" data-end="3039">Logical date ranges enforced</p>
</li>
<li data-start="3040" data-end="3083">
<p data-start="3042" data-end="3083">Cascade deletion protection recommended</p>
</li>
</ul>
<hr data-start="3085" data-end="3088">
<h2 data-start="3090" data-end="3103">Statistics</h2>
<ul data-start="3104" data-end="3323">
<li data-start="3104" data-end="3161">
<p data-start="3106" data-end="3161">Count of total, upcoming, ongoing, completed missions</p>
</li>
<li data-start="3162" data-end="3198">
<p data-start="3164" data-end="3198">Distribution by location and NGO</p>
</li>
<li data-start="3199" data-end="3252">
<p data-start="3201" data-end="3252">Temporal analysis and upcoming mission monitoring</p>
</li>
<li data-start="3253" data-end="3323">
<p data-start="3255" data-end="3323">Supports NGO performance, resource planning, and impact assessment</p>
</li>
</ul>
<hr data-start="3325" data-end="3328">
<h2 data-start="3330" data-end="3354">Setup &amp; Configuration</h2>
<ul data-start="3355" data-end="3537">
<li data-start="3355" data-end="3389">
<p data-start="3357" data-end="3389">.NET 6+, Entity Framework Core</p>
</li>
<li data-start="3390" data-end="3466">
<p data-start="3392" data-end="3466">Custom validation attributes: <code data-start="3422" data-end="3436">[FutureDate]</code>, <code data-start="3438" data-end="3464">[DateAfter("StartDate")]</code></p>
</li>
<li data-start="3467" data-end="3537">
<p data-start="3469" data-end="3537">DI: <code data-start="3473" data-end="3535">services.AddScoped&lt;INgoMissionService, NgoMissionService&gt;();</code></p>
</li>
</ul>
<hr data-start="3539" data-end="3542">
<h2 data-start="3544" data-end="3551">DTOs</h2>
<ul data-start="3552" data-end="3857">
<li data-start="3552" data-end="3632">
<p data-start="3554" data-end="3632">NgoMissionDto: Basic info + computed fields (Status, DaysRemaining, NGOName)</p>
</li>
<li data-start="3633" data-end="3676">
<p data-start="3635" data-end="3676">CreateNgoMissionDto: Input for creation</p>
</li>
<li data-start="3677" data-end="3729">
<p data-start="3679" data-end="3729">UpdateNgoMissionDto: Input for updates (partial)</p>
</li>
<li data-start="3730" data-end="3775">
<p data-start="3732" data-end="3775">NgoMissionFilterDto: Filtering parameters</p>
</li>
<li data-start="3776" data-end="3813">
<p data-start="3778" data-end="3813">MissionStatsDto: Statistical data</p>
</li>
<li data-start="3814" data-end="3857">
<p data-start="3816" data-end="3857">DateRangeDto: Start/end date parameters</p>
</li>
</ul>
<hr data-start="3859" data-end="3862">
<h2 data-start="3864" data-end="3889">Testing Considerations</h2>
<ul data-start="3890" data-end="4073">
<li data-start="3890" data-end="3987">
<p data-start="3892" data-end="3987">Unit Tests: status calculation, days remaining, date validation, filter logic, error handling</p>
</li>
<li data-start="3988" data-end="4073">
<p data-start="3990" data-end="4073">Integration Tests: mission lifecycle, date range queries, statistics, performance</p>
</li>
</ul>
<hr data-start="4075" data-end="4078">
<h2 data-start="4080" data-end="4097">Best Practices</h2>
<ul data-start="4098" data-end="4434">
<li data-start="4098" data-end="4158">
<p data-start="4100" data-end="4158">Separation of Concerns: Controller, Service, Data layers</p>
</li>
<li data-start="4159" data-end="4201">
<p data-start="4161" data-end="4201">Custom Validation: reusable attributes</p>
</li>
<li data-start="4202" data-end="4242">
<p data-start="4204" data-end="4242">Logging: detailed for all operations</p>
</li>
<li data-start="4243" data-end="4316">
<p data-start="4245" data-end="4316">Performance: eager loading, projection, pagination, optimized queries</p>
</li>
<li data-start="4317" data-end="4393">
<p data-start="4319" data-end="4393">Security: role-based authorization, input validation, foreign key checks</p>
</li>
<li data-start="4394" data-end="4434">
<p data-start="4396" data-end="4434">Audit Logging: track mission changes</p>
</li>
</ul>
<hr data-start="4436" data-end="4439">
<h2 data-start="4441" data-end="4463">Future Enhancements</h2>
<ul data-start="4464" data-end="4769">
<li data-start="4464" data-end="4508">
<p data-start="4466" data-end="4508">Mission resources: equipment, volunteers</p>
</li>
<li data-start="4509" data-end="4546">
<p data-start="4511" data-end="4546">Geolocation and map visualization</p>
</li>
<li data-start="4547" data-end="4580">
<p data-start="4549" data-end="4580">Budget tracking and reporting</p>
</li>
<li data-start="4581" data-end="4627">
<p data-start="4583" data-end="4627">Volunteer management and impact assessment</p>
</li>
<li data-start="4628" data-end="4689">
<p data-start="4630" data-end="4689">Document attachments, notifications, calendar integration</p>
</li>
<li data-start="4690" data-end="4769">
<p data-start="4692" data-end="4769">Repository pattern, caching, background jobs, API versioning, health checks</p>
</li>
</ul>
<hr data-start="4771" data-end="4774">
<h2 data-start="4776" data-end="4793">Error Handling</h2>
<ul data-start="4794" data-end="5026">
<li data-start="4794" data-end="4848">
<p data-start="4796" data-end="4848">HTTP Codes: 200, 201, 400, 401, 403, 404, 409, 500</p>
</li>
<li data-start="4849" data-end="4947">
<p data-start="4851" data-end="4947">Specific scenarios: non-existent NGO, invalid date range, past start date, unauthorized access</p>
</li>
<li data-start="4948" data-end="5026">
<p data-start="4950" data-end="5026">Standard error format: <code data-start="4973" data-end="5024">{ success: false, message: "...", errors: [...] }</code></p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>