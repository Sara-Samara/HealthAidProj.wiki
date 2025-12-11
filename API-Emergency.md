<html>
<body>
<!--StartFragment--><h1 data-start="89" data-end="147">🚑 Emergency Management System</h1>
<h2 data-start="149" data-end="165">📌 Overview</h2>
<p data-start="166" data-end="252">The Emergency Management System is a core module of <strong data-start="218" data-end="234">HealthAidAPI</strong>, responsible for:</p>
<ul data-start="253" data-end="414">
<li data-start="253" data-end="281">
<p data-start="255" data-end="281">Creating emergency cases</p>
</li>
<li data-start="282" data-end="306">
<p data-start="284" data-end="306">Assigning responders</p>
</li>
<li data-start="307" data-end="347">
<p data-start="309" data-end="347">Locating nearby responders using GPS</p>
</li>
<li data-start="348" data-end="377">
<p data-start="350" data-end="377">Managing case status flow</p>
</li>
<li data-start="378" data-end="414">
<p data-start="380" data-end="414">Logging all actions for auditing</p>
</li>
</ul>
<hr data-start="416" data-end="419">
<h2 data-start="421" data-end="442">🏗️ Architecture</h2>
<h3 data-start="443" data-end="466"><strong data-start="447" data-end="466">Main Components</strong></h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Component | Type | Description
-- | -- | --
EmergencyController | API Controller | Handles HTTP endpoints
IEmergencyService | Interface | Defines business logic contract
EmergencyService | Service | Implements emergency workflows
DTOs | Models | Used for input/output validation
Entities | Database Models | Persistent data structures

