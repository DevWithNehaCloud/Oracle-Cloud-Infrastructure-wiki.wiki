# OCI Compartment Architecture: Multi-Tier Hierarchical Setup using Terraform Modules

This documentation covers the design and deployment of a multi-tier compartment structure for the **Swiggy Dev Environment**. The architecture consists of a main parent environment compartment containing isolated sub-compartments for core infrastructure pillars: **Network** and **Storage**.

To maintain clean code and reusability, we transitioned to a **Direct Root-Module Parameter Approach**. While the centralized blueprint defines its input structure in `variables.tf`, the environment-specific values are now passed explicitly inside the root module blocks (`dev/compartment.tf`), eliminating the need for an extra `terraform.tfvars` file.
---

## 1. Directory Structure

The project is hosted under the `identity_service` repository. Environment layers (`dev`, `test`, `uat`, `prod`) execute independently by pulling generic source logic from the centralized `compartment_module`.

```text
identity_service/
│
├── compartment_module/          # Core Shared Module
│   ├── main.tf                 # Resource definitions
│   ├── variables.tf            # Module inputs
│   └── outputs.tf              # Module exports (Critical for dynamic mapping)
│
└── dev/                        # Dev Environment Execution Folder
    ├── compartment.tf          # Core topology (1 Parent + 2 Children)
    ├── provider.tf             # OCI Authentication Config
    └── private_key.pem         # API Private Key (Git-ignored)


2. Core Module Definitions (modules/compartment_module)
A. variables.tf
Declares the strict explicit schema required to construct any safe compartment instance on OCI.

variable "compartment_parent_id" {
  type        = string
  description = "OCI Parent Compartment OCID"
}

variable "compartment_name" {
  type        = string
  description = "Name of the compartment"
}

variable "compartment_description" {
  type        = string
  description = "Description for the compartment"
}

B. main.tf
Utilizes an explicit resource label (my_compartment). The safety lock enable_delete is configured to true to ensure agile lifecycle teardowns inside non-production tracks.

resource "oci_identity_compartment" "my_compartment" {
  compartment_id = var.compartment_parent_id
  name           = var.compartment_name
  description    = var.compartment_description
  enable_delete  = true 
}

C. outputs.tf
Captures the runtime metadata from the created OCI resource. This exported ID allows cascading dependencies dynamically into child blocks.

output "compartment_id" {
  value       = oci_identity_compartment.my_compartment.id
  description = "The OCID of the created compartment"
}

3. Environment Workspace Layout (dev/)
A. provider.tf
Handles regional scope boundaries and points directly to the workspace-enclosed API key asset.

terraform {
  required_providers {
    oci = {
      source  = "oracle/oci"
      version = "~> 5.0"
    }
  }
}

provider "oci" {
  tenancy_ocid     = "ocid1.tenancy.oc1..xxxxxx" 
  user_ocid        = "ocid1.user.oc1..xxxxxx"    
  fingerprint      = "xx:xx:xx:xx:xx:xx:xx:xx..."        
  region           = "us-ashburn-1"                      
  private_key_path = "./private_key.pem"                 
}


B. compartment.tf
Builds the dynamic chain structure. Notice how the Storage and Network blocks implicitly rely on the outputs of the Parent block, eliminating hardcoded IDs or loose external variables files.

# ==========================================================
# 1. PARENT COMPARTMENT: swiggy-dev-compartment
# ==========================================================
module "swiggy_dev_parent" {
  source = "../compartment_module"

  compartment_parent_id   = "ocid1.tenancy.oc1..xxxxxx" # Target Root ID
  compartment_name        = "swiggy-dev-compartment"
  compartment_description = "Main Parent Compartment for Dev Environment"
}

# ==========================================================
# 2. CHILD COMPARTMENT: swiggy-dev-storage-compartment
# ==========================================================
module "swiggy_dev_storage" {
  source = "../compartment_module"

  compartment_parent_id   = module.swiggy_dev_parent.compartment_id
  compartment_name        = "swiggy-dev-storage-compartment"
  compartment_description = "Child Compartment for Dev Storage Resources"
}

# ==========================================================
# 3. CHILD COMPARTMENT: swiggy-dev-network-compartment
# ==========================================================
module "swiggy_dev_network" {
  source = "../compartment_module"

  compartment_parent_id   = module.swiggy_dev_parent.compartment_id
  compartment_name        = "swiggy-dev-network-compartment"
  compartment_description = "Child Compartment for Dev Network Resources"
}


4. Execution & Validation Steps
Step 1: Initialize Workspace
Run initialization inside the target environment folder to pull specific providers and properly wire regional relative modules path links.

cd identity_service/dev/
terraform init

Add your terminal screenshot here showing successful init:
![Terraform Init Screenshot]([Insert your terraform init screenshot link or upload here])


Step 2: Dry Run Compilation Check
Run a speculative plan validation to confirm that the sequential execution paths evaluate correctly, showing exactly 3 resources ready to be deployed.

terraform plan

Add your terminal screenshot here showing the Plan summary output (3 to add):
![Terraform Plan Screenshot]([Insert your terraform plan screenshot link or upload here])

Key Architectural Benefits Realized

Implicit Dependency Graphing: Passing module.swiggy_dev_parent.compartment_id instructs Terraform's scheduler to block child creations until the core environment zone settles securely.