# Connecting Local Terraform Code to GitHub using OCI Code Editor

This guide explains the step-by-step process of securely pushing your local Terraform code from the OCI (Oracle Cloud Infrastructure) Console's built-in Code Editor to a GitHub repository.

---

## Step 1: Create a New Repository on GitHub
First, we need to create an empty space (Repository) on GitHub to host our project.

1. Go to your **GitHub** account and log in.
2. In the top-right corner, click the **`+` (Plus icon)** and select **New repository**.
3. Enter a **Repository name** (e.g., `terraform-oci-infra`).
4. Set the visibility to **Public** or **Private** based on your preference.
5. **CRITICAL:** Under the "Initialize this repository with" section, **do not check README, .gitignore, or License**. Leave it completely blank.
6. Click the **Create repository** button.
7. Copy the **HTTPS URL** displayed on the screen. 
   *(It will look like: `https://github.com/your-username/your-repo-name.git`)*

> **[Insert Screenshot of GitHub Repository Creation Here]**

---

## Step 2: Open OCI Code Editor & Configure Git Identity
Now, open the OCI Code Editor to set up your Git credentials. This tells Git who is making the changes.

1. Log in to your **OCI Console**.
2. Click the **Code Editor** icon in the top navigation bar to open the terminal and workspace.
3. Run the following commands in the Code Editor terminal:

```bash
# Set your Git email address
git config --global user.email "your-email@example.com"

# Set your Git profile name
git config --global user.name "Your Name"