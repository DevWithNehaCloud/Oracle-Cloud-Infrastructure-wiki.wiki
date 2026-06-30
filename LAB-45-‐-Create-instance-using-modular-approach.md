# Infrastructure as Code (IaC) using Terraform: Multi-Environment Setup

This documentation explains the multi-environment cloud infrastructure architecture designed and deployed on Oracle Cloud Infrastructure (OCI) using a **Modular Approach** in Terraform.

We have provisioned four separate environments tailored to specific business and engineering needs:
* **Development (Dev):** For initial feature implementation and coding.
* **Testing (Test/QA):** For quality assurance and automated scripts.
* **User Acceptance Testing (UAT/Staging):** Mirroring production for final client approvals.
* **Production (Prod):** Live environment optimized for real-time application users.

---

## 📂 Project Directory Structure

To maintain clean code separation and reusability, we followed a structured directory pattern under the root folder `compute_service`. Each environment isolates its own Terraform state backend files, while leveraging a shared, reusable module for core compute resources.

Below is the directory tree of our setup:


```text
compute_service/
├── instance_module/               # Reusable Architecture Core
│   ├── main.tf                    # Core OCI compute resource configurations
│   └── variables.tf               # Input parameter definitions (OCPU, Memory, etc.)
├── dev/                           # Development Environment
│   ├── instance.tf                # Calls instance_module with Dev variables
│   ├── provider.tf                # OCI provider & authentication setup
│   ├── priv_key.pem               # Private key for SSH access
│   ├── terraform.tfstate          # Local state file for Dev
│   └── terraform.tfstate.backup
├── test/                          # Testing Environment
│   ├── instance.tf                # Calls instance_module with Test variables
│   ├── provider.tf                # OCI provider setup
│   ├── priv_key.pem               # Private key for SSH access
│   ├── terraform.tfstate          # Local state file for Test
│   └── terraform.tfstate.backup
├── uat/                           # UAT Environment
│   ├── instance.tf                # Calls instance_module with UAT variables
│   ├── provider.tf                # OCI provider setup
│   ├── priv_key.pem               # Private key for SSH access
│   ├── terraform.tfstate          # Local state file for UAT
│   └── terraform.tfstate.backup
└── prod/                          # Production Environment
    ├── instance.tf                # Calls instance_module with Prod variables
    ├── provider.tf                # OCI provider setup
    ├── priv_key.pem               # Private key for SSH access
    ├── terraform.tfstate          # Local state file for Prod
    └── terraform.tfstate.backup

📸 Directory Structure Screenshot
Add a screenshot of your VS Code file explorer pane showing this structure expanded.

(Replace this placeholder link with your actual screenshot)
<img width="822" height="310" alt="image" src="https://github.com/user-attachments/assets/f51151cd-8732-4b76-b2ef-4071e804986b" />

```


## ⚙️ Environment Configuration Strategy

We have differentiated the environments by varying their Compute Shapes (OCPU & Memory) and Boot Volume Sizes inside each environment's `instance.tf` parameters. This balance optimizes cloud expenditure for testing while guaranteeing high availability and performance in Production.

| Environment | OCPU Count | Memory (GB) | Boot Volume Size | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Dev** | 1 | 12 GB | 50 GB | Lightweight, active development & debugging. |
| **Test** | 2 | 16 GB | 50 GB | Standard QA cycles and automated unit testing. |
| **UAT** | 2 | 32 GB | 100 GB | High-capacity staging for client reviews. |
| **Prod** | 4 | 64 GB | 150 GB | Live deployment environment for production workloads. |

---

## 🚀 Step-by-Step Execution Workflow

To deploy or update any specific environment, the process requires navigating into that environment's distinct folder before running Terraform commands. This safely isolates the `terraform.tfstate` logic.

### Step 1: Initialize the Working Directory
Navigate to the desired environment folder (e.g., `cd dev`) and run initialize to fetch provider plugins and parse the shared module references.


~~~
terraform init
~~~
```

Step 2: Validate and Plan the Infrastructure
Generate an execution plan to verify what resources will be created or altered according to that environment's customized sizing parameters.

---

~~~
terraform plan
~~~

---

Step 3: Apply the Configuration
Execute the changes to provision the OCI compute instance.


~~~
terraform apply 
~~~

---

🔍 Verification & Artifacts
After successful deployment, each environment successfully maintains its unique cloud footprint tracked separately via local backend state configurations (terraform.tfstate).

📸 OCI Console Dashboards
Add screenshots from your Oracle Cloud console showcasing the active instances running under different shapes.

Dev/Test Instances View:
(Replace this placeholder link with your actual Dev/Test screenshot)

UAT/Prod Instances View:
(Replace this placeholder link with your actual UAT/Prod screenshot)




