# OCI Three-Tier Architecture

## Overview

Three-Tier Architecture is a common enterprise application design pattern where the application is divided into three logical layers:

1. Web Layer (Presentation Layer)
2. Application Layer (Business Logic Layer)
3. Database Layer (Data Layer)

This architecture improves security, scalability, availability, and manageability.

---

## Architecture Diagram with WAF

```text
                    Internet
                        |
                        |
                 +------------+
                 | OCI WAF    |
                 +------------+
                        |
                        |
            +----------------------+
            |  Public Load Balancer |
            |    (Public Subnet)    |
            +----------------------+
                        |
                        |
                +---------------+
                |  Backend Set  |
                +---------------+
                        |
                        |
        +----------------------------------+
        |     Application Servers          |
        |    (App Subnet - Private)        |
        +----------------------------------+
                        |
                        |
        +----------------------------------+
        |       Database Servers           |
        |     (DB Subnet - Private)        |
        +----------------------------------+
```


## OCI Components Used

| Component | Purpose |
|------------|---------|
| VCN | Provides isolated network |
| Public Subnet | Hosts Load Balancer |
| Private App Subnet | Hosts Application Servers |
| Private DB Subnet | Hosts Database Servers |
| Load Balancer | Distributes incoming traffic |
| NSG / Security Lists | Controls network access |
| Route Tables | Controls traffic routing |
| Internet Gateway | Allows internet access |
| WAF (Optional) | Protects against web attacks |

---

## Traffic Flow

### Step 1: User Access

User accesses the application using:

https://myapplication.com

The DNS record resolves to the Public IP of the OCI Load Balancer.

---

### Step 2: Request Reaches Load Balancer

The request reaches the Public Load Balancer.

The Load Balancer:

- Listens on Port 80 or 443
- Terminates SSL (optional)
- Performs health checks
- Routes traffic to healthy backend servers

---

### Step 3: Listener Receives Request

A Listener is configured on the Load Balancer.

Example:

- Protocol: HTTP/HTTPS
- Port: 80 or 443

The Listener accepts incoming requests and forwards them to the configured Backend Set.

---

### Step 4: Backend Set Processing

Backend Set contains one or more Application Servers.

Example:

Backend Set
├── App Server 1
├── App Server 2
└── App Server 3

The Load Balancer selects a healthy backend server using policies such as:

- Round Robin
- Least Connections
- IP Hash

---

### Step 5: Request Sent to Application Server

The selected Application Server processes:

- Business Logic
- API Requests
- Authentication
- Application Processing

The Application Servers reside in a Private Subnet and are not directly accessible from the Internet.

---

### Step 6: Application Connects to Database

Application Servers communicate with Database Servers located in a separate Private DB Subnet.

Only required ports are opened.

Example:

- MySQL : 3306
- Oracle DB : 1521
- PostgreSQL : 5432

---

### Step 7: Response Returned

Database returns data to the Application Server.

Application Server processes the response and sends it back through the Load Balancer to the User.

---

## Where WAF is Placed?

WAF (Web Application Firewall) is deployed in front of the Public Load Balancer.

Traffic Flow:

Internet
   |
   |
OCI WAF
   |
   |
Public Load Balancer
   |
Backend Set
   |
Application Servers
   |
Database Servers

---

## Purpose of WAF

WAF protects web applications from common attacks:

- SQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- DDoS Mitigation
- Malicious Bots
- OWASP Top 10 Threats

WAF filters malicious requests before they reach the Load Balancer or Application Servers.

---

## Security Design

### Load Balancer NSG

Allow:

- TCP 80
- TCP 443

Source:

0.0.0.0/0

---

### App Server NSG

Allow:

- TCP 80 or 8080

Source:

Load Balancer Subnet or Load Balancer NSG

---

### Database NSG

Allow:

- TCP 1521

Source:

Application Subnet

---

## Benefits

- Improved Security
- Better Scalability
- High Availability
- Load Distribution
- Fault Isolation
- Easier Maintenance

---

## Interview Explanation

"In OCI, we implemented a Three-Tier Architecture where the Load Balancer was deployed in a public subnet and application servers were deployed in a private application subnet. Internet traffic first reached the public Load Balancer through its public IP address. The Listener accepted requests on port 80/443 and forwarded them to a Backend Set containing multiple application servers. The application servers processed business logic and communicated with database servers located in a separate private database subnet. For additional security, OCI WAF was deployed in front of the Load Balancer to protect against SQL Injection, XSS, and other web-based attacks."



## Step 1: Create Web, App and DB Subnets

Created three separate subnets for the three-tier architecture:

* `swiggy-dev-web-subnet`
* `swiggy-dev-app-subnet`
* `swiggy-dev-db-subnet`

Created a dedicated **route table** and **custom security list** for each subnet and attached them to their respective subnets.

* `swiggy-dev-web-rt` → `swiggy-dev-web-sl`
* `swiggy-dev-app-rt` → `swiggy-dev-app-sl`
* `swiggy-dev-db-rt` → `swiggy-dev-db-sl`

The default security list was not used. Custom security lists were created for each tier to implement tier-specific network access controls.


<img width="1917" height="735" alt="image" src="https://github.com/user-attachments/assets/728b6625-72e6-4465-bce9-477c2a92c030" />

<img width="1917" height="629" alt="image" src="https://github.com/user-attachments/assets/850f413e-c9bb-498f-ba99-e7f85c4c7415" />

<img width="1917" height="723" alt="image" src="https://github.com/user-attachments/assets/0b568e0b-d312-498c-b1b5-df6f8d724af1" />

create instance in swiggy-compute-and-storage-compartment

<img width="1917" height="701" alt="image" src="https://github.com/user-attachments/assets/8236cf33-98cb-4083-be01-10ed3664630e" />

## Step 2: Create Public Load Balancer

Created a public load balancer in the `swiggy-dev-web-subnet` to distribute incoming client traffic across the web tier instances.

### Configuration Details

* **Load Balancer Name:** `swiggy-dev-lb`
* **Type:** Public Load Balancer
* **Compartment:** `swiggy-dev-network`
* **Subnet:** `swiggy-dev-web-subnet`
* **Listener Protocol:** HTTP
* **Listener Port:** 80
* **Backend Set:** `swiggy-dev-web-bs`
* **Health Check Protocol:** HTTP
* **Health Check Port:** 80
* **Health Check URL Path:** `/`

The load balancer listener receives incoming requests on port `80` and forwards them to the backend web servers configured in the backend set. Health checks are enabled to continuously monitor backend availability and route traffic only to healthy instances.


<img width="1917" height="747" alt="image" src="https://github.com/user-attachments/assets/798ee849-44d3-4b92-9a9c-6ada9c8476fb" />


