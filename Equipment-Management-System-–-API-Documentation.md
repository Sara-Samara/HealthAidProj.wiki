<html>
<body>
<!--StartFragment--><h1 data-start="154" data-end="203">Equipment Management System – API Documentation</h1>
<h2 data-start="205" data-end="216">Overview</h2>
<p data-start="217" data-end="480">The <strong data-start="221" data-end="252">Equipment Management System</strong> is an inventory and asset tracking module in <strong data-start="298" data-end="314">HealthAidAPI</strong> for managing medical and operational equipment in NGOs. It covers the full lifecycle: tracking, maintenance scheduling, location transfers, and statistical analysis.</p>
<hr data-start="482" data-end="485">
<h2 data-start="487" data-end="502">Architecture</h2>
<h3 data-start="503" data-end="522">Main Components</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Component | Type | Description
-- | -- | --
EquipmentController | API Controller | Handles HTTP requests for equipment
IEquipmentService | Interface | Defines business logic for equipment
EquipmentService | Service | Implements equipment business logic
Equipment | Entity | Database model for equipment
DTOs | EquipmentDto, Create/UpdateEquipmentDto, FilterDto, StatsDto, MaintenanceScheduleDto, TransferDto, BulkUpdateDto | Input/output models

</div></div>
<hr data-start="1015" data-end="1018">
<h2 data-start="1020" data-end="1037">Database Model</h2>
<h3 data-start="1039" data-end="1052">Equipment</h3>
<ul data-start="1053" data-end="1509">
<li data-start="1053" data-end="1268">
<p data-start="1055" data-end="1268"><strong data-start="1055" data-end="1066">Fields:</strong> EquipmentId, Name, Type, CurrentLocation, AvailableStatus, Model, SerialNumber, Description, Quantity, EstimatedValue, LastMaintenanceDate, NextMaintenanceDate, Condition, NGOId, AddedDate, UpdatedAt</p>
</li>
<li data-start="1269" data-end="1306">
<p data-start="1271" data-end="1306"><strong data-start="1271" data-end="1286">Navigation:</strong> Many-to-One → NGO</p>
</li>
<li data-start="1307" data-end="1509">
<p data-start="1309" data-end="1335"><strong data-start="1309" data-end="1333">Computed Properties:</strong></p>
<ul data-start="1338" data-end="1509">
<li data-start="1338" data-end="1394">
<p data-start="1340" data-end="1394"><code data-start="1340" data-end="1358">NeedsMaintenance</code> → Next maintenance within 30 days</p>
</li>
<li data-start="1397" data-end="1448">
<p data-start="1399" data-end="1448"><code data-start="1399" data-end="1411">IsCritical</code> → Poor condition or in maintenance</p>
</li>
<li data-start="1451" data-end="1509">
<p data-start="1453" data-end="1509"><code data-start="1453" data-end="1475">DaysUntilMaintenance</code> → Countdown to next maintenance</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1511" data-end="1514">
<h2 data-start="1516" data-end="1532">API Endpoints</h2>
<h3 data-start="1534" data-end="1553">CRUD Operations</h3>
<ul data-start="1554" data-end="1944">
<li data-start="1554" data-end="1626">
<p data-start="1556" data-end="1626"><code data-start="1556" data-end="1576">GET /api/Equipment</code> – List all equipment (filter, pagination, sort)</p>
</li>
<li data-start="1627" data-end="1678">
<p data-start="1629" data-end="1678"><code data-start="1629" data-end="1654">GET /api/Equipment/{id}</code> – Get equipment by ID</p>
</li>
<li data-start="1679" data-end="1743">
<p data-start="1681" data-end="1743"><code data-start="1681" data-end="1702">POST /api/Equipment</code> – Create equipment (Admin, NGOManager)</p>
</li>
<li data-start="1744" data-end="1818">
<p data-start="1746" data-end="1818"><code data-start="1746" data-end="1771">PUT /api/Equipment/{id}</code> – Update equipment (partial updates allowed)</p>
</li>
<li data-start="1819" data-end="1870">
<p data-start="1821" data-end="1870"><code data-start="1821" data-end="1849">DELETE /api/Equipment/{id}</code> – Delete equipment</p>
</li>
<li data-start="1871" data-end="1944">
<p data-start="1873" data-end="1944"><code data-start="1873" data-end="1908">DELETE /api/Equipment/ngo/{ngoId}</code> – Delete all equipment for an NGO</p>
</li>
</ul>
<h3 data-start="1946" data-end="1973">Maintenance &amp; Transfers</h3>
<ul data-start="1974" data-end="2232">
<li data-start="1974" data-end="2040">
<p data-start="1976" data-end="2040"><code data-start="1976" data-end="2015">PATCH /api/Equipment/{id}/maintenance</code> – Schedule maintenance</p>
</li>
<li data-start="2041" data-end="2101">
<p data-start="2043" data-end="2101"><code data-start="2043" data-end="2079">PATCH /api/Equipment/{id}/transfer</code> – Transfer location</p>
</li>
<li data-start="2102" data-end="2177">
<p data-start="2104" data-end="2177"><code data-start="2104" data-end="2143">GET /api/Equipment/maintenance-needed</code> – Equipment needing maintenance</p>
</li>
<li data-start="2178" data-end="2232">
<p data-start="2180" data-end="2232"><code data-start="2180" data-end="2209">GET /api/Equipment/critical</code> – Critical equipment</p>
</li>
</ul>
<h3 data-start="2234" data-end="2258">Queries &amp; Statistics</h3>
<ul data-start="2259" data-end="2614">
<li data-start="2259" data-end="2315">
<p data-start="2261" data-end="2315"><code data-start="2261" data-end="2293">GET /api/Equipment/type/{type}</code> – Equipment by type</p>
</li>
<li data-start="2316" data-end="2384">
<p data-start="2318" data-end="2384"><code data-start="2318" data-end="2358">GET /api/Equipment/location/{location}</code> – Equipment by location</p>
</li>
<li data-start="2385" data-end="2438">
<p data-start="2387" data-end="2438"><code data-start="2387" data-end="2413">GET /api/Equipment/stats</code> – Equipment statistics</p>
</li>
<li data-start="2439" data-end="2497">
<p data-start="2441" data-end="2497"><code data-start="2441" data-end="2479">GET /api/Equipment/count/ngo/{ngoId}</code> – Count per NGO</p>
</li>
<li data-start="2498" data-end="2550">
<p data-start="2500" data-end="2550"><code data-start="2500" data-end="2534">PATCH /api/Equipment/bulk-update</code> – Bulk update</p>
</li>
<li data-start="2551" data-end="2614">
<p data-start="2553" data-end="2614"><code data-start="2553" data-end="2593">GET /api/Equipment/search/{searchTerm}</code> – Search equipment</p>
</li>
</ul>
<hr data-start="2616" data-end="2619">
<h2 data-start="2621" data-end="2637">Service Layer</h2>
<p data-start="2639" data-end="2668"><strong data-start="2639" data-end="2668">IEquipmentService Methods</strong></p>
<ul data-start="2669" data-end="2978">
<li data-start="2669" data-end="2746">
<p data-start="2671" data-end="2746">Full CRUD, filtering, stats, maintenance, transfers, bulk updates, search</p>
</li>
<li data-start="2747" data-end="2978">
<p data-start="2749" data-end="2768"><strong data-start="2749" data-end="2766">Key Features:</strong></p>
<ul data-start="2771" data-end="2978">
<li data-start="2771" data-end="2857">
<p data-start="2773" data-end="2857">Text, type, location, status, condition, maintenance, critical, value, NGO filters</p>
</li>
<li data-start="2860" data-end="2901">
<p data-start="2862" data-end="2901">Maintenance logic: <code data-start="2881" data-end="2899">NeedsMaintenance</code></p>
</li>
<li data-start="2904" data-end="2936">
<p data-start="2906" data-end="2936">Critical logic: <code data-start="2922" data-end="2934">IsCritical</code></p>
</li>
<li data-start="2939" data-end="2978">
<p data-start="2941" data-end="2978">Serial number uniqueness validation</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2980" data-end="2983">
<h2 data-start="2985" data-end="3004">Validation Rules</h2>
<p data-start="3006" data-end="3016"><strong data-start="3006" data-end="3016">Entity</strong></p>
<ul data-start="3017" data-end="3387">
<li data-start="3017" data-end="3038">
<p data-start="3019" data-end="3038">Name: 3–100 chars</p>
</li>
<li data-start="3039" data-end="3061">
<p data-start="3041" data-end="3061">Type: max 50 chars</p>
</li>
<li data-start="3062" data-end="3094">
<p data-start="3064" data-end="3094">CurrentLocation: 3–200 chars</p>
</li>
<li data-start="3095" data-end="3155">
<p data-start="3097" data-end="3155">AvailableStatus: Available, InUse, Maintenance, Reserved</p>
</li>
<li data-start="3156" data-end="3179">
<p data-start="3158" data-end="3179">Model: max 50 chars</p>
</li>
<li data-start="3180" data-end="3219">
<p data-start="3182" data-end="3219">SerialNumber: max 100 chars, unique</p>
</li>
<li data-start="3220" data-end="3250">
<p data-start="3222" data-end="3250">Description: max 500 chars</p>
</li>
<li data-start="3251" data-end="3280">
<p data-start="3253" data-end="3280">Quantity: positive number</p>
</li>
<li data-start="3281" data-end="3316">
<p data-start="3283" data-end="3316">EstimatedValue: positive number</p>
</li>
<li data-start="3317" data-end="3359">
<p data-start="3319" data-end="3359">Condition: Excellent, Good, Fair, Poor</p>
</li>
<li data-start="3360" data-end="3387">
<p data-start="3362" data-end="3387">NGOId: required, exists</p>
</li>
</ul>
<p data-start="3389" data-end="3397"><strong data-start="3389" data-end="3397">DTOs</strong></p>
<ul data-start="3398" data-end="3659">
<li data-start="3398" data-end="3471">
<p data-start="3400" data-end="3471">CreateEquipmentDto: Required fields, serial uniqueness, NGO existence</p>
</li>
<li data-start="3472" data-end="3511">
<p data-start="3474" data-end="3511">UpdateEquipmentDto: Partial updates</p>
</li>
<li data-start="3512" data-end="3560">
<p data-start="3514" data-end="3560">MaintenanceScheduleDto: Future date required</p>
</li>
<li data-start="3561" data-end="3608">
<p data-start="3563" data-end="3608">EquipmentTransferDto: New location required</p>
</li>
<li data-start="3609" data-end="3659">
<p data-start="3611" data-end="3659">BulkEquipmentUpdateDto: Equipment IDs required</p>
</li>
</ul>
<hr data-start="3661" data-end="3664">
<h2 data-start="3666" data-end="3683">Business Logic</h2>
<ul data-start="3684" data-end="3923">
<li data-start="3684" data-end="3752">
<p data-start="3686" data-end="3752"><strong data-start="3686" data-end="3707">Status Lifecycle:</strong> Available → InUse → Maintenance → Reserved</p>
</li>
<li data-start="3753" data-end="3809">
<p data-start="3755" data-end="3809"><strong data-start="3755" data-end="3776">Condition Levels:</strong> Excellent → Good → Fair → Poor</p>
</li>
<li data-start="3810" data-end="3859">
<p data-start="3812" data-end="3859"><strong data-start="3812" data-end="3828">Maintenance:</strong> Scheduled, overdue, upcoming</p>
</li>
<li data-start="3860" data-end="3923">
<p data-start="3862" data-end="3923"><strong data-start="3862" data-end="3885">Critical Equipment:</strong> Poor condition or under maintenance</p>
</li>
</ul>
<hr data-start="3925" data-end="3928">
<h2 data-start="3930" data-end="3955">Statistics &amp; Analytics</h2>
<ul data-start="3956" data-end="4090">
<li data-start="3956" data-end="4057">
<p data-start="3958" data-end="4057"><strong data-start="3958" data-end="3970">Metrics:</strong> Total, by status, by condition, by type, by location, asset value, maintenance needs</p>
</li>
<li data-start="4058" data-end="4090">
<p data-start="4060" data-end="4090"><strong data-start="4060" data-end="4090">EquipmentStatsDto Example:</strong></p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="4091" data-end="4584"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"totalEquipment"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">150</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"availableEquipment"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">85</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"inUseEquipment"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">45</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"maintenanceEquipment"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">12</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"reservedEquipment"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">8</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"criticalEquipment"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">10</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"needsMaintenanceCount"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">18</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"totalValue"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">1250000.00</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"equipmentByType"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"Medical"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">80</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Surgical"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">40</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Diagnostic"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">20</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Support"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">10</span></span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"equipmentByCondition"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"Excellent"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">50</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Good"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">70</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Fair"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">25</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Poor"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">5</span></span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"equipmentByLocation"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"Main Clinic"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">60</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Field Hospital"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">45</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Storage"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">25</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Mobile Unit"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">20</span></span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4586" data-end="4589">
<h2 data-start="4591" data-end="4614">Equipment Categories</h2>
<ul data-start="4615" data-end="4737">
<li data-start="4615" data-end="4737">
<p data-start="4617" data-end="4737">Medical, Surgical, Diagnostic, Laboratory, Monitoring, Emergency, Support, Transport, IT/Communication, Administrative</p>
</li>
</ul>
<hr data-start="4739" data-end="4742">
<h2 data-start="4744" data-end="4768">Setup &amp; Configuration</h2>
<ul data-start="4769" data-end="4986">
<li data-start="4769" data-end="4837">
<p data-start="4771" data-end="4837">DI: <code data-start="4775" data-end="4835">services.AddScoped&lt;IEquipmentService, EquipmentService&gt;();</code></p>
</li>
<li data-start="4838" data-end="4889">
<p data-start="4840" data-end="4889">Required Packages: EF Core, AutoMapper, Logging</p>
</li>
<li data-start="4890" data-end="4986">
<p data-start="4892" data-end="4986">Database: Indexes for Type, Location, Status, Condition; FK constraints; unique SerialNumber</p>
</li>
</ul>
<hr data-start="4988" data-end="4991">
<h2 data-start="4993" data-end="5018">Testing Considerations</h2>
<ul data-start="5019" data-end="5249">
<li data-start="5019" data-end="5139">
<p data-start="5021" data-end="5139"><strong data-start="5021" data-end="5036">Unit Tests:</strong> Maintenance calculation, critical identification, serial uniqueness, filter logic, stats, validation</p>
</li>
<li data-start="5140" data-end="5249">
<p data-start="5142" data-end="5249"><strong data-start="5142" data-end="5164">Integration Tests:</strong> Lifecycle, maintenance workflow, transfer, bulk updates, large dataset performance</p>
</li>
</ul>
<hr data-start="5251" data-end="5254">
<h2 data-start="5256" data-end="5273">Best Practices</h2>
<ul data-start="5274" data-end="5464">
<li data-start="5274" data-end="5345">
<p data-start="5276" data-end="5345">Separation of concerns, computed properties, centralized validation</p>
</li>
<li data-start="5346" data-end="5404">
<p data-start="5348" data-end="5404">Logging, error handling, pagination, optimized queries</p>
</li>
<li data-start="5405" data-end="5464">
<p data-start="5407" data-end="5464">Role-based authorization, input validation, audit trail</p>
</li>
</ul>
<hr data-start="5466" data-end="5469">
<h2 data-start="5471" data-end="5493">Future Enhancements</h2>
<ul data-start="5494" data-end="5851">
<li data-start="5494" data-end="5693">
<p data-start="5496" data-end="5693">QR/Barcode tracking, maintenance history, warranty tracking, depreciation, usage tracking, reservation system, mobile app integration, geolocation, predictive maintenance, procurement integration</p>
</li>
<li data-start="5694" data-end="5851">
<p data-start="5696" data-end="5851">Code: Repository pattern, caching, background jobs, API versioning, health checks, rate limiting, webhook support, GraphQL, event sourcing, microservices</p>
</li>
</ul>
<hr data-start="5853" data-end="5856">
<h2 data-start="5858" data-end="5875">Error Handling</h2>
<ul data-start="5876" data-end="6068">
<li data-start="5876" data-end="5936">
<p data-start="5878" data-end="5936"><strong data-start="5878" data-end="5895">Common Codes:</strong> 200, 201, 400, 401, 403, 404, 409, 500</p>
</li>
<li data-start="5937" data-end="6068">
<p data-start="5939" data-end="6068"><strong data-start="5939" data-end="5953">Scenarios:</strong> Non-existent NGO, duplicate serial number, invalid status/condition, past maintenance dates, unauthorized access</p>
</li>
</ul>
<hr data-start="6070" data-end="6073">
<h2 data-start="6075" data-end="6093">User Experience</h2>
<ul data-start="6094" data-end="6545">
<li data-start="6094" data-end="6219">
<p data-start="6096" data-end="6219"><strong data-start="6096" data-end="6115">Admin Features:</strong> Filtering, bulk operations, critical alerts, maintenance planning, location management, stats, export</p>
</li>
<li data-start="6220" data-end="6359">
<p data-start="6222" data-end="6359"><strong data-start="6222" data-end="6238">Operational:</strong> Real-time status, maintenance reminders, location tracking, condition monitoring, inventory management, value tracking</p>
</li>
<li data-start="6360" data-end="6454">
<p data-start="6362" data-end="6454"><strong data-start="6362" data-end="6376">Reporting:</strong> Inventory, maintenance, financial, utilization, condition, location reports</p>
</li>
<li data-start="6455" data-end="6545">
<p data-start="6457" data-end="6545"><strong data-start="6457" data-end="6471">Technical:</strong> API access, webhooks, exports, integration, audit trail, backup/restore</p></li></ul><!--EndFragment-->
</body>
</html>