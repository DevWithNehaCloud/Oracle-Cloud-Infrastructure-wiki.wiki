# Service Gateway

## Overview

Service Gateway provides private connectivity from a VCN to Oracle services, allowing instances in private subnets to access public oracle services like Object Storage without requiring a public IP, Internet Gateway, or NAT Gateway.
With a Service Gateway, instances in a **Private Subnet** can access services such as **Object Storage** while using only private IP addresses.

The traffic remains on Oracle's private network and never traverses the Internet, which improves both security and performance. 

---

## Why Do We Need a Service Gateway?

In many organizations, application servers are deployed in a **Private Subnet** and do not have Public IP addresses.

These servers may need to:

- Store application backups in Object Storage
- Download files from Object Storage
- Access supported Oracle services securely

Without a Service Gateway, traffic would need to go through the Internet using an Internet Gateway or NAT Gateway.

A Service Gateway provides a private and secure path to Oracle services. :contentReference[oaicite:1]{index=1}

---

## Real-World Example

Consider the following scenario:

- An Application Server is deployed in a Private Subnet.
- Daily application backups need to be stored in OCI Object Storage.
- The server does not have a Public IP.

Instead of sending backup traffic through the Internet, a Service Gateway is configured.

### Traffic Flow

```text
Application Server
       |
       v
Service Gateway
       |
       v
Object Storage
```

The backup data travels entirely within Oracle's network and never passes through the public Internet. :contentReference[oaicite:2]{index=2}

---

## Key Benefits

- Private access to Oracle services
- No Public IP required
- Traffic does not traverse the Internet
- Improved security
- Commonly used with Object Storage backups
- Can be used by resources in Private Subnets

:contentReference[oaicite:3]{index=3}

---

## NAT Gateway vs Service Gateway

| NAT Gateway | Service Gateway |
|------------|----------------|
| Used to access the Internet | Used to access Oracle services |
| Traffic goes outside OCI | Traffic stays within OCI |
| Used for software updates, package downloads | Used for Object Storage and other supported OCI services |
| Route Destination: 0.0.0.0/0 | Route Destination: All <Region> Services in Oracle Services Network |

:contentReference[oaicite:4]{index=4}

---

## Example Architecture

```text
                    OCI REGION

        +--------------------------+
        |      Object Storage      |
        +------------+-------------+
                     ^
                     |
             Service Gateway
                     ^
                     |
      +----------------------------+
      |     Private Subnet         |
      |                            |
      |  Application Server        |
      |  (No Public IP)            |
      +----------------------------+

Traffic remains within Oracle Network
No Internet Exposure
```

---

## Common Use Cases

- Object Storage backups
- Log archival to Object Storage
- Secure access to Oracle services from Private Subnets
- Enterprise environments where Internet exposure must be minimized

