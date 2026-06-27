# Terraform Overview

## What is Terraform?

Terraform is an open-source **Infrastructure as Code (IaC)** tool developed by HashiCorp. It allows you to define, provision, and manage cloud infrastructure using simple configuration files instead of manually creating resources through a cloud console.

With Terraform, infrastructure is described as code in **`.tf` (Terraform) files**, making deployments automated, repeatable, and version-controlled.

Instead of performing multiple manual steps in the OCI Console, you can define your infrastructure once and let Terraform create and manage it automatically.

---

## Why Use Terraform?

Terraform helps organizations:

- Automate infrastructure deployment
- Eliminate manual configuration errors
- Maintain consistency across environments
- Track infrastructure changes through version control
- Reuse infrastructure configurations
- Deploy resources faster and more efficiently

---

## Example: Traditional Method vs Terraform

### Traditional Manual Method

To create an OCI Compute Instance manually, you would:

1. Log in to the OCI Console.
2. Navigate to **Compute → Instances**.
3. Select the Compartment.
4. Enter the Instance Name.
5. Select the Availability Domain.
6. Choose the Image and Shape.
7. Select the VCN and Subnet.
8. Configure SSH Keys.
9. Click **Create Instance**.

Every time a new environment is required, these steps must be repeated manually.

### Terraform Method

Instead, define the infrastructure in a Terraform configuration file:

```hcl
resource "oci_core_instance" "web_server" {
  display_name = "web-server"

  shape = "VM.Standard.E4.Flex"

  create_vnic_details {
    subnet_id = var.subnet_id
  }
}
```

Then execute:

```bash
terraform init
terraform plan
terraform apply
```

Terraform automatically provisions the infrastructure defined in the configuration file.

---

# Infrastructure as Code (IaC)

Infrastructure as Code (IaC) is the practice of managing and provisioning infrastructure through code rather than manual processes.

### Benefits of IaC

- Consistency
- Automation
- Version Control
- Faster Deployments
- Reduced Human Error
- Easy Rollback and Recovery

---

# Terraform Core Workflow

Terraform follows a simple workflow:

```text
Write Configuration
        │
        ▼
 terraform init
        │
        ▼
 terraform plan
        │
        ▼
 terraform apply
        │
        ▼
 Infrastructure Created
        │
        ▼
 terraform destroy
(Optional Resource Cleanup)
```

---

## Step 1: Write Configuration

Create Terraform configuration files (`.tf`) that define the desired infrastructure.

Example:

```hcl
resource "oci_core_instance" "app_server" {
  display_name = "app-server"
}
```

---

## Step 2: Terraform Init

Initialize the working directory and download required provider plugins.

```bash
terraform init
```

**Purpose:**

- Downloads the OCI Provider
- Initializes the Terraform working directory
- Prepares Terraform for execution

---

## Step 3: Terraform Plan

Review the changes Terraform will make before deployment.

```bash
terraform plan
```

Terraform compares:

- Current Infrastructure State
- Desired Configuration

And generates an execution plan.

---

## Step 4: Terraform Apply

Create or modify resources.

```bash
terraform apply
```

Terraform provisions the infrastructure according to the configuration.

---

## Step 5: Terraform Destroy (Optional)

Remove resources managed by Terraform.

```bash
terraform destroy
```

Useful for:

- Lab environments
- Temporary resources
- Testing deployments

---

# Terraform Architecture

```text
+-------------------+
| Terraform Config  |
|    (*.tf Files)   |
+---------+---------+
          |
          ▼
+-------------------+
| Terraform Core    |
+---------+---------+
          |
          ▼
+-------------------+
| OCI Provider      |
+---------+---------+
          |
          ▼
+-------------------+
| Oracle Cloud OCI  |
+-------------------+
```

## Components

### Terraform Configuration

Contains infrastructure definitions written in HCL (HashiCorp Configuration Language).

### Terraform Core

Processes configuration files and determines what actions need to be performed.

### OCI Provider

Acts as a bridge between Terraform and OCI APIs.

### OCI Resources

Examples include:

- Compute Instances
- VCNs
- Subnets
- Route Tables
- Security Lists
- Network Security Groups (NSGs)
- Load Balancers
- Block Volumes

