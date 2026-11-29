# OCI Lab: Dynamic Group + Vault Access Using Instance Principal

## 1. Lab Overview

### Objective

Implement secure credential management using OCI Vault, Dynamic Groups, IAM Policies, and Instance Principal Authentication.

The objective is to allow an OCI Compute Instance to securely retrieve a database password stored in OCI Vault without storing OCI user API keys or credentials on the Compute Instance.

### Real-World Use Case

In a production environment, an application running on an OCI Compute Instance needs to connect to a database.

Instead of storing database credentials in application configuration files or source code, we store them securely in OCI Vault.

The application can retrieve the credentials at runtime using Instance Principal authentication.

### Architecture Flow

```text
                    OCI TENANCY
                         |
                         |
                     OCI VAULT
                         |
                Master Encryption Key
                     (AES-256)
                         |
                         |
                    DB_PASSWORD
                      (Secret)
                         |
                         |
                     IAM POLICY
                         |
                         |
                   DYNAMIC GROUP
                    VaultAccessDG
                         |
                         |
                  COMPUTE INSTANCE
                     (test-vault)
                         |
                         |
              INSTANCE PRINCIPAL AUTH
                         |
                         |
                   OCI CLI / SDK
                         |
                         |
                 RETRIEVE VAULT SECRET
                         |
                         |
                  APPLICATION RUNTIME
                         |
                         |
                   ORACLE DATABASE
```

---

## 2. Lab Environment

| Parameter | Configuration |
|---|---|
| Cloud Provider | Oracle Cloud Infrastructure |
| Region | Ashburn (us-ashburn-1) |
| Compartment | swiggy-dev-network-compartment |
| Compute Instance | test-vault |
| Operating System | Oracle Linux Server 9.8 |
| OCI CLI Version | 3.95.1 |
| Authentication | Instance Principal |
| Vault Name | DG-Test-Vault |
| Encryption Key | DG-Test-Encryption-Key |
| Secret Name | DB_PASSWORD |
| Dynamic Group | VaultAccessDG |
| IAM Policy | VaultAccessPolicy |

**Note:** Replace actual OCIDs with the appropriate OCIDs from your OCI environment. Never publish real passwords or private keys in a public GitHub repository.

---

## 3. Step 1: Create OCI Vault

Navigate to:

Identity & Security → Key Management & Secret Management → Vault

Create a new Vault.

Configuration:

| Parameter | Value |
|---|---|
| Vault Name | DG-Test-Vault |
| Compartment | swiggy-dev-network-compartment |
| Region | Ashburn |
| Status | Active |

The Vault provides secure storage and management of encryption keys and secrets.

---

## 4. Step 2: Create Master Encryption Key

Navigate to:

Vault → Master Encryption Keys → Create Key

Configuration:

| Parameter | Value |
|---|---|
| Key Name | DG-Test-Encryption-Key |
| Protection Mode | Software |
| Algorithm | AES |
| Key Length | 256 bits |

The Master Encryption Key is used to encrypt the Secret stored in OCI Vault.

Selected Configuration:

Software Protection Mode with AES-256 encryption.

---

## 5. Step 3: Create a Secret

Navigate to:

Vault → Secrets → Create Secret

Configuration:

| Parameter | Value |
|---|---|
| Secret Name | DB_PASSWORD |
| Description | Test database password for Dynamic Group lab |
| Encryption Key | DG-Test-Encryption-Key |
| Secret Content | TestPassword@123 |
| Cross-Region Replication | Disabled |
| Automatic Rotation | Disabled |

For this lab, we used a dummy database password.

After creating the Secret, copy its Secret OCID.

```bash
SECRET_OCID=<YOUR_SECRET_OCID>
```

**Important:** The Secret OCID identifies the Secret resource. It is not the actual password.

---

## 6. Step 4: Create Dynamic Group

Navigate to:

Identity & Security → Domains → Default Domain → Dynamic Groups

Create a Dynamic Group.

