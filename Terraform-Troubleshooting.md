# Terraform Working Directory Behavior and Troubleshooting

## Important Terraform Behavior

Terraform does **not** run a specific `.tf` file.

Instead, Terraform reads and combines **all `.tf` files present in the current working directory** and treats them as a single configuration.

### Example

Suppose the current directory contains:

```text
instance.tf
instance2.tf
network.tf
security.tf
```

When you run:

```bash
terraform plan
```

or

```bash
terraform apply
```

Terraform will read **all four files** and process every resource defined in them.

Terraform does **not** execute only the file you are currently editing.

---

## Example Scenario

### instance.tf

```hcl
resource "oci_core_instance" "server1" {
  ...
}
```

### instance2.tf

```hcl
resource "oci_core_instance" "server2" {
  ...
}
```

### network.tf

```hcl
resource "oci_core_vcn" "vcn1" {
  ...
}
```

When you run:

```bash
terraform plan
```

Terraform evaluates all resources together:

- server1
- server2
- vcn1

Even if you were only making changes in `instance2.tf`.

---

## Why Did Terraform Show "4 to Add"?

The directory contained two instance resources:

### instance.tf

```hcl
resource "oci_core_instance" "generated_oci_core_instance" {
  ...
}
```

### instance2.tf

```hcl
resource "oci_core_instance" "server" {
  count = 3
  ...
}
```

Terraform calculated:

```text
generated_oci_core_instance = 1 instance

server[count=3] = 3 instances

Total = 4 instances
```

Therefore the plan displayed:

```text
Plan: 4 to add, 0 to change, 0 to destroy.
```

---

## How to Work with a Separate Terraform Configuration

If you want Terraform to process only a specific configuration:

### Option 1: Create a Separate Directory

```bash
mkdir ThreeInstanceTest
cd ThreeInstanceTest
```

Copy only the required Terraform files into that directory.

Example:

```bash
cp ~/instance2.tf .
```

Then run:

```bash
terraform init
terraform plan
terraform apply
```

Terraform will process only the files present in that directory.

---

### Option 2: Rename Unused Files

Terraform only reads files with the `.tf` extension.

Example:

```bash
mv instance.tf instance.tf.bak
```

Now Terraform will ignore `instance.tf`.

---

## Provider Configuration in a New Directory

When creating a new Terraform project directory, the OCI provider configuration must also be present.

Example:

```hcl
provider "oci" {
  auth             ="APIKey"
  tenancy_ocid     = "<TENANCY_OCID>"
  user_ocid        = "<USER_OCID>"
  private_key_path = "/home/ngsoftlook/privkey.pem"
  fingerprint      = "<FINGERPRINT>"
  region           = "us-ashburn-1"
}
```

If the provider block is missing, Terraform may fail with errors such as:

```text
Error: can not create client, bad configuration:
did not find a proper configuration for key id
```

---

## Key Learnings

- Terraform processes all `.tf` files in the current directory.
- Terraform does not execute a single `.tf` file independently.
- Resources from multiple `.tf` files are combined into one configuration.
- A new working directory requires its own provider configuration.
- Files that do not have the `.tf` extension are ignored by Terraform.
- Using `count` allows multiple resources to be created from a single resource block.
- Always review the output of `terraform plan` before running `terraform apply`.


If want to create 3 instance at once then add these lines in the code

<img width="626" height="157" alt="image" src="https://github.com/user-attachments/assets/ac33abfe-41b4-4f33-a719-a26dd2499ef5" />

save the file and then again run terraform plan and terraform apply.

<img width="1583" height="252" alt="image" src="https://github.com/user-attachments/assets/9ea73eda-791b-4334-8ece-7e0eb2bd5b3c" />

### Note - in this instance case name would be - terraform-instance-1, terraform-instance-2, terraform-instance-3

If you want to change(update the name of that instances not recreate the instances)then the code would be(before the resource block)

<img width="562" height="331" alt="image" src="https://github.com/user-attachments/assets/e3348471-050b-432c-a46d-5571116b28b4" />

<img width="1605" height="269" alt="image" src="https://github.com/user-attachments/assets/78da32bb-d68e-49a2-b269-6b723a70e6b1" />

If you want to recreate these 3 servers (in new .tf file copy entire content) and change these lines in the code

<img width="592" height="196" alt="image" src="https://github.com/user-attachments/assets/a2679549-d000-4750-afba-c9f4d0c00bc0" />

<img width="742" height="137" alt="image" src="https://github.com/user-attachments/assets/00887f50-92d0-4205-9ea2-4b9216aee773" />

<img width="1452" height="177" alt="image" src="https://github.com/user-attachments/assets/5f718297-f933-4ba4-84b7-6038e520c789" />

---------------------------------------------------------------------------------------------------------------------------------------------------------

