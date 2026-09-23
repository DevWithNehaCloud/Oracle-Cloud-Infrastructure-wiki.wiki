# Prepare DR and Establish Inter-Region Hub Connectivity Using DRG and RPC

> **Lab Note:** For this lab, Ashburn was used as the Primary region and Hyderabad as the DR (Secondary) region because Hyderabad had already been subscribed for testing and learning purposes. In a production environment, the DR region should be selected based on business requirements, compliance, latency, disaster recovery strategy, and regulatory considerations.


## Objective

The objective of this lab is to prepare a Disaster Recovery (DR) environment in a secondary OCI region (Hyderabad), establish private connectivity between the primary region (Ashburn) and DR region using DRG and Remote Peering Connection (RPC), and validate connectivity using private IP communication.

---

## Architecture

### Primary Region (Ashburn)

| Resource | CIDR |
|----------|-------|
| Hub VCN | 10.0.0.0/24 |
| Public Subnet | 10.0.0.0/25 |
| Private Subnet | 10.0.0.128/25 |
| Bastion VM | 10.0.0.x |

### DR Region (Hyderabad)

| Resource | CIDR |
|----------|-------|
| Hub VCN | 10.0.2.0/24 |
| Public Subnet | 10.0.2.0/25 |
| Private Subnet | 10.0.2.128/25 |
| Test VM | 10.0.2.x |

---

## High Level Architecture

```text
Ashburn Region (Primary)
------------------------------------------------
Hub VCN (10.0.0.0/24)
      |
      |
     DRG
      |
      |
     RPC
================ OCI Backbone Network ================
     RPC
      |
      |
     DRG
      |
      |
Hub VCN (10.0.2.0/24)

------------------------------------------------
Hyderabad Region (DR)
```

---

# Step 1 - Subscribe to DR Region

1. Navigate to:

```text
Identity & Security
→ Regions
```

2. Subscribe to:

```text
ap-hyderabad-1
```

3. Wait until the region becomes active.

---

# Step 2 - Create DR Hub VCN

Navigate to:

```text
Networking
→ Virtual Cloud Networks
→ Create VCN
```

Provide:

| Parameter | Value |
|------------|--------|
| VCN Name | hyd-hub-vcn |
| CIDR Block | 10.0.2.0/24 |

---

# Step 3 - Create Public Subnet

Navigate to:

```text
VCN
→ Create Subnet
```

| Parameter | Value |
|------------|--------|
| Name | hyd-hub-public-subnet |
| CIDR | 10.0.2.0/25 |
| Type | Public |

---

# Step 4 - Create Private Subnet

Navigate to:

```text
VCN
→ Create Subnet
```

| Parameter | Value |
|------------|--------|
| Name | hyd-hub-private-subnet |
| CIDR | 10.0.2.128/25 |
| Type | Private |

---

# Step 5 - Create DRG in Hyderabad

Navigate to:

```text
Networking
→ Dynamic Routing Gateways
→ Create DRG
```

Example:

```text
hyd-drg
```

---

# Step 6 - Attach Hub VCN to DRG

Navigate to:

```text
DRG
→ Create Attachment
```

Select:

```text
Attachment Type : VCN
VCN : hyd-hub-vcn
```

Verify attachment status:

```text
Attached
```

---

# Step 7 - Create RPC in Hyderabad

Navigate to:

```text
DRG
→ Remote Peering Connections
→ Create RPC
```

Example:

```text
hyd-to-ash-rpc
```

Save the RPC.

---

# Step 8 - Create RPC in Ashburn

Navigate to:

```text
Ashburn Region
→ DRG
→ Remote Peering Connections
→ Create RPC
```

Example:

```text
ash-to-hyd-rpc
```

---

# Step 9 - Establish RPC Peering

Copy the Hyderabad RPC OCID.

Navigate to Ashburn RPC.

```text
Actions
→ Establish Connection
```

Provide:

| Parameter | Value |
|------------|--------|
| Region | ap-hyderabad-1 |
| Remote RPC OCID | Hyderabad RPC OCID |

