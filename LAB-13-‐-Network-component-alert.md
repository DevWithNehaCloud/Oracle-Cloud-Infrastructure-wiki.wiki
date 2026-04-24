<html>
<body>
<!--StartFragment--><h1 data-section-id="1x5jus" data-start="124" data-end="160">🌐 Network Component Alerts in OCI</h1>
<h2 data-section-id="138347v" data-start="162" data-end="202">📌 What are Network Component Alerts?</h2>
<p data-start="204" data-end="344">Network Component Alerts are <strong data-start="233" data-end="343">notifications triggered when network-related resources or metrics cross a defined threshold or face issues</strong>.</p>
<p data-start="346" data-end="440">These alerts help you monitor the health, performance, and availability of your cloud network.</p>
<hr data-start="442" data-end="445">
<h2 data-section-id="s9te7f" data-start="447" data-end="486">🔹 Why are Network Alerts Important?</h2>
<ul data-start="488" data-end="656">
<li data-section-id="ywr8gi" data-start="488" data-end="523">
Detect network failures quickly
</li>
<li data-section-id="xxypq9" data-start="524" data-end="560">
Prevent downtime of applications
</li>
<li data-section-id="1pl3pr2" data-start="561" data-end="600">
Monitor traffic and security issues
</li>
<li data-section-id="vucy9i" data-start="601" data-end="656">
Take immediate action (auto-scaling, troubleshooting)
</li>
</ul>
<hr data-start="658" data-end="661">
<h2 data-section-id="1u4os7m" data-start="663" data-end="703">⚙️ Network Components You Can Monitor</h2>
<h3 data-section-id="zo3cs" data-start="705" data-end="742">1. 🌍 Virtual Cloud Network (VCN)</h3>
<ul data-start="743" data-end="827">
<li data-section-id="1oq5qeu" data-start="743" data-end="792">
Monitor overall network traffic and flow logs
</li>
<li data-section-id="1dxq0re" data-start="793" data-end="827">
Detect unusual spikes or drops
</li>
</ul>
<hr data-start="829" data-end="832">
<h3 data-section-id="4lgpb3" data-start="834" data-end="857">2. 🚪 Load Balancer</h3>
<ul data-start="858" data-end="939">
<li data-section-id="dbd4j1" data-start="858" data-end="939">
Metrics:
<ul data-start="871" data-end="939">
<li data-section-id="ry4pve" data-start="871" data-end="888">
Request count
</li>
<li data-section-id="hiq0jx" data-start="891" data-end="918">
Error rate (5xx errors)
</li>
<li data-section-id="138crhs" data-start="921" data-end="939">
Backend health
</li>
</ul>
</li>
</ul>
<p data-start="941" data-end="960">👉 Alert Example:</p>
<blockquote data-start="961" data-end="995">
<p data-start="963" data-end="995">Trigger alert if error rate &gt; 5%</p>
</blockquote>
<hr data-start="997" data-end="1000">
<h3 data-section-id="1kqj7xk" data-start="1002" data-end="1029">3. 🔗 VPN / FastConnect</h3>
<ul data-start="1030" data-end="1090">
<li data-section-id="1o4vm74" data-start="1030" data-end="1090">
Monitor:
<ul data-start="1043" data-end="1090">
<li data-section-id="1m9l3yl" data-start="1043" data-end="1070">
Tunnel status (UP/DOWN)
</li>
<li data-section-id="1qkallf" data-start="1073" data-end="1090">
Data transfer
</li>
</ul>
</li>
</ul>
<p data-start="1092" data-end="1111">👉 Alert Example:</p>
<blockquote data-start="1112" data-end="1144">
<p data-start="1114" data-end="1144">Notify if VPN tunnel goes DOWN</p>
</blockquote>
<hr data-start="1146" data-end="1149">
<h3 data-section-id="wfmr0w" data-start="1151" data-end="1187">4. 🖥️ Network Interfaces (VNIC)</h3>
<ul data-start="1188" data-end="1249">
<li data-section-id="1mlh03y" data-start="1188" data-end="1249">
Monitor:
<ul data-start="1201" data-end="1249">
<li data-section-id="102emui" data-start="1201" data-end="1230">
Incoming/outgoing traffic
</li>
<li data-section-id="vpp4ey" data-start="1233" data-end="1249">
Packet drops
</li>
</ul>
</li>
</ul>
<p data-start="1251" data-end="1270">👉 Alert Example:</p>
<blockquote data-start="1271" data-end="1308">
<p data-start="1273" data-end="1308">Alert if packet drop rate increases</p>
</blockquote>
<hr data-start="1310" data-end="1313">
<h3 data-section-id="obqjrk" data-start="1315" data-end="1367">5. 🔥 Security Lists / NSG (Indirect Monitoring)</h3>
<ul data-start="1368" data-end="1467">
<li data-section-id="1pad1ob" data-start="1368" data-end="1467">
No direct metrics, but:
<ul data-start="1396" data-end="1467">
<li data-section-id="16hcw91" data-start="1396" data-end="1434">
Use logs to detect blocked traffic
</li>
<li data-section-id="1rzra6w" data-start="1437" data-end="1467">
Identify misconfigurations
</li>
</ul>
</li>
</ul>
<hr data-start="1469" data-end="1472">
<h2 data-section-id="105j6zi" data-start="1474" data-end="1502">🚨 How Alerts Work in OCI</h2>
<ol data-start="1504" data-end="1706">
<li data-section-id="19d9h88" data-start="1504" data-end="1552">
Metrics collected by <strong data-start="1528" data-end="1550">Monitoring Service</strong>
</li>
<li data-section-id="lgiyjk" data-start="1553" data-end="1591">
Alarm is created with a condition
</li>
<li data-section-id="11rop6c" data-start="1592" data-end="1639">
When threshold is crossed → Alarm triggers
</li>
<li data-section-id="6py343" data-start="1640" data-end="1668">
Message sent to a Topic
</li>
<li data-section-id="144hpbs" data-start="1669" data-end="1706">
Notification delivered (Email/SMS)
</li>
</ol>
<hr data-start="1708" data-end="1711">
<h2 data-section-id="13h3djb" data-start="1713" data-end="1757">🔄 Example Scenario (Load Balancer Alert)</h2>
<pre class="overflow-visible! px-0!" data-start="1759" data-end="1947"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>High Error Rate on Load Balancer</span><br><span>        ↓</span><br><span>Monitoring detects error rate &gt; 5%</span><br><span>        ↓</span><br><span>Alarm is triggered</span><br><span>        ↓</span><br><span>Topic receives message</span><br><span>        ↓</span><br><span>Notification sent to Admin</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1949" data-end="1952">
<h2 data-section-id="4tip8d" data-start="1954" data-end="1981">🌐 Network Component Alert Examples

