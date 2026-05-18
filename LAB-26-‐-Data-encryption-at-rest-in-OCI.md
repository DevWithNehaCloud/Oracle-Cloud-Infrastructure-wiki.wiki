# Data Encryption at Rest in OCI

# What is Data Encryption at Rest?

Data Encryption at Rest means:
- Data stored inside storage services is encrypted automatically.
- If someone gets physical access to storage, they still cannot read the data without the encryption key.

In OCI, encryption protects:
- Block Volumes
- Boot Volumes
- Object Storage
- File Storage
- Databases

---

# Simple Definition

Encryption at Rest means:
> Converting stored data into unreadable encrypted format to protect it from unauthorized access.

---

# Real-Life Example

Suppose a company stores:
- Customer data
- Bank details
- Employee records

inside OCI storage.

If storage is hacked or disks are stolen:
- Normal data can be read directly.
- Encrypted data cannot be read without the encryption key.

That is why encryption at rest is important.

---

# How OCI Encryption at Rest Works

```text
Original Data
      ↓
Encryption Key Encrypts Data
      ↓
Encrypted Data Stored in Storage
      ↓
Authorized User Decrypts Data
```

---

# Types of Encryption Keys Used

# 1. Oracle Managed Key

- OCI automatically manages keys.
- Easy to use.
- Default option.

## Example
OCI automatically encrypts Block Volume using Oracle-managed key.

---

# 2. Customer Managed Key

- Customer creates and controls the key using OCI Vault.
- More security and control.
- Used in enterprise environments.

## Example
Company stores its own encryption key in OCI Vault and uses it for storage encryption.

---

# Why Encryption at Rest is Important

- Protects sensitive data
- Prevents unauthorized access
- Meets compliance requirements
- Improves cloud security
- Secures backup data

---

# OCI Services Supporting Encryption at Rest

| OCI Service | Encryption Support |
|---|---|
| Block Volume | Yes |
| Boot Volume | Yes |
| Object Storage | Yes |
| File Storage | Yes |
| Database Services | Yes |

---

# Real Scenario Example

# Banking Application

A banking company stores:
- Customer account details
- Transaction records
- ATM PIN information

inside OCI Database and Block Storage.

Using Encryption at Rest:
- Data remains encrypted in storage.
- Even storage administrators cannot directly read raw data.

---

# Difference Between Encryption at Rest and Encryption in Transit

| Encryption at Rest | Encryption in Transit |
|---|---|
| Protects stored data | Protects moving data |
| Works on storage | Works during network transfer |
| Example: Disk encryption | Example: HTTPS/SSL |

---

# Steps to Configure Encryption at Rest Using OCI Vault

# Step 1: Create OCI Vault

# Step 2: Create Encryption Key




---

# Practical Example

# Scenario

You are creating a Block Volume for a production database server.

## Configuration

| Setting | Value |
|---|---|
| Vault Name | ecommerce-prod-vault |
| Key Name | db-storage-key |
| Resource | Block Volume |
| Encryption Type | Customer Managed Key |

Result:
- Entire volume data becomes encrypted.

---

# Benefits of Customer-Managed Encryption

- Full key control
- Better compliance
- Key rotation support
- Enterprise-grade security

---

# Key Rotation

Key rotation means:
- Creating a new version of encryption key regularly.

Benefits:
- Better security
- Reduced risk of key compromise

---

# Advantages of Encryption at Rest

- Data protection
- Secure backups
- Compliance support
- Reduced security risks
- Protects against storage theft

---

# Limitations

- Requires proper key management
- Lost keys may cause data access issues
- Advanced encryption setups may increase cost

---

# Best Practices

## Do
- Use OCI Vault for key management
- Rotate encryption keys regularly
- Use least privilege IAM policies
- Enable audit logging

## Avoid
- Hardcoding encryption credentials
- Sharing keys manually
- Using overly broad access permissions

---

# Short Summary

Data Encryption at Rest in OCI protects stored data by encrypting it using encryption keys.

OCI supports:
- Oracle-managed encryption
- Customer-managed encryption using OCI Vault

It is used to secure:
- Volumes
- Databases
- Object Storage
- File Systems

Encryption ensures stored data remains unreadable to unauthorized users.


## Step 1: Steps to create Encryption Key
Generate or import an encryption key.

Open Vault information page and click on Master encryption keys then click on create key

<img width="1592" height="746" alt="image" src="https://github.com/user-attachments/assets/b3d395a5-8921-4080-98aa-c0370d651ea6" />

<img width="1592" height="622" alt="image" src="https://github.com/user-attachments/assets/990642d5-3317-4f77-b544-46fa23629626" />

Select compartment, give the name of keys, select protection mode and click on Create key

<img width="1917" height="752" alt="image" src="https://github.com/user-attachments/assets/a8bb7847-dc75-4417-aab0-0a5da6d0918d" />

Now you can see Key is created (myapp-dev-vault-keys)

<img width="1592" height="747" alt="image" src="https://github.com/user-attachments/assets/7d71c422-0e53-433a-b34f-11173d3a9f5d" />

<img width="1587" height="607" alt="image" src="https://github.com/user-attachments/assets/8f1d9afd-a33d-4725-909d-78373ad2e269" />


