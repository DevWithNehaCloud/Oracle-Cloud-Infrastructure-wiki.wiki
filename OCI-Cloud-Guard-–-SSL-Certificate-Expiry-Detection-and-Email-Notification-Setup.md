# OCI Cloud Guard – SSL Certificate Expiry Detection and Email Notification Setup

## Objective

The objective of this practical is to configure OCI Cloud Guard to detect SSL certificates that are approaching their expiration date and send email notifications before the certificates expire.

This helps administrators identify expiring SSL certificates in advance and take necessary action to avoid application or website availability issues.

### Services Used

- OCI Cloud Guard
- Detector Recipes
- Cloud Guard Targets
- OCI Notifications
- Email Subscription
- OCI Events Service

---

## Step 01 – Clone the Oracle-Managed Configuration Detector Recipe

**Navigation:**

OCI Console → Cloud Guard → Configuration → Recipes

### Steps

- Open the Recipes section.
- Search for the Oracle-managed recipe named `OCI Configuration Detector Recipe`.
- Click the three-dot menu (⋮) next to the recipe.
- Select **Clone**.
- Enter the custom recipe name:

  `Neha-SSL-Expiry-Detector`

- Complete the cloning process.

### Why did we clone the Oracle-managed recipe?

Oracle-managed recipes cannot be directly modified. Therefore, we cloned the Oracle-managed Configuration Detector Recipe to create our own custom recipe, where we could configure the required detector rules.

**Screenshots:**

- [SCREENSHOT 01: Cloud Guard Recipes page showing OCI Configuration Detector Recipe]
- [SCREENSHOT 02: Three-dot menu showing Clone option]
- [SCREENSHOT 03: Clone Recipe screen showing Neha-SSL-Expiry-Detector]

---

## Step 02 – Configure the SSL Certificate Expiry Detector Rule

After creating the custom recipe, open:

`Neha-SSL-Expiry-Detector`

### Steps

- Open the custom Configuration Detector Recipe.
- Search for the following detector rule:

  `Load balancer SSL certificate expiring soon`

- Open the rule details and verify its configuration.
- We found that the rule was already enabled.
- The expiry threshold was configured to 45 days.
- We retained the existing configuration.

### Detector Rule Configuration

| Setting | Value |
|---|---|
| Detector Rule | Load balancer SSL certificate expiring soon |
| Status | Enabled |
| Risk Level | Critical |
| Days before expiring | 45 |

### Explanation

The detector rule was already enabled, and the expiry threshold was configured to 45 days.

This means Cloud Guard can identify eligible Load Balancer SSL certificates approaching their expiration date within the configured threshold.

**Screenshots:**

- [SCREENSHOT 04: Custom Recipe showing SSL expiry detector rule]
- [SCREENSHOT 05: Detector Rule details showing Enabled status and 45 days]

---

## Step 03 – Attach the Custom Configuration Detector Recipe to a Cloud Guard Target

**Navigation:**

Cloud Guard → Configuration → Targets

### Steps

- Open the Targets section.
- Select the existing root Target:

  `cloudtenant26 (root)`

- Initially, the Target had the following recipes:
  - OCI Activity Detector Recipe
  - OCI Configuration Detector Recipe - Exception Lab
  - OCI Threat Detector Recipe

- Detach the existing Configuration Detector Recipe:

  `OCI Configuration Detector Recipe - Exception Lab`

- Attach our newly created custom recipe:

  `Neha-SSL-Expiry-Detector`

**Important:** We detached the old recipe from the Target; we did not delete the recipe itself.

### Final Target Configuration

| Detector Type | Attached Recipe |
|---|---|
| Activity | OCI Activity Detector Recipe |
| Configuration | Neha-SSL-Expiry-Detector |
| Threat | OCI Threat Detector Recipe |

The root Target remained Active.

### Why is Target attachment required?

Creating a Detector Recipe alone is not sufficient. The recipe must be attached to a Cloud Guard Target so that its detector rules are applied to resources within that Target's scope.

**Screenshots:**

- [SCREENSHOT 06: Cloud Guard Targets list]
- [SCREENSHOT 07: Root Target showing the attached detector recipes]
- [SCREENSHOT 08: Custom Configuration Detector Recipe attached to root Target]

---

## Step 04 – Create a Notification Topic in OCI Notifications

**Navigation:**

OCI Console → Search → Notifications → Topics

### Steps

- Open the Notifications service.
- Navigate to Topics.
- Select the compartment:

  `cloudtenant26 (root)`

- Click **Create Topic**.
- Enter the following details:

### Notification Topic Details

| Setting | Value |
|---|---|
| Topic Name | CloudGuard-SSL-Expiry-Topic |
| Compartment | cloudtenant26 (root) |
| Description | Email notifications for SSL certificate expiry detected by Cloud Guard |

- Click **Create Topic**.

### Why do we create a Topic?

A Notification Topic acts as a central destination for notifications.

We will connect this Topic to an Events Service Rule so that matching Cloud Guard events can trigger notifications to its subscribers.

**Screenshots:**

- [SCREENSHOT 09: Notifications service – Topics page]
- [SCREENSHOT 10: Create Topic form]
- [SCREENSHOT 11: Successfully created Notification Topic]

---

## Step 05 – Create and Confirm an Email Subscription

After creating the Notification Topic, we configured an Email Subscription.

