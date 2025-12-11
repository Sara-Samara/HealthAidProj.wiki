<html>
<body>
<!--StartFragment--><h1 data-start="139" data-end="191">Sponsorships Management System – API Documentation</h1>
<h2 data-start="193" data-end="204">Overview</h2>
<p data-start="205" data-end="421">The Sponsorships Management System is a crowdfunding module in <strong data-start="268" data-end="284">HealthAidAPI</strong> that enables donors to support patients’ medical and life needs. It handles sponsorship campaigns, donations, tracking, and reporting.</p>
<hr data-start="423" data-end="426">
<h2 data-start="428" data-end="443">Architecture</h2>
<h3 data-start="444" data-end="463">Main Components</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Component | Type | Description
-- | -- | --
SponsorshipsController | API Controller | Handles HTTP requests
ISponsorshipService | Interface | Defines business logic
SponsorshipService | Service | Implements workflows
Entities | Sponsorship, Donation | Database models
DTOs | Create/Update SponsorshipDto, DonateToSponsorshipDto, FilterDto, StatsDto | Input/output models

</div></div>
<hr data-start="882" data-end="885">
<h2 data-start="887" data-end="905">Database Models</h2>
<h3 data-start="907" data-end="922">Sponsorship</h3>
<ul data-start="923" data-end="1310">
<li data-start="923" data-end="983">
<p data-start="925" data-end="983">SponsorshipId, GoalDescription, GoalAmount, AmountRaised</p>
</li>
<li data-start="984" data-end="1032">
<p data-start="986" data-end="1032">Status: Active, Completed, Cancelled, Paused</p>
</li>
<li data-start="1033" data-end="1087">
<p data-start="1035" data-end="1087">Category: Medical, Education, Shelter, Food, Other</p>
</li>
<li data-start="1088" data-end="1129">
<p data-start="1090" data-end="1129">Story, ImageUrl, Deadline, DonorCount</p>
</li>
<li data-start="1130" data-end="1165">
<p data-start="1132" data-end="1165">PatientId, CreatedAt, UpdatedAt</p>
</li>
<li data-start="1166" data-end="1227">
<p data-start="1168" data-end="1227">Relations: One-to-Many → Donations, Many-to-One → Patient</p>
</li>
<li data-start="1228" data-end="1310">
<p data-start="1230" data-end="1310">Computed Properties: ProgressPercentage, IsFullyFunded, IsUrgent, AmountNeeded</p>
</li>
</ul>
<h3 data-start="1312" data-end="1324">Donation</h3>
<ul data-start="1325" data-end="1514">
<li data-start="1325" data-end="1370">
<p data-start="1327" data-end="1370">DonationId, Amount, DonationDate, Message</p>
</li>
<li data-start="1371" data-end="1425">
<p data-start="1373" data-end="1425">PaymentMethod, Status (Completed, Pending, Failed)</p>
</li>
<li data-start="1426" data-end="1452">
<p data-start="1428" data-end="1452">DonorId, SponsorshipId</p>
</li>
<li data-start="1453" data-end="1514">
<p data-start="1455" data-end="1514">Relations: Many-to-One → Donor, Many-to-One → Sponsorship</p>
</li>
</ul>
<hr data-start="1516" data-end="1519">
<h2 data-start="1521" data-end="1537">API Endpoints</h2>
<h3 data-start="1539" data-end="1559">Sponsorship CRUD</h3>
<ul data-start="1560" data-end="1984">
<li data-start="1560" data-end="1630">
<p data-start="1562" data-end="1630"><code data-start="1562" data-end="1585">GET /api/Sponsorships</code> – List with filtering, pagination, sorting</p>
</li>
<li data-start="1631" data-end="1708">
<p data-start="1633" data-end="1708"><code data-start="1633" data-end="1661">GET /api/Sponsorships/{id}</code> – Get sponsorship by ID (includes donations)</p>
</li>
<li data-start="1709" data-end="1775">
<p data-start="1711" data-end="1775"><code data-start="1711" data-end="1735">POST /api/Sponsorships</code> – Create sponsorship (Admin, Manager)</p>
</li>
<li data-start="1776" data-end="1847">
<p data-start="1778" data-end="1847"><code data-start="1778" data-end="1806">PUT /api/Sponsorships/{id}</code> – Update sponsorship (partial updates)</p>
</li>
<li data-start="1848" data-end="1917">
<p data-start="1850" data-end="1917"><code data-start="1850" data-end="1881">DELETE /api/Sponsorships/{id}</code> – Delete sponsorship (Admin only)</p>
</li>
<li data-start="1918" data-end="1984">
<p data-start="1920" data-end="1984"><code data-start="1920" data-end="1957">PATCH /api/Sponsorships/{id}/status</code> – Update status manually</p>
</li>
</ul>
<h3 data-start="1986" data-end="1999">Donations</h3>
<ul data-start="2000" data-end="2072">
<li data-start="2000" data-end="2072">
<p data-start="2002" data-end="2072"><code data-start="2002" data-end="2038">POST /api/Sponsorships/{id}/donate</code> – Add donation to a sponsorship</p>
</li>
</ul>
<h3 data-start="2074" data-end="2098">Statistics &amp; Queries</h3>
<ul data-start="2099" data-end="2514">
<li data-start="2099" data-end="2162">
<p data-start="2101" data-end="2162"><code data-start="2101" data-end="2130">GET /api/Sponsorships/stats</code> – Overall platform statistics</p>
</li>
<li data-start="2163" data-end="2242">
<p data-start="2165" data-end="2242"><code data-start="2165" data-end="2195">GET /api/Sponsorships/urgent</code> – Active sponsorships with deadline ≤ 7 days</p>
</li>
<li data-start="2243" data-end="2324">
<p data-start="2245" data-end="2324"><code data-start="2245" data-end="2285">GET /api/Sponsorships/featured?count=5</code> – Sponsorships with highest progress</p>
</li>
<li data-start="2325" data-end="2412">
<p data-start="2327" data-end="2412"><code data-start="2327" data-end="2383">GET /api/Sponsorships/patient/{patientId}/total-raised</code> – Total raised for patient</p>
</li>
<li data-start="2413" data-end="2514">
<p data-start="2415" data-end="2514"><code data-start="2415" data-end="2450">POST /api/Sponsorships/{id}/close</code> – Close sponsorship (Completed or Cancelled based on funding)</p>
</li>
</ul>
<hr data-start="2516" data-end="2519">
<h2 data-start="2521" data-end="2537">Service Layer</h2>
<p data-start="2539" data-end="2570"><strong data-start="2539" data-end="2570">ISponsorshipService Methods</strong></p>
<ul data-start="2571" data-end="2841">
<li data-start="2571" data-end="2634">
<p data-start="2573" data-end="2634">CRUD operations, filtering, statistics, donation processing</p>
</li>
<li data-start="2635" data-end="2706">
<p data-start="2637" data-end="2706">Automatic status calculation (Active, Completed, Cancelled, Paused)</p>
</li>
<li data-start="2707" data-end="2764">
<p data-start="2709" data-end="2764">Urgent status calculation for near-deadline campaigns</p>
</li>
<li data-start="2765" data-end="2841">
<p data-start="2767" data-end="2841">Computed properties update: ProgressPercentage, AmountNeeded, DonorCount</p>
</li>
</ul>
<p data-start="2843" data-end="2864"><strong data-start="2843" data-end="2864">Donation Workflow</strong></p>
<ol data-start="2865" data-end="3049">
<li data-start="2865" data-end="2910">
<p data-start="2868" data-end="2910">Validate sponsorship and donor existence</p>
</li>
<li data-start="2911" data-end="2938">
<p data-start="2914" data-end="2938">Create donation record</p>
</li>
<li data-start="2939" data-end="2985">
<p data-start="2942" data-end="2985">Update sponsorship amount and donor count</p>
</li>
<li data-start="2986" data-end="3017">
<p data-start="2989" data-end="3017">Update donor total donated</p>
</li>
<li data-start="3018" data-end="3049">
<p data-start="3021" data-end="3049">Return updated sponsorship</p>
</li>
</ol>
<hr data-start="3051" data-end="3054">
<h2 data-start="3056" data-end="3075">Validation Rules</h2>
<p data-start="3077" data-end="3092"><strong data-start="3077" data-end="3092">Sponsorship</strong></p>
<ul data-start="3093" data-end="3378">
<li data-start="3093" data-end="3126">
<p data-start="3095" data-end="3126">GoalDescription: 10-500 chars</p>
</li>
<li data-start="3127" data-end="3146">
<p data-start="3129" data-end="3146">GoalAmount: &gt; 0</p>
</li>
<li data-start="3147" data-end="3195">
<p data-start="3149" data-end="3195">Status: Active, Completed, Cancelled, Paused</p>
</li>
<li data-start="3196" data-end="3250">
<p data-start="3198" data-end="3250">Category: Medical, Education, Shelter, Food, Other</p>
</li>
<li data-start="3251" data-end="3284">
<p data-start="3253" data-end="3284">Story: Optional, ≤ 1000 chars</p>
</li>
<li data-start="3285" data-end="3331">
<p data-start="3287" data-end="3331">ImageUrl: Optional, valid URL, ≤ 500 chars</p>
</li>
<li data-start="3332" data-end="3354">
<p data-start="3334" data-end="3354">Deadline: Optional</p>
</li>
<li data-start="3355" data-end="3378">
<p data-start="3357" data-end="3378">PatientId: Required</p>
</li>
</ul>
<p data-start="3380" data-end="3392"><strong data-start="3380" data-end="3392">Donation</strong></p>
<ul data-start="3393" data-end="3473">
<li data-start="3393" data-end="3414">
<p data-start="3395" data-end="3414">DonorId: Required</p>
</li>
<li data-start="3415" data-end="3433">
<p data-start="3417" data-end="3433">Amount: &gt; 0.01</p>
</li>
<li data-start="3434" data-end="3473">
<p data-start="3436" data-end="3473">PaymentMethod: Required, ≤ 50 chars</p>
</li>
</ul>
<hr data-start="3475" data-end="3478">
<h2 data-start="3480" data-end="3497">Business Logic</h2>
<ul data-start="3498" data-end="3731">
<li data-start="3498" data-end="3562">
<p data-start="3500" data-end="3562">Sponsorship Lifecycle: Active → Completed/Cancelled → Paused</p>
</li>
<li data-start="3563" data-end="3604">
<p data-start="3565" data-end="3604">Urgent Status: Deadline within 7 days</p>
</li>
<li data-start="3605" data-end="3658">
<p data-start="3607" data-end="3658">Fully funded detection: AmountRaised ≥ GoalAmount</p>
</li>
<li data-start="3659" data-end="3731">
<p data-start="3661" data-end="3731">Automatic real-time updates for progress, urgent status, donor count</p>
</li>
</ul>
<hr data-start="3733" data-end="3736">
<h2 data-start="3738" data-end="3763">Statistics &amp; Analytics</h2>
<ul data-start="3764" data-end="4056">
<li data-start="3764" data-end="3805">
<p data-start="3766" data-end="3805">Total sponsorships, active, completed</p>
</li>
<li data-start="3806" data-end="3845">
<p data-start="3808" data-end="3845">Total goal amount and amount raised</p>
</li>
<li data-start="3846" data-end="3883">
<p data-start="3848" data-end="3883">Total donations and unique donors</p>
</li>
<li data-start="3884" data-end="3935">
<p data-start="3886" data-end="3935">Sponsorship distribution by category and status</p>
</li>
<li data-start="3936" data-end="3965">
<p data-start="3938" data-end="3965">Urgent sponsorships count</p>
</li>
<li data-start="3966" data-end="4056">
<p data-start="3968" data-end="4056">Use Cases: Dashboard analytics, donor impact, campaign tracking, financial forecasting</p>
</li>
</ul>
<hr data-start="4058" data-end="4061">
<h2 data-start="4063" data-end="4084">Financial Features</h2>
<ul data-start="4085" data-end="4286">
<li data-start="4085" data-end="4136">
<p data-start="4087" data-end="4136">Real-time progress percentage and amount needed</p>
</li>
<li data-start="4137" data-end="4161">
<p data-start="4139" data-end="4161">Donor count tracking</p>
</li>
<li data-start="4162" data-end="4229">
<p data-start="4164" data-end="4229">Multi-donor support, donation messages, payment method tracking</p>
</li>
<li data-start="4230" data-end="4286">
<p data-start="4232" data-end="4286">Atomic donation transactions and financial integrity</p>
</li>
</ul>
<hr data-start="4288" data-end="4291">
<h2 data-start="4293" data-end="4317">Setup &amp; Configuration</h2>
<ul data-start="4318" data-end="4516">
<li data-start="4318" data-end="4352">
<p data-start="4320" data-end="4352">.NET 6+, Entity Framework Core</p>
</li>
<li data-start="4353" data-end="4443">
<p data-start="4355" data-end="4443">Dependency Injection: <code data-start="4377" data-end="4441">services.AddScoped&lt;ISponsorshipService, SponsorshipService&gt;();</code></p>
</li>
<li data-start="4444" data-end="4516">
<p data-start="4446" data-end="4516">Patient and Donor entities must exist for sponsorships and donations</p>
</li>
</ul>
<hr data-start="4518" data-end="4521">
<h2 data-start="4523" data-end="4530">DTOs</h2>
<ul data-start="4531" data-end="4890">
<li data-start="4531" data-end="4656">
<p data-start="4533" data-end="4656"><strong data-start="4533" data-end="4551">SponsorshipDto</strong>: Basic info + computed fields (ProgressPercentage, IsFullyFunded, IsUrgent, AmountNeeded, PatientName)</p>
</li>
<li data-start="4657" data-end="4746">
<p data-start="4659" data-end="4746"><strong data-start="4659" data-end="4691">Create/Update SponsorshipDto</strong>: Input models (partial updates supported for Update)</p>
</li>
<li data-start="4747" data-end="4793">
<p data-start="4749" data-end="4793"><strong data-start="4749" data-end="4775">DonateToSponsorshipDto</strong>: Donation input</p>
</li>
<li data-start="4794" data-end="4844">
<p data-start="4796" data-end="4844"><strong data-start="4796" data-end="4820">SponsorshipFilterDto</strong>: Filtering parameters</p>
</li>
<li data-start="4845" data-end="4890">
<p data-start="4847" data-end="4890"><strong data-start="4847" data-end="4870">SponsorshipStatsDto</strong>: Statistical data</p>
</li>
</ul>
<hr data-start="4892" data-end="4895">
<h2 data-start="4897" data-end="4922">Testing Considerations</h2>
<ul data-start="4923" data-end="5130">
<li data-start="4923" data-end="5029">
<p data-start="4925" data-end="5029">Unit Tests: Progress calculation, urgent status, fully funded logic, donation processing, filter logic</p>
</li>
<li data-start="5030" data-end="5130">
<p data-start="5032" data-end="5130">Integration Tests: Complete lifecycle, concurrent donations, statistics aggregation, performance</p>
</li>
</ul>
<hr data-start="5132" data-end="5135">
<h2 data-start="5137" data-end="5154">Best Practices</h2>
<ul data-start="5155" data-end="5452">
<li data-start="5155" data-end="5187">
<p data-start="5157" data-end="5187">Clear separation of concerns</p>
</li>
<li data-start="5188" data-end="5238">
<p data-start="5190" data-end="5238">Computed properties encapsulate business logic</p>
</li>
<li data-start="5239" data-end="5292">
<p data-start="5241" data-end="5292">Transaction safety and atomic donation processing</p>
</li>
<li data-start="5293" data-end="5348">
<p data-start="5295" data-end="5348">Logging and error handling for financial operations</p>
</li>
<li data-start="5349" data-end="5407">
<p data-start="5351" data-end="5407">Optimized queries, eager loading, pagination, indexing</p>
</li>
<li data-start="5408" data-end="5452">
<p data-start="5410" data-end="5452">Role-based authorization and audit trail</p>
</li>
</ul>
<hr data-start="5454" data-end="5457">
<h2 data-start="5459" data-end="5481">Future Enhancements</h2>
<ul data-start="5482" data-end="5740">
<li data-start="5482" data-end="5537">
<p data-start="5484" data-end="5537">Recurring donations, donation tiers, social sharing</p>
</li>
<li data-start="5538" data-end="5602">
<p data-start="5540" data-end="5602">Payment gateway integration, tax receipts, donor recognition</p>
</li>
<li data-start="5603" data-end="5667">
<p data-start="5605" data-end="5667">Campaign milestones, mobile payments, multi-currency support</p>
</li>
<li data-start="5668" data-end="5740">
<p data-start="5670" data-end="5740">Repository pattern, caching, background jobs, GraphQL, microservices</p>
</li>
</ul>
<hr data-start="5742" data-end="5745">
<h2 data-start="5747" data-end="5764">Error Handling</h2>
<ul data-start="5765" data-end="5942">
<li data-start="5765" data-end="5826">
<p data-start="5767" data-end="5826">Common HTTP codes: 200, 201, 400, 401, 403, 404, 409, 500</p>
</li>
<li data-start="5827" data-end="5942">
<p data-start="5829" data-end="5942">Specific scenarios: Non-existent patient/donor, invalid amount or category, concurrent donation race conditions</p>
</li>
</ul>
<hr data-start="5944" data-end="5947">
<h2 data-start="5949" data-end="5967">User Experience</h2>
<p data-start="5968" data-end="6202"><strong data-start="5968" data-end="5979">Public:</strong> Browse campaigns, view details, make donations, view statistics<br data-start="6043" data-end="6046">
<strong data-start="6046" data-end="6056">Admin:</strong> Campaign management, donation tracking, analytics dashboard<br data-start="6116" data-end="6119">
<strong data-start="6119" data-end="6129">Donor:</strong> Donation history, impact visibility, optional messages and recognition</p>
<!--EndFragment-->
</body>
</html>