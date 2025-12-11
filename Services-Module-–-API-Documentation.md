<html>
<body>
<!--StartFragment--><h2 data-start="175" data-end="186">Overview</h2>
<p data-start="187" data-end="411">The <strong data-start="191" data-end="210">Services Module</strong> manages healthcare services provided by doctors, NGOs, hospitals, clinics, and system services. Features include service creation, provider assignment, filtering, pagination, and statistical insights.</p>
<hr data-start="413" data-end="416">
<h2 data-start="418" data-end="449">Data Transfer Objects (DTOs)</h2>
<h3 data-start="451" data-end="479">AssignServiceProviderDto</h3>
<p data-start="480" data-end="519">Used to assign a provider to a service.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Property | Type | Validation
-- | -- | --
ProviderId | int | Required
ProviderType | string | Required, max 20, allowed: Doctor, NGO, System, Hospital, Clinic

</div></div>
<hr data-start="5872" data-end="5875">
<h2 data-start="5877" data-end="5894">Error Handling</h2>
<p data-start="5896" data-end="5907"><strong data-start="5896" data-end="5907">Format:</strong></p>
<pre class="overflow-visible! px-0!" data-start="5908" data-end="6010"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"success"</span></span><span><span class="hljs-punctuation">:</span></span><span> boolean</span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"description"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-comment">/* response or null */</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="6012" data-end="6119"><strong data-start="6012" data-end="6034">HTTP Status Codes:</strong> 200 OK, 201 Created, 400 Bad Request, 404 Not Found, 401 Unauthorized, 403 Forbidden</p>
<hr data-start="6121" data-end="6124">
<h2 data-start="6126" data-end="6148">Statistics Insights</h2>
<ul data-start="6149" data-end="6328">
<li data-start="6149" data-end="6183">
<p data-start="6151" data-end="6183">Service distribution by category</p>
</li>
<li data-start="6184" data-end="6208">
<p data-start="6186" data-end="6208">Provider type analysis</p>
</li>
<li data-start="6209" data-end="6249">
<p data-start="6211" data-end="6249">Free vs paid ratio and average pricing</p>
</li>
<li data-start="6250" data-end="6291">
<p data-start="6252" data-end="6291">Recent services created in last 30 days</p>
</li>
<li data-start="6292" data-end="6328">
<p data-start="6294" data-end="6328">Active vs inactive status overview</p>
</li>
</ul>
<hr data-start="6330" data-end="6333">
<h2 data-start="6335" data-end="6361">Database Considerations</h2>
<p data-start="6363" data-end="6392"><strong data-start="6363" data-end="6392">Indexing Recommendations:</strong></p>
<pre class="overflow-visible! px-0!" data-start="6393" data-end="6826"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">CREATE</span></span><span> INDEX IX_Services_Category_Status </span><span><span class="hljs-keyword">ON</span></span><span> Services(Category, Status);
</span><span><span class="hljs-keyword">CREATE</span></span><span> INDEX IX_Services_Provider </span><span><span class="hljs-keyword">ON</span></span><span> Services(ProviderId, ProviderType);
</span><span><span class="hljs-keyword">CREATE</span></span><span> INDEX IX_Services_Price </span><span><span class="hljs-keyword">ON</span></span><span> Services(Price) </span><span><span class="hljs-keyword">WHERE</span></span><span> Price </span><span><span class="hljs-keyword">IS</span></span><span> </span><span><span class="hljs-keyword">NOT NULL</span></span><span>;
</span><span><span class="hljs-keyword">CREATE</span></span><span> INDEX IX_Services_CreatedAt </span><span><span class="hljs-keyword">ON</span></span><span> Services(CreatedAt);
</span><span><span class="hljs-keyword">CREATE</span></span><span> INDEX IX_Services_Status </span><span><span class="hljs-keyword">ON</span></span><span> Services(Status);

</span><span><span class="hljs-keyword">CREATE</span></span><span> FULLTEXT INDEX </span><span><span class="hljs-keyword">ON</span></span><span> Services(Name, Description, Category)
    KEY INDEX PK_Services;
