# Integrate Datadog with Oracle Cloud Infrastructure (OCI)

## Overview

### Datadog is a cloud monitoring and observability platform that can collect metrics, logs, events, and resource information from Oracle Cloud Infrastructure (OCI).

In this lab, I integrated my OCI tenancy with Datadog using the OCI QuickStart Integration and verified resource discovery, metrics collection, log collection configuration, and dashboard creation.


## Why Organizations Choose Datadog Alongside OCI Monitoring

OCI Monitoring and Logging Analytics work well for OCI resources. However, in hybrid or multi-cloud environments (OCI, AWS, Azure, On-Premises), teams often need to manage multiple monitoring dashboards.

Datadog provides a single platform to monitor resources across different environments, making troubleshooting, alerting, and root-cause analysis faster and more efficient.

---

# Lab Environment

| Component | Value |
|------------|---------|
| Monitoring Tool | Datadog |
| Cloud Provider | Oracle Cloud Infrastructure (OCI) |
| Tenancy Name | cloudtenant26 |
| Integration Method | OCI QuickStart Integration |
| Datadog Account | Personal Lab |

---

# Architecture

```text
OCI Tenancy
     │
     ├── Metrics
     ├── Logs
     ├── Resources
     │
     ▼
Datadog OCI Integration
     │
     ▼
Datadog Dashboard
```

---

# Step 1 - Login to Datadog

1. Open Datadog.
2. Sign in to your Datadog account.
3. Navigate to:

```text
Integrations
```

4. Search for:

```text
Oracle Cloud Infrastructure
```

---

# Step 2 - Configure OCI Integration

1. Open the Oracle Cloud Infrastructure integration.
2. Click:

```text
Add New Tenancy
```

3. Configure the OCI QuickStart Integration.
4. Complete the deployment process.
5. Wait until the integration status shows as Installed.

After deployment, Datadog automatically creates the required OCI resources needed for monitoring and resource discovery.

---

# Step 3 - Verify OCI Resource Discovery

Navigate to:

```text
Infrastructure
```

Datadog successfully discovered resources from the OCI tenancy.

Verification:

```text
Cloud resources in cloudtenant26
```

This confirmed that Datadog was successfully connected to the OCI tenancy.

---

# Step 4 - Verify Metrics Collection

Navigate to:

```text
Metrics
→ Explorer
```

Search:

```text
oci
```

Several OCI metrics became available.

Example metric:

```text
oci.objectstorage.object_count
```

Filter used:

```text
tenancy_name:cloudtenant26
```

---

# Step 5 - Validate Object Storage Metrics

Query used:

```text
sum:oci.objectstorage.object_count{tenancy_name:cloudtenant26} by {name}.as_count()
```

Datadog successfully identified the Object Storage buckets.

Detected Buckets:

```text
compute-capacity-inventory
test-bucket
swiggy-tf-state-bucket
```

This confirmed that OCI Object Storage metrics were successfully reaching Datadog.

---

# Step 6 - Create Dashboard

From Metrics Explorer:

```text
Share
→ Save to Dashboard
```

Dashboard Name:

```text
OCI Monitoring Dashboard
```

Added Widget:

```text
oci.objectstorage.object_count
```

The dashboard successfully displayed OCI Object Storage metrics collected from the tenancy.

---

# Step 7 - Verify Log Collection Configuration

Navigate to:

```text
Integrations
→ Oracle Cloud Infrastructure
→ Log Collection
```

Verification:

```text
Enabled (37)
Disabled (0)
```

This confirmed that log collection was enabled for OCI services.

---

# Datadog Agent vs OCI Integration

## Without Datadog Agent

Using only OCI Integration:

```text
OCI
 │
 ▼
Datadog
```

Available Features:

- Resource Discovery
- Cloud Metrics
- Object Storage Metrics
- OCI Logs
- Dashboards
- Events

No Datadog Agent installation is required.

---

## With Datadog Agent

The Datadog Agent is installed directly on an OCI Compute Instance.

```text
OCI Compute Instance
        │
        ▼
Datadog Agent
        │
        ▼
Datadog
```

Additional Monitoring Features:

- CPU Utilization
- Memory Utilization
- Disk Usage
- Process Monitoring
- Application Logs
- Custom Metrics
- APM Tracing

---

# Where is the Datadog Agent Installed?

The Datadog Agent is installed on an OCI Compute Instance.

Example:

```text
Compute Instance
├── Oracle Linux
└── Datadog Agent
```

A dedicated Agent Server is not required.

Typically, the Agent is installed on:

- Application Servers
- Web Servers
- Database Servers
- Middleware Servers

that require detailed monitoring.

---

# Important Observation

During this lab:

- No OCI Compute Instances existed.
- No Load Balancers existed.
- No Datadog Agent was installed.

Even without an Agent, Datadog successfully collected:

- OCI Resource Information
- Object Storage Metrics
- OCI Metadata
- Dashboard Data

This demonstrates that OCI QuickStart Integration can provide monitoring visibility without installing a Datadog Agent.

---

# Interview Answer

### How did you integrate OCI with Datadog?

I integrated OCI with Datadog using the OCI QuickStart Integration. After the deployment completed successfully, Datadog automatically discovered resources from my OCI tenancy. I verified Object Storage metrics in Metrics Explorer, confirmed log collection configuration, and created an OCI Monitoring Dashboard. I also learned the difference between agent-based and agentless monitoring in Datadog.

---

# Conclusion

