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
ls
whoami
date
```

---

# Step 4: Check OCI CLI Version

Run:

```bash
oci --version
```

This verifies that OCI CLI is already installed in Cloud Shell.

---

# Step 5: Check Current Region

Run:

```bash
oci iam region list
```

This command displays available OCI regions.

---

# Step 6: List Compartments

Run:

```bash
oci iam compartment list --all
```

Purpose:
- Displays available compartments in OCI tenancy

---

# Step 7: Create a Test File

Run:

```bash
touch testfile.txt
ls
```

Purpose:
- Creates a sample file in Cloud Shell

---

# Step 8: Check Storage Space

Run:

```bash
df -h
```

Purpose:
- Displays available storage in Cloud Shell

---

# Step 9: Create Directory

Run:

```bash
mkdir cloudshell-demo
cd cloudshell-demo
pwd
```

Purpose:
- Creates and navigates into a new directory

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