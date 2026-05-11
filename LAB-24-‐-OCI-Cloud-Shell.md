# OCI Cloud Shell Lab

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

# Step 1: Login to OCI Console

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