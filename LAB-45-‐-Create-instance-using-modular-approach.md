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