Configuration:

| Parameter | Value |
|---|---|
| Name | VaultAccessDG |
| Description | Allow Compute Instances to access Vault Secret |

### Matching Rule

```text
instance.compartment.id = '<COMPARTMENT_OCID>'
```

Replace `<COMPARTMENT_OCID>` with the OCID of the compartment containing the Compute Instance.

### Purpose

This matching rule automatically includes matching Compute Instances in the specified compartment as members of the Dynamic Group.

When a new matching Compute Instance is created in the same compartment, it can automatically become a member of this Dynamic Group.

---

## 7. Step 5: Create IAM Policy

Navigate to:

Identity & Security → Policies → Create Policy

Configuration:

| Parameter | Value |
|---|---|
| Policy Name | VaultAccessPolicy |
| Description | Allow Dynamic Group to read a specific Vault Secret |

### Policy Statement

```text
Allow dynamic-group VaultAccessDG to read secret-bundles in compartment swiggy-dev-network-compartment where target.secret.id='<SECRET_OCID>'
```

Replace `<SECRET_OCID>` with the actual Secret OCID.

### Policy Explanation

- Allow: Grants permission.
- dynamic-group VaultAccessDG: Specifies the Dynamic Group.
- read secret-bundles: Allows reading Secret Bundle contents.
- compartment: Defines the compartment scope.
- target.secret.id: Restricts access to the specified Secret OCID.

### Security Principle

We followed the Principle of Least Privilege by granting access to the specific Secret instead of granting broad access to all Vault Secrets.

---

## 8. Step 6: Prepare Compute Instance

We used a Linux Compute Instance in the same compartment.

During SSH troubleshooting, the SSH connection initially failed because inbound TCP port 22 was not allowed.

We checked the Security List and allowed SSH traffic.

### SSH Ingress Rule

| Parameter | Value |
|---|---|
| Source CIDR | Authorized client public IP |
| Protocol | TCP |
| Destination Port | 22 |
| Direction | Ingress |

After allowing SSH traffic, we successfully connected to the Linux Compute Instance using PuTTY.

### Operating System Verification

Command:

```bash
cat /etc/os-release
```

Output confirmed:

```text
NAME="Oracle Linux Server"
VERSION="9.8"
ID="ol"
VERSION_ID="9.8"
PRETTY_NAME="Oracle Linux Server 9.8"
```

---

## 9. Step 7: Configure Internet Connectivity

Initially, OCI CLI installation failed because the required outbound connectivity was not available.

We checked the VCN networking configuration.

### Internet Gateway

- Created and attached an Internet Gateway to the VCN.
- Added a default route in the subnet route table.

Route Rule:

| Destination CIDR | Target |
|---|---|
| 0.0.0.0/0 | Internet Gateway |

### Egress Security Rule

For the lab connectivity test, we configured:

| Parameter | Value |
|---|---|
| Destination CIDR | 0.0.0.0/0 |
| Protocol | All Protocols |
| Direction | Egress |

After configuring the outbound rule, package installation started working.

### Networking Concept

- Ingress: Traffic entering the Compute Instance.
- Egress: Traffic leaving the Compute Instance.
- Stateful Security Rules: Return traffic for an established connection is automatically allowed.

For outbound software downloads, inbound TCP 80 and 443 rules are not required when using stateful security rules.

### Production Recommendation

Instead of allowing all protocols to all destinations, restrict outbound traffic to required destinations and ports.

For example:

- Allow TCP 443 for HTTPS package downloads.
- Allow TCP 80 only when HTTP access is required.
- Restrict unnecessary outbound traffic.

---

## 10. Step 8: Install OCI CLI

We used Oracle Linux Server 9.8.

### Enable Developer Repository

```bash
sudo dnf -y install oraclelinux-developer-release-el9
```

### Install OCI CLI

```bash
sudo dnf install -y python39-oci-cli
```

### Verify Installation

```bash
oci --version
```

Output:

```text
3.95.1
```

