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


### NOTE:-you cannot select multiple Availability Domains (ADs) for a single instance in Oracle Cloud Infrastructure.

🧠 Simple Explanation
AD = Data center

Instance = Server

A single server cannot physically exist in multiple data centers at the same time.

🔄 What if you need high availability?

Instead of one instance in multiple ADs, you should:

✅ Recommended Approach
Create multiple instances
Place them in different ADs
Use:
Load Balancer
Auto Scaling

👉 This ensures:

High availability
Fault tolerance
🧾 Example
Instance-1 → AD-1
Instance-2 → AD-2
Load Balancer distributes traffic

If AD-1 fails → AD-2 still works ✅

✅ Short Definition 

In OCI, a single instance can be deployed in only one Availability Domain. To achieve high availability, multiple instances must be deployed across different ADs.


### Vendor Lock-in: Understanding Cloud Dependency

**Vendor Lock-in** is the risk where a customer becomes dependent on a vendor for products and services, unable to switch to another vendor without substantial switching costs or Vendor Lock-in occurs when an organization’s infrastructure, applications, or data become so tightly integrated with a specific cloud provider's proprietary APIs, services, and architecture that switching to another provider (like AWS or Azure) becomes economically or technically prohibitive.


#### Why it happens in OCI:
* **Proprietary Services:** Using OCI-exclusive tools (like OCI Autonomous Database) that lack direct, compatible equivalents in other clouds.
* **API Coupling:** Writing application code that directly calls OCI-specific APIs for identity, storage, or messaging.
* **Data Gravity:** When the sheer volume of data stored in OCI makes the cost and time of moving that data to another provider unsustainable.

#### How to mitigate (The Architect's Approach):
* **Use Open Standards:** Use open-source databases (like PostgreSQL) instead of proprietary ones when possible.
* **Containerization:** Use **Kubernetes (OKE)**. Since Kubernetes is a standard, a containerized app can be moved from OCI to any other cloud provider with minimal changes.
* **Infrastructure as Code (IaC):** Use **Terraform**. Even if you change clouds, your infrastructure deployment logic stays consistent in the same language.

What is T-Shirt Sizing?

T-shirt sizing is a simple way to classify resources (like compute instances) into sizes such as:

Small (S), Medium (M), Large (L), Extra Large (XL)

Instead of using exact CPU/RAM numbers, it groups configurations into easy-to-understand categories.


### T-Shirt Sizing: Capacity Planning Strategy

T-Shirt Sizing simplifies the complex process of selecting OCI VM Shapes by creating standard 'tiers' of performance.

#### Why we use it:
* **Speed:** Faster decision-making for dev teams (e.g., "Just give me a Medium VM").
* **Budgeting:** Financial teams can assign standard costs to 'Small', 'Medium', and 'Large' sizes rather than tracking thousands of unique configurations.
* **Standardization:** Reduces configuration drift by ensuring all production web servers use the same 'Medium' specification.

#### Key Architectural Rule:
T-Shirt Sizing is not static. As your application scales, OCI’s **Flexible Shapes (Flex Shapes)** allow you to adjust the OCPU and RAM within that "T-shirt" category without needing to change the underlying infrastructure instance, making it a perfect match for modern OCI architecture.


### OCI T-Shirt Sizing Menu (Standardized Resource Allocation)

Architects use T-Shirt sizing to standardize resource requests, making capacity planning, budgeting, and deployment significantly faster.

| Size | Use Case | OCI VM Shape (Example) | Resources |
| :--- | :--- | :--- | :--- |
| **Small (S)** | Dev/Test, Low-traffic Web App | `VM.Standard.E5.Micro` | 1 OCPU, 1GB RAM |
| **Medium (M)** | Mid-tier App, Production Web | `VM.Standard.E5.Flex` | 2 OCPU, 16GB RAM |
| **Large (L)** | Heavy Database, Analytics | `VM.Standard.E5.Flex` | 8 OCPU, 64GB RAM |
| **XL** | High-performance Clusters | `BM.Standard.E5.128` | Bare Metal (128 OCPU) |

---
*Note: In OCI, we prefer using **Flexible Shapes (Flex)** for Medium and Large sizes, allowing us to 'Right-Size' the exact OCPU and RAM without needing to migrate to a different instance type.*



### What is an OCI Shape?

A **Shape** defines the compute capacity of your instance. It is the architectural foundation that dictates the performance ceiling of your workload.

