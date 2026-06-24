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