OCI CLI was successfully installed.

---

## 11. Step 9: Verify Instance Principal Authentication

We used Instance Principal authentication instead of configuring OCI user API keys.

Command:

```bash
oci os ns get --auth instance_principal
```

Successful output:

```json
{
  "data": "YOUR_OBJECT_STORAGE_NAMESPACE"
}
```

### What Does This Confirm?

- OCI CLI is working.
- The Compute Instance can authenticate using its instance identity.
- Instance Principal authentication is successful.
- OCI APIs can be accessed using the instance identity.

No OCI user API private key was configured on the Compute Instance.

---

## 12. Step 10: Retrieve Secret from OCI Vault

We used the Secret OCID copied during Secret creation.

Command:

```bash
oci secrets secret-bundle get \
  --secret-id '<SECRET_OCID>' \
  --stage CURRENT \
  --auth instance_principal
```

### Successful Output

The command returned the Secret Bundle details.

Important fields:

| Field | Meaning |
|---|---|
| secret-id | Identifies the Secret |
| content | Base64-encoded Secret content |
| content_type | BASE64 |
| stages | CURRENT and LATEST |
| version-number | Secret version number |
| time-of-deletion | Null when deletion is not scheduled |

We successfully retrieved the Secret Bundle from OCI Vault.

---

## 13. Step 11: Decode Base64 Secret Content

The Secret Bundle content was returned in Base64 format.

For our lab, the returned Base64 value was:

```text
VGVzdFBhc3N3b3JkQDEyMw==
```

We decoded it using:

```bash
echo 'VGVzdFBhc3N3b3JkQDEyMw==' | base64 --decode
```

Output:

```text
TestPassword@123
```

### Result

The original dummy password was successfully retrieved and decoded.

This confirmed that:

1. Instance Principal authentication was successful.
2. The Compute Instance was included in the Dynamic Group.
3. The IAM Policy allowed access to the specified Secret.
4. The Compute Instance successfully retrieved the Secret Bundle.
5. The Secret content was successfully decoded.

**Important:** This was a validation test. In production, applications should retrieve and consume secrets securely at runtime rather than exposing passwords in terminal output or application logs.

---

## 14. What Did We Achieve as an OCI Infrastructure Engineer?

Our responsibility was to implement and validate secure credential management infrastructure.

| Infrastructure Activity | Responsibility |
|---|---|
| OCI Vault creation | Infrastructure Team |
| Master Encryption Key creation | Infrastructure Team |
| Database Secret creation | Infrastructure Team, coordinating with DBA |
| Dynamic Group creation | Infrastructure Team |
| IAM Policy configuration | Infrastructure Team |
| Instance Principal authentication | Infrastructure Team |
| OCI CLI installation | Infrastructure Team |
| Secret retrieval validation | Infrastructure Team |
| Access control and permissions | Infrastructure Team |
| Monitoring and audit | Infrastructure Team |
| Secret rotation coordination | Infrastructure Team + DBA + Application Team |

---

## 15. What Information Do We Provide to the Application Team?

After completing the infrastructure configuration and access validation, we provide the Application Team with the following information:

| Information | Details |
|---|---|
| OCI Region | us-ashburn-1 |
| Vault Name | DG-Test-Vault |
| Secret Name | DB_PASSWORD |
| Secret OCID | <SECRET_OCID> |
| Authentication Method | Instance Principal |
| Dynamic Group | VaultAccessDG |
| Access Permission | IAM Policy configured |
| Retrieval Method | OCI SDK / OCI API |

### Handover Message to Application Team

The OCI Infrastructure Team has configured OCI Vault, created the Master Encryption Key, stored the database credentials as a Secret, and configured Dynamic Group and IAM Policy permissions.

The Compute Instance has been validated successfully using Instance Principal authentication.

The application can now integrate with OCI Vault using the OCI SDK and retrieve the required Secret at runtime using the provided Secret OCID and region.