## Provider Configuration Best Practice in Terraform

Provider configuration should always be defined in the **Root Module**, not inside child modules.

### Recommended Structure

```text
dev/
├── provider.tf
├── instance.tf
├── variables.tf
└── outputs.tf

instance_module/
├── main.tf
├── variables.tf
└── outputs.tf
```

In the above example:

* `dev` is the Root Module.
* `instance_module` is a Child Module.
* The OCI provider configuration must be placed in the Root Module (`dev/provider.tf`).

### Example

```hcl
provider "oci" {
  auth             = "APIKey"
  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  private_key_path = var.private_key_path
  fingerprint      = var.fingerprint
  region           = var.region
}
```

### Why?

When Terraform runs from a directory, it expects provider configurations to be available in the Root Module. Child modules inherit the provider configuration from the Root Module.

If the provider configuration is defined only inside a child module, Terraform may fail with errors such as:

```text
## Provider "registry.terraform.io/hashicorp/oci" requires explicit configuration.
```

### Key Takeaway

The provider configuration does **not** need to be in the same file as the resource definition. However, it should be present in the **Root Module from which Terraform commands are executed**.

## Benefits of Keeping `provider.tf` in Each Environment

### Environment Independence

Each environment can have its own:

* OCI region
* OCI user
* API key
* Authentication configuration

without affecting other environments.

---

### Easier Troubleshooting

Provider-related issues can be isolated to a specific environment.

For example:

```text id="1zc3aq"
dev/provider.tf
test/provider.tf
uat/provider.tf
prod/provider.tf
```

If a configuration issue occurs in Dev, it can be fixed without impacting Test, UAT, or Production.

---

### Better Reusability

The same module can be reused by multiple environments without modification.

```hcl id="hcd3xk"
module "instance" {
  source = "../instance_module"
}
```

The module remains generic and reusable because provider details are managed by the calling environment.

---

### Alignment with Terraform Best Practices

Terraform recommends keeping provider configurations in the root module and keeping child modules provider-agnostic whenever possible.

This makes the infrastructure code easier to maintain and reuse across multiple environments.

---

## Lesson Learned

During implementation, provider-related issues were encountered when `provider.tf` existed only inside the `instance_module` directory.

The issue was resolved by moving the provider configuration to each environment directory (`dev`, `test`, `uat`, and `prod`) and allowing the environments to call the shared module.

This resulted in:

* Cleaner architecture
* Better environment isolation
* Easier troubleshooting
* Improved module reusability
* Compliance with Terraform best practices

---

## Conclusion

Although it may seem convenient to keep `provider.tf` inside the shared module, Terraform works more effectively when provider configurations are defined in the root module (environment directory) and modules are used only for reusable resource definitions.

By moving `provider.tf` into each environment directory, the infrastructure becomes easier to manage, troubleshoot, and scale while maintaining a clean separation between environment-specific configuration and reusable Terraform code.




# Understanding the Advanced Modular Approach: Root vs. Child Variables

In our advanced modular approach, we added `variables.tf` and `terraform.tfvars` inside our `dev` folder. Now, we have a `variables.tf` file in **two** different places. 

Here is the simplest explanation of the difference between them:

---

### 📦 1. Child Module Variables (`instance_module/variables.tf`)
Think of this file as a **"Requirement List"** or an empty box.
* **What it does:** It tells Terraform *what* inputs the module needs to create an instance (for example: Name, Memory, CPU).
* **Important Point:** It contains **NO hardcoded values**. It only defines the structure. It waits for the values to come from the outside.

### 🏢 2. Root Module Variables (`compute_service/dev/variables.tf`)
Think of this file as a **"Bridge"** or a connector.
* **What it does:** It sits in the `dev` folder and connects your actual environment values to the Child Module.
* **How it works:** It takes the real data from your `terraform.tfvars` file and passes it down into the module block.

---

### 🔄 The Data Flow (How values move)

To make it fully clear, look at how a value like memory size flows through your files:

1. **`terraform.tfvars` (The Actual Answer):**
   ```hcl
   dev_memory = "12"


1.dev/variables.tf (The Bridge):

variable "dev_memory" { type = string }

2. dev/instance.tf (The Connection):

module "dev_instance_creation" {
  source            = "/home/ngsoftlook/compute_service/instance_module"
  env_memory_in_gbs = var.dev_memory  # Passing the value to the module
}

3. instance_module/variables.tf (The Receiver):

variable "env_memory_in_gbs" { type = string }


🎯 Key Takeaway
Inside the Module (instance_module): Defines WHAT input is needed.

Inside the Environment (dev): Controls WHICH actual value goes into that input.

Thanks to this setup, if you want to change your server configuration in the future, you never need to touch the main code or the module folder. You only change the simple values inside terraform.tfvars!
