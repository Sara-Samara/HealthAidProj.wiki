<html>
<body>
<!--StartFragment--><h1 data-start="88" data-end="143">Emergency Management System – Wiki (Short &amp; Complete)</h1>
<h2 data-start="145" data-end="158">Overview</h2>
<p data-start="159" data-end="238">The Emergency Management System is part of <strong data-start="202" data-end="218">HealthAidAPI</strong>, responsible for:</p>
<ul data-start="239" data-end="409">
<li data-start="239" data-end="267">
<p data-start="241" data-end="267">Creating emergency cases</p>
</li>
<li data-start="268" data-end="292">
<p data-start="270" data-end="292">Assigning responders</p>
</li>
<li data-start="293" data-end="341">
<p data-start="295" data-end="341">Locating nearby responders using coordinates</p>
</li>
<li data-start="342" data-end="378">
<p data-start="344" data-end="378">Managing case status transitions</p>
</li>
<li data-start="379" data-end="409">
<p data-start="381" data-end="409">Logging all system actions</p>
</li>
</ul>
<hr data-start="411" data-end="414">
<h2 data-start="416" data-end="433">Architecture</h2>
<h3 data-start="434" data-end="453">Main Components</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Component | Type | Description
-- | -- | --
EmergencyController | API Controller | Handles HTTP requests
IEmergencyService | Interface | Defines business logic rules
EmergencyService | Service | Implements emergency workflows
DTOs | Models | Used for request/response validation
Entities | Database Models | Stored domain objects

</div></div>
<hr data-start="830" data-end="833">
<h2 data-start="835" data-end="859">Key Database Models</h2>
<h3 data-start="861" data-end="878">EmergencyCase</h3>
<p data-start="879" data-end="888">Includes:</p>
<ul data-start="889" data-end="1109">
<li data-start="889" data-end="895">
<p data-start="891" data-end="895">Id</p>
</li>
<li data-start="896" data-end="909">
<p data-start="898" data-end="909">PatientId</p>
</li>
<li data-start="910" data-end="927">
<p data-start="912" data-end="927">EmergencyType</p>
</li>
<li data-start="928" data-end="970">
<p data-start="930" data-end="970">Priority (Low, Medium, High, Critical)</p>
</li>
<li data-start="971" data-end="1004">
<p data-start="973" data-end="1004">Location, Latitude, Longitude</p>
</li>
<li data-start="1005" data-end="1056">
<p data-start="1007" data-end="1056">Status (Active, Assigned, InProgress, Resolved)</p>
</li>
<li data-start="1057" data-end="1083">
<p data-start="1059" data-end="1083">ResponderId (optional)</p>
</li>
<li data-start="1084" data-end="1109">
<p data-start="1086" data-end="1109">CreatedAt, ResolvedAt</p>
</li>
</ul>
<h3 data-start="1111" data-end="1133">EmergencyResponder</h3>
<p data-start="1134" data-end="1143">Includes:</p>
<ul data-start="1144" data-end="1289">
<li data-start="1144" data-end="1158">
<p data-start="1146" data-end="1158">Id, UserId</p>
</li>
<li data-start="1159" data-end="1200">
<p data-start="1161" data-end="1200">Type (Paramedic, Doctor, Nurse, etc.)</p>
</li>
<li data-start="1201" data-end="1219">
<p data-start="1203" data-end="1219">Specialization</p>
</li>
<li data-start="1220" data-end="1235">
<p data-start="1222" data-end="1235">IsAvailable</p>
</li>
<li data-start="1236" data-end="1259">
<p data-start="1238" data-end="1259">Latitude, Longitude</p>
</li>
<li data-start="1260" data-end="1278">
<p data-start="1262" data-end="1278">ResponseRadius</p>
</li>
<li data-start="1279" data-end="1289">
<p data-start="1281" data-end="1289">Rating</p>
</li>
</ul>
<h3 data-start="1291" data-end="1307">EmergencyLog</h3>
<p data-start="1308" data-end="1317">Includes:</p>
<ul data-start="1318" data-end="1388">
<li data-start="1318" data-end="1337">
<p data-start="1320" data-end="1337">EmergencyCaseId</p>
</li>
<li data-start="1338" data-end="1348">
<p data-start="1340" data-end="1348">Action</p>
</li>
<li data-start="1349" data-end="1364">
<p data-start="1351" data-end="1364">PerformedBy</p>
</li>
<li data-start="1365" data-end="1374">
<p data-start="1367" data-end="1374">Notes</p>
</li>
<li data-start="1375" data-end="1388">
<p data-start="1377" data-end="1388">CreatedAt</p>
</li>
</ul>
<hr data-start="1390" data-end="1393">
<h2 data-start="1395" data-end="1413">API Endpoints</h2>
<h3 data-start="1415" data-end="1444">Get All Emergency Cases</h3>
<p data-start="1445" data-end="1479"><code data-start="1445" data-end="1479">GET /api/emergency?status=Active</code></p>
<h3 data-start="1481" data-end="1501">Get Case by ID</h3>
<p data-start="1502" data-end="1527"><code data-start="1502" data-end="1527">GET /api/emergency/{id}</code></p>
<h3 data-start="1529" data-end="1557">Create Emergency Alert</h3>
<p data-start="1558" data-end="1604"><code data-start="1558" data-end="1585">POST /api/emergency/alert</code><br data-start="1585" data-end="1588">
Body includes:</p>
<ul data-start="1605" data-end="1703">
<li data-start="1605" data-end="1618">
<p data-start="1607" data-end="1618">patientId</p>
</li>
<li data-start="1619" data-end="1636">
<p data-start="1621" data-end="1636">emergencyType</p>
</li>
<li data-start="1637" data-end="1649">
<p data-start="1639" data-end="1649">priority</p>
</li>
<li data-start="1650" data-end="1662">
<p data-start="1652" data-end="1662">location</p>
</li>
<li data-start="1663" data-end="1687">
<p data-start="1665" data-end="1687">latitude / longitude</p>
</li>
<li data-start="1688" data-end="1703">
<p data-start="1690" data-end="1703">description</p>
</li>
</ul>
<h3 data-start="1705" data-end="1727">Assign Responder</h3>
<p data-start="1728" data-end="1819"><code data-start="1728" data-end="1770">PUT /api/emergency/{id}/assign-responder</code><br data-start="1770" data-end="1773">
Body includes: responderId, assignedByUserId</p>
<h3 data-start="1821" data-end="1848">Get Nearby Responders</h3>
<p data-start="1849" data-end="1916"><code data-start="1849" data-end="1916">GET /api/emergency/nearby-responders?latitude=&amp;longitude=&amp;radius=</code></p>
<h3 data-start="1918" data-end="1942">Register Responder</h3>
<p data-start="1943" data-end="1975"><code data-start="1943" data-end="1975">POST /api/emergency/responders</code></p>
<hr data-start="1977" data-end="1980">
<h2 data-start="1982" data-end="2006">Core Business Logic</h2>
<h3 data-start="2008" data-end="2027">Priority Levels</h3>
<ul data-start="2028" data-end="2149">
<li data-start="2028" data-end="2061">
<p data-start="2030" data-end="2061">Critical → immediate response</p>
</li>
<li data-start="2062" data-end="2090">
<p data-start="2064" data-end="2090">High → within 15 minutes</p>
</li>
<li data-start="2091" data-end="2121">
<p data-start="2093" data-end="2121">Medium → within 30 minutes</p>
</li>
<li data-start="2122" data-end="2149">
<p data-start="2124" data-end="2149">Low → within 60 minutes</p>
</li>
</ul>
<h3 data-start="2151" data-end="2182">Responder Matching Criteria</h3>
<ol data-start="2183" data-end="2326">
<li data-start="2183" data-end="2213">
<p data-start="2186" data-end="2213">Available responders only</p>
</li>
<li data-start="2214" data-end="2241">
<p data-start="2217" data-end="2241">Within response radius</p>
</li>
<li data-start="2242" data-end="2290">
<p data-start="2245" data-end="2290">Distance calculated using Haversine formula</p>
</li>
<li data-start="2291" data-end="2326">
<p data-start="2294" data-end="2326">Sorted by proximity and rating</p>
</li>
</ol>
<h3 data-start="2328" data-end="2343">Status Flow</h3>
<pre class="overflow-visible! px-0!" data-start="2344" data-end="2455"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">Active</span></span><span> → </span><span><span class="hljs-variable">Assigned</span></span><span> → </span><span><span class="hljs-built_in">In</span></span><span> </span><span><span class="hljs-variable">Progress</span></span><span> → </span><span><span class="hljs-variable">Resolved</span></span><span>
          ↑                  ↑
          └────── </span><span><span class="hljs-variable">Reopened</span></span><span> ─┘