The database password should not be hardcoded in the application source code or configuration files.

**Important:** We provide the Secret OCID and access details, not the decoded database password.

---

## 16. Responsibility Separation: Infrastructure vs DBA vs Application Team

| Team | Responsibilities |
|---|---|
| OCI Infrastructure Team | Vault, Encryption Keys, Secrets, Dynamic Groups, IAM Policies, access control, audit and monitoring |
| Database Team | Database user creation, password generation, password changes, database availability and administration |
| Application Team | OCI SDK integration, runtime Secret retrieval, application configuration and database connectivity |

### End-to-End Production Flow

```text
Database Team
     |
     | Creates database user and password
     |
     v
OCI Infrastructure Team
     |
     | Creates Vault and Encryption Key
     | Stores database password as Secret
     | Configures Dynamic Group and IAM Policy
     |
     v
Application Team
     |
     | Integrates OCI SDK
     | Uses Instance Principal
     | Retrieves Secret at runtime
     |
     v
Oracle Database
     |
     | Application establishes DB connection
     |
     v
Application Running Successfully
```

---

## 17. What Is Not Yet Completed?

The Infrastructure configuration and Secret retrieval validation are completed.

The following activities are planned for the next phase:

- [ ] Python application development.
- [ ] OCI SDK integration.
- [ ] Runtime Secret retrieval from application code.
- [ ] Database connectivity testing.
- [ ] Secret version rotation practical.
- [ ] IAM permission failure and troubleshooting practical.
- [ ] OCI Audit Logs verification.
- [ ] Production-style secret rotation workflow.

These activities will extend the current lab into an end-to-end application integration scenario.

---

## 18. Important Interview Questions

### Q1. Why did you use OCI Vault?

We used OCI Vault to securely store and manage sensitive credentials such as database passwords instead of hardcoding them in application configuration files.

### Q2. Why did you use Dynamic Groups?

Dynamic Groups identify OCI resources such as Compute Instances based on matching rules and allow us to grant IAM permissions to those resources.

### Q3. What is Instance Principal Authentication?

Instance Principal allows an OCI Compute Instance to authenticate to OCI services using its own identity without storing user API keys on the instance.

### Q4. Why did you create an IAM Policy?

The Dynamic Group identifies the Compute Instance, while the IAM Policy grants the required permissions to access the Vault Secret.

### Q5. Why did you retrieve the Secret manually?

We retrieved the Secret using OCI CLI to validate Instance Principal authentication, IAM permissions, and Vault access before handing over the integration details to the Application Team.

### Q6. Does the Infrastructure Team provide the database password to the Application Team?

Normally, we provide the Secret OCID, region, and authentication details. The application retrieves the actual password securely from OCI Vault at runtime.

### Q7. Who manages database password rotation?

The Database Team manages the actual database password change. The Infrastructure Team coordinates updating the Secret version in Vault, and the Application Team ensures that the application uses the latest credential.

### Q8. Does changing the Secret in Vault automatically change the database password?

No. Updating a Secret in Vault does not change the actual database password. The database password must also be changed in the database, with coordination between the DBA, Infrastructure, and Application Teams.

---

## 19. Final Lab Outcome

**Successfully implemented and validated secure Secret access using OCI Vault, Dynamic Groups, IAM Policies, and Instance Principal Authentication.**

The Compute Instance retrieved a database password from OCI Vault without requiring OCI user API private keys.

This lab demonstrates an important real-world OCI Infrastructure Engineering use case: secure credential management and controlled workload access to sensitive resources.

### Lab Status

**Completed:**
- Infrastructure Setup
- Vault and Encryption Key Configuration
- Secret Creation
- Dynamic Group and IAM Policy Configuration
- Instance Principal Authentication
- Secret Retrieval and Base64 Decoding

**Next Phase:**
Application Integration using Python and OCI SDK.





## STEPS
1. created vault and master encryption key in the same compartment where our instance is

