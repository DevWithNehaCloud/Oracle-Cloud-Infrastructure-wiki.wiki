# Terraform Troubleshooting Guide

## Issue #1: Terraform Using Instance Principal Instead of API Key Authentication

### Error Encountered

While running the Terraform plan command:

```bash
terraform plan
```

Terraform was attempting to authenticate using **Instance Principal** instead of the intended **API Key Authentication** method.

As a result, authentication-related errors were observed, and Terraform was unable to communicate successfully with OCI services.

---

### How I Identified the Issue

I enabled Terraform debug logging and reviewed the environment configuration.

During troubleshooting, I discovered that the environment was configured to use Instance Principal authentication:

```bash
OCI_AUTH=InstancePrincipal
OCI_AUTH_TYPE=instance_principal
```

Because of these settings, Terraform was ignoring the API Key credentials and attempting to authenticate using Instance Principal.

---

### Root Cause

The OCI Provider was not explicitly instructed to use API Key authentication.

Terraform automatically picked up the Instance Principal authentication settings available in the environment.

---

### Resolution

I explicitly configured the OCI Provider to use API Key authentication by adding the following line to the provider block:

```hcl
provider "oci" {
  auth = "APIKey"

  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  fingerprint      = var.fingerprint
  private_key_path = var.private_key_path
  region           = var.region
}
```

After updating the provider configuration, Terraform successfully authenticated using the configured API Key credentials.

---

### Verification

```bash
terraform plan
terraform apply
```

Both commands executed successfully, confirming that Terraform was now using API Key authentication instead of Instance Principal authentication.

---

### Key Learning

When multiple OCI authentication methods are available, explicitly defining the authentication type in the provider configuration helps avoid unexpected authentication behavior.

---




### Useful Debug Commands

Generate Terraform debug log:

```bash
TF_LOG=DEBUG terraform plan > tf-debug.log
```

View the log file:

```bash
cat tf-debug.log
```

Search for authentication-related entries:

```bash
grep -i auth tf-debug.log
```

Search for OCI provider-related messages:

```bash
grep -i oci tf-debug.log
```



# Issue #2: Invalid Target Error While Destroying a Specific Module Instance

### Error Encountered

While attempting to destroy a specific instance created through a module, I executed the following command:

```bash
terraform destroy -target="module.dev_instance_creation["dev_instance03"]"
```

Terraform returned the following error:

```text
Error: Invalid target

Index brackets must contain either a literal number or a literal string.
```

---

### How I Identified the Issue

I carefully reviewed the target address and noticed that the command contained nested double quotes.

The resource key:

```text
"dev_instance03"
```

was already enclosed in double quotes inside the square brackets, while the entire target string was also wrapped in double quotes.

This caused Terraform to incorrectly parse the target address.

---

### Root Cause

Terraform could not correctly interpret the nested double quotes used inside the target argument.

Problematic command:

```bash
terraform destroy -target="module.dev_instance_creation["dev_instance03"]"
```

The outer and inner quotation marks conflicted with each other during parsing.

---

### Resolution

I enclosed the entire target address in single quotes while keeping the resource key inside double quotes:

```bash
terraform destroy -target='module.dev_instance_creation["dev_instance03"]'
```

This allowed Terraform to correctly interpret the module path and instance key.

---

### Verification

After executing the corrected command:

```bash
terraform destroy -target='module.dev_instance_creation["dev_instance03"]'
```

Terraform successfully identified the target resource and destroyed only the specified instance.

---

### Key Learning

When a Terraform target address contains a string key inside square brackets, the key must remain in double quotes. To avoid parsing issues, wrap the entire target expression in single quotes.

**Correct Format**

```bash
terraform destroy -target='module.<module_name>["resource_key"]'
```

**Example**

```bash
terraform destroy -target='module.dev_instance_creation["dev_instance03"]'
```

This approach prevents quote conflicts and ensures Terraform correctly interprets the target resource address.


# Issue #3: Root Module Variable Not Declared in Advanced Modular Approach

### Error Encountered

While running the Terraform plan command:

```bash
terraform plan
```

Terraform returned an error similar to:

```text
Error: Reference to undeclared input variable

A variable named "dev_shape" has not been declared.
```

or

```text
Error: Reference to undeclared input variable

A variable named "dev_boot_volume_size" has not been declared.
```

---

### Environment Setup

I was using an Advanced Modular Terraform Structure:

```text
compute_service/
│
├── dev/
│   ├── instance.tf
│   └── variables.tf
│
└── instance_module/
    ├── main.tf
    └── variables.tf
```

In this setup:

- `dev` folder acts as the Root Module.
- `instance_module` acts as the Child Module.

---

### How I Identified the Issue

In the Root Module (`dev/instance.tf`), I was passing values to the module as shown below:

```hcl
module "dev_instance_creation" {

  env_shape            = var.dev_shape
  env_swiggy_finance   = var.dev_swiggy_finance
  env_boot_volume_size = var.dev_boot_volume_size

}
```

The Child Module (`instance_module/variables.tf`) already contained:

```hcl
variable "env_shape" {}
variable "env_swiggy_finance" {}
variable "env_boot_volume_size" {}
```

However, Terraform was still failing during the plan phase.

After reviewing the configuration, I realized that the Root Module variables were missing.

---

### Root Cause

I had declared the module variables inside:

```text
instance_module/variables.tf
```

but forgot to declare the corresponding Root Module variables inside:

```text
dev/variables.tf
```

Terraform was trying to read:

```hcl
var.dev_shape
var.dev_swiggy_finance
var.dev_boot_volume_size
```

but these variables did not exist in the Root Module.

As a result, Terraform could not resolve the variable references and failed during validation.

---

### Resolution

I added the missing variable declarations in the Root Module (`dev/variables.tf`):

```hcl
variable "dev_shape" {
  type = string
}

variable "dev_swiggy_finance" {
  type = string
}

variable "dev_boot_volume_size" {
  type = number
}
```

After declaring the Root Module variables, Terraform successfully passed the values to the Child Module.

---

### Verification

```bash
terraform validate
terraform plan
```

Both commands completed successfully after adding the missing variable declarations.

---

### Key Learning

In an Advanced Modular Terraform Structure, variables must be declared at both levels when required:

```text
Root Module Variable
        ↓
Module Input
        ↓
Child Module Variable
        ↓
Resource Consumption
```

Declaring a variable only inside the Child Module is not sufficient if the Root Module is referencing its own variable names (for example, `var.dev_shape` or `var.dev_boot_volume_size`).

Both the Root Module and Child Module must have the required variable definitions for successful variable mapping.