</span></span></code></div></div></pre>
<p data-start="6828" data-end="6849"><strong data-start="6828" data-end="6849">Performance Tips:</strong></p>
<ul data-start="6850" data-end="7001">
<li data-start="6850" data-end="6885">
<p data-start="6852" data-end="6885">Use pagination for list endpoints</p>
</li>
<li data-start="6886" data-end="6911">
<p data-start="6888" data-end="6911">Selective field loading</p>
</li>
<li data-start="6912" data-end="6963">
<p data-start="6914" data-end="6963">Cache statistics and frequently accessed services</p>
</li>
<li data-start="6964" data-end="7001">
<p data-start="6966" data-end="7001">Async/await for database operations</p>
</li>
</ul>
<hr data-start="7003" data-end="7006">
<h2 data-start="7008" data-end="7025">Usage Examples</h2>
<p data-start="7027" data-end="7045"><strong data-start="7027" data-end="7045">Create Service</strong></p>
<pre class="overflow-visible! px-0!" data-start="7046" data-end="7330"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>POST /api/services
Authorization: Bearer &lt;token&gt;
{
  "name": "Telemedicine Consultation",
  "description": "Remote medical consultation via video call",
  "category": "Consultation",
  "price": 50.00,
  "status": "Active",
  "providerId": 123,
  "providerType": "Doctor"
}
</span></code></div></div></pre>
<p data-start="7332" data-end="7351"><strong data-start="7332" data-end="7351">Filter Services</strong></p>
<pre class="overflow-visible! px-0!" data-start="7352" data-end="7468"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>GET /api/services?category=Medical&amp;minPrice=0&amp;maxPrice=100&amp;page=1&amp;pageSize=10&amp;sortBy=price&amp;sortDesc=true
</span></code></div></div></pre>
<p data-start="7470" data-end="7489"><strong data-start="7470" data-end="7489">Assign Provider</strong></p>
<pre class="overflow-visible! px-0!" data-start="7490" data-end="7623"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>POST /api/services/45/assign-provider
Authorization: Bearer &lt;token&gt;
{
  "providerId": 456,
  "providerType": "Hospital"
}
</span></code></div></div></pre>
<p data-start="7625" data-end="7643"><strong data-start="7625" data-end="7643">Get Statistics</strong></p>
<pre class="overflow-visible! px-0!" data-start="7644" data-end="7709"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>GET /api/services/stats
Authorization: Bearer &lt;token&gt;
</span></code></div></div></pre>
<p data-start="7711" data-end="7732"><strong data-start="7711" data-end="7732">Get Free Services</strong></p>
<pre class="overflow-visible! px-0!" data-start="7733" data-end="7786"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>GET /api/services/free?category=Emergency
</span></code></div></div></pre>
<hr data-start="7788" data-end="7791">
<h2 data-start="7793" data-end="7810">Best Practices</h2>
<ul data-start="7811" data-end="8056">
<li data-start="7811" data-end="7842">
<p data-start="7813" data-end="7842">Validate provider assignments</p>
</li>
<li data-start="7843" data-end="7884">
<p data-start="7845" data-end="7884">Log all create/update/delete operations</p>
</li>
<li data-start="7885" data-end="7910">
<p data-start="7887" data-end="7910">Track audit information</p>
</li>
<li data-start="7911" data-end="7957">
<p data-start="7913" data-end="7957">Implement rate limiting for public endpoints</p>
</li>
<li data-start="7958" data-end="8005">
<p data-start="7960" data-end="8005">Cache frequently accessed services/statistics</p>
</li>
<li data-start="8006" data-end="8029">
<p data-start="8008" data-end="8029">Monitor usage metrics</p>
</li>
<li data-start="8030" data-end="8056">
<p data-start="8032" data-end="8056">Regular database backups</p>
</li>
</ul>
<hr data-start="8058" data-end="8061">
<h2 data-start="8063" data-end="8085">Future Enhancements</h2>
<ul data-start="8086" data-end="8369">
<li data-start="8086" data-end="8115">
<p data-start="8088" data-end="8115">Service booking integration</p>
</li>
<li data-start="8116" data-end="8150">
<p data-start="8118" data-end="8150">Ratings and reviews for services</p>
</li>
<li data-start="8151" data-end="8186">
<p data-start="8153" data-end="8186">Advanced geolocation-based search</p>
</li>
<li data-start="8187" data-end="8217">
<p data-start="8189" data-end="8217">Service packages and bundles</p>
</li>
<li data-start="8218" data-end="8253">
<p data-start="8220" data-end="8253">Promotional pricing and discounts</p>
</li>
<li data-start="8254" data-end="8285">
<p data-start="8256" data-end="8285">Real-time analytics dashboard</p>
</li>
<li data-start="8286" data-end="8323">
<p data-start="8288" data-end="8323">Multi-language service descriptions</p>
</li>
<li data-start="8324" data-end="8369">
<p data-start="8326" data-end="8369">Support for attachments (documents, images)</p></li></ul><!--EndFragment-->
</body>
</html>