---

# Terraform State File

Terraform maintains a state file named:

```text
terraform.tfstate
```

The state file keeps track of resources created by Terraform and maps them to actual cloud resources.

### State File Workflow

```text
Terraform Configuration
          │
          ▼
    terraform.tfstate
          │
          ▼
     OCI Resources
```

### Why is the State File Important?

- Tracks existing infrastructure
- Detects configuration changes
- Prevents duplicate resource creation
- Maintains resource mapping

---

When Terraform creates or manages infrastructure resources, it automatically generates a **Terraform State File (`terraform.tfstate`)**.

The state file stores information about the resources managed by Terraform, such as:

- Resource IDs
- Resource attributes
- Current infrastructure state
- Resource dependencies

Terraform uses this file to compare the **current infrastructure state** with the **desired configuration** defined in the `.tf` files and determine what changes need to be applied.

### Important Notes

- The `terraform.tfstate` file is created automatically after a successful `terraform apply`.
- Terraform updates the state file whenever infrastructure changes are made.
- A backup file named `terraform.tfstate.backup` is also maintained automatically.
- The state file is critical for Terraform operations and should not be modified manually.

> **Note:** The Terraform State File is stored in JSON format. Although it can be opened and edited manually, direct modification of the state file is not recommended, as it may create inconsistencies between Terraform and the actual infrastructure.

# Frequently Used Terraform Commands

| Command | Description |
|----------|-------------|
| `terraform init` | Initialize Terraform |
| `terraform validate` | Validate configuration syntax |
| `terraform fmt` | Format Terraform files |
| `terraform plan` | Preview infrastructure changes |
| `terraform apply` | Create or update resources |
| `terraform show` | Display Terraform state information |
| `terraform destroy` | Delete managed resources |

---

# Terraform vs Traditional Manual Method

| Feature | Terraform | Manual Console Method |
|----------|-----------|----------------------|
| Automation | ✅ Yes | ❌ No |
| Repeatability | ✅ High | ❌ Low |
| Version Control | ✅ Supported | ❌ Not Supported |
| Deployment Speed | ✅ Fast | ❌ Slower |
| Human Error | ✅ Reduced | ❌ Higher |
| Scalability | ✅ Excellent | ❌ Limited |
| Infrastructure Documentation | ✅ Built into Code | ❌ Separate Documentation Required |
| Multi-Environment Deployment | ✅ Easy | ❌ Time Consuming |
| Resource Reusability | ✅ High | ❌ Low |

---

# Common OCI Resources Managed by Terraform

Terraform can automate the creation and management of:

- Compute Instances
- Virtual Cloud Networks (VCNs)
- Public and Private Subnets
- Internet Gateways
- NAT Gateways
- Service Gateways
- Route Tables
- Security Lists
- Network Security Groups (NSGs)
- Load Balancers
- Block Volumes
- Object Storage Resources

---

# Advantages of Terraform

- Infrastructure as Code (IaC)
- Consistent Deployments
- Reusable Configurations
- Faster Provisioning
- Version Control Integration
- Reduced Operational Errors
- Easy Resource Management
- Multi-Cloud Support

---

# Conclusion

Terraform enables administrators and DevOps engineers to manage OCI infrastructure through code rather than manual console operations.

By following Infrastructure as Code (IaC) principles, Terraform provides:

- Automation
- Consistency
- Repeatability
- Scalability
- Efficient Infrastructure Management

This makes Terraform one of the most widely adopted tools for modern cloud infrastructure deployment and management.















# Steps to Create Instance through terraform and stack

## Step 1. First create instance in OCI console


<img width="1917" height="812" alt="image" src="https://github.com/user-attachments/assets/e6419d5b-0a2d-4588-9dd1-de3fb8c840cd" />

## Step 2 Create Stack

Stack Configuration

In the Stack configuration page, all settings are already configured with the default values, so no changes are required. Simply review the details and click Next.

Things to Check

Stack Name: terraform-dev-instance

Compartment: Hub_compute_and_storage_compartment

Terraform Version: 1.5.x (Latest version available for the stack)

<img width="1917" height="870" alt="image" src="https://github.com/user-attachments/assets/bffae482-ae61-45bd-93dd-73be31d5daaf" />