Click:

```text
Establish Connection
```

---

# Step 10 - Verify RPC Status

Navigate to:

```text
DRG
→ Remote Peering Connections
```

Verify:

```text
Peer Status = PEERED
```

Expected:

```text
Ashburn RPC     → PEERED
Hyderabad RPC   → PEERED
```

---

# Step 11 - Configure Route Table (Ashburn)

Navigate to:

```text
Hub Public Subnet
→ Route Table
```

Add Rule:

| Destination | Target |
|------------|---------|
| 10.0.2.0/24 | DRG |

---

# Step 12 - Configure Route Table (Hyderabad)

Navigate to:

```text
Hub Public Subnet
→ Route Table
```

Add Rule:

| Destination | Target |
|------------|---------|
| 10.0.0.0/24 | DRG |

---

# Step 13 - Configure Security Rules (Ashburn)

Navigate to:

```text
Security List
→ Ingress Rules
```

Add:

| Source CIDR | Protocol |
|-------------|-----------|
| 10.0.2.0/24 | ICMP |

---

# Step 14 - Configure Security Rules (Hyderabad)

Navigate to:

```text
Security List
→ Ingress Rules
```

Add:

| Source CIDR | Protocol |
|-------------|-----------|
| 10.0.0.0/24 | ICMP |

---

# Step 15 - Launch Test VM in Hyderabad Hub VCN

Navigate to:

```text
Compute
→ Create Instance
```

Select:

| Parameter | Value |
|------------|--------|
| VCN | hyd-hub-vcn |
| Subnet | hyd-hub-public-subnet |
| Public IP | Yes |

Example:

```text
hyd-test-vm
```

---

# Step 16 - Connectivity Validation

Login to Ashburn Bastion Server.

Example:

```bash
ssh opc@<Ashburn-Public-IP>
```

Verify Hyderabad VM connectivity using Private IP:

```bash
ping 10.0.2.x
```

Expected Result:

```text
64 bytes from 10.0.2.x
icmp_seq=1 ttl=61 time=xx ms
```

---

# Step 17 - Security Validation

To validate security controls:

1. Remove ICMP ingress rule from Hyderabad Security List.
2. Retry ping.

Expected:

```text
100% packet loss
```

3. Re-add ICMP rule.
4. Retry ping.

Expected:

```text
Ping successful
```

This confirms Security List enforcement is working correctly.

---

# Troubleshooting Performed

### Issue

Ping failed after successful RPC peering.

### Root Cause

Test VM was deployed in Hyderabad Spoke VCN instead of Hyderabad Hub VCN.

### Resolution

Created VM in:

```text
hyd-hub-vcn
```

Configured:

```text
Route Table
Security List
DRG Route
```

Connectivity was restored successfully.

---

# Validation Checklist

- [x] Hyderabad Region Subscribed
- [x] DR Hub VCN Created
- [x] Public Subnet Created
- [x] Private Subnet Created
- [x] DRG Created
- [x] DRG Attached to VCN
- [x] RPC Created in Ashburn
- [x] RPC Created in Hyderabad
- [x] RPC Peering Established
- [x] Route Tables Configured
- [x] Security Lists Configured
- [x] Test VM Created
- [x] Private IP Connectivity Verified
- [x] Security Validation Performed

---

# Result

Successfully prepared a Disaster Recovery environment in Hyderabad region and established private inter-region connectivity between Ashburn and Hyderabad using DRG and Remote Peering Connection (RPC). Connectivity was validated using private IP communication over the OCI backbone network.

---

# Interview Questions

### What is RPC?

RPC (Remote Peering Connection) enables private communication between VCNs located in different OCI regions using Oracle's backbone network.

### Why use RPC instead of Public Internet?

RPC provides secure, private, and low-latency connectivity without exposing traffic to the public internet.

### What is the purpose of DRG?

DRG acts as a virtual router that connects VCNs to remote networks, on-premises environments, and other OCI regions.

