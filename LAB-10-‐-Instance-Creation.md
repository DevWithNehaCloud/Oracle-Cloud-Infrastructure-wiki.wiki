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

## 🔹  Types of Instances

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

Step 1: Navigate to burger menu, select Compute and click on Instances.

<img width="1918" height="735" alt="image" src="https://github.com/user-attachments/assets/c635b1f8-33bc-4d92-a1d1-77f81c8628bb" />





Step 2:  Click on create instance. Parent compartment should be "Hub_Compute_and_Storage_Compartment"

<img width="1918" height="725" alt="image" src="https://github.com/user-attachments/assets/79fbdc57-eca1-40b7-9213-be4ec9f1773c" />

<img width="1918" height="606" alt="image" src="https://github.com/user-attachments/assets/12f08ac2-1f7f-4607-bea3-07147543e04e" />

<img width="1918" height="822" alt="image" src="https://github.com/user-attachments/assets/29c18741-1a14-4665-8df7-86f7646bd701" />





Step 3- In the Image section, click Change Image. Select Oracle Linux as the image (it is free in OCI, you can select the image as per your requirement).

<img width="1918" height="832" alt="image" src="https://github.com/user-attachments/assets/89d83c18-55bb-4921-97d4-382c8b7b5910" />

<img width="1918" height="802" alt="image" src="https://github.com/user-attachments/assets/e6b4e754-efef-4aa4-88fc-c9433dd06738" />



Step -4 Click on Change Shape, then select Virtual Machine. Choose the required Shape Series based on your workload. Click on the shape name to customize the configuration by selecting the appropriate number of OCPUs and Memory as per your requirement. Once the desired configuration is selected, click on Select Shape to proceed.

<img width="1918" height="877" alt="image" src="https://github.com/user-attachments/assets/aced00b9-883f-4a89-a6e8-3df6193c1ba6" />

<img width="1918" height="816" alt="image" src="https://github.com/user-attachments/assets/ad31bcc4-55c9-48d6-b0ab-7a47a80c4449" />


Step -5 Click on Next. Now page moves to Networking. In Primary Network, Select "select existing virtual cloud network". (Always select public subnet in the VCN).

<img width="1918" height="706" alt="image" src="https://github.com/user-attachments/assets/e8575466-0403-44c7-940a-1e3b0c0b1c3e" />

<img width="1918" height="806" alt="image" src="https://github.com/user-attachments/assets/d7138f44-60ad-45ea-bec0-5fb467bb1138" />

<img width="1918" height="662" alt="image" src="https://github.com/user-attachments/assets/3dcffbac-b108-4c1c-a073-b45c0375f5fc" />





Step -6 In "Private IPv4 assignments, select automatically assign private IPv4 address. In Public IPv4 address assignments, enable "Automatically assign public IPv4 address"

<img width="1917" height="802" alt="image" src="https://github.com/user-attachments/assets/96f176ee-a02b-41f6-833d-ad02cb0e1457" />




Step -7 Select 'Generate a key pair for me' in the Add SSH Key section, then download and save both the (private and public) keys.

<img width="1918" height="821" alt="image" src="https://github.com/user-attachments/assets/8ce66331-9127-4af0-b803-80e6df8d80ce" />



Step -8 Enable "Specify a custom boot volume size and performance setting" (In real time, select custom Boot and select 100 GB minimum to upgrades)

<img width="1918" height="812" alt="image" src="https://github.com/user-attachments/assets/0f1f367e-c0ef-44a1-b300-24af6d3c17b9" />



Step -9 Check the Estimated Cost and review all the details 

<img width="1918" height="817" alt="image" src="https://github.com/user-attachments/assets/4b8a823d-9b3b-4e79-abd6-e674c87cdb11" />

<img width="1918" height="846" alt="image" src="https://github.com/user-attachments/assets/2e162f2c-4d44-4e8a-9960-d2346198da85" />





Step 10- Now the instance is created.

<img width="1918" height="785" alt="image" src="https://github.com/user-attachments/assets/02a7cfcd-cee6-4720-8993-c6328aba56a0" />

<img width="1918" height="883" alt="image" src="https://github.com/user-attachments/assets/c07e4079-3431-4143-a3cf-297ef495dcdb" />

<img width="1918" height="838" alt="image" src="https://github.com/user-attachments/assets/74bb6e29-b8f8-4fc7-aa57-ba3e9afbeaba" />




Step 11-Next, download the software PuTTY key Generator and convert the private key into .ppk format

<img width="813" height="582" alt="image" src="https://github.com/user-attachments/assets/05ff575c-dd75-4ba6-bcfc-42047b0fd1d9" />

<img width="806" height="578" alt="image" src="https://github.com/user-attachments/assets/6cfbca2d-ac07-4cf0-87c0-c1366dbeb3f7" />



Step 12- Now we login to the server that we have created just now (Bastion-server) by using putty application and in the Host Name (IP Address) we put 
         our public IP address


<img width="626" height="542" alt="image" src="https://github.com/user-attachments/assets/4536daf8-e482-4a61-8c96-d0e8bb3b2260" />



<img width="622" height="560" alt="image" src="https://github.com/user-attachments/assets/22643a0d-6cf5-41a4-9828-2b27303b423f" />

<img width="1141" height="726" alt="image" src="https://github.com/user-attachments/assets/7694b91f-5593-46e2-a761-18c1be3c2edf" />


<img width="822" height="517" alt="image" src="https://github.com/user-attachments/assets/6f099468-6115-4745-b9d2-7a3df627b095" />