<img width="1917" height="748" alt="image" src="https://github.com/user-attachments/assets/1dd24530-3bde-4e7b-81a2-69662466ba5a" />

<img width="1917" height="812" alt="image" src="https://github.com/user-attachments/assets/fb3ab353-0e8c-4430-9474-4ab799eb7d3a" />

<img width="737" height="202" alt="image" src="https://github.com/user-attachments/assets/03092aeb-b1bc-41c5-b0df-c0b9bf270bf3" />


### Important Note

On the **Review** page, there is a checkbox option called **Run Apply**.

**Do not select this checkbox.** If you enable **Run Apply** and then click **Create**, OCI will immediately execute the Terraform configuration and create the instance automatically.

but as of now our objective is only to create the **Stack** and review the Terraform scripts generated by the stack. Therefore, leave the **Run Apply** checkbox unchecked and click **Create** directly.

### Download the Terraform Configuration

Now we will download the **Terraform Configuration** file in to our local computer. This file contains all the Terraform scripts generated by the stack and can be used later for review, modification, or deployment.



<img width="1917" height="557" alt="image" src="https://github.com/user-attachments/assets/7bb72a1e-2604-4c3f-b5c0-060f7a541845" />

<img width="1917" height="572" alt="image" src="https://github.com/user-attachments/assets/9fdfe2c5-8353-4350-9172-662ecb7dcdd1" />

Now open code editor within OCI

<img width="1917" height="540" alt="image" src="https://github.com/user-attachments/assets/56bb4e3c-215f-4a97-bb03-90458112b4a3" />

<img width="1917" height="780" alt="image" src="https://github.com/user-attachments/assets/016285e4-6ad9-4890-8647-b47e0f6a71b9" />

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/eab6f62b-ba77-4530-a63f-a90d450cca99" />

press ctrl+s, give the name instance.tf and click on save to save the file

<img width="656" height="566" alt="image" src="https://github.com/user-attachments/assets/b4640f5a-25d6-45b4-8e4b-8617d6667a39" />


now copy the entire content of main.tf

<img width="1917" height="977" alt="image" src="https://github.com/user-attachments/assets/b974a437-8cf4-4ffc-aeec-a1908a98509f" />

and paste it here in the code editor

<img width="1917" height="752" alt="image" src="https://github.com/user-attachments/assets/9df76d42-9835-4d2b-a497-a5ad641cbe49" />

now right click on the file name(instance.tf here) and then click on open in integrated terminal

<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/213f6c73-c8ce-4f26-9e90-d0f102a916e4" />

now in terminal type terraform init

<img width="1495" height="217" alt="image" src="https://github.com/user-attachments/assets/4e19bdab-60c6-45c0-8d0a-354b1af0200f" />

<img width="1497" height="222" alt="image" src="https://github.com/user-attachments/assets/97e04c98-8696-40f2-9d3b-15b9993a5cff" />

now in terminal type terraform plan

<img width="1552" height="250" alt="image" src="https://github.com/user-attachments/assets/a7f62d7f-0297-47b6-8d3c-57addb6d0e69" />

throwing an error here

<img width="1495" height="251" alt="image" src="https://github.com/user-attachments/assets/8af8a012-1083-4063-adc9-9435bd9d6636" />

remove this line, save the file and run again terraform plan

<img width="1552" height="352" alt="image" src="https://github.com/user-attachments/assets/e985352e-ba91-4753-a8b1-58327292fced" />

again throwing an error

<img width="1512" height="222" alt="image" src="https://github.com/user-attachments/assets/67b28810-72ed-4919-9167-587b91f96fe5" />

add this provider block

<img width="1557" height="397" alt="image" src="https://github.com/user-attachments/assets/798d53fb-fb42-427f-ac9a-c6e7ea2283ca" />

you can take the provider details from here and download the private key

After downloading the private key (.pem) file, copy its entire contents and create a new file named **privkey.pem** in your code editor. Paste the copied private key content into this file and save it.

Next, update the **provider block** in your Terraform configuration and specify the path to this `privkey.pem` file. This enables Terraform to use the private key for authentication when connecting to OCI.


<img width="1602" height="537" alt="image" src="https://github.com/user-attachments/assets/00281516-c4e5-4d87-871c-366e9c48886d" />

