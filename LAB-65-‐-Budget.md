# Oracle Cloud Infrastructure (OCI) Budgets and Cost Management

## 1. Overview
OCI Budgets is a governance tool used to track and manage cloud spending across compartments or specific resources tagged with cost-tracking tags. It helps organizations and cloud engineers monitor their monthly spend, prevent accidental billing spikes, and receive proactive threshold-based email alerts.

### Key Concepts
* **Budget Scope:** The scope defines where the budget applies. It can be targeted to an entire Tenancy (Root Compartment), a specific child compartment, or filtered by Cost-Tracking Tags.
* **Monthly Reset:** Budgets operate on a monthly recurring cycle and reset automatically on the specified day of each month.
* **Alert Rules:** Automated triggers linked to the budget that evaluate spending against defined thresholds and send notifications to email recipients.
* **Threshold Metrics:**
  * **Actual Spend:** Alerts trigger when real-time, accrued spending reaches or exceeds the threshold.
  * **Forecasted Spend:** Alerts trigger when OCI's predictive algorithms estimate that the monthly budget will exceed the threshold based on historical trends.

---

## 2. Key Benefits of OCI Budgets
* **100% Free of Charge:** Creating and maintaining budgets and alert rules does not incur any cloud cost.
* **Proactive Protection:** Immediate notification ensures orphan resources (unattached storage, running compute instances, unassigned IPs) are detected before causing large invoices.
* **Multi-Tiered Alerting:** Multiple alert rules can be configured on a single budget (e.g., 50%, 80%, 100% threshold limits).

---

## 3. Step-by-Step Implementation Guide

### Step 1: Navigate to Budgets
1. Log in to the **OCI Console**.
2. Open the **Navigation Menu** (top-left corner).
3. Scroll to **Billing & Cost Management** and select **Budgets**.

<img width="1916" height="735" alt="image" src="https://github.com/user-attachments/assets/8f8a3af0-3a67-4ec9-88b5-681089305019" />


---

### Step 2: Configure Budget Parameters
1. Click the **Create Budget** button.
2. In the configuration window, provide the following details:
   * **Name:** Specify a descriptive name (e.g., `Zero-Spend-Alert` or `Monthly-Lab-Budget`).
   * **Description:** Add contextual notes for tracking purpose.
   * **Budget Scope:** Select **Compartment** (choose the Root Compartment to track tenancy-wide expenses) or **Cost-Tracking Tag**.
   * **Budget Amount:** Enter the maximum spending limit in your account currency (e.g., `0.10` or `1.00` SGD for near-zero spend tracking).
   * **Budget Start Day:** Select the monthly reset day (typically day `1` of the month).

<img width="867" height="626" alt="image" src="https://github.com/user-attachments/assets/cb6fc76d-6376-49ec-897c-9186aff27551" />


---

### Step 3: Configure Alert Rules and Notifications
1. Under the **Alert Rules** section:
   * **Metric:** Select **Actual Spend** (avoids premature triggers from predictive spikes).
   * **Threshold Type:** Select **Percentage of Budget** (set to `100%`) or specify an **Absolute Amount**.
   * **Email Recipients:** Enter one or more valid email addresses (comma-separated) to receive alerts.
   * **Email Message (Optional):** Enter a custom notification message with actionable remediation steps.
2. Click **Create Budget** at the bottom to finalize.

<img width="850" height="545" alt="image" src="https://github.com/user-attachments/assets/4c1b576c-616d-4d12-bc88-29524112ca07" />

<img width="1912" height="620" alt="image" src="https://github.com/user-attachments/assets/1ee0655c-af91-440d-b9ae-7c1ffd8348a8" />


---

### Step 4: Verification
1. Verify that the budget appears in the **Budgets List** with the status **Active**.
2. Confirm the displayed values for **Current Spend**, **Budget Amount**, and **Forecasted Spend**.
3. Check the linked **Alert Rules** tab within the budget details page to ensure triggers are properly registered.

<img width="1662" height="437" alt="image" src="https://github.com/user-attachments/assets/8447dcdc-6fa9-4c42-a427-1f2cea109346" />

<img width="1667" height="701" alt="image" src="https://github.com/user-attachments/assets/dbc17571-1c2e-440f-8806-e8b88ce38158" />

<img width="1652" height="602" alt="image" src="https://github.com/user-attachments/assets/448f0f47-69ac-43ca-8ba4-15ba6b3d9998" />

