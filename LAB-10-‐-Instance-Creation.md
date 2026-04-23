## 💻 Instance in OCI
### 📌 What is an Instance?

An instance in Oracle Cloud Infrastructure is a virtual server (compute resource) that runs applications in the cloud.

It provides the necessary computing power such as CPU, memory, storage, and networking—just like a physical computer.

🧠 Simple Definition

An instance is a virtual machine in OCI used to run applications and workloads in the cloud.

⚙️ Key Components of an Instance

🧠 CPU (Processor) – Executes tasks

💾 Memory (RAM) – Runs applications

💽 Storage – Stores data (boot volume, block storage)

🌐 Network – Connects using public/private IP

🔹##  Types of Instances

**Virtual Machine (VM)**

Runs on shared hardware

Cost-effective and flexible

**Bare Metal Instance**
Dedicated physical server
High performance and full control
🧾 Example

You create an instance in Oracle Cloud Infrastructure and:

Install Linux or Windows
Deploy a web server (Apache/Nginx)
Access it via SSH or RDP

👉 It works like your own server hosted in the cloud.

🧠 Real-Life Analogy

An instance is like renting a computer online instead of buying one physically.

🚀 Why Use Instances?
No need for physical hardware
Easy to scale (increase CPU/RAM)
Pay-as-you-go pricing
High availability


✅ Short Definition (Exam Ready)

In OCI, an instance is a virtual server that provides compute resources to run applications in the cloud.




<html>
<body>
<!--StartFragment--><h1 data-section-id="1qoun9n" data-start="284" data-end="321">⚙️ Capacity Types in OCI (Expanded)</h1>
<h2 data-section-id="swxmxz" data-start="323" data-end="348">1️⃣ On-Demand Capacity</h2>
<ul data-start="349" data-end="413">
<li data-section-id="1vmxozf" data-start="349" data-end="376">
Standard default option
</li>
<li data-section-id="p954yy" data-start="377" data-end="413">
Always available when you launch
</li>
</ul>
<p data-start="415" data-end="470">👉 <strong data-start="418" data-end="430">Example:</strong><br data-start="430" data-end="433">
Production web server (must not stop)</p>
<hr data-start="472" data-end="475">
<h2 data-section-id="hwbhfq" data-start="477" data-end="504">2️⃣ Preemptible Capacity</h2>
<ul data-start="505" data-end="547">
<li data-section-id="6862j0" data-start="505" data-end="547">
Low-cost but can be terminated anytime
</li>
</ul>
<p data-start="549" data-end="600">👉 <strong data-start="552" data-end="564">Example:</strong><br data-start="564" data-end="567">
Batch jobs, background processing that can restart if interrupted.</p>
<hr data-start="602" data-end="605">
<h2 data-section-id="1c8hjfr" data-start="607" data-end="654">3️⃣ Reserved Capacity (Capacity Reservation)</h2>
<ul data-start="655" data-end="742">
<li data-section-id="1rhwmjm" data-start="655" data-end="694">
You <strong data-start="661" data-end="692">reserve capacity in advance</strong>
</li>
<li data-section-id="1le76o8" data-start="695" data-end="742">
Ensures resources are available when needed
</li>
</ul>
<p data-start="744" data-end="818">👉 <strong data-start="747" data-end="759">Example:</strong><br data-start="759" data-end="762">
Planning a big app launch → reserve instances beforehand</p>
<hr data-start="820" data-end="823">
<h2 data-section-id="mgses3" data-start="825" data-end="870">4️⃣ Dedicated Capacity (Dedicated VM Host)</h2>
<ul data-start="871" data-end="951">
<li data-section-id="fh3ee9" data-start="871" data-end="917">
Physical server reserved for your use only
</li>
<li data-section-id="vs2zww" data-start="918" data-end="951">
No sharing with other tenants
</li>
</ul>
<p data-start="953" data-end="1016">👉 <strong data-start="956" data-end="968">Example:</strong><br data-start="968" data-end="971">
Compliance or security-sensitive applications</p>
<hr data-start="1018" data-end="1021">
<h1 data-section-id="12y7l51" data-start="1023" data-end="1043">
</html>

## ⚙️ Capacity Types in OCI

| Type              | Availability | Cost    | Use Case              |
|-------------------|-------------|---------|-----------------------|
| On-Demand         | High        | Medium  | General workloads     |
| Preemptible       | Low         | Low     | Fault-tolerant jobs   |
| Reserved Capacity | Guaranteed  | Planned | Predictable workloads |
| Dedicated Host    | Exclusive   | High    | Security/compliance   |



🧠 Simple Understanding

On-Demand → Use anytime

Preemptible → Cheap but risky

Reserved → Pre-book resources

Dedicated → Full hardware control

⚠️ Important Note

In exams or docs:

Sometimes only On-Demand + Preemptible are called “capacity types”
Others (Reserved & Dedicated) are considered capacity options/features

✅ Short Definition 

In OCI, capacity types define how compute resources are allocated, including On-Demand, Preemptible, Reserved Capacity, and Dedicated Hosts, each offering different levels of availability, cost, and control.