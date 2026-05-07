# Cloud Service Health Dashboard

## Overview

The Cloud Service Health Dashboard in Oracle Cloud Infrastructure (OCI) is used to monitor the health status of OCI services and regions.

It helps administrators check:
- Current service health status
- Ongoing incidents or outages
- Resolved issues
- Service degradation alerts
- Historical outage records

This dashboard is useful for identifying whether an issue is occurring from the OCI platform side instead of the application or server side.

---

## Accessing the Cloud Service Health Dashboard

In OCI Console:

1. Click on **Announcements** from the top navigation menu

<img width="1917" height="202" alt="image" src="https://github.com/user-attachments/assets/d11b15b7-2088-4d0e-b4f8-dbfd42fb0e7e" />

2. Select **View Health Dashboard**

<img width="1555" height="717" alt="image" src="https://github.com/user-attachments/assets/132a56b7-5b0b-4b11-a5f8-aa6ccf1ec8e8" />


After opening the dashboard, the current status of OCI services and regions can be viewed.


<img width="1801" height="871" alt="image" src="https://github.com/user-attachments/assets/1da4ea32-c911-4c39-afec-d17ce7c9ed65" />


---

## Current Service Status

The dashboard displays the health status of multiple OCI services.

Status indicators include:
- Green → Service is operating normally
- Yellow/Orange → Service degradation or partial issue
- Red → Major outage or service disruption

This helps administrators quickly identify whether OCI services are functioning properly.

---

## Viewing Historical Incidents

The Health Dashboard also provides historical incident details.

To check previous issues:
1. Open the Health Dashboard
2. Click on **History**

<img width="1632" height="701" alt="image" src="https://github.com/user-attachments/assets/9b60f803-ced6-413b-a638-67df6ece9805" />

3. Select the required month or incident
4. Click on **View More**

<img width="1702" height="702" alt="image" src="https://github.com/user-attachments/assets/2c8ada8c-9eec-4b2d-a135-a0a1250a16ea" />


Example:
- March 2026 incident
- OCI VCN Ashburn – Resolved

This indicates that an outage or service issue occurred during that period and was later resolved by Oracle.

---

## Incident Details

Each incident record may contain:
- Incident summary
- Affected service or region
- Current status
- Severity level
- Resolution updates
- Reference number / Incident ID

The reference number is important for tracking and communicating with Oracle Support.

<img width="1437" height="382" alt="image" src="https://github.com/user-attachments/assets/36becf34-b4de-4f2b-8177-501505297a1b" />


---

## Raising a Support Ticket

If additional clarification or updates are required, a support ticket can be raised with Oracle Technical Support.

To raise a support request:
1. Go to search type **support center** then click on Technical support requests.

<img width="1917" height="632" alt="image" src="https://github.com/user-attachments/assets/367b8fac-1ed9-4b25-9b07-8f7866acb3b9" />

2. Create a new support ticket
3. Provide the incident reference number
4. Select severity level
5. Describe the issue and business impact

Oracle Support will provide updates and resolution details for the reported issue.

---

## Subscription Requirement

Creating a support ticket with Oracle Technical Support requires:
- Valid OCI subscription
- Paid support plan / paid account access

Users with free-tier accounts may have limited support options.

---

## Benefits of Cloud Service Health Dashboard

- Helps identify OCI-side outages quickly
- Provides real-time service health visibility
- Reduces troubleshooting time
- Tracks historical incidents and outages
- Assists in communication with Oracle Support
- Improves incident management and monitoring

---

## Note

Before troubleshooting application or server-level issues, always verify the OCI Health Dashboard to confirm whether the issue is related to Oracle Cloud services.