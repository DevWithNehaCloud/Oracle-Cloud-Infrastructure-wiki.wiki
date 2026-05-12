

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

# Step 3: Now select the compartment and give the name of the private network definition and then click on create.

<img width="622" height="752" alt="image" src="https://github.com/user-attachments/assets/498dc330-eece-4083-8dc0-542c2eb3dd7d" />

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

<img width="607" height="210" alt="image" src="https://github.com/user-attachments/assets/54b82d64-937b-4ba7-a104-c6e189645412" />

<img width="647" height="142" alt="image" src="https://github.com/user-attachments/assets/e18fe2c3-2569-4bdb-8ea2-0e3f7a5e043a" />

<img width="552" height="157" alt="image" src="https://github.com/user-attachments/assets/e5b268f4-0cdc-4286-a6d8-5b2e81217d9f" />

<img width="1920" height="512" alt="image" src="https://github.com/user-attachments/assets/66b4b917-d19d-480f-bbd3-ae7562495d11" />

<img width="756" height="291" alt="image" src="https://github.com/user-attachments/assets/8db74b72-a118-469b-a9d4-e62305cb0e8c" />

<img width="681" height="185" alt="image" src="https://github.com/user-attachments/assets/732edd06-a6ee-426c-abe9-a394104a7067" />















































































1. Open OCI Console
2. Enter Username and Password
3. Login successfully

---

# Step 2: Open OCI Cloud Shell

1. On the top-right corner of OCI Console, click the **Cloud Shell icon (>_)**
2. Wait for the terminal to start
3. Cloud Shell environment will open in the browser

---

# Step 3: Verify Cloud Shell is Working

Run basic Linux commands:

```bash
pwd
whoami
date
```
<img width="522" height="137" alt="image" src="https://github.com/user-attachments/assets/f2f1fe9b-9c35-4b57-ad8a-ac336ba9f027" />

---

# Step 4: Check OCI CLI Version

Run:

```bash
oci --version
```

This verifies that OCI CLI is already installed in Cloud Shell.

<img width="472" height="71" alt="image" src="https://github.com/user-attachments/assets/1063a27d-3700-4509-91b6-7e0335877b94" />

---

# Step 5: Check Current Region

Run:

```bash
oci iam region list
```

This command displays available OCI regions.

<img width="1131" height="570" alt="image" src="https://github.com/user-attachments/assets/195aa188-ba35-47a3-a174-8a5e1535913d" />


---

# Step 6: List Compartments

Run:

```bash
oci iam compartment list --all
```

Purpose:
- Displays available compartments in OCI tenancy

<img width="1067" height="612" alt="image" src="https://github.com/user-attachments/assets/6820e7c9-858c-464b-b70c-b2c18da2b860" />
<img width="692" height="161" alt="image" src="https://github.com/user-attachments/assets/18b64819-0fa0-438a-8da2-821a6c0467e3" />


---

# Step 7: Create a Test File

Run:

```bash
touch testfile.txt
ls
```
<img width="622" height="82" alt="image" src="https://github.com/user-attachments/assets/cec3bc41-bfc9-4d14-b64a-e057e0672193" />


Purpose:
- Creates a sample file in Cloud Shell

---

# Step 8: Check Storage Space

Run:

```bash
df -h
```
<img width="877" height="196" alt="image" src="https://github.com/user-attachments/assets/d8cf2a6e-0b96-4b28-a8fa-0839574ec5a3" />


Purpose:
- Displays available storage in Cloud Shell

---
The free -h command is used to display system memory usage information in a human-readable format.

Purpose

It shows:

Total RAM
Used memory
Free memory
Swap memory
<img width="782" height="101" alt="image" src="https://github.com/user-attachments/assets/93400943-08d8-404c-a53a-c992ca0ef168" />


# Step 9: Create Directory

Run:

```bash
mkdir cloudshell-demo
cd cloudshell-demo
pwd
```

Purpose:
- Creates and navigates into a new directory

<img width="1095" height="97" alt="image" src="https://github.com/user-attachments/assets/e9ad69e1-6f46-44d8-8f0e-0830e72be0dc" />


---

# Step 10: Exit Cloud Shell

Run:

```bash
exit
```

Or simply close the Cloud Shell window.

---

# Common OCI Cloud Shell Commands

| Command | Purpose |
|----------|----------|
| pwd | Show current directory |
| ls | List files |
| mkdir | Create directory |
| touch | Create file |
| df -h | Check storage |
| oci --version | Check OCI CLI version |
| oci iam region list | List OCI regions |

---

# Expected Output

- Cloud Shell terminal opens successfully
- Linux commands execute properly
- OCI CLI commands return results
- Files and directories are created successfully

---

# Conclusion

In this lab, we successfully:
- Opened OCI Cloud Shell
- Executed Linux commands
- Used OCI CLI commands
- Managed files and directories inside Cloud Shell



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