# NAT Gateway in OCI

## Overview

A **NAT Gateway (Network Address Translation Gateway)** allows instances in a **Private Subnet** to access the internet without assigning them a Public IP address.

It provides **outbound-only internet connectivity**, which means:

✅ Private instances can download packages, updates, patches, and access external APIs.

✅ Private instances remain inaccessible from the internet.

❌ Internet users cannot initiate connections to private instances.

This helps maintain security while still allowing internet access when required. :contentReference[oaicite:0]{index=0}

---

## Why Do We Need a NAT Gateway?

By default, an instance in a private subnet has only a private IP address and cannot directly communicate with the internet.

Common use cases:

- OS package updates (`yum update`, `dnf update`)
- Software installation
- Downloading application dependencies
- Accessing GitHub repositories
- Calling external APIs
- Security patch downloads

A NAT Gateway solves this problem without exposing the server to the internet. :contentReference[oaicite:1]{index=1}

---

## How NAT Gateway Works

When a private instance sends traffic to the internet:

1. The request reaches the NAT Gateway through a Route Table.
2. NAT Gateway replaces the instance's private IP with its own public IP.
3. The request is sent to the internet.
4. The response comes back to the NAT Gateway.
5. NAT Gateway forwards the response to the original private instance.

The internet only sees the NAT Gateway's public IP, not the private instance. :contentReference[oaicite:2]{index=2}

---

## Architecture Diagram

```text
+-------------------+
| Private Instance  |
| 10.0.1.10         |
+---------+---------+
          |
          | Route: 0.0.0.0/0
          v
+-------------------+
|   NAT Gateway     |
| Public IP Assigned|
+---------+---------+
          |
          |
          v
+-------------------+
|     Internet      |
| GitHub, Oracle,   |
| Linux Repos, APIs |
+-------------------+
```

---

## Key Features

- Outbound internet access for private instances
- No Public IP required on the instance
- Blocks inbound internet connections
- Highly available managed OCI service
- Supports TCP, UDP, and ICMP traffic
- Improves security by keeping servers private :contentReference[oaicite:3]{index=3}

---

## Route Table Configuration

To use a NAT Gateway, add the following route rule in the **Private Subnet Route Table**:

| Destination CIDR | Target Type |
|------------------|-------------|
| 0.0.0.0/0 | NAT Gateway |

This sends all internet-bound traffic through the NAT Gateway. 

---

## NAT Gateway vs Internet Gateway

| NAT Gateway | Internet Gateway |
|------------|------------------|
| Used for Private Subnets | Used for Public Subnets |
| No Public IP required on instance | Public IP required |
| Outbound traffic only | Inbound and Outbound traffic |
| More secure | Publicly accessible |

---

## Real-Time Example

Suppose an application server is running in a private subnet and needs to install Apache:

```bash
sudo dnf install httpd -y
```

The server sends the request through the NAT Gateway, downloads the package from the internet, and receives the response.

At the same time, nobody from the internet can directly SSH or access that private server.

---

## Conclusion

A NAT Gateway provides secure outbound internet access for private instances. It allows servers to download updates, software, and access external services while keeping them protected from direct internet exposure. This makes it a common and recommended solution for production environments in OCI.

---

STEPS

1. login from bastion-jump-server to swiggy private server

~~~
mkdir keys
~~~

~~~
cd keys
~~~

~~~
vi privatekey.pem
~~~
paste the private key content and check

~~~
cat privatekey.pem
~~~

~~~
chmod 600 privatekey.pem
~~~

<img width="543" height="83" alt="image" src="https://github.com/user-attachments/assets/c009bde5-2cbd-43b5-be1d-986b99057c85" />

~~~
pwd
~~~

~~~
ssh -i /home/opc/keys/privatekey.pem opc@10.0.1.30
~~~
<img width="867" height="207" alt="image" src="https://github.com/user-attachments/assets/033fda6b-ed9f-4286-8d47-256f4f614e49" />


2. After logging into the Private Instance, test the current Internet connectivity.

<img width="1011" height="82" alt="image" src="https://github.com/user-attachments/assets/ed275838-3d68-4af2-844a-c56badb5202b" />

its not working

3. checked the route table

<img width="1607" height="762" alt="image" src="https://github.com/user-attachments/assets/4ec70d6a-30ed-4c71-a72c-73e24d4df306" />


4. checked the security list

<img width="1716" height="805" alt="image" src="https://github.com/user-attachments/assets/bd994c2b-4ef7-4025-9285-5dacf8ff11a1" />