<img width="1537" height="732" alt="image" src="https://github.com/user-attachments/assets/90cee6e6-a46c-4ead-83b1-e9b11fad8886" />

<img width="1532" height="752" alt="image" src="https://github.com/user-attachments/assets/5a610da7-1cc7-4760-a0a0-5230414c9519" />



Once again, the terraform plan command is hanging during execution

Now add this line

<img width="1532" height="402" alt="image" src="https://github.com/user-attachments/assets/6fab8b53-8d18-4aad-85d1-feabd1e60b19" />


Terraform plan was hanging because the OCI Cloud Shell environment was defaulting to Instance Principal authentication. The OCI Provider ignored the API key credentials specified in the provider block. Explicitly setting auth = "APIKey" in the OCI provider configuration resolved the issue and Terraform was able to generate the execution plan successfully.

After adding this line, the terraform plan command executed successfully without any errors.

Now run the command terraform apply

type yes

Now check in console instance has been created successfully

<img width="1596" height="552" alt="image" src="https://github.com/user-attachments/assets/df11c798-2244-4dc9-9282-f8a62aadf65d" />


<img width="1557" height="250" alt="image" src="https://github.com/user-attachments/assets/ca5eb71f-3451-4c49-a04f-92ba445e6938" />

# Now I am creating another terraform-database-server in private subnet only with private IP using terraform script. this time i will not take help of OCI console, I already have a script I will only modify it and create an instance

<img width="1595" height="637" alt="image" src="https://github.com/user-attachments/assets/53956fe5-3e4e-454b-bc25-a3b4c302bf8b" />

<img width="1530" height="590" alt="image" src="https://github.com/user-attachments/assets/21aae05e-bc98-4f44-87dc-b8907f9f4f5b" />

<img width="792" height="211" alt="image" src="https://github.com/user-attachments/assets/a6177de4-458d-4840-8685-f6312d89db7a" />

throwing an error

<img width="1484" height="219" alt="image" src="https://github.com/user-attachments/assets/a171b741-ecab-456c-adbe-462c692a1d69" />

delete the provider block because in the same directory int should be only once and give the unique instance name here(this name is not the name that will be visible in console) and save the file again

Terraform treats all `.tf` files within the same directory as a single configuration. Therefore, the default OCI provider configuration should be defined only once. Defining multiple default `provider "oci"` blocks in the same Terraform configuration will result in a **Duplicate Provider Configuration** error.

<img width="1552" height="637" alt="image" src="https://github.com/user-attachments/assets/3f2e1cb6-4a18-4829-8f54-641f56a4a93b" />

now it has been initialized successfully

<img width="1550" height="247" alt="image" src="https://github.com/user-attachments/assets/a375b445-c789-4b69-95b2-199f8402b62c" />

<img width="1487" height="223" alt="image" src="https://github.com/user-attachments/assets/23f7c1e8-346e-4788-b744-e18179d087c0" />

Now run terraform plan

<img width="1497" height="142" alt="image" src="https://github.com/user-attachments/assets/a6a4f8dc-6444-4747-8bf4-abef8ac9666e" />

ran successfully

Now run terraform apply

<img width="1415" height="336" alt="image" src="https://github.com/user-attachments/assets/2c96ccdb-a801-4456-b3c0-05a26c6046dc" />

<img width="1387" height="216" alt="image" src="https://github.com/user-attachments/assets/90a84e77-960c-4427-9bda-88f3257cc05f" />

instance has been created successfully you can check in console now

<img width="1487" height="236" alt="image" src="https://github.com/user-attachments/assets/ed338eab-fbc6-403f-9085-5845c72d7e62" />

instace has been created with only private IP

<img width="1607" height="561" alt="image" src="https://github.com/user-attachments/assets/b5fff727-0ffc-466c-8aeb-6e85474cc2b2" />

To stop an OCI Compute Instance using Terraform, update the instance resource by setting the `state` attribute to `STOPPED` save the file and then run `terraform plan` and then `terraform apply`  .
~~~
  state = "STOPPED"
~~~


<img width="1157" height="377" alt="image" src="https://github.com/user-attachments/assets/fcdecdd1-2cd4-4b2e-bb5e-f62776537cd5" />