</span></span></code></div></div></pre>
<hr data-start="2457" data-end="2460">
<h2 data-start="2462" data-end="2483">Validation Rules</h2>
<h3 data-start="2485" data-end="2503">EmergencyCase:</h3>
<ul data-start="2504" data-end="2667">
<li data-start="2504" data-end="2540">
<p data-start="2506" data-end="2540">emergencyType: max 50 characters</p>
</li>
<li data-start="2541" data-end="2573">
<p data-start="2543" data-end="2573">location: max 500 characters</p>
</li>
<li data-start="2574" data-end="2610">
<p data-start="2576" data-end="2610">description: max 1000 characters</p>
</li>
<li data-start="2611" data-end="2667">
<p data-start="2613" data-end="2667">priority must be one of: Low, Medium, High, Critical</p>
</li>
</ul>
<h3 data-start="2669" data-end="2689">AssignResponder:</h3>
<ul data-start="2690" data-end="2744">
<li data-start="2690" data-end="2714">
<p data-start="2692" data-end="2714">responderId required</p>
</li>
<li data-start="2715" data-end="2744">
<p data-start="2717" data-end="2744">assignedByUserId required</p>
</li>
</ul>
<hr data-start="2746" data-end="2749">
<h2 data-start="2751" data-end="2769">Audit Logging</h2>
<p data-start="2770" data-end="2808">The system logs all important actions:</p>
<ul data-start="2809" data-end="2909">
<li data-start="2809" data-end="2831">
<p data-start="2811" data-end="2831">Emergency creation</p>
</li>
<li data-start="2832" data-end="2857">
<p data-start="2834" data-end="2857">Assignment operations</p>
</li>
<li data-start="2858" data-end="2876">
<p data-start="2860" data-end="2876">Status updates</p>
</li>
<li data-start="2877" data-end="2909">
<p data-start="2879" data-end="2909">Case resolution or reopening</p>
</li>
</ul>
<hr data-start="2911" data-end="2914">
<h2 data-start="2916" data-end="2939">Setup Requirements</h2>
<ul data-start="2940" data-end="3001">
<li data-start="2940" data-end="2951">
<p data-start="2942" data-end="2951">.NET 6+</p>
</li>
<li data-start="2952" data-end="2977">
<p data-start="2954" data-end="2977">Entity Framework Core</p>
</li>
<li data-start="2978" data-end="3001">
<p data-start="2980" data-end="3001">AutoMapper (optional)</p></li></ul><!--EndFragment-->
</body>
</html>