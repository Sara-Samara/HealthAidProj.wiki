<html>
<body>
<!--StartFragment--><h2 data-start="225" data-end="236">Overview</h2>
<p data-start="237" data-end="484">The <strong data-start="241" data-end="270">Medical Facilities Module</strong> manages healthcare facilities including hospitals, clinics, pharmacies, and other medical service providers. Features include facility registration, geolocation-based search, user reviews, and facility management.</p>
<hr data-start="486" data-end="489">
<h2 data-start="491" data-end="522">Data Transfer Objects (DTOs)</h2>
<h3 data-start="524" data-end="545">FacilityReviewDto</h3>
<p data-start="546" data-end="596">Represents a review/rating for a medical facility.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Property | Type | Description
-- | -- | --
Id | int | Unique review ID
FacilityId | int | Reviewed facility ID
UserId | int | Reviewing user ID
UserName | string | User full name
Rating | int | Rating score (1–5)
Comment | string | Review comment
CreatedAt | DateTime | Review creation timestamp

</div></div>
<hr data-start="2739" data-end="2742">
<h2 data-start="2744" data-end="2760">Service Layer</h2>
<h3 data-start="2762" data-end="2789">IMedicalFacilityService</h3>
<p data-start="2790" data-end="2824">Interface for facility operations.</p>
<p data-start="2826" data-end="2838"><strong data-start="2826" data-end="2838">Methods:</strong></p>
<pre class="overflow-visible! px-0!" data-start="2839" data-end="3415"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-csharp"><span><span>Task&lt;List&lt;MedicalFacilityDto&gt;&gt; GetMedicalFacilitiesAsync(</span><span><span class="hljs-built_in">string</span></span><span>? type, </span><span><span class="hljs-built_in">bool</span></span><span>? verified, </span><span><span class="hljs-built_in">decimal</span></span><span>? minRating);
Task&lt;MedicalFacilityDto?&gt; GetMedicalFacilityByIdAsync(</span><span><span class="hljs-built_in">int</span></span><span> id);
</span><span><span class="hljs-function">Task&lt;MedicalFacilityDto&gt; <span class="hljs-title">CreateMedicalFacilityAsync</span></span></span><span>(</span><span><span class="hljs-params">CreateMedicalFacilityDto dto</span></span><span>);
Task&lt;MedicalFacilityDto?&gt; UpdateMedicalFacilityAsync(</span><span><span class="hljs-built_in">int</span></span><span> id, UpdateMedicalFacilityDto dto);
</span><span><span class="hljs-function">Task&lt;FacilityReviewDto&gt; <span class="hljs-title">AddFacilityReviewAsync</span></span></span><span>(</span><span><span class="hljs-params"><span class="hljs-built_in">int</span></span></span><span> facilityId, CreateFacilityReviewDto dto);
Task&lt;List&lt;MedicalFacilityDto&gt;&gt; GetNearbyFacilitiesAsync(</span><span><span class="hljs-built_in">decimal</span></span><span> latitude, </span><span><span class="hljs-built_in">decimal</span></span><span> longitude, </span><span><span class="hljs-built_in">decimal</span></span><span> radius, </span><span><span class="hljs-built_in">string</span></span><span>? type);
</span></span></code></div></div></pre>
<h3 data-start="3417" data-end="3443">MedicalFacilityService</h3>
<p data-start="3444" data-end="3461"><strong data-start="3444" data-end="3461">Key Features:</strong></p>
<ul data-start="3462" data-end="3650">
<li data-start="3462" data-end="3513">
<p data-start="3464" data-end="3513">Filtering &amp; sorting by type, verification, rating</p>
</li>
<li data-start="3514" data-end="3558">
<p data-start="3516" data-end="3558">Geolocation search using Haversine formula</p>
</li>
<li data-start="3559" data-end="3608">
<p data-start="3561" data-end="3608">Review management with automatic rating updates</p>
</li>
<li data-start="3609" data-end="3650">
<p data-start="3611" data-end="3650">Entity-to-DTO mapping including reviews</p>
</li>
</ul>
<p data-start="3652" data-end="3671"><strong data-start="3652" data-end="3671">Helper Methods:</strong></p>
<ul data-start="3672" data-end="3745">
<li data-start="3672" data-end="3706">
<p data-start="3674" data-end="3706"><code data-start="3674" data-end="3706">UpdateFacilityRatingInternal()</code></p>
</li>
<li data-start="3707" data-end="3730">
<p data-start="3709" data-end="3730"><code data-start="3709" data-end="3730">CalculateDistance()</code></p>
</li>
<li data-start="3731" data-end="3745">
<p data-start="3733" data-end="3745"><code data-start="3733" data-end="3745">MapToDto()</code></p>
</li>
</ul>
<hr data-start="3747" data-end="3750">
<h2 data-start="3752" data-end="3769">API Controller</h2>
<p data-start="3771" data-end="3811"><strong data-start="3771" data-end="3786">Base Route:</strong> <code data-start="3787" data-end="3809">/api/medicalfacility</code></p>
<p data-start="3813" data-end="3827"><strong data-start="3813" data-end="3827">Endpoints:</strong></p>
<ol data-start="3829" data-end="4518">
<li data-start="3829" data-end="3939">
<p data-start="3832" data-end="3939"><code data-start="3832" data-end="3858">GET /api/medicalfacility</code> – Retrieve all facilities with optional filters: <code data-start="3908" data-end="3914">type</code>, <code data-start="3916" data-end="3926">verified</code>, <code data-start="3928" data-end="3939">minRating</code></p>
</li>
<li data-start="3940" data-end="4013">
<p data-start="3943" data-end="4013"><code data-start="3943" data-end="3974">GET /api/medicalfacility/{id}</code> – Retrieve facility by ID with reviews</p>
</li>
<li data-start="4014" data-end="4139">
<p data-start="4017" data-end="4139"><code data-start="4017" data-end="4044">POST /api/medicalfacility</code> – Create new facility<br data-start="4066" data-end="4069">
<strong data-start="4072" data-end="4081">Body:</strong> <code data-start="4082" data-end="4108">CreateMedicalFacilityDto</code><br data-start="4108" data-end="4111">
<strong data-start="4114" data-end="4127">Response:</strong> 201 Created</p>
</li>
<li data-start="4140" data-end="4234">
<p data-start="4143" data-end="4234"><code data-start="4143" data-end="4174">PUT /api/medicalfacility/{id}</code> – Update facility<br data-start="4192" data-end="4195">
<strong data-start="4198" data-end="4207">Body:</strong> <code data-start="4208" data-end="4234">UpdateMedicalFacilityDto</code></p>
</li>
<li data-start="4235" data-end="4365">
<p data-start="4238" data-end="4365"><code data-start="4238" data-end="4278">POST /api/medicalfacility/{id}/reviews</code> – Add a review<br data-start="4293" data-end="4296">
<strong data-start="4299" data-end="4308">Body:</strong> <code data-start="4309" data-end="4334">CreateFacilityReviewDto</code><br data-start="4334" data-end="4337">
<strong data-start="4340" data-end="4353">Response:</strong> 201 Created</p>
</li>
<li data-start="4366" data-end="4518">
<p data-start="4369" data-end="4518"><code data-start="4369" data-end="4402">GET /api/medicalfacility/nearby</code> – Find facilities within radius<br data-start="4434" data-end="4437">
<strong data-start="4440" data-end="4461">Query Parameters:</strong> <code data-start="4462" data-end="4472">latitude</code>, <code data-start="4474" data-end="4485">longitude</code>, <code data-start="4487" data-end="4495">radius</code> (default 5 km), <code data-start="4512" data-end="4518">type</code></p>
</li>
</ol>
<hr data-start="4520" data-end="4523">
<h2 data-start="4525" data-end="4551">Database Considerations</h2>
<ul data-start="4553" data-end="4871">
<li data-start="4553" data-end="4668">
<p data-start="4555" data-end="4575"><strong data-start="4555" data-end="4573">Relationships:</strong></p>
<ul data-start="4578" data-end="4668">
<li data-start="4578" data-end="4625">
<p data-start="4580" data-end="4625"><code data-start="4580" data-end="4597">MedicalFacility</code> has many <code data-start="4607" data-end="4623">FacilityReview</code></p>
</li>
<li data-start="4628" data-end="4668">
<p data-start="4630" data-end="4668"><code data-start="4630" data-end="4646">FacilityReview</code> belongs to one <code data-start="4662" data-end="4668">User</code></p>
</li>
</ul>
</li>
<li data-start="4669" data-end="4871">
<p data-start="4671" data-end="4689"><strong data-start="4671" data-end="4687">Performance:</strong></p>
<ul data-start="4692" data-end="4871">
<li data-start="4692" data-end="4744">
<p data-start="4694" data-end="4744">Denormalized average rating in <code data-start="4725" data-end="4742">MedicalFacility</code></p>
</li>
<li data-start="4747" data-end="4844">
<p data-start="4749" data-end="4844">Geolocation currently in-memory; consider PostGIS, SQL Spatial, geohashing for large datasets</p>
</li>
<li data-start="4847" data-end="4871">
<p data-start="4849" data-end="4871">Index recommendations:</p>
</li>
</ul>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="4872" data-end="5129"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">CREATE</span></span><span> INDEX IX_MedicalFacilities_Location </span><span><span class="hljs-keyword">ON</span></span><span> MedicalFacilities(Latitude, Longitude);
</span><span><span class="hljs-keyword">CREATE</span></span><span> INDEX IX_MedicalFacilities_Type_Verified </span><span><span class="hljs-keyword">ON</span></span><span> MedicalFacilities(Type, Verified);
</span><span><span class="hljs-keyword">CREATE</span></span><span> INDEX IX_FacilityReviews_FacilityId </span><span><span class="hljs-keyword">ON</span></span><span> FacilityReviews(FacilityId);
</span></span></code></div></div></pre>
<hr data-start="5131" data-end="5134">
<h2 data-start="5136" data-end="5153">Error Handling</h2>
<p data-start="5155" data-end="5176"><strong data-start="5155" data-end="5176">Success Response:</strong></p>
<pre class="overflow-visible! px-0!" data-start="5177" data-end="5290"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"success"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">true</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Operation successful message"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-comment">/* response data */</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="5292" data-end="5311"><strong data-start="5292" data-end="5311">Error Response:</strong></p>
<pre class="overflow-visible! px-0!" data-start="5312" data-end="5396"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"success"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">false</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Error description"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">null</span></span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="5398" data-end="5484"><strong data-start="5398" data-end="5420">HTTP Status Codes:</strong> 200 OK, 201 Created, 404 Not Found, 500 Internal Server Error</p>
<hr data-start="5486" data-end="5489">
<h2 data-start="5491" data-end="5508">Usage Examples</h2>
<p data-start="5510" data-end="5529"><strong data-start="5510" data-end="5529">Create Facility</strong></p>
<pre class="overflow-visible! px-0!" data-start="5530" data-end="5856"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>POST /api/medicalfacility
{
  "name": "City General Hospital",
  "type": "Hospital",
  "address": "123 Medical Street",
  "latitude": 40.7128,
  "longitude": -74.0060,
  "contactNumber": "+1234567890",
  "email": "info@cityhospital.com",
  "services": "Emergency, Surgery, Pediatrics",
  "operatingHours": "24/7"
}
</span></code></div></div></pre>
<p data-start="5858" data-end="5872"><strong data-start="5858" data-end="5872">Add Review</strong></p>
<pre class="overflow-visible! px-0!" data-start="5873" data-end="6012"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>POST /api/medicalfacility/1/reviews
{
  "userId": 123,
  "rating": 5,
  "comment": "Excellent service and professional staff"
}
</span></code></div></div></pre>
<p data-start="6014" data-end="6035"><strong data-start="6014" data-end="6035">Nearby Facilities</strong></p>
<pre class="overflow-visible! px-0!" data-start="6036" data-end="6139"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>GET /api/medicalfacility/nearby?latitude=40.7128&amp;longitude=-74.0060&amp;radius=10&amp;type=Pharmacy
</span></code></div></div></pre>
<p data-start="6141" data-end="6162"><strong data-start="6141" data-end="6162">Filter Facilities</strong></p>
<pre class="overflow-visible! px-0!" data-start="6163" data-end="6239"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>GET /api/medicalfacility?type=Clinic&amp;verified=true&amp;minRating=4.0
</span></code></div></div></pre>
<hr data-start="6241" data-end="6244">
<h2 data-start="6246" data-end="6263">Best Practices</h2>
<ul data-start="6265" data-end="6634">
<li data-start="6265" data-end="6305">
<p data-start="6267" data-end="6305"><strong data-start="6267" data-end="6282">Validation:</strong> DTO data annotations</p>
</li>
<li data-start="6306" data-end="6354">
<p data-start="6308" data-end="6354"><strong data-start="6308" data-end="6320">Logging:</strong> Structured error and event logs</p>
</li>
<li data-start="6355" data-end="6405">
<p data-start="6357" data-end="6405"><strong data-start="6357" data-end="6372">Pagination:</strong> Recommended for large datasets</p>
</li>
<li data-start="6406" data-end="6451">
<p data-start="6408" data-end="6451"><strong data-start="6408" data-end="6426">Rate Limiting:</strong> For review submissions</p>
</li>
<li data-start="6452" data-end="6509">
<p data-start="6454" data-end="6509"><strong data-start="6454" data-end="6466">Caching:</strong> Frequently accessed facilities &amp; ratings</p>
</li>
<li data-start="6510" data-end="6582">
<p data-start="6512" data-end="6582"><strong data-start="6512" data-end="6525">Security:</strong> Authentication &amp; authorization for sensitive endpoints</p>
</li>
<li data-start="6583" data-end="6634">
<p data-start="6585" data-end="6634"><strong data-start="6585" data-end="6600">Monitoring:</strong> Track response times and errors</p>
</li>
</ul>
<hr data-start="6636" data-end="6639">
<h2 data-start="6641" data-end="6663">Future Enhancements</h2>
<ul data-start="6665" data-end="6927">
<li data-start="6665" data-end="6704">
<p data-start="6667" data-end="6704">Full-text search for names/services</p>
</li>
<li data-start="6705" data-end="6744">
<p data-start="6707" data-end="6744">Pagination (offset/limit or cursor)</p>
</li>
<li data-start="6745" data-end="6782">
<p data-start="6747" data-end="6782">Facility images and review photos</p>
</li>
<li data-start="6783" data-end="6827">
<p data-start="6785" data-end="6827">Analytics: trending, performance metrics</p>
</li>
<li data-start="6828" data-end="6863">
<p data-start="6830" data-end="6863">Appointment booking integration</p>
</li>
<li data-start="6864" data-end="6906">
<p data-start="6866" data-end="6906">WebSocket for real-time rating updates</p>
</li>
<li data-start="6907" data-end="6927">
<p data-start="6909" data-end="6927">CSV/Excel export</p>
</li>
</ul>
<hr data-start="6929" data-end="6932">
<h2 data-start="6934" data-end="6958">Related Documentation</h2>
<ul data-start="6960" data-end="7097">
<li data-start="6960" data-end="6993">
<p data-start="6962" data-end="6993">Database Schema Documentation</p>
</li>
<li data-start="6994" data-end="7034">
<p data-start="6996" data-end="7034">Authentication &amp; Authorization Guide</p>
</li>
<li data-start="7035" data-end="7062">
<p data-start="7037" data-end="7062">API Versioning Strategy</p>
</li>
<li data-start="7063" data-end="7097">
<p data-start="7065" data-end="7097">Performance Optimization Guide</p>
</li>
</ul>
<p data-start="7099" data-end="7191"><strong data-start="7099" data-end="7116">Last Updated:</strong> [Current Date]<br data-start="7131" data-end="7134">
<strong data-start="7134" data-end="7146">Version:</strong> 1.0.0<br data-start="7152" data-end="7155">
<strong data-start="7155" data-end="7170">Maintainer:</strong> HealthAid API Team</p><!--EndFragment-->
</body>
</html>