<img width="1677" height="561" alt="image" src="https://github.com/user-attachments/assets/990de41d-b293-40d3-a201-c859cc115e93" />


<img width="1677" height="587" alt="image" src="https://github.com/user-attachments/assets/0fde78c8-7531-4125-9728-17a659559b7c" />

2. now creating secret in vault

<img width="1922" height="777" alt="image" src="https://github.com/user-attachments/assets/bd0f5c56-0ab9-4854-afeb-791825154f7b" />

<img width="1917" height="811" alt="image" src="https://github.com/user-attachments/assets/7d636f02-425f-4d7e-99f9-806131b549a1" />

<img width="1642" height="616" alt="image" src="https://github.com/user-attachments/assets/68f8f377-6c32-4f3d-b2bb-16d8c56dab51" />

After creating the Secret, copy and save its Secret OCID. It is required for the testing step.

3. now creating dynamic group

<img width="1917" height="797" alt="image" src="https://github.com/user-attachments/assets/2ead614b-289c-463a-aab5-8c2007eeaad5" />

<img width="1637" height="467" alt="image" src="https://github.com/user-attachments/assets/7201b27c-62c9-4db5-ac20-c1e108ceb2ec" />

 
<img width="1917" height="777" alt="image" src="https://github.com/user-attachments/assets/f5dd973a-f977-41f7-b340-e49d01ac601c" />

Replace <COMPARTMENT_OCID> with the OCID of the compartment where your instance is. 

This rule includes all matching Compute Instances in that compartment as members of the Dynamic Group.


<img width="1667" height="532" alt="image" src="https://github.com/user-attachments/assets/f87ea724-c1d2-4ffd-82ff-37841d8df042" />

4. now creating IAM policy

<img width="1919" height="555" alt="image" src="https://github.com/user-attachments/assets/8686dd5e-7388-455d-98f0-40d1d66c0d50" />


<img width="1911" height="752" alt="image" src="https://github.com/user-attachments/assets/fa316520-2e7f-46be-bcc6-e6df461325ed" />

<img width="1605" height="682" alt="image" src="https://github.com/user-attachments/assets/6b8da7f5-a0b4-466f-8e9a-a8116723e9d1" />

5. now login to the instance

after installing OCI CLI 

~~~
oci --version
~~~

<img width="457" height="76" alt="image" src="https://github.com/user-attachments/assets/3744a968-edb6-4989-a549-4b5e14fa13b6" />

6. Instance Principal Authentication Test

~~~
oci os ns get --auth instance_principal
~~~

<img width="716" height="107" alt="image" src="https://github.com/user-attachments/assets/32b652f0-e8aa-42b2-87a0-c4f82b7b59c0" />

7. Now Retrieve Vault Secret 

~~~
oci secrets secret-bundle get --secret-id '<YOUR_SECRET_OCID>' --stage CURRENT --auth instance_principal
~~~

<img width="1905" height="471" alt="image" src="https://github.com/user-attachments/assets/003039c7-48e2-4cb3-9749-c6cc45a58b1e" />


8. now Decode the Secret

~~~
echo 'VGVzdFBhc3N3b3JkQDEyMw==' | base64 --decode
~~~

<img width="1199" height="51" alt="image" src="https://github.com/user-attachments/assets/a6670126-9bad-4e21-a631-7f0dbe27980c" />



As an OCI Infrastructure Engineer, I was responsible for implementing secure credential management using OCI Vault.

First, I created an OCI Vault and a Master Encryption Key using AES-256 encryption.

Then, I stored the database credentials as a Secret in Vault.

I created a Dynamic Group for the Compute Instances and configured an IAM policy to allow them to read the specific Secret using Instance Principal authentication.

I also tested the access from the Compute Instance using OCI CLI to verify that the instance could successfully retrieve the Secret without storing any OCI API private keys.

After validating the access, I provided the Secret OCID, region, and authentication details to the Application Team so they could integrate OCI Vault with the application using OCI SDK.

