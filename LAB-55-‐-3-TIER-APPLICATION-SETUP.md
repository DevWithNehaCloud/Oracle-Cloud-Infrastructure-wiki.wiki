# OCI Three-Tier Architecture

## Overview

Three-Tier Architecture is a common enterprise application design pattern where the application is divided into three logical layers:

1. Web Layer (Presentation Layer)
2. Application Layer (Business Logic Layer)
3. Database Layer (Data Layer)

This architecture improves security, scalability, availability, and manageability.

---

## Architecture Diagram with WAF

                    Internet
                        |
                        |
                 +------------+
                 |    DNS     |
                 +------------+
                        |
                        |
                 +------------+
                 |  OCI WAF   |
                 +------------+
                        |
                        |
            +----------------------+
            | Public Load Balancer |
            |   (Public Subnet)    |
            +----------------------+
                        |
                        |
                +---------------+
                |  Backend Set  |
                +---------------+
                        |
                        |
        +----------------------------------+
        |      Application Servers         |
        |    (App Subnet - Private)        |
        +----------------------------------+
                        |
                        |
        +----------------------------------+
        |        Database Servers          |
        |     (DB Subnet - Private)        |
        +----------------------------------+

---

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

- The DNS record resolves to the Public IP of the OCI Load Balancer.

- OCI WAF inspects and filters malicious requests such as SQL Injection and XSS attacks.

- Valid traffic is forwarded to the Public Load Balancer.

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
~~~
Internet
   |
   |
  DNS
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
~~~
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


first login to jump server(hub-vcn, public subnet) and from there login to our private app server


<img width="602" height="47" alt="image" src="https://github.com/user-attachments/assets/74c5d3c7-fdfd-4f73-b4f2-be6ab948ecc9" />

now install apache, it will not install because NAT gateway is missing.

~~~
yum install httpd
~~~

so now create the nat gateway in the vcn where your private VM is and attach it to the custom route table of app subnet

<img width="1657" height="616" alt="image" src="https://github.com/user-attachments/assets/d8f0fcc0-e387-4433-8b99-61f9bfa94994" />

now it is successfully installed.

<img width="1200" height="470" alt="image" src="https://github.com/user-attachments/assets/2352e5a1-4e5c-40c4-8ea8-0e997471443a" />

~~~
cd /var/www/html/
~~~

~~~
pwd
~~~

~~~
vi index.html
~~~

paste the html application content and save it esc :wq!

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

<img width="1516" height="702" alt="image" src="https://github.com/user-attachments/assets/948eeaaa-b81f-409c-aea2-e9c173d3e9ac" />

<img width="1917" height="550" alt="image" src="https://github.com/user-attachments/assets/c38111da-b6b0-4c6a-bbef-172583c6052c" />

<img width="1910" height="542" alt="image" src="https://github.com/user-attachments/assets/90a32c1e-7cbb-4515-be28-384f21c81b2c" />

<img width="1436" height="537" alt="image" src="https://github.com/user-attachments/assets/39220f73-7997-40c2-89b5-bbb08a3b40dc" />

<img width="1526" height="683" alt="image" src="https://github.com/user-attachments/assets/e33a29f1-82ce-49d7-a4ac-940aa2369ff7" />

<img width="1572" height="441" alt="image" src="https://github.com/user-attachments/assets/acfe4e7f-15fc-4aa0-8d8f-cd1025a189a1" />

<img width="1402" height="502" alt="image" src="https://github.com/user-attachments/assets/bbc18ee3-dbf7-41b2-b5bb-b8129b23aac7" />

<img width="1367" height="232" alt="image" src="https://github.com/user-attachments/assets/75c41f64-1d78-4614-b3cb-949af398fc53" />

<img width="1681" height="607" alt="image" src="https://github.com/user-attachments/assets/5a23e026-2d6e-4b82-9ac8-6cc8112e65b6" />

retention period for non-prod one month and for prod three month


<img width="1821" height="477" alt="image" src="https://github.com/user-attachments/assets/128d35a5-c807-41df-8d27-16f78063ea6d" />


<img width="1510" height="640" alt="image" src="https://github.com/user-attachments/assets/52df8d55-94f2-4080-ba18-b1fd6a92afec" />

<img width="1917" height="702" alt="image" src="https://github.com/user-attachments/assets/a932b479-e0e2-4ccc-b6f1-8016b8c9f5da" />

load balancer is now created and showing the backend server health as critical

<img width="1917" height="802" alt="image" src="https://github.com/user-attachments/assets/fffee430-2369-4716-9774-3d012651241d" />

<img width="1652" height="467" alt="image" src="https://github.com/user-attachments/assets/e387c960-0444-4753-9f76-68b1e617c409" />

now when I am am opening the public ip of load balancer on browser it is giving an error mentioned below

<img width="1917" height="840" alt="image" src="https://github.com/user-attachments/assets/aa3f8bb2-f238-41ce-937a-270823f3e398" />

So now we will do troubleshooting 
## STEP-1
first we will check in that VCN(spoke-dev-vcn) internet gateway is there or not if not create it