#### Key Characteristics:
* **OCPU Count:** Determines the processing power.
* **Memory (RAM):** Determines the instance's ability to handle concurrent data processes.
* **Network Bandwidth:** The throughput allocated to the instance.

#### Pro-Architect Tip: The Power of 'Flex Shapes'
Unlike static cloud environments, OCI **Flexible Shapes** allow you to dynamically adjust your OCPU and memory allocation even after the instance is running. This enables **Right-Sizing**, where you pay only for the exact hardware your workload requires, optimizing both performance and cost.


## ⚙️ OCPU vs vCPU
📌 What is OCPU?

In Oracle Cloud Infrastructure, an OCPU (Oracle CPU) represents:

1 physical CPU core = 2 hardware threads

📌 What is vCPU?

In most cloud providers (like AWS, Azure), a vCPU (virtual CPU) represents:

1 hardware thread of a CPU core



| Feature     | OCPU            | vCPU             |
|-------------|-----------------|------------------|
| Definition  | 1 physical core | 1 thread         |
| Threads     | 2 threads       | 1 thread         |
| Performance | Higher          | Lower (per unit) |


🧠 Simple Understanding

1 OCPU = 2 vCPUs

🧾 Example
If you choose 2 OCPUs in OCI →
👉 You get performance similar to 4 vCPUs

🎯 Why This Matters?

Helps in comparing pricing across cloud providers
Better capacity planning

✅ Short Definition 

OCPU in OCI represents a full physical CPU core (2 threads), while vCPU represents a single thread of a CPU core used in other cloud platforms.


### 🐧 Oracle Linux vs Oracle Autonomous Linux

📌 Overview

Oracle Linux → Traditional operating system managed by users

Oracle Autonomous Linux → Self-managing OS with automation using Oracle services

## 🆚 Oracle Linux vs Oracle Autonomous Linux

| Feature            | Oracle Linux                         | Oracle Autonomous Linux              |
|-------------------|-------------------------------------|--------------------------------------|
| Management        | Manual (user-managed)               | Automated (self-managing)            |
| Patching          | Manual updates                      | Automatic patching (no downtime)     |
| Security          | User responsibility                 | Built-in automated security          |
| Monitoring        | Manual setup                        | Integrated monitoring & alerts       |
| Downtime          | Possible during updates             | Near zero downtime                   |
| Automation        | Limited                             | High (uses OCI automation)           |
| Use Case          | Full control environments           | Cloud-native, low-maintenance apps   |

🧠 Simple Difference

Oracle Linux = You manage everything

Oracle Autonomous Linux = Oracle manages it for you automatically

🧾 Example
Oracle Linux:
You manually install updates, monitor system, fix issues

Oracle Autonomous Linux:
System automatically patches, monitors, and secures itself

🎯 When to Use
Use Oracle Linux → when you need full control

Use Autonomous Linux → when you want automation and less maintenance

✅ Short Definition 

Oracle Linux is a user-managed operating system, while Oracle Autonomous Linux is a self-managing OS that automates patching, security, and monitoring in OCI.


## Steps to Create an Instance

Step 1: After login go to the navigation menu, select Compute and click on Instances




Step 2:  Click on create instance → parent compartment should be "Hub_Compute_and_Storage_Compartment"


Step 3- In the Image section, click Change Image. Select Oracle Linux as the image (it is free in OCI; if there is any specific OS requirement, select the desired image from the list).


Step -4 Click on Change Shape, then select Virtual Machine. Choose the required Shape Series based on your workload. Click on the shape name to customize the configuration by selecting the appropriate number of OCPUs and Memory as per your requirement. Once the desired configuration is selected, click on Select Shape to proceed.


Step -5 Click on Next. Now page moves to Networking. In Primary Network, Select "select existing virtual cloud network". (Always select public subnet in the VCN).


Step -6 In "Private IPv4 assignments, select automatically assign private IPv4 address. In Public IPv4 address assignments, enable "Automatically assign public IPv4 address"



Step -7 Select “Generate a key pair for me” in the Add SSH Key section, then download and securely store both the private and public keys, ensuring the private key is not lost.


Step -8 Enable "Specify a custom boot volume size and performance setting" (In real time, select custom Boot and select 100 GB minimum to upgrades)


Step -9 To see Estimated Cost and review all the details 



Step 10- Overview

Step 11- To connect via putty using public ip






