Performance Monitoring and Alerting in OCI (CPU & Memory)
Overview

In Oracle Cloud Infrastructure (OCI), monitoring helps you track the health and performance of your compute instances. You can monitor metrics like CPU and memory usage and set alerts to get notified when thresholds are exceeded.

Key Components

1. Monitoring Service

OCI provides a built-in Monitoring Service to collect and analyze metrics such as:

CPU utilization
Memory usage
Network traffic

2. Metrics for Compute Instances
CPU Utilization
Measures how much CPU is being used.
Available by default in OCI.

Example:
80% CPU usage means high workload on instance.
Memory Utilization
Shows how much RAM is being used.
Requires enabling OS Management / Monitoring agent.

Example:
90% memory usage may cause performance issues.
Creating Alarms (Alerting)

What is an Alarm?

An alarm monitors a metric and triggers a notification when a condition is met.

Example Alerts
CPU Alert
Condition: CPU Utilization > 80% for 5 minutes
Action: Send email notification
Memory Alert
Condition: Memory Usage > 85%
Action: Trigger alert to admin
Notifications

OCI uses the Notifications Service to send alerts via:

Email
SMS
Slack / HTTPS
Best Practices
Set realistic thresholds (avoid too many alerts)
Monitor both CPU and memory together
Use dynamic groups + policies for automation
Enable monitoring agent for detailed metrics
Review alarms regularly
Simple Example

Imagine a web server:

CPU spikes to 90%
Alarm triggers
You receive email
You scale instance or fix issue
Summary

Performance monitoring in OCI ensures:

Better resource utilization
Early issue detection
Improved application reliability


## Steps to create performance monitoring and CPU alerts

1.Navigate to burger menu select compute and go to instances

<img width="1303" height="717" alt="image" src="https://github.com/user-attachments/assets/6dda0aac-9734-4d4f-9419-a5521c8f0ec9" />


2.Select the instance that you have created

<img width="1918" height="678" alt="image" src="https://github.com/user-attachments/assets/657df054-eb0d-41d6-8228-cf42aa405cf7" />


3.Inside the instance go to monitoring tab

<img width="1918" height="832" alt="image" src="https://github.com/user-attachments/assets/36d82e17-dcaf-44a2-b227-47040f5e58cf" />


4.Now in the Monitoring tab, click on the three dots in the CPU Utilization section and select the option to create an alarm on this query. 

<img width="1918" height="858" alt="image" src="https://github.com/user-attachments/assets/2d97335e-873f-4c0b-889e-6d2dd0de4571" />



5. While creating the alarm in OCI, enter the alarm name, add a brief summary, and verify the metric description to ensure it matches the selected CPU utilization metric.

<img width="1918" height="768" alt="image" src="https://github.com/user-attachments/assets/1fd2c402-abf3-47dc-823e-41ddf72e73c1" />
<img width="1918" height="397" alt="image" src="https://github.com/user-attachments/assets/c5019597-03ed-442a-9fe5-776d3dd73aea" />




6.Select the appropriate notification topic to specify who should receive the alert when the alarm is triggered. Once selected, click Save Alarm to finalize and create the alarm.

<img width="1918" height="798" alt="image" src="https://github.com/user-attachments/assets/ad770245-ab10-4fd2-a2d0-ddc8ae532616" />

<img width="1471" height="658" alt="image" src="https://github.com/user-attachments/assets/7e50a08c-3a2d-4074-81ef-c5cd3f8980e1" />

<img width="987" height="555" alt="image" src="https://github.com/user-attachments/assets/adfaea23-5bec-4f8d-86cb-8f20990189a2" />

<img width="1881" height="758" alt="image" src="https://github.com/user-attachments/assets/d4c2c870-5613-4587-ab70-1fe7387cb91c" />
<img width="1875" height="726" alt="image" src="https://github.com/user-attachments/assets/9e3b65ba-b660-454f-8f49-5365b8ece84b" />

6. To see the alarm that you have created navigate to burger menu click on observability and management then click on Monitoring.

<img width="1917" height="745" alt="image" src="https://github.com/user-attachments/assets/67b6706a-00ff-4122-b2dd-98e95c90f0cf" />

<img width="1507" height="696" alt="image" src="https://github.com/user-attachments/assets/938b22fb-ad86-4a1f-85eb-f642b59d488e" />

<img width="1913" height="732" alt="image" src="https://github.com/user-attachments/assets/dae52a5f-a18f-4751-a261-fb3bd6774fea" />


🔹 CPU Load Testing & Alert Verification (OCI)
🔸 Objective

👉 “CPU load was artificially increased using background processes, and verified using top and uptime commands. Alarm was triggered when CPU crossed threshold and returned to OK state after load normalization.”

🔹 Steps to Increase CPU Load
1. Connect to Instance
Login to the instance using PuTTY (SSH)
2. Generate CPU Load using Python

Run the following command:

python3 -c "while True: pass"

👉 This command runs an infinite loop and continuously consumes CPU.



<img width="1918" height="878" alt="image" src="https://github.com/user-attachments/assets/803cd7a9-c06c-4b27-b96b-043ca0547659" />



3. Increase Load Further (Optional)
Run the same command multiple times (2–4 times) in separate sessions or background
This increases CPU utilization above threshold (e.g., 70–80%)
🔹 Verify CPU Usage
1. Check CPU Utilization
top

👉 Displays real-time CPU usage


[Run to check high CPU usage from top command]

2. Check Load Average (LR)
uptime

👉 Shows system load average

Example:

load average: 2.00, 1.80, 1.50


[Run uptime command showing load average]

🔹 Stop CPU Load
pkill -f python3

👉 Stops all running Python processes

🔹 Alarm Verification

- When CPU usage crosses threshold:
- Alarm state → FIRING
- When CPU returns to normal:
- Alarm state → OK

<img width="1286" height="692" alt="image" src="https://github.com/user-attachments/assets/a1b1decb-bb2d-447d-ba88-8da15bb50a09" />

<img width="1246" height="628" alt="image" src="https://github.com/user-attachments/assets/7186998b-eb95-423a-a0d0-a4bca557b26f" />

<img width="1497" height="721" alt="image" src="https://github.com/user-attachments/assets/5eac1766-ac66-4d0c-8be8-5d8459e34248" />

<img width="1227" height="756" alt="image" src="https://github.com/user-attachments/assets/77378651-619f-4aef-9b0c-f138e154ab9c" />


🔹 Key Concept
Python infinite loop is a reliable method to simulate CPU load
Multiple executions increase CPU usage further
Monitoring alarms validate system performance thresholds
🔹 Conclusion

CPU load testing helps ensure that OCI monitoring and alerting are working correctly. By simulating high utilization and verifying alarm states, we can confirm system reliability and responsiveness.

