<img width="1672" height="325" alt="image" src="https://github.com/user-attachments/assets/6ce24f1c-759e-4b95-b5bc-6c2234871891" />

now attach internet gateway to route rule of web subnet custom route table

<img width="1917" height="777" alt="image" src="https://github.com/user-attachments/assets/51054ae5-bf49-4595-91d3-61069b5dac33" />

<img width="1917" height="675" alt="image" src="https://github.com/user-attachments/assets/675cdd51-652c-48d0-ac65-64c3dbdae919" />

now IGW is attached to route rule of web subnet custom route table

<img width="1632" height="670" alt="image" src="https://github.com/user-attachments/assets/cbf94e9a-a409-4364-a404-175ab201cc6e" />

now again check the url and its still showing the same error

<img width="1657" height="737" alt="image" src="https://github.com/user-attachments/assets/6b43b505-ccb9-4a76-a8a5-b571e9bcc196" />

## STEP-2

whether my web subnet custom security list is listening ingress on port 80 or not

<img width="1625" height="672" alt="image" src="https://github.com/user-attachments/assets/393eb907-6204-486c-ab9e-683643215d9a" />

<img width="1917" height="662" alt="image" src="https://github.com/user-attachments/assets/da81978c-0b8b-4b7b-8a23-de6671fefe00" />

<img width="1631" height="677" alt="image" src="https://github.com/user-attachments/assets/80e784e3-a158-432f-9f3a-471326b41b6f" />

now again checked the url and found that its still not running but this time  error has changed,  now its showing **502 bad gateway**

<img width="1916" height="195" alt="image" src="https://github.com/user-attachments/assets/0a9301b1-f88d-405d-ad82-a2cc0d0d869e" />

## STEP -3 

till load balancer everything is fine now  so we don't need to check gateway and route table within the same VCN, traffic is reaching to the load balancer

so now we have to check the egress rule and add the app subnet CIDR on TCP port 80 of **web subnet egress rule**

<img width="1626" height="662" alt="image" src="https://github.com/user-attachments/assets/a56e997b-77c8-4fe0-9cc8-e8cc101d9d97" />

adding traffic going from web subnet to app subnet

<img width="1917" height="745" alt="image" src="https://github.com/user-attachments/assets/56cd8354-52eb-49cb-a7aa-5e0da4d09dd8" />

<img width="1606" height="427" alt="image" src="https://github.com/user-attachments/assets/22e49fdb-9173-4e5c-961b-3f888d2844cc" />


and

so now we have to check the ingress rule and add the web subnet CIDR on TCP port 80 of **app subnet ingress rule** and in egress all allowed

adding traffic coming from web subnet to app subnet

<img width="1626" height="661" alt="image" src="https://github.com/user-attachments/assets/7bcc8e19-0855-487a-8556-8d5f312d136e" />

<img width="1917" height="672" alt="image" src="https://github.com/user-attachments/assets/ca473af0-e324-4f91-8f91-e6fd390a3162" />

<img width="1659" height="602" alt="image" src="https://github.com/user-attachments/assets/fa75d74b-aa5c-4e39-983d-389a4532418d" />

<img width="1652" height="287" alt="image" src="https://github.com/user-attachments/assets/7549c7c1-0a3b-40dd-8669-8429dbc9c1d8" />

still load balancer backend server health is showing critical

checked listener and found that it is listening on port 80

<img width="1657" height="622" alt="image" src="https://github.com/user-attachments/assets/4cebd6de-4b13-44bc-bf92-5d79927b4dd6" />


showing connection failed now update the health check and in place of TCP we will give HTTP

<img width="1667" height="702" alt="image" src="https://github.com/user-attachments/assets/f7d390d1-c2fd-46e0-a7e7-79f3dee95b31" />

<img width="1532" height="692" alt="image" src="https://github.com/user-attachments/assets/35e2036e-b47d-45c6-8cdd-dcaf8b8b65f2" />

## STEP 4 -

login again to private VM and will check if server level firewall is enable or not

~~~
systemctl status firewalld
~~~

<img width="1182" height="307" alt="image" src="https://github.com/user-attachments/assets/25b21809-9559-4b08-ab77-768b2142168b" />

### Server-Level Firewall Configuration

As we can see, the **server-level firewall (`firewalld`) is enabled** on the private server.

We have two options to allow HTTP traffic on **port 80**:

1. Disable the server-level firewall.
2. Keep the firewall enabled and explicitly allow port 80.

We verified the firewall status using:

```bash
systemctl status firewalld
```

Since the firewall is enabled, it can block incoming HTTP traffic on port 80 even if the OCI Security List or NSG allows it.

For this lab, we will choose the first option and **disable the server-level firewall**:

```bash
sudo systemctl stop firewalld
sudo systemctl disable firewalld
```

After disabling the firewall, port 80 traffic will no longer be blocked at the operating-system level.

now the application is successfully hosted on application.

<img width="1917" height="967" alt="image" src="https://github.com/user-attachments/assets/174dace5-2564-40cd-97d2-8ec960b00a11" />