### How did you validate inter-region connectivity?

I configured DRG route rules, established RPC peering, configured security rules, and verified communication using private IP ping between VMs in Ashburn and Hyderabad regions.

### What troubleshooting did you perform?

Initially, the test VM was deployed in the Hyderabad Spoke VCN. After identifying the issue, I deployed the VM in the Hyderabad Hub VCN, verified routing and security configurations, and successfully established connectivity.


## STEPS

## Creating the Hub VCN in the Hyderabad DR region

<img width="1917" height="735" alt="image" src="https://github.com/user-attachments/assets/e0e733ff-76dc-4409-88bd-020198cf81d1" />

### Creating a Public Subnet in the Hyderabad Hub VCN

<img width="1917" height="692" alt="image" src="https://github.com/user-attachments/assets/4cb08ccb-03e1-4d12-8eff-6b177576ab2d" />

<img width="1917" height="577" alt="image" src="https://github.com/user-attachments/assets/b31bd87f-3c0d-456d-804c-7c86ba0c454c" />

### Creating a Private Subnet in the Hyderabad Hub VCN

<img width="1297" height="597" alt="image" src="https://github.com/user-attachments/assets/2936c3d7-c077-45a1-8e50-501c63adc5e4" />

<img width="1917" height="567" alt="image" src="https://github.com/user-attachments/assets/d71ae056-5d47-42ef-8ae5-c71a75294a48" />

<img width="1917" height="707" alt="image" src="https://github.com/user-attachments/assets/f42d8b0f-7e78-4494-bfc3-4bf14e1bd7e9" />

## Creating the Spoke VCN in the Secondary (DR) Region

<img width="1915" height="710" alt="image" src="https://github.com/user-attachments/assets/27ced27f-f623-4819-9b48-5733ceb3125d" />

### Creating the Public Subnet in the DR Spoke VCN

<img width="1916" height="601" alt="image" src="https://github.com/user-attachments/assets/23d6f194-4201-43c9-87d9-ed04027d3185" />

<img width="1887" height="617" alt="image" src="https://github.com/user-attachments/assets/3b421db2-9ca4-4259-9b00-95419c5dccf5" />

### Creating the Private Subnet in the DR Spoke VCN

<img width="1557" height="607" alt="image" src="https://github.com/user-attachments/assets/20e6986c-3ab2-4975-bf7a-79c44d6418c8" />

<img width="1911" height="612" alt="image" src="https://github.com/user-attachments/assets/93f9b707-1f3c-484f-9bfd-dcba39dc84e7" />

<img width="1672" height="712" alt="image" src="https://github.com/user-attachments/assets/643a4dd2-7434-411b-8c02-d28a1beed566" />

Creating a DRG in the Secondary (DR) Region to Connect the Hub and Spoke VCNs

<img width="1672" height="537" alt="image" src="https://github.com/user-attachments/assets/7562a52a-b913-47de-8cce-238de82d934a" />

Attaching the Hub VCN to the DRG in the Secondary (DR) Region

<img width="1917" height="707" alt="image" src="https://github.com/user-attachments/assets/fbfe6d15-bf93-4410-b7cd-d06edea73e9d" />

Attaching the Spoke VCN to the DRG in the Secondary (DR) Region

<img width="1917" height="697" alt="image" src="https://github.com/user-attachments/assets/6c219887-405a-447b-8d9c-f47b015eac0f" />

<img width="1657" height="592" alt="image" src="https://github.com/user-attachments/assets/e45f42da-9b32-4ef2-9cdd-e2b05ef2671b" />

Creating RPCs in the Primary and Secondary (DR) Regions

primary region

<img width="1677" height="422" alt="image" src="https://github.com/user-attachments/assets/7802338e-f868-4ce8-80fe-e4db1c6bf8db" />

<img width="1566" height="53" alt="image" src="https://github.com/user-attachments/assets/bf2cd0d3-ef87-4cea-bb33-93f3ea4f0d4c" />

secondary region