Now you can check in console that this instance that I have created just now is in stopped mode

<img width="1587" height="492" alt="image" src="https://github.com/user-attachments/assets/d70bef38-91ed-40dd-89b0-c0b67169c5a1" />

to again run the instance type
~~~
state = "RUNNING" 
~~~

save the file and then run `terraform plan` and then `terraform apply`  .

<img width="1592" height="486" alt="image" src="https://github.com/user-attachments/assets/fa1143c6-6c82-416e-a0ab-ca96d6a86323" />


## Important Considerations Before Running Terraform Destroy

Before executing the `terraform destroy` command, it is recommended to review the resources that Terraform plans to delete.

Use the following command to preview the resources that will be destroyed:

```bash
terraform plan -destroy
```

This command provides a detailed execution plan showing all resources that Terraform intends to remove.

### Why Review the Destroy Plan?

Terraform manages resources based on its current state file (`terraform.tfstate`). If multiple resources exist within the same Terraform configuration, the `terraform destroy` command will attempt to delete **all resources managed by that state**.

For example, if the current Terraform configuration contains two compute instances:

- Terraform Server
- Database Server

Running the following command:

```bash
terraform destroy
```

will destroy both instances, along with any other resources managed by the Terraform state.

Therefore, reviewing the destroy plan before execution helps prevent accidental deletion of critical resources.

---

## Destroying a Specific Resource

If only a specific resource needs to be deleted, use the `-target` option.

### Example: Destroy a Specific OCI Compute Instance

```bash
terraform destroy -target=oci_core_instance.database_server
```

In this example, only the `database_server` instance will be destroyed, while all other Terraform-managed resources will remain unchanged.

### Another Example

```bash
terraform destroy -target=oci_core_instance.terraform_server
```

This command destroys only the `terraform_server` instance.

---

## Recommended Workflow

Always follow this sequence before deleting infrastructure:

```bash
terraform plan -destroy
terraform destroy
```

This approach allows you to:

- Review the resources that will be deleted.
- Validate the destroy operation before execution.
- Avoid accidental removal of production or shared infrastructure.
- Ensure only the intended resources are affected.

<img width="1490" height="277" alt="image" src="https://github.com/user-attachments/assets/79b7b1b2-de27-4d0b-a2ec-130b1c519143" />

<img width="1493" height="372" alt="image" src="https://github.com/user-attachments/assets/945e8a32-5591-449e-ba28-347446a88894" />

<img width="1537" height="139" alt="image" src="https://github.com/user-attachments/assets/d7db9b96-9121-44a8-a151-dac40dcdf6f8" />


<img width="1549" height="212" alt="image" src="https://github.com/user-attachments/assets/dcdfec4b-720e-4d3d-abe3-59ef2d1c4d18" />

<img width="1477" height="280" alt="image" src="https://github.com/user-attachments/assets/8a46ae94-944f-4042-a988-ecc7afb65e58" />

<img width="1485" height="335" alt="image" src="https://github.com/user-attachments/assets/1d96c27a-9ad6-4095-8faf-8da106e2db41" />

<img width="1487" height="189" alt="image" src="https://github.com/user-attachments/assets/1383c6e8-c6d9-49cb-83bf-0f92091af5e9" />

instance has been terminated, now you can check in console

<img width="1592" height="327" alt="image" src="https://github.com/user-attachments/assets/1e755e93-a9e8-465a-8718-1b0ae28a9110" />

## Create Instance through Stack using GUI

### 1. Save the Instance Configuration as a Stack

In the OCI Console, begin creating a Compute Instance and provide all the required configuration details. On the Review page, click Save as Stack instead of Create. This action saves the instance configuration as an OCI Resource Manager Stack, allowing the resource to be provisioned and managed using Terraform within OCI.

<img width="1912" height="752" alt="image" src="https://github.com/user-attachments/assets/11c2a078-68e4-40b0-8dfc-2f8925fcf0eb" />

<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/80ea292e-ccae-4eab-938d-a19abadba714" />

### 2: Verify the Created Stack in Resource Manager

After clicking Save as Stack, the stack is created in OCI Resource Manager. Navigate to Developer Services → Resource Manager → Stacks and verify that the newly created stack appears in the list with an Active status.

