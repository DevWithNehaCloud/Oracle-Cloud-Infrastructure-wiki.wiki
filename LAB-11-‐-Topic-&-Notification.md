In OCI, Topics and Notifications are the core components of the OCI Notifications Service (ONS). They work together to implement a Pub/Sub (Publish/Subscribe) architecture, which is a modern way for different cloud services to communicate without being directly connected to each other.

<html>
<body>
<!--StartFragment--><h2 data-section-id="16dw62j" data-start="189" data-end="211">📌 What is a Topic?</h2>
<p data-start="213" data-end="307">A <strong data-start="215" data-end="224">Topic</strong> is a <strong data-start="230" data-end="255">communication channel</strong> used to send messages to multiple users or systems.</p>
<ul data-start="309" data-end="397">
<li data-section-id="ilu739" data-start="309" data-end="337">
It acts like a <strong data-start="326" data-end="335">group</strong>
</li>
<li data-section-id="uo88kd" data-start="338" data-end="397">
You publish a message once → it goes to all subscribers
</li>
</ul>
<h3 data-section-id="y5k2eb" data-start="399" data-end="423">🧠 Simple Definition</h3>
<blockquote data-start="424" data-end="525">
<p data-start="426" data-end="525">A <strong data-start="428" data-end="437">Topic</strong> is a central place where messages are sent and distributed to all subscribed endpoints.</p>
</blockquote>
<hr data-start="527" data-end="530">
<h2 data-section-id="4756aa" data-start="532" data-end="561">📩 What is a Notification?</h2>
<p data-start="563" data-end="644">A <strong data-start="565" data-end="581">Notification</strong> is the <strong data-start="589" data-end="613">actual message/alert</strong> sent to users through a topic.</p>
<ul data-start="646" data-end="748">
<li data-section-id="cbt80" data-start="646" data-end="699">
Triggered by events (like alarms, failures, etc.)
</li>
<li data-section-id="ilp8xm" data-start="700" data-end="748">
Delivered via Email, SMS, or other endpoints
</li>
</ul>
<h3 data-section-id="y5k2eb" data-start="750" data-end="774">🧠 Simple Definition</h3>
<blockquote data-start="775" data-end="853">
<p data-start="777" data-end="853">A <strong data-start="779" data-end="795">Notification</strong> is an alert message sent to users when something happens.</p>
</blockquote>
<hr data-start="855" data-end="858">
<h2 data-section-id="1g2p41y" data-start="860" data-end="904">🔗 How Topic &amp; Notification Work Together</h2>
<ol data-start="906" data-end="1096">
<li data-section-id="185kuvy" data-start="906" data-end="927">
Create a <strong data-start="918" data-end="927">Topic</strong>
</li>
<li data-section-id="fc1190" data-start="928" data-end="971">
Add <strong data-start="935" data-end="952">Subscriptions</strong> (Email, SMS, etc.)
</li>
<li data-section-id="1mzd07r" data-start="972" data-end="1037">
A service (like Monitoring Alarm) sends a message to the topic
</li>
<li data-section-id="9iam1o" data-start="1038" data-end="1096">
The topic delivers <strong data-start="1060" data-end="1077">notifications</strong> to all subscribers
</li>
</ol>
<hr data-start="1098" data-end="1101">
<h2 data-section-id="13q0vid" data-start="1103" data-end="1141">⚙️ Real-Time Example (CPU Alert 🚨)</h2>
<h3 data-section-id="by87rm" data-start="1143" data-end="1156">Scenario:</h3>
<p data-start="1157" data-end="1205">You want to get notified when CPU usage is high.</p>
<h3 data-section-id="onac65" data-start="1207" data-end="1217">Steps:</h3>
<ol data-start="1219" data-end="1517">
<li data-section-id="nxzpy3" data-start="1219" data-end="1267">
Create a Topic<br data-start="1236" data-end="1239">
👉 Name: <code data-start="1251" data-end="1267">High-CPU-Alert</code>
</li>
<li data-section-id="lxjjqz" data-start="1269" data-end="1323">
Add Subscription<br data-start="1288" data-end="1291">
👉 Email: <code data-start="1304" data-end="1323">admin@example.com</code>
</li>
<li data-section-id="6l8sva" data-start="1325" data-end="1383">
Create Alarm in Monitoring<br data-start="1354" data-end="1357">
👉 Condition: CPU &gt; 80%
</li>
<li data-section-id="a3t9aj" data-start="1385" data-end="1517">
When CPU exceeds 80%:
<ul data-start="1413" data-end="1517">
<li data-section-id="1hm5628" data-start="1413" data-end="1431">
Alarm triggers
</li>
<li data-section-id="1fmjh91" data-start="1435" data-end="1464">
Message sent to <strong data-start="1453" data-end="1462">Topic</strong>
</li>
<li data-section-id="8vc0du" data-start="1468" data-end="1517">
Topic sends <strong data-start="1482" data-end="1506">Notification (Email)</strong> to admin
</li>
</ul>
</li>
</ol>
<hr data-start="1519" data-end="1522">
<h2 data-section-id="y8gnuv" data-start="1524" data-end="1549">🔄 Flow Diagram (Text)</h2>
<pre class="overflow-visible! px-0!" data-start="1551" data-end="1712"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>Compute Instance (CPU High)</span><br><span>        ↓</span><br><span>Monitoring Alarm Triggered</span><br><span>        ↓</span><br><span>Topic (High-CPU-Alert)</span><br><span>        ↓</span><br><span>Notification (Email/SMS)</span><br><span>        ↓</span><br><span>Admin/User</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1714" data-end="1717">
<h2 data-section-id="1q7oj12" data-start="1719" data-end="1740">🧾 
<html>
<body>
🔑 Key Differences: Topic vs Notification

