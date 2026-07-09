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