</div></div>
<hr data-start="868" data-end="871">
<h2 data-start="873" data-end="900">📊 Key Database Models</h2>
<h3 data-start="902" data-end="923"><strong data-start="906" data-end="923">EmergencyCase</strong></h3>
<ul data-start="924" data-end="1155">
<li data-start="924" data-end="930">
<p data-start="926" data-end="930">Id</p>
</li>
<li data-start="931" data-end="944">
<p data-start="933" data-end="944">PatientId</p>
</li>
<li data-start="945" data-end="962">
<p data-start="947" data-end="962">EmergencyType</p>
</li>
<li data-start="963" data-end="1010">
<p data-start="965" data-end="1010">Priority <em data-start="974" data-end="1008">(Low / Medium / High / Critical)</em></p>
</li>
<li data-start="1011" data-end="1044">
<p data-start="1013" data-end="1044">Location + Latitude/Longitude</p>
</li>
<li data-start="1045" data-end="1101">
<p data-start="1047" data-end="1101">Status <em data-start="1054" data-end="1099">(Active → Assigned → InProgress → Resolved)</em></p>
</li>
<li data-start="1102" data-end="1128">
<p data-start="1104" data-end="1128">ResponderId (optional)</p>
</li>
<li data-start="1129" data-end="1155">
<p data-start="1131" data-end="1155">CreatedAt / ResolvedAt</p>
</li>
</ul>
<h3 data-start="1157" data-end="1183"><strong data-start="1161" data-end="1183">EmergencyResponder</strong></h3>
<ul data-start="1184" data-end="1320">
<li data-start="1184" data-end="1198">
<p data-start="1186" data-end="1198">Id, UserId</p>
</li>
<li data-start="1199" data-end="1230">
<p data-start="1201" data-end="1230">Type <em data-start="1206" data-end="1228">(Paramedic, Doctor…)</em></p>
</li>
<li data-start="1231" data-end="1249">
<p data-start="1233" data-end="1249">Specialization</p>
</li>
<li data-start="1250" data-end="1265">
<p data-start="1252" data-end="1265">IsAvailable</p>
</li>
<li data-start="1266" data-end="1290">
<p data-start="1268" data-end="1290">Latitude / Longitude</p>
</li>
<li data-start="1291" data-end="1309">
<p data-start="1293" data-end="1309">ResponseRadius</p>
</li>
<li data-start="1310" data-end="1320">
<p data-start="1312" data-end="1320">Rating</p>
</li>
</ul>
<h3 data-start="1322" data-end="1342"><strong data-start="1326" data-end="1342">EmergencyLog</strong></h3>
<ul data-start="1343" data-end="1436">
<li data-start="1343" data-end="1362">
<p data-start="1345" data-end="1362">EmergencyCaseId</p>
</li>
<li data-start="1363" data-end="1396">
<p data-start="1365" data-end="1396">Action <em data-start="1372" data-end="1394">(Created, Assigned…)</em></p>
</li>
<li data-start="1397" data-end="1412">
<p data-start="1399" data-end="1412">PerformedBy</p>
</li>
<li data-start="1413" data-end="1422">
<p data-start="1415" data-end="1422">Notes</p>
</li>
<li data-start="1423" data-end="1436">
<p data-start="1425" data-end="1436">CreatedAt</p>
</li>
</ul>
<hr data-start="1438" data-end="1441">
<h2 data-start="1443" data-end="1469">🔌 Main API Endpoints</h2>
<h3 data-start="1471" data-end="1503">✔️ Get All Emergency Cases</h3>
<p data-start="1504" data-end="1538"><code data-start="1504" data-end="1538">GET /api/emergency?status=Active</code></p>
<h3 data-start="1540" data-end="1563">✔️ Get Case by ID</h3>
<p data-start="1564" data-end="1589"><code data-start="1564" data-end="1589">GET /api/emergency/{id}</code></p>
<h3 data-start="1591" data-end="1622">✔️ Create Emergency Alert</h3>
<p data-start="1623" data-end="1743"><code data-start="1623" data-end="1650">POST /api/emergency/alert</code><br data-start="1650" data-end="1653">
<strong data-start="1653" data-end="1662">Body:</strong> patientId, emergencyType, priority, location, latitude, longitude, description</p>
<h3 data-start="1745" data-end="1770">✔️ Assign Responder</h3>
<p data-start="1771" data-end="1857"><code data-start="1771" data-end="1813">PUT /api/emergency/{id}/assign-responder</code><br data-start="1813" data-end="1816">
<strong data-start="1816" data-end="1825">Body:</strong> responderId, assignedByUserId</p>
<h3 data-start="1859" data-end="1889">✔️ Get Nearby Responders</h3>
<p data-start="1890" data-end="1957"><code data-start="1890" data-end="1957">GET /api/emergency/nearby-responders?latitude=&amp;longitude=&amp;radius=</code></p>
<h3 data-start="1959" data-end="1990">✔️ Register New Responder</h3>
<p data-start="1991" data-end="2025"><code data-start="1991" data-end="2023">POST /api/emergency/responders</code></p>
<hr data-start="2027" data-end="2030">
<h2 data-start="2032" data-end="2059">🧠 Core Business Logic</h2>
<h3 data-start="2061" data-end="2086"><strong data-start="2065" data-end="2086">Priority Handling</strong></h3>
<ul data-start="2087" data-end="2193">
<li data-start="2087" data-end="2123">
<p data-start="2089" data-end="2123"><strong data-start="2089" data-end="2102">Critical:</strong> immediate response</p>
</li>
<li data-start="2124" data-end="2146">
<p data-start="2126" data-end="2146"><strong data-start="2126" data-end="2135">High:</strong> &lt; 15 min</p>
</li>
<li data-start="2147" data-end="2171">
<p data-start="2149" data-end="2171"><strong data-start="2149" data-end="2160">Medium:</strong> &lt; 30 min</p>
</li>
<li data-start="2172" data-end="2193">
<p data-start="2174" data-end="2193"><strong data-start="2174" data-end="2182">Low:</strong> &lt; 60 min</p>
</li>
</ul>
<h3 data-start="2195" data-end="2231"><strong data-start="2199" data-end="2231">Responder Matching Algorithm</strong></h3>
<ol data-start="2232" data-end="2381">
<li data-start="2232" data-end="2264">
<p data-start="2235" data-end="2264">Filter available responders</p>
</li>
<li data-start="2265" data-end="2299">
<p data-start="2268" data-end="2299">Filter within response radius</p>
</li>
<li data-start="2300" data-end="2347">
<p data-start="2303" data-end="2347">Calculate distance using Haversine formula</p>
</li>
<li data-start="2348" data-end="2381">
<p data-start="2351" data-end="2381">Sort by proximity and rating</p>
</li>
</ol>
<h3 data-start="2383" data-end="2402"><strong data-start="2387" data-end="2402">Status Flow</strong></h3>
<pre class="overflow-visible! px-0!" data-start="2403" data-end="2514"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">Active</span></span><span> → </span><span><span class="hljs-variable">Assigned</span></span><span> → </span><span><span class="hljs-built_in">In</span></span><span> </span><span><span class="hljs-variable">Progress</span></span><span> → </span><span><span class="hljs-variable">Resolved</span></span><span>
          ↑                  ↑
          └────── </span><span><span class="hljs-variable">Reopened</span></span><span> ─┘