| Feature  | Topic              | Notification                  |
|----------|--------------------|-------------------------------|
| Purpose  | Channel / Group    | Message / Alert               |
| Role     | Holds subscribers  | Delivers information          |
| Example  | High-CPU-Alert     | "CPU usage is above 80%"      |
</body></html><!--EndFragment-->
</body>
</html>

</div></div>
<hr data-start="1963" data-end="1966">
<h2 data-section-id="19dolc6" data-start="1968" data-end="1986">🧠 Easy Analogy</h2>
<ul data-start="1988" data-end="2068">
<li data-section-id="i4nt9v" data-start="1988" data-end="2018">
<strong data-start="1990" data-end="1999">Topic</strong> = WhatsApp Group
</li>
<li data-section-id="3sas1a" data-start="2019" data-end="2068">
<strong data-start="2021" data-end="2037">Notification</strong> = Message sent in that group
</li>
</ul>
<hr data-start="2070" data-end="2073">
<h2 data-section-id="1w6oq64" data-start="2075" data-end="2109">✅ Short Definition </h2>
<blockquote data-start="2111" data-end="2291">
<p data-start="2113" data-end="2291">In OCI, a <strong data-start="2123" data-end="2132">Topic</strong> is a communication channel used to send messages to multiple subscribers, while a <strong data-start="2215" data-end="2231">Notification</strong> is the actual alert message delivered to those subscribers.</p></blockquote><!--EndFragment-->
</body>
</html>


## Steps to create Topic and Subscriptions

1. Select burger menu

2. Navigate to Developer Services and click on "Notifications"

<img width="1918" height="830" alt="image" src="https://github.com/user-attachments/assets/b5fce4fe-f388-4287-a8dc-eed5653dda15" />


3. select the compartment where instance is created, then click on create topic.

<img width="1737" height="791" alt="image" src="https://github.com/user-attachments/assets/8418c63e-d913-4b72-ad34-d7a61378c273" />


4.Enter name, description and select root compartment then click on create.

<img width="1917" height="876" alt="image" src="https://github.com/user-attachments/assets/e2e8ce7a-3fd7-4ac7-8836-8b6f7736f314" />

5.To create the subscription click on subscription option

<img width="1918" height="735" alt="image" src="https://github.com/user-attachments/assets/99141730-fba5-423c-903c-0656ef06de07" />

6.click on create subscription 

<img width="1918" height="723" alt="image" src="https://github.com/user-attachments/assets/ca54a98e-169c-4dab-9645-b4ce957aa7f7" />

7.In configure subscription, inside protocol select Email from drop down and provide the valid email to get the notification and click on create

<img width="1918" height="825" alt="image" src="https://github.com/user-attachments/assets/1b43e5f6-b577-409f-8f12-c588da235e44" />


<img width="927" height="651" alt="image" src="https://github.com/user-attachments/assets/464f09e0-4b33-45dd-bdac-59edcd4c9fb0" />

<img width="877" height="870" alt="image" src="https://github.com/user-attachments/assets/0660178d-467e-4d03-9d60-f0b1fa03393d" />

<img width="1576" height="701" alt="image" src="https://github.com/user-attachments/assets/8bf69af2-5b09-45ff-b2de-acef9b283c50" />