5: Create the NAT Gateway

Now that we have verified the existing connectivity, Route Table, and Security List configuration, we can proceed with creating the NAT Gateway.

Now adding NAT Gateway in OCI Console

Open the OCI Console ➔ Navigate to Networking ➔ Virtual Cloud Networks (VCN).

In your spoke VCN, click on Gateways and verify whether a NAT Gateway already exists.

If it does not exist, click Create NAT Gateway, provide a name, and create it.

<img width="1692" height="810" alt="image" src="https://github.com/user-attachments/assets/33a531b5-d1da-41fe-994d-fe0a87490ea3" />

<img width="1918" height="780" alt="image" src="https://github.com/user-attachments/assets/3296a427-946a-4b58-b9d2-708d100ba072" />

its created

<img width="1667" height="410" alt="image" src="https://github.com/user-attachments/assets/82a42210-9b95-4d74-b473-17c817878df1" />


6. Now navigate to your Private Subnet and open its associated Route Table.

Click Add Route Rules and enter the following details:

Target Type: NAT Gateway
Destination CIDR Block: 0.0.0.0/0
Target NAT Gateway: Select your NAT Gateway
Click Add Route Rules.

<img width="1918" height="862" alt="image" src="https://github.com/user-attachments/assets/202fb161-2389-44f0-b1b3-8f621882fb03" />

<img width="1918" height="767" alt="image" src="https://github.com/user-attachments/assets/9edd1a96-aa16-400e-af86-730424720e6c" />

<img width="1628" height="727" alt="image" src="https://github.com/user-attachments/assets/1bda0286-67c8-48e3-a82a-0b1de53f6994" />

7. again verify the internet connectivity

<img width="1526" height="477" alt="image" src="https://github.com/user-attachments/assets/f3859e5e-9af2-4712-a79f-4495c35f9b0a" />

It's working  now

8. Install a Package to Verify Outbound Connectivity

~~~
sudo dnf install -y telnet
~~~

<img width="1923" height="896" alt="image" src="https://github.com/user-attachments/assets/ce106329-7aad-45a9-bcec-e21e04b29657" />

installed successfully

installing nginx

~~~
sudo dnf install -y nginx
~~~

<img width="1040" height="147" alt="image" src="https://github.com/user-attachments/assets/145a7776-9689-435c-8cc0-c3741db76708" />

installed successfully



# Route Selection in OCI (Longest Prefix Match)

## How Does OCI Choose a Route?

When multiple route rules match the same destination, OCI uses the **Longest Prefix Match (LPM)** rule.

This means OCI always selects the route with the **most specific CIDR block** (the route with the largest subnet mask).

The more specific the route, the higher its priority.

---

## Example

Consider the following route rules:

| Destination CIDR | Target |
|------------------|---------|
| 0.0.0.0/0 | NAT Gateway |
| 10.0.0.0/16 | DRG |
| 10.0.1.0/24 | Service Gateway |

Now suppose traffic is destined for:

```text
10.0.1.50
```

This IP matches all three routes:

- 0.0.0.0/0
- 10.0.0.0/16
- 10.0.1.0/24

OCI chooses:

```text
10.0.1.0/24 → Service Gateway
```

because **/24 is more specific than /16 and /0**.

---

## Another Example

| Destination CIDR | Target |
|------------------|---------|
| 0.0.0.0/0 | NAT Gateway |
| 192.168.0.0/16 | DRG |
| 192.168.1.0/24 | LPG |

Traffic Destination:

```text
192.168.1.25
```

Matching Routes:

- 0.0.0.0/0
- 192.168.0.0/16
- 192.168.1.0/24

Selected Route:

```text
192.168.1.0/24 → LPG
```

because **/24 is the longest prefix and therefore has the highest priority**.

---

## Interview Question

### Q: If multiple route rules match a destination IP, how does OCI decide which route to use?

### Answer:

OCI uses the **Longest Prefix Match (LPM)** algorithm. When multiple routes match a destination IP, OCI selects the route with the most specific CIDR block (largest subnet mask). For example, if routes for `0.0.0.0/0`, `10.0.0.0/16`, and `10.0.1.0/24` all match the destination `10.0.1.50`, OCI chooses `10.0.1.0/24` because it is the most specific route.

---

## Quick Interview Tip

Remember:

```text
/32 > /28 > /24 > /16 > /8 > /0
```

The route with the **longest prefix length** wins.

This is called **Longest Prefix Match (LPM)**.