Successfully integrated Oracle Cloud Infrastructure (OCI) with Datadog and verified:

- OCI Resource Discovery
- OCI Metrics Collection
- Object Storage Monitoring
- Dashboard Creation
- Log Collection Configuration
- Agent vs Agentless Monitoring

The integration was validated using OCI tenancy:

```text
cloudtenant26
```

Datadog successfully detected OCI resources and collected OCI metrics without requiring a Datadog Agent installation.



## STEPS

<img width="1896" height="845" alt="image" src="https://github.com/user-attachments/assets/ffba2aeb-d47e-460a-aa17-fe2950b29ea7" />

<img width="1001" height="690" alt="image" src="https://github.com/user-attachments/assets/476833a9-c723-4dfd-b369-5f8a058145b4" />

<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/42cf3892-3f25-4119-a9e7-ea00a8fc640d" />

<img width="1775" height="820" alt="image" src="https://github.com/user-attachments/assets/6438b5c8-c22a-4a56-a358-32ad848f7197" />

<img width="1917" height="662" alt="image" src="https://github.com/user-attachments/assets/88e47c59-8648-4429-8837-f4bbb71d83b3" />

<img width="1906" height="876" alt="image" src="https://github.com/user-attachments/assets/974ee26e-f740-4f09-abc2-b2b23aa02758" />

<img width="992" height="282" alt="image" src="https://github.com/user-attachments/assets/b2c05585-c2ad-42a4-b5ce-dd0f03758e21" />

copy and save the datadog application key

<img width="1331" height="192" alt="image" src="https://github.com/user-attachments/assets/b950d39b-28dc-43cf-8206-da8c555edf60" />

<img width="1892" height="837" alt="image" src="https://github.com/user-attachments/assets/d9abc62c-cde7-473f-b53a-79227a5bf91e" />

now you will be redirected to this console login page

<img width="1242" height="632" alt="image" src="https://github.com/user-attachments/assets/fab18be3-0474-4286-b057-baace81f0224" />

after login automatically you will be redirected to this page

<img width="1407" height="842" alt="image" src="https://github.com/user-attachments/assets/326fb844-5749-42a5-8241-b00fd1010971" />

<img width="1917" height="760" alt="image" src="https://github.com/user-attachments/assets/abb18c0f-13ad-46c7-a166-67d9dbf1988b" />

<img width="1852" height="795" alt="image" src="https://github.com/user-attachments/assets/3d38c246-fa70-4966-91b0-3a8e973d62cd" />

<img width="1917" height="602" alt="image" src="https://github.com/user-attachments/assets/09739422-b0d3-4821-adf6-3fb643fe97a8" />

<img width="1917" height="717" alt="image" src="https://github.com/user-attachments/assets/7e6c34b9-5098-4a67-8481-166d5f345a68" />

now got an email from oracle

<img width="915" height="617" alt="image" src="https://github.com/user-attachments/assets/85c3a4a0-a25d-4b80-bd2e-dad6a2469a23" />

<img width="1687" height="642" alt="image" src="https://github.com/user-attachments/assets/c1115dcf-315c-4d34-82b0-445ff7931db6" />

go to datadog site

<img width="1917" height="497" alt="image" src="https://github.com/user-attachments/assets/ae2df2c0-0510-4369-b96c-672a49f2a964" />

<img width="1912" height="872" alt="image" src="https://github.com/user-attachments/assets/525a171a-93d2-4baf-b11d-c9f8ce1d0bf9" />

<img width="1917" height="925" alt="image" src="https://github.com/user-attachments/assets/c676eaeb-b232-41db-a5c2-78076b19b20a" />


<img width="1917" height="870" alt="image" src="https://github.com/user-attachments/assets/2e15d34c-8d51-42b6-8809-79fedccc2c32" />

<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/86b55197-2cbf-48ac-8c31-71682c42d542" />

<img width="1910" height="867" alt="image" src="https://github.com/user-attachments/assets/4add6101-a0a7-432e-a7c3-9df756be16d9" />

<img width="1922" height="860" alt="image" src="https://github.com/user-attachments/assets/abbe4061-c68b-4604-8e06-8af82abba75f" />

<img width="1917" height="752" alt="image" src="https://github.com/user-attachments/assets/b3bfd685-9aa6-4b67-9b81-b16064546842" />

<img width="507" height="382" alt="image" src="https://github.com/user-attachments/assets/a014d852-619b-4bc6-bd64-758a3cfe7782" />

<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/666e6a10-a90f-4ae1-aa0f-e565056f2393" />

<img width="1918" height="867" alt="image" src="https://github.com/user-attachments/assets/8ba50820-6fd1-47c4-b84e-1bbf7fbaba0e" />

<img width="1917" height="875" alt="image" src="https://github.com/user-attachments/assets/97d93065-ee3a-40cc-a385-cbcf8d475ca5" />






## Bits AI Overview

Bits AI is Datadog's AI-powered assistant that can analyze metrics, logs, dashboards, alerts, and incidents using natural language queries.

In this lab environment, the Bits AI interface was available, but AI Credits were not allocated to the account. Therefore, AI-assisted analysis was not tested.

Common use cases:
- Analyze metrics using natural language
- Investigate alerts
- Correlate logs and metrics
- Generate dashboards and monitoring insights


<img width="1917" height="862" alt="image" src="https://github.com/user-attachments/assets/646a6975-df85-48f6-8b8a-ea8141c75d1c" />