<img width="1917" height="618" alt="image" src="https://github.com/user-attachments/assets/3befbc7d-16dd-4585-8bdc-ac902f1b24dd" />

### 3: Open the Stack and Run a Plan Job

Open the newly created stack in Resource Manager and run a Plan job. The Plan job analyzes the Terraform configuration and displays the resources that will be created, modified, or deleted without actually provisioning any resources.

<img width="1592" height="642" alt="image" src="https://github.com/user-attachments/assets/40192c24-25d9-4ff5-84aa-5a6d5130ac6e" />

<img width="1917" height="742" alt="image" src="https://github.com/user-attachments/assets/8a0361b8-da29-4c22-9bfe-297555122e14" />

### 4: Review the Plan Job Output

Once the Plan job completes successfully, navigate to the Jobs section of the stack and review the plan output. Verify the resources that Terraform intends to create and ensure the configuration is correct before proceeding with the Apply operation.

<img width="1595" height="737" alt="image" src="https://github.com/user-attachments/assets/632d7ab8-0743-4eb7-81f7-f7bbafb406c1" />

### 5: Run the Apply Job

After reviewing the Plan job output, click Apply to provision the resources defined in the Terraform configuration. The Apply job executes the Terraform code and creates the required resources in OCI.

<img width="1592" height="652" alt="image" src="https://github.com/user-attachments/assets/d2b0a58b-a231-43b3-9369-be457e75f0cf" />

<img width="1917" height="752" alt="image" src="https://github.com/user-attachments/assets/c4359163-fc66-4729-b9ee-a0e4126d8bd7" />

### 6: Review the Apply Job Output

Once the Apply job completes, navigate to the Jobs section of the stack and verify that the job status is Succeeded, confirming that the resources have been created successfully.

<img width="1592" height="767" alt="image" src="https://github.com/user-attachments/assets/96f8b6b5-9b7e-47a0-85ed-3d24caf6c8c0" />

### 7: Verify the Created Compute Instance

After the Apply job completes successfully, navigate to the OCI Console and verify that the Compute Instance has been created and is running as expected.

<img width="1592" height="557" alt="image" src="https://github.com/user-attachments/assets/94075c23-44e9-4505-b53b-318bf00aec76" />

### 8: Run the Destroy Job

To remove the resources created by the stack, open the stack in OCI Resource Manager and run a Destroy job. The Destroy job executes the Terraform configuration in reverse and deletes all resources managed by the stack.

Running a Plan job before Destroy is optional. If required, you can run a plan to review the resources that will be deleted. However, in most cases, you can directly execute the Destroy job from the stack without running a plan first.



<img width="1587" height="641" alt="image" src="https://github.com/user-attachments/assets/c1c7e83c-5b17-4a7a-b48a-1379003bed0d" />

<img width="1917" height="751" alt="image" src="https://github.com/user-attachments/assets/76eefd6c-4369-446c-abeb-b443e68b3afe" />

<img width="1582" height="717" alt="image" src="https://github.com/user-attachments/assets/c43e268c-0f24-4195-83e3-5480e44bfb7c" />

<img width="1595" height="646" alt="image" src="https://github.com/user-attachments/assets/dd532708-b93f-45c8-820b-228eb8f4a1bf" />

<img width="1917" height="750" alt="image" src="https://github.com/user-attachments/assets/0a366db7-1c54-4733-89f3-7dbc17d724de" />

### 9: Review the Destroy Job Output

Once the Destroy job completes, navigate to the Jobs section of the stack and verify that the job status is Succeeded, confirming that all resources managed by the stack have been deleted successfully.

<img width="1592" height="760" alt="image" src="https://github.com/user-attachments/assets/25a69f63-07d6-4306-87cb-3fbd8854b7d2" />

### 10: Verify Resource Deletion

After the Destroy job completes successfully, navigate to the OCI Console and verify that the Compute Instance and any other resources created by the stack have been removed successfully. This confirms that all resources managed by the stack have been deleted as expected.

<img width="1592" height="551" alt="image" src="https://github.com/user-attachments/assets/03496159-2c33-4200-bf22-7a6e0e9f5b64" />


