I was also responsible for access control, monitoring, auditing, and coordinating secret rotation.

creating new secret version in oci vault

<img width="1917" height="805" alt="image" src="https://github.com/user-attachments/assets/82149ef4-cb92-4e07-a27c-635671aa61d1" />

<img width="1632" height="807" alt="image" src="https://github.com/user-attachments/assets/50d52f3d-9326-4cb8-a76c-d1b183c93447" />

<img width="1917" height="765" alt="image" src="https://github.com/user-attachments/assets/1a61d1f7-7bee-4266-8c39-c93eb7494562" />

<img width="1632" height="486" alt="image" src="https://github.com/user-attachments/assets/88f74bf0-7422-46e9-b8b1-3e6826985456" />

now check the new version from server

~~~
oci secrets secret-bundle get --secret-id 'your secret OCID' --stage CURRENT --auth instance_principal
~~~

<img width="1917" height="477" alt="image" src="https://github.com/user-attachments/assets/a8d17f31-eeec-44a3-95e0-6d440daf8524" />

decode the new secret version

~~~
echo 'TmV3VGVzdFBhc3N3b3JkQDQ1Ng==' | base64 --decode
~~~
<img width="919" height="51" alt="image" src="https://github.com/user-attachments/assets/b4624bcb-ff26-4b35-b022-2ddfc0cc0cc6" />

you can also check the old version

~~~
oci secrets secret-bundle get --secret-id 'your secret OCID' --version-number 1 --auth instance_principal
~~~

<img width="1917" height="452" alt="image" src="https://github.com/user-attachments/assets/ffb82de5-026a-43ca-818b-b4ff46cdc8fb" />


## Step 7: IAM Permission Troubleshooting

### Objective
To understand how OCI IAM policies control access to Vault secrets and troubleshoot authorization issues.
Scenario
Assume that the application team reports an issue while retrieving a secret from OCI Vault using Instance Principal authentication.

The Compute Instance returns a NotAuthorizedOrNotFound error.
Practical Approach
We will simulate this real-world scenario by temporarily modifying the IAM policy and removing the permission required to access the specific Vault secret.

We will then:
1. Temporarily remove or modify the secret access permission in the VaultAccessPolicy.
2. Attempt to retrieve the secret from the Compute Instance using OCI CLI and Instance Principal authentication.
3. Observe and analyze the authorization error.
4. Restore the original IAM policy statement.
5. Retry the secret retrieval command.
6. Verify that the Compute Instance can successfully access the Vault secret again.
Expected Outcome
- Understand how IAM policies control access to OCI Vault secrets.
- Identify authorization failures caused by missing IAM permissions.
- Troubleshoot NotAuthorizedOrNotFound errors.
- Restore the required IAM permissions and validate secret access.
Note: This is a controlled lab exercise. IAM policy changes should be carefully reviewed before implementation in production environments.


<img width="1919" height="615" alt="image" src="https://github.com/user-attachments/assets/2ee9db87-8c4f-4c7e-b8b3-93a715746fc9" />

### we are changing in the dynamic group policy instead of read verb we changing as inspect for testing purpose only

<img width="1536" height="772" alt="image" src="https://github.com/user-attachments/assets/e24c41bf-457f-4918-8de4-cd25ef5391ec" />

now will run the same command in server and it should give an authorization error

~~~
oci secrets secret-bundle get --secret-id 'ocid1.vaultsecret.oc1.iad.amaaaaaa72peuoqagz23otzkcmyos4tyf7dml2twrfdrwp2sph4lu346haza' --stage CURRENT --auth instance_principal
~~~

<img width="1917" height="432" alt="image" src="https://github.com/user-attachments/assets/3acd0389-52fd-4c5d-83cb-84a3eef44303" />


now changing back to read permission

no authorization error now. error resolved by correcting the policy statement(verb)

<img width="1917" height="472" alt="image" src="https://github.com/user-attachments/assets/49ae2141-74aa-4566-9469-39e97d53633e" />

