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