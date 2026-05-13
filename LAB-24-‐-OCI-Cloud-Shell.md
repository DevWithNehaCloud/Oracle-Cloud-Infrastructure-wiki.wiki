

## Objective
Learn how to use OCI Cloud Shell to run Linux commands and manage OCI resources directly from the browser.

---

# What is OCI Cloud Shell?

OCI Cloud Shell is a browser-based terminal provided by Oracle Cloud Infrastructure.

It allows users to:
- Run Linux commands
- Use OCI CLI commands
- Access cloud resources
- Manage OCI services without installing software locally

---

# Pre-Requisites

- OCI Account
- Logged into OCI Console
- Internet Connection

---

# Step 1: Login to OCI Console then click on developer tools and then click on Cloud Shell.

<img width="1915" height="202" alt="image" src="https://github.com/user-attachments/assets/b6f6c9e3-f062-45c6-bcc8-98fde1f43cbe" />

<img width="1917" height="477" alt="image" src="https://github.com/user-attachments/assets/53fba283-f4da-4e2d-b569-16ac6b16255a" />

Now by default as you can see you are connected with public network where you can run your basic linux commands.

<img width="1917" height="408" alt="image" src="https://github.com/user-attachments/assets/090d8774-a7e2-4e3b-a7c3-f3b19e0723e0" />

<img width="522" height="137" alt="image" src="https://github.com/user-attachments/assets/f2f1fe9b-9c35-4b57-ad8a-ac336ba9f027" />

# Step 2: Now change the Network public to Private network definition list.

<img width="1917" height="532" alt="image" src="https://github.com/user-attachments/assets/422b3cf2-ce9e-45c1-b91a-04744fbf7c2a" />

Now click on Create private network definition.

<img width="1265" height="477" alt="image" src="https://github.com/user-attachments/assets/eea46e74-a2ad-4af3-9d70-b09b9e447ffb" />

# Step 3: Now select the compartment(where you have created the VCN) and give the name of the private network definition, select use as active network and then click on create.

<img width="772" height="822" alt="image" src="https://github.com/user-attachments/assets/26fa2840-ecf5-4e66-b69b-e89edd062b4c" />

<img width="632" height="207" alt="image" src="https://github.com/user-attachments/assets/77ace349-547a-4505-8e63-8ce9563eac16" />


As you can see now private network definition is created. click on close.

<img width="1267" height="756" alt="image" src="https://github.com/user-attachments/assets/20fd24ca-7507-4ddd-88f9-b9ae5f55ae5d" />

# Step 4: Now again click on Private network definition list.

<img width="1732" height="411" alt="image" src="https://github.com/user-attachments/assets/5edfec85-b99e-40f9-b079-520bcd02fc71" />

Now click on three dots and click on Use as active network.

<img width="1262" height="730" alt="image" src="https://github.com/user-attachments/assets/687cecd6-eb5f-493e-a93f-bc92e3d7da28" />

again click on Use as active network and then click on close.

<img width="937" height="187" alt="image" src="https://github.com/user-attachments/assets/3850e835-25f0-48a6-9974-05ece3721698" />

As you can see, now we are connected with our private network that is Sandbox-PND-01

<img width="1907" height="359" alt="image" src="https://github.com/user-attachments/assets/987fdb35-b6a3-4e39-861e-41ce4fc06583" />


Now, first we create a directory and inside that directory we create a file then we download this file from OCI cloud shell to our local laptop.


<img width="482" height="22" alt="image" src="https://github.com/user-attachments/assets/db6c65cc-f3ac-43a3-85fa-19493699b37d" />









<img width="617" height="66" alt="image" src="https://github.com/user-attachments/assets/8a163682-fe9b-4bb9-85e4-9350058fe3ec" />




<img width="632" height="77" alt="image" src="https://github.com/user-attachments/assets/0250f102-45ac-47b8-9756-3d72ad732371" />




<img width="647" height="142" alt="image" src="https://github.com/user-attachments/assets/e18fe2c3-2569-4bdb-8ea2-0e3f7a5e043a" />



<img width="552" height="157" alt="image" src="https://github.com/user-attachments/assets/e5b268f4-0cdc-4286-a6d8-5b2e81217d9f" />



<img width="1920" height="512" alt="image" src="https://github.com/user-attachments/assets/66b4b917-d19d-480f-bbd3-ae7562495d11" />



<img width="756" height="291" alt="image" src="https://github.com/user-attachments/assets/8db74b72-a118-469b-a9d4-e62305cb0e8c" />


<img width="681" height="185" alt="image" src="https://github.com/user-attachments/assets/732edd06-a6ee-426c-abe9-a394104a7067" />


<img width="1197" height="232" alt="image" src="https://github.com/user-attachments/assets/3a634389-1010-4433-a444-59cb4ed43729" />


<img width="990" height="227" alt="image" src="https://github.com/user-attachments/assets/cea38f36-d4ef-4077-9f7f-b093ce3d0e4a" />


# OCI Network Types in Cloud Shell

## 1. Public Network
### Definition
A **Public Network** allows resources to communicate with the internet using public IP addresses.

### When We Use It
- Accessing websites or APIs from the internet
- SSH access to instances
- Hosting public applications

### Common Usage
Most commonly used for:
- Web servers
- Bastion servers
- Internet-facing applications

---

## 2. OCI Service Network
### Definition
An **OCI Service Network** provides private access to Oracle Cloud services without using the public internet.