| Component     | Metric        | Alert Condition |
|---------------|--------------|-----------------|
| Load Balancer | Error Rate    | > 5%            |
| VPN           | Tunnel Status | DOWN            |
| VNIC          | Packet Drops  | High            |
| VCN           | Traffic       | Sudden spike    |

</div></div>
<hr data-start="2197" data-end="2200">
<h2 data-section-id="d9j2er" data-start="2202" data-end="2222">🧠 Best Practices</h2>
<ul data-start="2224" data-end="2438">
<li data-section-id="1lo95yc" data-start="2224" data-end="2273">
Set realistic thresholds (avoid false alerts)
</li>
<li data-section-id="183e6ls" data-start="2274" data-end="2318">
Use multiple alarms (warning + critical)
</li>
<li data-section-id="ujdtyw" data-start="2319" data-end="2354">
Monitor both traffic and errors
</li>
<li data-section-id="13jgd97" data-start="2355" data-end="2400">
Integrate alerts with Notification Topics
</li>
<li data-section-id="pyil2" data-start="2401" data-end="2438">
Regularly review logs and metrics
</li>
</ul>
<hr data-start="2440" data-end="2443">
<h2 data-section-id="1w6oq64" data-start="2445" data-end="2479">✅ Short Definition </h2>
<blockquote data-start="2481" data-end="2693">
<p data-start="2483" data-end="2693">Network Component Alerts in OCI are notifications triggered when network resources like load balancers, VPNs, or traffic metrics exceed defined thresholds, helping maintain network performance and availability.</p>
</blockquote>
<hr data-start="2695" data-end="2698">

</body>
</html>


## Steps to create Network component alert

1.Navigate to burger menu and choose the option "Observability & Management" and select the option Rules under "Event Service"

<img width="1918" height="762" alt="image" src="https://github.com/user-attachments/assets/6ca593b8-303a-438a-95a9-2b4fdbeae9af" />



2.Select the option create rule

<img width="1297" height="452" alt="image" src="https://github.com/user-attachments/assets/7a54d481-b6f3-47dd-8d7e-8e013f7d2195" />



3.Enter a Rule Name, Description, Service name, Event Type then click on create rule


<img width="1841" height="642" alt="image" src="https://github.com/user-attachments/assets/dcd44a60-a4c1-4265-8765-88b619611ae8" />

<img width="1887" height="516" alt="image" src="https://github.com/user-attachments/assets/1bea35ac-af5b-4c44-bee3-26d523fa331e" />

<img width="1918" height="623" alt="image" src="https://github.com/user-attachments/assets/07d38b29-a058-412c-ac56-3cbe0828f657" />


