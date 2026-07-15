# Connecting Local Terraform Code to GitHub using OCI Code Editor

This guide explains the step-by-step process of securely pushing your local Terraform code from the OCI (Oracle Cloud Infrastructure) Console's built-in Code Editor to a GitHub repository.

---

### Step 1: Create a New Repository on GitHub
First, we need to create an empty space (Repository) on GitHub to host our project.

1. Go to your **GitHub** account and log in.
2. In the top-right corner, click the **`+` (Plus icon)** and select **New repository**.
3. Enter a **Repository name** (e.g., `oci-terraform-code`).
4. Set the visibility to **Public** 
5. **CRITICAL:** Under the "Initialize this repository with" section, **enable README**
6. Click the **Create repository** button.
7. Copy the **HTTPS URL** displayed on the screen. 
*(It will look like: `https://github.com/your-username/your-repo-name.git`)*

<img width="1917" height="871" alt="image" src="https://github.com/user-attachments/assets/df3918f2-1f7f-4321-acd7-3aeb241b3ada" />


---

### Step 2: Open OCI Code Editor & Configure Git Identity
Now, open the OCI Code Editor to set up your Git credentials. This tells Git who is making the changes.

1. Log in to your **OCI Console**.
2. Click the **Code Editor** icon in the top navigation bar to open the terminal and workspace.
3. Run the following commands in the Code Editor terminal:


### Set your Git email address
```
git config --global user.email "your-email@example.com"
```
### Set your Git profile name
```
git config --global user.name "Your Name"
```

<img width="1455" height="696" alt="image" src="https://github.com/user-attachments/assets/2053405f-8610-442c-971d-6e29883e82f8" />

### Step 3: Enable Credential Helper (To Avoid Repeated Passwords)

To prevent OCI Code Editor from asking for your credentials every single time you push or pull code, run this command to make Git remember them:
```
git config --global credential.helper store
```
Note: After running this, Git will prompt you for your username and token only once during the first push. It will then securely save them for future use.

### Step 4: Initialize Git & Stage Terraform Code

Let's initialize Git in your project directory and stage your Terraform files for the initial commit.

Navigate to your Terraform project folder in the terminal using cd your-folder-name.

Execute the following commands in sequence:

### 1. Initialize a blank local Git repository
```
git init
```
### 2. Stage all files in the current directory
```
git add .
```

### 3. Check the status (All files should now appear in green text)
```
git status
```
[Insert Screenshot of git status Output Here]

### Step 5: Commit & Link to GitHub

Now, create a snapshot of your current code version and link your local project to the GitHub remote repository.

### 1. Commit your staged changes with a descriptive message
```
git commit -m "Initial details of my terraform repo"
```

### 2. Link your local repository to GitHub
# (Replace <your-copied-github-url> with the HTTPS URL you copied in Step 1)
```
git remote add origin <your-copied-github-url>
```

[Insert Screenshot of Adding Remote Origin Here]

### Step 6: Push Code to GitHub

This is the final execution step where your local Terraform code gets securely uploaded to your GitHub repository.

### Push the local master branch code to the remote origin repository
```
git push -u origin master
```

⚠️ Authentication Note:
When you run this command, the terminal will prompt you for:

Username: Type your GitHub username.

Password: Do not enter your standard GitHub account password. GitHub requires a Personal Access Token (PAT) here. Paste your token and press Enter.

Once authenticated, your code will successfully upload!

[Insert Screenshot of Successful Git Push Terminal Output Here]


🎯 Verification on GitHub
Since we pushed directly to the main tracking branch (master), there is no need to perform any Merge actions on GitHub.

Simply refresh your GitHub repository page in your web browser.

You will now see all your Terraform structure files (main.tf, variables.tf, etc.) successfully uploaded and visible online!

[Insert Final Screenshot of Uploaded Files on GitHub Interface Here]