### When We Use It
- Accessing Object Storage privately
- Connecting OCI services securely
- Avoiding internet traffic

### Common Usage
Used when:
- Security is important
- Traffic should stay inside OCI network

---

## 3. Private Network Definition List
### Definition
A **Private Network Definition List** is a saved configuration file that defines private networking settings and rules.

### When We Use It
- Reusing network configurations
- Automating network setup
- Exporting/importing network settings

### Common Usage
Mostly used in:
- Automation
- Infrastructure as Code
- Cloud Shell networking configurations

---

## 4. Ephemeral Private Network Setup
### Definition
An **Ephemeral Private Network** is a temporary private network created for short-term communication and automatically removed after use.

### When We Use It
- Temporary testing
- Short-lived sessions
- Secure temporary connectivity

### Common Usage
Used for:
- Temporary workloads
- Testing environments
- Session-based networking

---

# Quick Difference Table

| Network Type | Internet Access | Private Communication | Temporary/Permanent | Common Use |
|---|---|---|---|---|
| Public Network | Yes | No | Permanent | Public apps, SSH |
| OCI Service Network | No | Yes | Permanent | OCI services access |
| Private Network Definition List | No | Yes | Permanent Config | Reusable configurations |
| Ephemeral Private Network Setup | No | Yes | Temporary | Testing, short-term access |

---

# Which One is Used Most?

| Network Type | Usage Frequency |
|---|---|
| Public Network | Most Common |
| OCI Service Network | Very Common |
| Private Network Definition List | Used in automation |
| Ephemeral Private Network Setup | Less Common |













# OCI Cloud Shell vs PuTTY

## Overview

Both OCI Cloud Shell and PuTTY are used to run Linux commands, but OCI Cloud Shell provides additional cloud management and automation capabilities directly from the OCI Console.

---

# Difference Between OCI Cloud Shell and PuTTY

| OCI Cloud Shell | PuTTY |
|-----------------|--------|
| Browser-based terminal | Local SSH client |
| No installation required | Requires installation |
| OCI CLI pre-installed | OCI CLI must be installed manually |
| Directly connected with OCI Console | Manual SSH connection required |
| Accessible from anywhere | Depends on local system |
| Secure Oracle-managed environment | Depends on local machine configuration |

---

# Professional Use of OCI Cloud Shell

## 1. Quick OCI Resource Management

Cloud engineers use OCI Cloud Shell to:
- Manage compute instances
- Create and manage buckets
- Check networking resources
- Run OCI CLI commands
- Troubleshoot cloud resources

without manually connecting to servers.

---

## 2. OCI CLI Already Installed

OCI Cloud Shell already contains OCI CLI.

Example:

```bash
oci --version
```

### Benefit
No need to:
- Install OCI CLI manually
- Configure credentials locally

---

# 3. Faster Troubleshooting

Professionals use Cloud Shell for:
- Checking VCN configuration
- Verifying instance status
- Testing network connectivity
- Running scripts
- Managing cloud resources

Example:

```bash
oci compute instance list
```

---

# 4. No SSH Key Setup Required

In PuTTY:
- SSH keys must be created
- Keys must be configured manually

In OCI Cloud Shell:
- Login to OCI Console
- Open Cloud Shell
- Start working immediately

---

# 5. Automation and Scripting

Cloud Shell is commonly used for:
- Bash scripting
- OCI automation
- Terraform commands
- Kubernetes management
- DevOps operations

---

# 6. Secure Environment

OCI Cloud Shell provides:
- Oracle-managed secure environment
- Temporary cloud session
- No dependency on local machine setup

This improves operational security in enterprise environments.

---

# Real Professional Scenario

## Example

A production server becomes unavailable.

The cloud engineer:
1. Opens OCI Console
2. Launches OCI Cloud Shell
3. Runs troubleshooting commands

Example:

```bash
oci compute instance list
```

The engineer can quickly:
- Verify instance status
- Check networking
- Validate attached volumes
- Troubleshoot issues

without configuring PuTTY or SSH manually.

---

# Simple Understanding

| Tool | Main Purpose |
|------|---------------|
| PuTTY | Connect to Linux server using SSH |
| OCI Cloud Shell | Full cloud management terminal inside OCI Console |

---

# Advantages of OCI Cloud Shell

- No software installation required
- OCI CLI already available
- Browser-based access
- Fast troubleshooting
- Useful for automation
- Secure cloud-managed environment
- Ideal for DevOps and cloud administration

---

# Conclusion


# Professional Usage

## OCI Cloud Shell is Professionally Used For

- OCI administration
- Cloud automation
- Troubleshooting OCI resources
- Running OCI CLI commands
- DevOps operations
- Terraform and Kubernetes management
- Managing cloud infrastructure directly from OCI Console

---

It saves time because everything is preconfigured inside the OCI Console.

## PuTTY is Professionally Used For

- Connecting to Linux servers using SSH
- Remote server administration
- Managing on-premises servers
- Accessing virtual machines manually
- Running Linux commands on remote systems
- Troubleshooting server-level issues
- Secure remote terminal access






## 4. Summary 

"I use **OCI Cloud Shell** for **Cloud Administration** because it provides a secure, managed environment with pre-installed DevOps tools like Terraform and the OCI CLI. However, for **Instance Management** and software installation inside a VM, I prefer using **PuTTY/SSH** for direct access to the Operating System."