**Navigation:**

Notifications → Topics → CloudGuard-SSL-Expiry-Topic → Subscriptions

### Steps to Create Email Subscription

- Open the newly created Topic:

  `CloudGuard-SSL-Expiry-Topic`

- Navigate to the Subscriptions section.
- Click **Create Subscription**.
- Select the subscription protocol:

  `Email`

- Enter the email address where notifications should be received.
- Create the subscription.

### Email Subscription Details

| Setting | Value |
|---|---|
| Protocol | Email |
| Email Address | Registered recipient email address |
| Topic | CloudGuard-SSL-Expiry-Topic |

### Confirm the Email Subscription

- OCI sent a confirmation email to the registered email address.
- We opened the confirmation email.
- We clicked the confirmation link.
- The email subscription was successfully confirmed.

**Subscription Status:** Confirmed

### Why is subscription confirmation required?

Creating a subscription does not automatically activate email delivery. The recipient must confirm the subscription through the confirmation email.

After confirmation, the subscription becomes active.

**Screenshots:**

- [SCREENSHOT 12: Topic details showing Subscriptions section]
- [SCREENSHOT 13: Create Email Subscription form]
- [SCREENSHOT 14: Confirmation email received from OCI]
- [SCREENSHOT 15: Subscription showing Confirmed/Active status]

---

## Step 06 – Create an Events Service Rule

After creating the Notification Topic and confirming the Email Subscription, we configured an Events Service Rule.

**Navigation:**

OCI Console → Observability & Management → Events Service → Rules

### Steps

- Open the Events Service.
- Navigate to Rules.
- Select the compartment:

  `cloudtenant26 (root)`

- Click **Create Rule**.

### Rule Details

| Setting | Value |
|---|---|
| Display Name | CloudGuard-SSL-Expiry-Email-Rule |
| Description | Send email when Cloud Guard detects SSL certificate expiry |

### Rule Conditions

Under Rule Conditions, configure the following:

| Setting | Selected Value |
|---|---|
| Service Name | Cloud Guard |
| Event Type | Detected - Problem |

This condition tells the Events Service to look for matching Problem events generated by Cloud Guard.

### Actions

Under Actions, configure the following:

| Setting | Selected Value |
|---|---|
| Action Type | Notifications |
| Notifications Compartment | cloudtenant26 (root) |
| Topic | CloudGuard-SSL-Expiry-Topic |

The selected Notifications Topic will be used as the destination for matching events.

### Validate and Create the Rule

- Click **Validate Rule**.
- Validation completed successfully.
- Click **Create Rule** to create the Events Service Rule.
- Verify that the newly created rule appears in the Rules list with Active status.

**Screenshots:**

- [SCREENSHOT 16: Events Service – Rules page]
- [SCREENSHOT 17: Create Rule – Rule Details]
- [SCREENSHOT 18: Rule Conditions showing Cloud Guard and Detected - Problem]
- [SCREENSHOT 19: Actions showing Notifications and CloudGuard-SSL-Expiry-Topic]
- [SCREENSHOT 20: Successful Validate Rule result]
- [SCREENSHOT 21: Created Events Service Rule showing Active status]

---

## Step 07 – End-to-End Architecture and Workflow

The complete configuration follows this workflow:

```text
OCI Load Balancer
       |
       v
SSL Certificate
       |
       v
OCI Cloud Guard Target
       |
       v
Custom Configuration Detector Recipe
Neha-SSL-Expiry-Detector
       |
       v
Load balancer SSL certificate expiring soon
       |
       v
Cloud Guard Problem Event
       |
       v
OCI Events Service Rule
       |
       v
Notifications Topic
CloudGuard-SSL-Expiry-Topic
       |
       v
Email Subscription
       |
       v
Email Notification


```

```



~~~
### Workflow Explanation

- Cloud Guard monitors eligible resources within the configured Target.
- The custom Configuration Detector Recipe contains the SSL certificate expiry detector rule.
- The detector rule checks eligible Load Balancer SSL certificates against the configured 45-day threshold.
- When Cloud Guard generates a matching Problem event, the Events Service evaluates the configured rule.
- The Events Service Rule sends the notification action to the selected Notifications Topic.
- The confirmed email subscribers of that Topic can receive the notification.

---

## Step 08 – Important Technical Notes

### 8.1 Detector Recipe and Target

A Cloud Guard Target can have one recipe for each detector type:

- Activity
- Configuration
- Threat

In this practical, we replaced the existing Configuration recipe with our custom recipe. The Activity and Threat recipes remained attached.

### 8.2 Events Rule Scope

Our current Events Rule uses:

- Service Name: Cloud Guard
- Event Type: Detected - Problem

Therefore, it may send notifications for other matching Cloud Guard Problem events as well, not only SSL certificate expiry.

We still need to investigate whether additional event filtering can restrict notifications specifically to SSL certificate expiry Problems.

### 8.3 OCI Certificate Auto-Renewal

OCI Certificates Service can automatically renew eligible certificates managed by that service when renewal rules are configured.

However, certificates issued by external Certificate Authorities or imported into OCI may require renewal through the external CA and updating the certificate in OCI.

### 8.4 Detection Verification

The configuration of the recipe, Target, Topic, Email Subscription, and Events Rule does not by itself prove that an actual SSL expiry event will be detected and delivered.

We must perform an end-to-end test.