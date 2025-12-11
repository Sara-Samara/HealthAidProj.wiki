<html>
<body>
<!--StartFragment--><h1 data-start="104" data-end="141">Services Module – API Documentation</h1>
<h2 data-start="143" data-end="154">Overview</h2>
<p data-start="155" data-end="379">The <strong data-start="159" data-end="178">Services Module</strong> manages healthcare services provided by doctors, NGOs, hospitals, clinics, and system services. Features include service creation, provider assignment, filtering, pagination, and statistical insights.</p>
<hr data-start="381" data-end="384">
<h2 data-start="386" data-end="417">Data Transfer Objects (DTOs)</h2>
<h3 data-start="419" data-end="447">AssignServiceProviderDto</h3>
<p data-start="448" data-end="487">Used to assign a provider to a service.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Property | Type | Validation
-- | -- | --
ProviderId | int | Required
ProviderType | string | Required, max 20, allowed: Doctor, NGO, System, Hospital, Clinic

</div></div>
<hr data-start="5840" data-end="5843">
<h2 data-start="5845" data-end="5862">Error Handling</h2>
<p data-start="5864" data-end="5875"><strong data-start="5864" data-end="5875">Format:</strong></p>
<pre class="overflow-visible! px-0!" data-start="5876" data-end="5978"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"success"</span></span><span><span class="hljs-punctuation">:</span></span><span> boolean</span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"description"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-comment">/* response or null */</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="5980" data-end="6087"><strong data-start="5980" data-end="6002">HTTP Status Codes:</strong> 200 OK, 201 Created, 400 Bad Request, 404 Not Found, 401 Unauthorized, 403 Forbidden</p>
<hr data-start="6089" data-end="6092">
<h2 data-start="6094" data-end="6116">Statistics Insights</h2>
<ul data-start="6117" data-end="6296">
<li data-start="6117" data-end="6151">
<p data-start="6119" data-end="6151">Service distribution by category</p>
</li>
<li data-start="6152" data-end="6176">
<p data-start="6154" data-end="6176">Provider type analysis</p>
</li>
<li data-start="6177" data-end="6217">
<p data-start="6179" data-end="6217">Free vs paid ratio and average pricing</p>
</li>
<li data-start="6218" data-end="6259">
<p data-start="6220" data-end="6259">Recent services created in last 30 days</p>
</li>
<li data-start="6260" data-end="6296">
<p data-start="6262" data-end="6296">Active vs inactive status overview</p>
</li>
</ul>
<hr data-start="6298" data-end="6301">
<h2 data-start="6303" data-end="6320">Usage Examples</h2>
<p data-start="6322" data-end="6340"><strong data-start="6322" data-end="6340">Create Service</strong></p>
<pre class="overflow-visible! px-0!" data-start="6341" data-end="6625"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>POST /api/services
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
<p data-start="6627" data-end="6646"><strong data-start="6627" data-end="6646">Filter Services</strong></p>
<pre class="overflow-visible! px-0!" data-start="6647" data-end="6763"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>GET /api/services?category=Medical&amp;minPrice=0&amp;maxPrice=100&amp;page=1&amp;pageSize=10&amp;sortBy=price&amp;sortDesc=true
</span></code></div></div></pre>
<p data-start="6765" data-end="6784"><strong data-start="6765" data-end="6784">Assign Provider</strong></p>
<pre class="overflow-visible! px-0!" data-start="6785" data-end="6918"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>POST /api/services/45/assign-provider
Authorization: Bearer &lt;token&gt;
{
  "providerId": 456,
  "providerType": "Hospital"
}
</span></code></div></div></pre>
<p data-start="6920" data-end="6938"><strong data-start="6920" data-end="6938">Get Statistics</strong></p>
<pre class="overflow-visible! px-0!" data-start="6939" data-end="7004"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>GET /api/services/stats
Authorization: Bearer &lt;token&gt;
</span></code></div></div></pre>
<p data-start="7006" data-end="7027"><strong data-start="7006" data-end="7027">Get Free Services</strong></p>
<pre class="overflow-visible! px-0!" data-start="7028" data-end="7081"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>GET /api/services/free?category=Emergency
</span></code></div></div></pre>
<hr data-start="7083" data-end="7086">
<h2 data-start="7088" data-end="7105">Best Practices</h2>
<ul data-start="7106" data-end="7351">
<li data-start="7106" data-end="7137">
<p data-start="7108" data-end="7137">Validate provider assignments</p>
</li>
<li data-start="7138" data-end="7179">
<p data-start="7140" data-end="7179">Log all create/update/delete operations</p>
</li>
<li data-start="7180" data-end="7205">
<p data-start="7182" data-end="7205">Track audit information</p>
</li>
<li data-start="7206" data-end="7252">
<p data-start="7208" data-end="7252">Implement rate limiting for public endpoints</p>
</li>
<li data-start="7253" data-end="7300">
<p data-start="7255" data-end="7300">Cache frequently accessed services/statistics</p>
</li>
<li data-start="7301" data-end="7324">
<p data-start="7303" data-end="7324">Monitor usage metrics</p>
</li>
<li data-start="7325" data-end="7351">
<p data-start="7327" data-end="7351">Regular database backups</p>
</li>
</ul>
<hr data-start="7353" data-end="7356">
<h2 data-start="7358" data-end="7380">Future Enhancements</h2>
<ul data-start="7381" data-end="7664">
<li data-start="7381" data-end="7410">
<p data-start="7383" data-end="7410">Service booking integration</p>
</li>
<li data-start="7411" data-end="7445">
<p data-start="7413" data-end="7445">Ratings and reviews for services</p>
</li>
<li data-start="7446" data-end="7481">
<p data-start="7448" data-end="7481">Advanced geolocation-based search</p>
</li>
<li data-start="7482" data-end="7512">
<p data-start="7484" data-end="7512">Service packages and bundles</p>
</li>
<li data-start="7513" data-end="7548">
<p data-start="7515" data-end="7548">Promotional pricing and discounts</p>
</li>
<li data-start="7549" data-end="7580">
<p data-start="7551" data-end="7580">Real-time analytics dashboard</p>
</li>
<li data-start="7581" data-end="7618">
<p data-start="7583" data-end="7618">Multi-language service descriptions</p>
</li>
<li data-start="7619" data-end="7664">
<p data-start="7621" data-end="7664">Support for attachments (documents, images)</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>