## Step 9: OCI Audit Logs – Secret Access Activity

## Objective

To monitor and investigate secret access activities performed by a Compute Instance using Instance Principal authentication.
Scenario
As an OCI Cloud Administrator, we need to track when a Compute Instance accesses a secret stored in OCI Vault.

OCI Audit Logs help us monitor API activities and investigate who performed an action, which resource was accessed, and when the operation occurred.
Practical Approach
We will:
1. Navigate to Observability & Management → Audit in the OCI Console.
2. Select the appropriate region (US Ashburn).
3. Select the relevant compartment.
4. Configure the date and time filters.
5. Search for Vault-related API activities.
6. Identify the GetSecretBundle operation, if recorded.
7. Open the event details and review the available information.
8. Verify the event timestamp, request details, principal identity, and resource information, wherever available.
Expected Outcome
- Understand how OCI Audit Logs capture API activities.
- Identify secret retrieval activities.
- Investigate which principal performed an API operation.
- Monitor access to sensitive resources stored in OCI Vault.
- Understand how Audit Logs support security monitoring and troubleshooting.
Note: Audit events are generated for OCI API activities. The exact event details and principal information depend on the API event and the available audit record.



<img width="1917" height="766" alt="image" src="https://github.com/user-attachments/assets/6b997c4f-1aee-47cd-b330-abd96255bc7a" />

<img width="1917" height="815" alt="image" src="https://github.com/user-attachments/assets/2a361d22-51ae-42a8-8f92-80de4be8282c" />

<img width="1585" height="772" alt="image" src="https://github.com/user-attachments/assets/ef42410a-e823-4c40-b587-008cac605042" />

<img width="1542" height="452" alt="image" src="https://github.com/user-attachments/assets/dba213ca-29e9-4aea-a759-cfdc1b4b715f" />


### I use OCI Audit Logs to track who accessed sensitive resources,
### which action was performed, when it happened, and whether the
### request was successful or failed.

### For example, I can verify Secret access through Instance Principal
### by checking the authentication type, principal ID, resource ID,
### source IP, timestamp, and response status.


## **Next Practical: Retrieving Secrets Using the OCI Python SDK**

So far, we have successfully retrieved secrets from OCI Vault using the OCI CLI. Now, we will perform the same operation using a Python application with the OCI Python SDK.

In real-world environments, applications can use the OCI SDK to securely retrieve secrets from OCI Vault instead of hardcoding passwords in the application source code.

first checking python SDK is installed or not

~~~
python3 -c "import oci; print(oci.__version__)"
~~~

open nano editor

~~~
nano get_secret.py
~~~


paste python code

~~~
import oci
import base64

# Secret OCID
SECRET_OCID = "ocid1.vaultsecret.oc1.iad.amaaaaaa72peuoqagz23otzkcmyos4tyf7dml2twrfdrwp2sph4lu346haza"

# Authenticate using Instance Principal
signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()

# Create OCI Secrets Client
client = oci.secrets.SecretsClient(
    config={},
    signer=signer,
    service_endpoint="https://secrets.vaults.us-ashburn-1.oci.oraclecloud.com"
)

# Retrieve the current secret bundle
response = client.get_secret_bundle(
    secret_id=SECRET_OCID,
    stage="CURRENT"
)

# Decode the secret content
content = response.data.secret_bundle_content.content
decoded_secret = base64.b64decode(content).decode("utf-8")

print("Secret retrieved successfully!")
print("Secret Version:", response.data.version_number)
print("Secret Value:", decoded_secret)

~~~

press ctrl+o, enter, ctrl_x

checking the saved content

~~~
cat get_secret.py
~~~

now run Python script 

~~~
python3 get_secret.py
~~~


<img width="622" height="137" alt="image" src="https://github.com/user-attachments/assets/caacb20a-4a48-4531-8a66-bdbe620931cd" />



### Python SDK Execution – Successful Secret Retrieval

