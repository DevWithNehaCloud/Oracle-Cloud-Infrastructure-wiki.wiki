# IaaS vs PaaS vs SaaS

Cloud services are commonly divided into three models:

- **IaaS (Infrastructure as a Service)**
- **PaaS (Platform as a Service)**
- **SaaS (Software as a Service)**

The main difference is **who manages what**.

| Component | On-Premises | IaaS | PaaS | SaaS |
|------------|------------|------|------|------|
| Applications | You | You | You | Provider |
| Data | You | You | You | Provider |
| Runtime | You | You | Provider | Provider |
| Middleware | You | You | Provider | Provider |
| Operating System | You | You | Provider | Provider |
| Virtualization | You | Provider | Provider | Provider |
| Servers | You | Provider | Provider | Provider |
| Storage | You | Provider | Provider | Provider |
| Networking | You | Provider | Provider | Provider |

---

## IaaS (Infrastructure as a Service)

In IaaS, the cloud provider manages the infrastructure, while the customer manages the operating system, applications, and data.

### Examples

| Service Provider | Example |
|------------------|---------|
| Oracle Cloud Infrastructure (OCI) | Compute Instance |
| AWS | EC2 |
| Microsoft Azure | Virtual Machines |
| Google Cloud | Compute Engine |

### Responsibilities

**Provider Manages:**
- Networking
- Storage
- Servers
- Virtualization

**Customer Manages:**
- Operating System
- Middleware
- Runtime
- Applications
- Data

### Use Case

Use IaaS when you need full control over the server and operating system.

---

## PaaS (Platform as a Service)

In PaaS, the cloud provider manages both the infrastructure and platform components, allowing developers to focus only on application development.

### Examples

| Service Provider | Example |
|------------------|---------|
| OCI | Autonomous Database |
| Google Cloud | App Engine |
| Microsoft Azure | App Service |
| AWS | Elastic Beanstalk |

### Responsibilities

**Provider Manages:**
- Networking
- Storage
- Servers
- Virtualization
- Operating System
- Middleware
- Runtime

**Customer Manages:**
- Applications
- Data

### Use Case

Use PaaS when you want to focus on coding and application deployment without managing servers.

---

## SaaS (Software as a Service)

In SaaS, the provider manages everything and delivers a ready-to-use application over the internet.

### Examples

| Provider | Example |
|-----------|---------|
| Google | Gmail |
| Microsoft | Microsoft 365 |
| Salesforce | Salesforce CRM |
| Zoom | Zoom |

### Responsibilities

**Provider Manages:**
- Applications
- Data
- Runtime
- Middleware
- Operating System
- Infrastructure

**Customer Manages:**
- Application Usage Only

### Use Case

Use SaaS when you simply need to use a software application without managing any infrastructure or platform components.

---

## Quick Comparison

| Feature | IaaS | PaaS | SaaS |
|----------|------|------|------|
| Control Level | High | Medium | Low |
| Server Management | Customer | Provider | Provider |
| Application Management | Customer | Customer | Provider |
| Maintenance Effort | High | Medium | Low |
| Best For | System Admins | Developers | End Users |

---

## Easy Memory Trick

### IaaS
**Rent the Infrastructure**
- Example: OCI Compute, AWS EC2

### PaaS
**Rent the Platform**
- Example: OCI Autonomous Database, Azure App Service

### SaaS
**Use the Software**
- Example: Gmail, Microsoft 365, Zoom

> **IaaS = Infrastructure**
>
> **PaaS = Platform**
>
> **SaaS = Software**