<img width="1671" height="511" alt="image" src="https://github.com/user-attachments/assets/3710f2a4-aba6-4893-953a-ee0048e0a4be" />

Copying the RPC OCID from the Secondary (DR) Region

<img width="1662" height="557" alt="image" src="https://github.com/user-attachments/assets/36378904-98b3-4643-ab73-12913a607e40" />


Pasting the Secondary Region RPC OCID into the Primary Region RPC

<img width="1660" height="490" alt="image" src="https://github.com/user-attachments/assets/bdca1508-0fb3-4d6d-beb8-3273252ca771" />

<img width="1530" height="552" alt="image" src="https://github.com/user-attachments/assets/17464417-54db-414a-8e1c-08eb339d4929" />

<img width="1527" height="77" alt="image" src="https://github.com/user-attachments/assets/35453c44-d8ce-4a54-b08d-32316bc8a30c" />

Verifying the RPC Peer Status in Both Regions

<img width="1656" height="815" alt="image" src="https://github.com/user-attachments/assets/beea93fc-2a35-41e0-86cf-4e949849a601" />

<img width="1662" height="595" alt="image" src="https://github.com/user-attachments/assets/36ddfd14-3e46-4683-9a1c-6642cdb7e001" />


Open the Hub VCN route table in the Ashburn (Primary) region and add a route rule with the DRG as the target, using the CIDR of the Hub VCN in the DR (Secondary) region as the destination.

<img width="1917" height="702" alt="image" src="https://github.com/user-attachments/assets/0b87cd6b-c6f0-4418-b9d7-84051fac3cb6" />

Open the Hub VCN route table in the Hyderabad (Secondary/DR) region and add a route rule with the DRG as the target, using the CIDR of the Hub VCN in the Ashburn (Primary) region as the destination CIDR block.

<img width="1917" height="762" alt="image" src="https://github.com/user-attachments/assets/f44fc03c-fb7a-4851-853e-bd7949f5750a" />

Create a public VM instance in the Hub VCN in both the Primary (Ashburn) and Secondary (Hyderabad/DR) regions for connectivity testing and DR validation.

<img width="1650" height="535" alt="image" src="https://github.com/user-attachments/assets/75ef458a-bac3-4187-9496-3a476359a8bd" />

<img width="1657" height="451" alt="image" src="https://github.com/user-attachments/assets/b05ebb83-5040-4af8-8d1c-ce4a9461a57f" />



Log in to the jump server (bastion host) in the Primary (Ashburn) region.

<img width="1080" height="156" alt="image" src="https://github.com/user-attachments/assets/9d15149c-8d1a-469a-be63-4e7811b2ddba" />

Ping the private IP address of the server in the Secondary (Hyderabad/DR) region to verify connectivity between the Primary and DR regions.

The ping test is not working because ICMP traffic is not allowed in the Security Lists (or NSGs) of the VCNs in either the Primary (Ashburn) or Secondary (Hyderabad/DR) region. Configure ICMP ingress and egress rules in both regions, then retry the connectivity test.

<img width="862" height="67" alt="image" src="https://github.com/user-attachments/assets/2f2cc492-a177-44c6-b211-cc0496979c06" />



Configure ICMP security rules in the Security Lists (or NSGs) of both the Primary (Ashburn) and Secondary (Hyderabad/DR) regions to allow ping traffic between the VCNs.

<img width="1657" height="530" alt="image" src="https://github.com/user-attachments/assets/1a1a8217-7636-41c0-8105-91bc9a08d932" />

<img width="1671" height="682" alt="image" src="https://github.com/user-attachments/assets/efa68450-80cf-4c1a-9112-a569b71ee9ed" />

The ping test is now successful, confirming that connectivity between the Primary (Ashburn) and Secondary (Hyderabad/DR) regions is working correctly after configuring the ICMP security rules.

<img width="1220" height="487" alt="image" src="https://github.com/user-attachments/assets/ef9d8e89-321d-444a-a6b4-bef464a08a4f" />