The Python application successfully authenticated with OCI using Instance Principal authentication and retrieved the current secret version from OCI Vault.

**Execution Result:**
- Authentication: Successful
- Secret Retrieval: Successful
- Secret Version: 2
- Secret Stage: CURRENT

This confirms that an application can securely retrieve secrets from OCI Vault using the OCI Python SDK without storing credentials directly in its source code.


Python SDK – Retrieve OCI Vault Secret Using Instance Principal (New Code)


~~~
import oci
import base64

# OCI Vault Secret OCID
SECRET_OCID = "ocid1.vaultsecret.oc1.iad.amaaaaaa72peuoqagz23otzkcmyos4tyf7dml2twrfdrwp2sph4lu346haza"

# Authenticate using Instance Principal
signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()

# Initialize OCI Secrets Client
client = oci.secrets.SecretsClient(
    config={},
    signer=signer,
    service_endpoint="https://secrets.vaults.us-ashburn-1.oci.oraclecloud.com"
)

# Retrieve the CURRENT version of the secret
response = client.get_secret_bundle(
    secret_id=SECRET_OCID,
    stage="CURRENT"
)

# Decode the Base64-encoded secret
content = response.data.secret_bundle_content.content
secret_value = base64.b64decode(content).decode("utf-8")

# Display only non-sensitive information
print("Secret retrieved successfully!")
print("Secret Version:", response.data.version_number)
print("Secret is available securely in memory.")
~~~

~~~
python3 get_secret_final.py
~~~

<img width="822" height="197" alt="image" src="https://github.com/user-attachments/assets/d47a8f86-3f8a-4d09-8165-cdc2cad870b6" />


output

~~~
Secret retrieved successfully!
Secret Version: 2
Secret is available securely in memory.
~~~

<html>
<body>
<!--StartFragment--><h3><span><strong>Security Improvement</strong></span></h3><div><div>
Previous Code | New Code
-- | --
Printed actual secret password | Does not print the password
Exposed sensitive information in terminal output | Keeps secret value in Python memory
Used for basic retrieval testing | Better approach for application integration

</div></div><p><span><span><strong>Important Security Notes:</strong></span></span></p><ul><li><div><div><p><span>Never print actual passwords, API keys, or other secret values in production logs.</span></p></div></div></li><li><div><div><p><span>Do not commit passwords or credentials to GitHub.</span></p></div></div></li><li><div><div><p><span>Keep Secret OCIDs and other environment-specific identifiers in configuration where appropriate.</span></p></div></div></li><li><div><div><p><span>Use IAM policies to grant only the required permissions.</span></p></div></div></li><li><div><div><p><span>Rotate secrets periodically and coordinate database password changes with the DBA and application team.</span></p></div></div></li></ul><!--EndFragment-->
</body>
</html>


Step 1: Final checklist
- [x] Dynamic Group created
- [x] IAM Policy tested
- [x] Vault and Master Encryption Key created
- [x] Secret retrieval through OCI CLI successful
- [x] Secret version rotation tested
- [x] Audit Logs verified
- [x] Python SDK retrieval successful
- [x] Production-safe Python code verified

As an OCI Infrastructure Engineer, I was responsible for creating and configuring OCI Vault, Master Encryption Keys, and Secrets.

For example, we stored database credentials securely in OCI Vault instead of keeping passwords in application configuration files.

After creating the secret, we shared the Secret OCID and required configuration details with the DBA and Application teams.

We configured Dynamic Groups and IAM policies to allow authorized compute instances to access the secret using Instance Principal authentication.

The application retrieves the current secret dynamically through OCI SDK or REST API.

This approach avoids hardcoding database passwords and improves credential security and management.


No, rotating a secret in OCI Vault does not automatically change the actual database password.

When a new secret version is created in OCI Vault, the DBA team must update the password in the database separately.

After that, the application retrieves the updated secret from OCI Vault using the Secret OCID and the CURRENT version.

This ensures that the application uses the latest credentials securely.