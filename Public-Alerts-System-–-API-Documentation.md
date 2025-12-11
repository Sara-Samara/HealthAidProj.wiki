<html>
<body>
<!--StartFragment--><h1 data-start="165" data-end="207">Public Alerts System – API Documentation</h1>
<h2 data-start="209" data-end="220">Overview</h2>
<p data-start="221" data-end="473">The <strong data-start="225" data-end="249">Public Alerts System</strong> in <strong data-start="253" data-end="269">HealthAidAPI</strong> broadcasts critical notifications, warnings, and updates to the public. It handles emergency alerts, health advisories, safety warnings, and other public information across regions and severity levels.</p>
<hr data-start="475" data-end="478">
<h2 data-start="480" data-end="495">Architecture</h2>
<h3 data-start="496" data-end="515">Main Components</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Component | Type | Description
-- | -- | --
PublicAlertService | Service | Implements alert business logic
IPublicAlertService | Interface | Defines alert operations
PublicAlert | Entity | Database model for alerts
DTOs | PublicAlertDto, Create/UpdatePublicAlertDto, FilterDto, AlertStatsDto | Input/output models

</div></div>
<hr data-start="873" data-end="876">
<h2 data-start="878" data-end="895">Database Model</h2>
<h3 data-start="897" data-end="912">PublicAlert</h3>
<ul data-start="913" data-end="1307">
<li data-start="913" data-end="1112">
<p data-start="915" data-end="1112"><strong data-start="915" data-end="926">Fields:</strong> PublicAlertId, Title, Description, Region, AlertType, Severity, Status, IsActive, MoreInfoUrl, ContactInfo, Latitude, Longitude, ExpiryDate, ViewCount, UserId, DatePosted, LastUpdated</p>
</li>
<li data-start="1113" data-end="1160">
<p data-start="1115" data-end="1160"><strong data-start="1115" data-end="1130">Navigation:</strong> Many-to-One → User (poster)</p>
</li>
<li data-start="1161" data-end="1307">
<p data-start="1163" data-end="1189"><strong data-start="1163" data-end="1187">Computed Properties:</strong></p>
<ul data-start="1192" data-end="1307">
<li data-start="1192" data-end="1260">
<p data-start="1194" data-end="1260"><code data-start="1194" data-end="1213">IsCurrentlyActive</code> → Status is Active and ExpiryDate not passed</p>
</li>
<li data-start="1263" data-end="1307">
<p data-start="1265" data-end="1307"><code data-start="1265" data-end="1274">TimeAgo</code> → Human-readable relative time</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="1309" data-end="1337">Example <code data-start="1321" data-end="1330">TimeAgo</code> Helper</h3>
<pre class="overflow-visible! px-0!" data-start="1338" data-end="1770"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-csharp"><span><span><span class="hljs-function"><span class="hljs-keyword">private</span></span></span><span> </span><span><span class="hljs-keyword">static</span></span><span> </span><span><span class="hljs-built_in">string</span></span><span> </span><span><span class="hljs-title">GetTimeAgo</span></span><span>(</span><span><span class="hljs-params">DateTime date</span></span><span>)
{
    </span><span><span class="hljs-keyword">var</span></span><span> timeSpan = DateTime.UtcNow - date;
    </span><span><span class="hljs-keyword">if</span></span><span> (timeSpan.TotalMinutes &lt; </span><span><span class="hljs-number">1</span></span><span>) </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-string">"Just now"</span></span><span>;
    </span><span><span class="hljs-keyword">if</span></span><span> (timeSpan.TotalHours &lt; </span><span><span class="hljs-number">1</span></span><span>) </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-string">$"<span class="hljs-subst">{(<span class="hljs-built_in">int</span></span></span></span><span>)timeSpan.TotalMinutes}m ago";
    </span><span><span class="hljs-keyword">if</span></span><span> (timeSpan.TotalDays &lt; </span><span><span class="hljs-number">1</span></span><span>) </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-string">$"<span class="hljs-subst">{(<span class="hljs-built_in">int</span></span></span></span><span>)timeSpan.TotalHours}h ago";
    </span><span><span class="hljs-keyword">if</span></span><span> (timeSpan.TotalDays &lt; </span><span><span class="hljs-number">30</span></span><span>) </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-string">$"<span class="hljs-subst">{(<span class="hljs-built_in">int</span></span></span></span><span>)timeSpan.TotalDays}d ago";
    </span><span><span class="hljs-keyword">return</span></span><span> date.ToString(</span><span><span class="hljs-string">"MMM dd, yyyy"</span></span><span>);
}
</span></span></code></div></div></pre>
<hr data-start="1772" data-end="1775">
<h2 data-start="1777" data-end="1793">API Endpoints</h2>
<h3 data-start="1795" data-end="1810">Alerts CRUD</h3>
<ul data-start="1811" data-end="2225">
<li data-start="1811" data-end="1892">
<p data-start="1813" data-end="1892"><code data-start="1813" data-end="1836">GET /api/PublicAlerts</code> – List alerts with filtering, pagination, and sorting</p>
</li>
<li data-start="1893" data-end="1943">
<p data-start="1895" data-end="1943"><code data-start="1895" data-end="1923">GET /api/PublicAlerts/{id}</code> – Get alert by ID</p>
</li>
<li data-start="1944" data-end="2009">
<p data-start="1946" data-end="2009"><code data-start="1946" data-end="1970">POST /api/PublicAlerts</code> – Create alert (Authenticated users)</p>
</li>
<li data-start="2010" data-end="2084">
<p data-start="2012" data-end="2084"><code data-start="2012" data-end="2040">PUT /api/PublicAlerts/{id}</code> – Update alert (Original poster or Admin)</p>
</li>
<li data-start="2085" data-end="2148">
<p data-start="2087" data-end="2148"><code data-start="2087" data-end="2118">DELETE /api/PublicAlerts/{id}</code> – Delete alert (Admin only)</p>
</li>
<li data-start="2149" data-end="2225">
<p data-start="2151" data-end="2225"><code data-start="2151" data-end="2195">PATCH /api/PublicAlerts/{id}/toggle-status</code> – Activate/Deactivate alert</p>
</li>
</ul>
<h3 data-start="2227" data-end="2244">Other Queries</h3>
<ul data-start="2245" data-end="2471">
<li data-start="2245" data-end="2303">
<p data-start="2247" data-end="2303"><code data-start="2247" data-end="2285">GET /api/PublicAlerts/recent?count=5</code> – Recent alerts</p>
</li>
<li data-start="2304" data-end="2362">
<p data-start="2306" data-end="2362"><code data-start="2306" data-end="2343">GET /api/PublicAlerts/user/{userId}</code> – Alerts by user</p>
</li>
<li data-start="2363" data-end="2415">
<p data-start="2365" data-end="2415"><code data-start="2365" data-end="2394">GET /api/PublicAlerts/stats</code> – Alert statistics</p>
</li>
<li data-start="2416" data-end="2471">
<p data-start="2418" data-end="2471"><code data-start="2418" data-end="2448">GET /api/PublicAlerts/active</code> – Active alerts only</p>
</li>
</ul>
<hr data-start="2473" data-end="2476">
<h2 data-start="2478" data-end="2494">Service Layer</h2>
<p data-start="2496" data-end="2527"><strong data-start="2496" data-end="2527">IPublicAlertService Methods</strong></p>
<ul data-start="2528" data-end="2644">
<li data-start="2528" data-end="2592">
<p data-start="2530" data-end="2592">CRUD operations, filtering, statistics, toggle active status</p>
</li>
<li data-start="2593" data-end="2644">
<p data-start="2595" data-end="2644">TimeAgo calculation and IsCurrentlyActive logic</p>
</li>
</ul>
<p data-start="2646" data-end="2662"><strong data-start="2646" data-end="2662">Key Features</strong></p>
<ul data-start="2663" data-end="2849">
<li data-start="2663" data-end="2744">
<p data-start="2665" data-end="2744"><strong data-start="2665" data-end="2679">Filtering:</strong> Region, type, severity, active status, date range, text search</p>
</li>
<li data-start="2745" data-end="2849">
<p data-start="2747" data-end="2849"><strong data-start="2747" data-end="2762">Statistics:</strong> Total alerts, active alerts, critical alerts, distribution by type, severity, region</p>
</li>
</ul>
<hr data-start="2851" data-end="2854">
<h2 data-start="2856" data-end="2875">Validation Rules</h2>
<p data-start="2877" data-end="2892"><strong data-start="2877" data-end="2892">PublicAlert</strong></p>
<ul data-start="2893" data-end="3265">
<li data-start="2893" data-end="2915">
<p data-start="2895" data-end="2915">Title: 5–200 chars</p>
</li>
<li data-start="2916" data-end="2946">
<p data-start="2918" data-end="2946">Description: 10–1000 chars</p>
</li>
<li data-start="2947" data-end="2970">
<p data-start="2949" data-end="2970">Region: 3–100 chars</p>
</li>
<li data-start="2971" data-end="3026">
<p data-start="2973" data-end="3026">AlertType: Health, Safety, Weather, Security, Other</p>
</li>
<li data-start="3027" data-end="3068">
<p data-start="3029" data-end="3068">Severity: Low, Medium, High, Critical</p>
</li>
<li data-start="3069" data-end="3106">
<p data-start="3071" data-end="3106">Status: Active, Resolved, Expired</p>
</li>
<li data-start="3107" data-end="3155">
<p data-start="3109" data-end="3155">MoreInfoUrl: Optional, valid URL ≤ 500 chars</p>
</li>
<li data-start="3156" data-end="3193">
<p data-start="3158" data-end="3193">ContactInfo: Optional, ≤ 50 chars</p>
</li>
<li data-start="3194" data-end="3217">
<p data-start="3196" data-end="3217">Latitude: -90 to 90</p>
</li>
<li data-start="3218" data-end="3244">
<p data-start="3220" data-end="3244">Longitude: -180 to 180</p>
</li>
<li data-start="3245" data-end="3265">
<p data-start="3247" data-end="3265">UserId: Required</p>
</li>
</ul>
<p data-start="3267" data-end="3275"><strong data-start="3267" data-end="3275">DTOs</strong></p>
<ul data-start="3276" data-end="3383">
<li data-start="3276" data-end="3329">
<p data-start="3278" data-end="3329"><code data-start="3278" data-end="3300">CreatePublicAlertDto</code>: Required fields validated</p>
</li>
<li data-start="3330" data-end="3383">
<p data-start="3332" data-end="3383"><code data-start="3332" data-end="3354">UpdatePublicAlertDto</code>: Partial updates supported</p>
</li>
</ul>
<hr data-start="3385" data-end="3388">
<h2 data-start="3390" data-end="3407">Business Logic</h2>
<ul data-start="3408" data-end="3714">
<li data-start="3408" data-end="3454">
<p data-start="3410" data-end="3454"><strong data-start="3410" data-end="3424">Lifecycle:</strong> Active → Resolved → Expired</p>
</li>
<li data-start="3455" data-end="3538">
<p data-start="3457" data-end="3538"><strong data-start="3457" data-end="3489">Automatic Status Management:</strong> <code data-start="3490" data-end="3509">IsCurrentlyActive</code> based on status and expiry</p>
</li>
<li data-start="3539" data-end="3652">
<p data-start="3541" data-end="3563"><strong data-start="3541" data-end="3561">Severity Levels:</strong></p>
<ul data-start="3566" data-end="3652">
<li data-start="3566" data-end="3580">
<p data-start="3568" data-end="3580">Low → Info</p>
</li>
<li data-start="3583" data-end="3604">
<p data-start="3585" data-end="3604">Medium → Advisory</p>
</li>
<li data-start="3607" data-end="3625">
<p data-start="3609" data-end="3625">High → Warning</p>
</li>
<li data-start="3628" data-end="3652">
<p data-start="3630" data-end="3652">Critical → Emergency</p>
</li>
</ul>
</li>
<li data-start="3653" data-end="3714">
<p data-start="3655" data-end="3714"><strong data-start="3655" data-end="3671">Alert Types:</strong> Health, Safety, Weather, Security, Other</p>
</li>
</ul>
<hr data-start="3716" data-end="3719">
<h2 data-start="3721" data-end="3746">Statistics &amp; Analytics</h2>
<ul data-start="3747" data-end="3859">
<li data-start="3747" data-end="3834">
<p data-start="3749" data-end="3834">Metrics: Total, active, critical alerts, type &amp; region distribution, today’s alerts</p>
</li>
<li data-start="3835" data-end="3859">
<p data-start="3837" data-end="3859">AlertStatsDto Example:</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="3860" data-end="4190"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"totalAlerts"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">150</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"activeAlerts"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">25</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"criticalAlerts"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">8</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"alertsByType"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"Health"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">80</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Safety"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">40</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Weather"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">20</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Security"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">8</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Other"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">2</span></span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"alertsByRegion"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"North"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">50</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"South"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">40</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"East"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">35</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"West"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">25</span></span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"alertsBySeverity"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"Low"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">60</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Medium"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">50</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"High"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">30</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"Critical"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">10</span></span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"todayAlerts"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">5</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4192" data-end="4195">
<h2 data-start="4197" data-end="4221">Geographical Features</h2>
<ul data-start="4222" data-end="4385">
<li data-start="4222" data-end="4253">
<p data-start="4224" data-end="4253"><strong data-start="4224" data-end="4235">Region:</strong> Text-based area</p>
</li>
<li data-start="4254" data-end="4302">
<p data-start="4256" data-end="4302"><strong data-start="4256" data-end="4272">Coordinates:</strong> Optional latitude/longitude</p>
</li>
<li data-start="4303" data-end="4385">
<p data-start="4305" data-end="4385"><strong data-start="4305" data-end="4319">Use Cases:</strong> Regional health advisories, localized weather and safety alerts</p>
</li>
</ul>
<hr data-start="4387" data-end="4390">
<h2 data-start="4392" data-end="4416">Setup &amp; Configuration</h2>
<ul data-start="4417" data-end="4649">
<li data-start="4417" data-end="4489">
<p data-start="4419" data-end="4489">DI: <code data-start="4423" data-end="4487">services.AddScoped&lt;IPublicAlertService, PublicAlertService&gt;();</code></p>
</li>
<li data-start="4490" data-end="4541">
<p data-start="4492" data-end="4541">Required Packages: EF Core, AutoMapper, Logging</p>
</li>
<li data-start="4542" data-end="4649">
<p data-start="4544" data-end="4649">Database: Indexed columns for Region, AlertType, Severity, DatePosted; foreign key constraints for User</p>
</li>
</ul>
<hr data-start="4651" data-end="4654">
<h2 data-start="4656" data-end="4681">Testing Considerations</h2>
<ul data-start="4682" data-end="4842">
<li data-start="4682" data-end="4750">
<p data-start="4684" data-end="4750">Unit Tests: TimeAgo, active status, filtering, stats, validation</p>
</li>
<li data-start="4751" data-end="4842">
<p data-start="4753" data-end="4842">Integration Tests: Full lifecycle, permission checks, edge-case filters, large datasets</p>
</li>
</ul>
<hr data-start="4844" data-end="4847">
<h2 data-start="4849" data-end="4866">Best Practices</h2>
<ul data-start="4867" data-end="5098">
<li data-start="4867" data-end="4933">
<p data-start="4869" data-end="4933">Separation of concerns, computed properties for business logic</p>
</li>
<li data-start="4934" data-end="4976">
<p data-start="4936" data-end="4976">UTC time usage, human-readable formats</p>
</li>
<li data-start="4977" data-end="5029">
<p data-start="4979" data-end="5029">Logging, optimized queries, pagination, indexing</p>
</li>
<li data-start="5030" data-end="5068">
<p data-start="5032" data-end="5068">Role-based access and audit trails</p>
</li>
<li data-start="5069" data-end="5098">
<p data-start="5071" data-end="5098">Automatic expiry handling</p>
</li>
</ul>
<hr data-start="5100" data-end="5103">
<h2 data-start="5105" data-end="5127">Future Enhancements</h2>
<ul data-start="5128" data-end="5390">
<li data-start="5128" data-end="5168">
<p data-start="5130" data-end="5168">Push notifications, email/SMS alerts</p>
</li>
<li data-start="5169" data-end="5212">
<p data-start="5171" data-end="5212">Multilingual support, media attachments</p>
</li>
<li data-start="5213" data-end="5270">
<p data-start="5215" data-end="5270">Alert templates, geofencing, social media integration</p>
</li>
<li data-start="5271" data-end="5317">
<p data-start="5273" data-end="5317">Critical alert verification and escalation</p>
</li>
<li data-start="5318" data-end="5390">
<p data-start="5320" data-end="5390">Analytics dashboard, caching, API versioning, GraphQL, microservices</p>
</li>
</ul>
<hr data-start="5392" data-end="5395">
<h2 data-start="5397" data-end="5414">Error Handling</h2>
<ul data-start="5415" data-end="5604">
<li data-start="5415" data-end="5480">
<p data-start="5417" data-end="5480"><strong data-start="5417" data-end="5439">Common HTTP Codes:</strong> 200, 201, 400, 401, 403, 404, 409, 500</p>
</li>
<li data-start="5481" data-end="5604">
<p data-start="5483" data-end="5604"><strong data-start="5483" data-end="5497">Scenarios:</strong> Non-existent User, invalid severity/type, expired alert updates, unauthorized access, concurrent updates</p>
</li>
</ul>
<hr data-start="5606" data-end="5609">
<h2 data-start="5611" data-end="5629">User Experience</h2>
<p data-start="5630" data-end="5885"><strong data-start="5630" data-end="5641">Public:</strong> Browse, filter, and view alerts with time context and severity indicators<br data-start="5715" data-end="5718">
<strong data-start="5718" data-end="5738">Admin/Moderator:</strong> Create/update/delete alerts, track statistics, manage expiry, bulk operations<br data-start="5816" data-end="5819">
<strong data-start="5819" data-end="5833">Technical:</strong> API access, webhooks, export, integration support</p>
<!--EndFragment-->
</body>
</html>