</span></span></code></div></div></pre>
<hr data-start="2516" data-end="2519">
<h2 data-start="2521" data-end="2545">🔒 Validation Rules</h2>
<h3 data-start="2546" data-end="2568"><strong data-start="2550" data-end="2568">EmergencyCase:</strong></h3>
<ul data-start="2569" data-end="2704">
<li data-start="2569" data-end="2597">
<p data-start="2571" data-end="2597">emergencyType ≤ 50 chars</p>
</li>
<li data-start="2598" data-end="2622">
<p data-start="2600" data-end="2622">location ≤ 500 chars</p>
</li>
<li data-start="2623" data-end="2651">
<p data-start="2625" data-end="2651">description ≤ 1000 chars</p>
</li>
<li data-start="2652" data-end="2704">
<p data-start="2654" data-end="2704">priority must be: Low / Medium / High / Critical</p>
</li>
</ul>
<h3 data-start="2706" data-end="2730"><strong data-start="2710" data-end="2730">AssignResponder:</strong></h3>
<ul data-start="2731" data-end="2785">
<li data-start="2731" data-end="2755">
<p data-start="2733" data-end="2755">responderId required</p>
</li>
<li data-start="2756" data-end="2785">
<p data-start="2758" data-end="2785">assignedByUserId required</p>
</li>
</ul>
<hr data-start="2787" data-end="2790">
<h2 data-start="2792" data-end="2813">📝 Audit Logging</h2>
<p data-start="2814" data-end="2851">The system logs all critical actions:</p>
<ul data-start="2852" data-end="2946">
<li data-start="2852" data-end="2874">
<p data-start="2854" data-end="2874">Emergency creation</p>
</li>
<li data-start="2875" data-end="2899">
<p data-start="2877" data-end="2899">Responder assignment</p>
</li>
<li data-start="2900" data-end="2918">
<p data-start="2902" data-end="2918">Status changes</p>
</li>
<li data-start="2919" data-end="2946">
<p data-start="2921" data-end="2946">Resolution or reopening</p>
</li>
</ul>
<hr data-start="2948" data-end="2951">
<h2 data-start="2953" data-end="2966">🔧 Setup</h2>
<ul data-start="2967" data-end="3046">
<li data-start="2967" data-end="2978">
<p data-start="2969" data-end="2978">.NET 6+</p>
</li>
<li data-start="2979" data-end="3004">
<p data-start="2981" data-end="3004">Entity Framework Core</p>
</li>
<li data-start="3005" data-end="3046">
<p data-start="3007" data-end="3046">AutoMapper (optional but recommended)</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>