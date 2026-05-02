# Types of Backup Policy in OCI (Block Volume)

In OCI, a Backup Policy defines how often backups are taken and how long they are retained for block volumes.

## 1. Bronze Policy

- Frequency: Weekly backups

- Retention: Short duration (few weeks)

- Use Case: Non-critical data, dev/test environments

👉 Example:
A test server where losing a few days of data is acceptable.

## 2. Silver Policy

- Frequency: Daily backups + Weekly backups

- Retention: Medium duration

- Use Case: Normal production workloads

👉 Example:
A web application where daily recovery is required.

## 3. Gold Policy

- Frequency: Daily + Weekly + Monthly backups

- Retention: Long duration

- Use Case: Critical business applications

👉 Example:
A banking or e-commerce database where long-term data safety is important.


## In Oracle Cloud Infrastructure, custom backup policies are also available when predefined policies (Bronze, Silver, Gold) do not meet specific business requirements.

A Custom Backup Policy allows you to define your own backup schedule and retention rules based on business requirements.

You can configure:

- Backup frequency (hourly, daily, weekly, etc.)

- Retention duration (days, weeks, months)

- Provides full flexibility compared to default policies

👉 Example:
A company requires:

- Daily backups (retain for 7 days)

- Weekly backups (retain for 4 weeks)

- Monthly backups (retain for 12 months)

This requirement does not exactly match default policies, so a custom backup policy is created.


| Policy  | Backup Frequency              | Retention       | Use Case                    |
|---------|-----------------------------|-----------------|-----------------------------|
| Bronze  | Weekly                      | Short-term      | Dev/Test                    |
| Silver  | Daily + Weekly              | Medium-term     | Normal production           |
| Gold    | Daily + Weekly + Monthly    | Long-term       | Critical workloads          |
| Custom  | User-defined                | User-defined    | Specific business needs     |


In OCI Block Volume backups, Automatic policies (like Bronze, Silver, Gold) are scheduled backups taken at defined intervals.
Manual backups are taken on-demand, usually before deployment or any major change for safety.

| Backup Type   | Description                                      | Use Case                          |
|--------------|--------------------------------------------------|-----------------------------------|
| Automatic    | Scheduled backups (Bronze/Silver/Gold policies)  | Regular data protection           |
| Manual       | On-demand backup taken by user                   | Before deployment or changes      |


Custom policy is also automatic (scheduled); the only difference is that we define the backup schedule ourselves.




# OCI Custom Backup Policy 


## Steps to create Custom Backup Policy

1. Create Backup Policy
- Go to Storage → Block Volumes → Backup Policies
- Click Create Backup Policy
- Enter:
      - Name
      - Compartment
      - (Optional) Cross-region copy
- Click on Create Backup Policy



<img width="1918" height="792" alt="image" src="https://github.com/user-attachments/assets/6b7f7a3c-8b9a-4c71-a975-ed2c69d321c4" />

<img width="1918" height="735" alt="image" src="https://github.com/user-attachments/assets/bb3720fa-5083-4e05-8409-26f1d8abc360" />

<img width="1918" height="752" alt="image" src="https://github.com/user-attachments/assets/ef99c05c-f15a-4f84-97e8-bfd8fd883b3a" />

<img width="1918" height="730" alt="image" src="https://github.com/user-attachments/assets/75ac98bf-698c-41b7-9f06-51718c63390d" />

<img width="1918" height="760" alt="image" src="https://github.com/user-attachments/assets/5337cad4-5de6-4aee-9cd6-b4fe1e20ea1a" />

🔹 2. Add Backup Schedule

Schedule is added after policy creation

- Open the created policy
- Click Add Schedule

<img width="1918" height="716" alt="image" src="https://github.com/user-attachments/assets/ab5ecafc-9bc0-4b1d-afdb-adc4cdc00db1" />

Configure:
- Schedule Type → Daily / Weekly / Monthly
(Only one at a time, but multiple schedules can be added)
- Backup Type
Incremental (Recommended)
→ Takes backup of only changed data since last backup
→ Faster and uses less storage

Full Backup

→ Takes complete backup every time
→ Slower and consumes more storage
- Time Zone →
Time Zone
Regional Data Center Time (Recommended)
→ Uses your local region time (e.g., IST in India)
→ Easier to understand and manage
UTC
→ Universal time standard, can be confusing in daily operations
- Hours of the Day →
→ Defines backup time (e.g., 2 AM daily)
- Retention (Days) →
→ Defines how long backup is stored (e.g., 7 days)

3. Add Multiple Schedules If you want
Use Add Schedule again to add:
Daily + Weekly + Monthly

<img width="1868" height="679" alt="image" src="https://github.com/user-attachments/assets/b1744886-8440-4f15-b691-e82d3a1015da" />



<img width="1912" height="415" alt="image" src="https://github.com/user-attachments/assets/a7a24de3-1c4a-41ae-b4d8-17399ad77859" />

<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/1d95022c-4d46-4eb0-a264-6d7f7a662b09" />

4. Attach Policy to Block Volume
- Go to Storage → Block Volumes
- Open your Block Volume
- Click Edit Block Volume
- Select your Custom Backup Policy from dropdown
- Click Update

<img width="1596" height="662" alt="image" src="https://github.com/user-attachments/assets/6c124674-c20b-481d-975b-fbf5b3b684f4" />

<img width="1592" height="756" alt="image" src="https://github.com/user-attachments/assets/173752cb-601d-47b9-a38a-c72f4e40072d" />


<img width="1536" height="732" alt="image" src="https://github.com/user-attachments/assets/0a831a42-b8f7-4791-9967-e80ab4e1b28e" />

🔹 Key Points
- A volume can have only one backup policy at a time
- Existing backups are not deleted when policy is changed
- Backups run automatically based on:
     - Schedule
     - Retention rules

👉 “In OCI, a custom backup policy is created, schedules are added, and then the policy is attached to a block volume to enable automated backups.”












