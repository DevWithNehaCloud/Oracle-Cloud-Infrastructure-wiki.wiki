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


create jump server and connect private instance

<img width="1407" height="385" alt="image" src="https://github.com/user-attachments/assets/db1f61c6-6eb7-4ebd-9712-00829c43dc40" />



<img width="1916" height="720" alt="image" src="https://github.com/user-attachments/assets/819ff21b-0f80-434f-95a3-ef5edeff46aa" />

<img width="1900" height="581" alt="image" src="https://github.com/user-attachments/assets/abf9b603-16a1-437b-89dd-e34dda5030d0" />

<img width="1917" height="667" alt="image" src="https://github.com/user-attachments/assets/648769e6-3d64-49d8-bac8-d5cae7b1aad6" />

service gateway has been created now in spoke vcn

<img width="1636" height="527" alt="image" src="https://github.com/user-attachments/assets/1fe0fef2-8957-4574-9d56-9f38065e1788" />

now adding service gateway in spoke-dev-route-table

<img width="1917" height="682" alt="image" src="https://github.com/user-attachments/assets/248835bb-e882-4de7-b6f4-db2bde6314ac" />

<img width="1640" height="680" alt="image" src="https://github.com/user-attachments/assets/bdc5db2d-e0ee-4427-9280-7b261a683bd2" />

create the dynamic group and added private instance OCID


<img width="1065" height="791" alt="image" src="https://github.com/user-attachments/assets/14464646-a25b-41d4-8e55-e9b2da0088f5" />

<img width="1010" height="767" alt="image" src="https://github.com/user-attachments/assets/ce664f84-db30-4a0f-bccb-78ece943ccef" />

<img width="1012" height="746" alt="image" src="https://github.com/user-attachments/assets/96810d7e-3d52-4258-815b-e66efb4c6ddc" />

dynamic group has been created now

<img width="1010" height="716" alt="image" src="https://github.com/user-attachments/assets/c45c6054-b810-4770-aac5-fbf289cd920f" />


now Create a policy that grants Object Storage access to the Dynamic Group.

give the compartment name where your bucket is

## Policy Statement

```text
Allow dynamic-group DG-ObjectStorage-Test to read objects in compartment <Compartment-Name>
```

This policy allows instances in the Dynamic Group to read Object Storage objects.


<img width="1921" height="642" alt="image" src="https://github.com/user-attachments/assets/1a1e20c1-c74f-47c9-bf7c-48a915763e2c" />


install oci cli without nat gateway

~~~
cat /etc/os-release
~~~

~~~
sudo dnf -y install oraclelinux-developer-release-el9
~~~

~~~
sudo dnf install -y python39-oci-cli
~~~

~~~
oci --version
~~~

~~~
oci os ns get --auth instance_principal
~~~

~~~
oci os object list --auth instance_principal --bucket-name demo-service-gw-bucket --namespace-name idmubuehmgd8

~~~

<img width="1827" height="390" alt="image" src="https://github.com/user-attachments/assets/22f39385-ed51-421a-90d8-7aea98420240" />

now download the file

~~~
oci os object get \
--auth instance_principal \
--bucket-name demo-service-gw-bucket \
--namespace-name idmubuehmgd8 \
--name sample.txt \
--file sample.txt
~~~

<img width="862" height="166" alt="image" src="https://github.com/user-attachments/assets/36acec09-fe4b-40fa-ba76-4ac88bdbb8ef" />

~~~
cat sample.txt
~~~

<img width="1431" height="55" alt="image" src="https://github.com/user-attachments/assets/f2d90716-b323-4677-91c6-6751a93d21c4" />



# Service Gateway – Practical Implementation & Testing

## Objective

To verify that a **Private Instance can access Oracle Object Storage through a Service Gateway without requiring Internet access or a NAT Gateway.**

## Implementation Steps

### 1. Created a Private Instance

- Created a Compute Instance in the **Private Subnet of the Spoke VCN**.

### 2. Connected to the Private Instance

- Connected to the Private Instance through the **Jump Server**.

### 3. Created a Service Gateway

- Created a **Service Gateway in the Spoke VCN**.
- Configured the required route to allow traffic to Oracle Services through the Service Gateway.

### 4. Created a Dynamic Group

- Created a **Dynamic Group**.
- Added the Private Instance to the Dynamic Group using its **Instance OCID** as the matching rule.

### 5. Created an IAM Policy

- Created an **IAM Policy** to allow the Dynamic Group to access **Object Storage**.

### 6. Installed OCI CLI

- Installed **OCI CLI** on the Private Instance **without using a NAT Gateway**.

### 7. Verified Instance Principal Authentication

- Used **Instance Principal authentication** to verify access to OCI services.

    oci os ns get --auth instance_principal

- Successfully retrieved the Object Storage namespace.

### 8. Accessed the Object Storage Bucket

- Accessed the Object Storage bucket from the Private Instance using **Instance Principal authentication**.
- Verified that `sample.txt` was available in the bucket.

    oci os object list \
    --auth instance_principal \
    --bucket-name demo-service-gw-bucket \
    --namespace-name <NAMESPACE>

### 9. Accessed `sample.txt`

- Downloaded `sample.txt` from the Object Storage bucket to the Private Instance.

    oci os object get \
    --auth instance_principal \
    --bucket-name demo-service-gw-bucket \
    --namespace-name <NAMESPACE> \
    --name sample.txt \
    --file sample.txt

- Verified the downloaded file and its content:

    ls -l sample.txt
    cat sample.txt

## Result

The **Private Instance successfully accessed the Object Storage bucket and `sample.txt` through the Service Gateway** using **Instance Principal authentication, Dynamic Group, and IAM Policy**, without requiring **Internet access or a NAT Gateway**.

## Architecture

    Spoke VCN
         |
    +----------------+
    | Private        |
    | Instance       |
    +----------------+
         |
         | Instance Principal
         v
    +----------------+
    | Dynamic Group  |
    +----------------+
         |
         | IAM Policy
         v
    +----------------+
    | Object Storage |
    +----------------+
         ^
         |
    +----------------+
    | Service        |
    | Gateway        |
    +----------------+
         |
         v
    Oracle Services Network

## Key Takeaway

- **Dynamic Group + IAM Policy** provides the required **authorization** for the Private Instance to access Object Storage.
- **Instance Principal** allows the Private Instance to authenticate to OCI services without using API keys or an OCI configuration file.
- **Service Gateway** provides **private connectivity to Oracle services** from the VCN.
- The Private Instance can access **Object Storage without Internet access or a NAT Gateway**.
- The successful access of `sample.txt` from the Private Instance confirms that the complete **Dynamic Group + IAM Policy + Instance Principal + Service Gateway** setup is working successfully.


