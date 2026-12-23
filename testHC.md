
# OCI Custom Logging + Service Connector Hub + Object Storage

## 1. Objective

The objective of this lab is to configure an end-to-end application logging pipeline in Oracle Cloud Infrastructure (OCI).

We will:

1. Create a Compute Instance.
2. Create a Dynamic Group.
3. Configure IAM permissions.
4. Create an application log file on the Compute Instance.
5. Configure OCI Logging Agent to collect application logs.
6. Create a Log Group and Custom Log.
7. Verify logs in OCI Logging.
8. Create a Service Connector Hub.
9. Configure OCI Logging as the Source and Object Storage as the Target.
10. Verify that logs are automatically delivered to Object Storage.

## 2. What is OCI Service Connector Hub?

OCI Service Connector Hub is a fully managed OCI service that connects different OCI services and moves data between them.

It is commonly used to collect, process, and deliver data such as logs.

For example:

- OCI Logging → Object Storage
- OCI Logging → Streaming

### Why do we use Service Connector Hub?

- To automatically transfer logs from OCI Logging to Object Storage.
- To centralize log storage.
- To retain logs for auditing and troubleshooting.
- To avoid manually downloading logs from OCI Logging.
- To integrate supported OCI services.

### Main Components

A Service Connector consists of three main components:

**1. Source**

Defines where the data comes from.

In our lab:
- Source Service: OCI Logging
- Source: Our Custom Application Log

**2. Task (Optional)**

Defines what processing should be performed before delivering data to the target.

Examples:
- Filtering records.
- Selecting specific log data.
- Supported data transformations.

We did not configure any additional task in this lab.

**3. Target**

Defines where the data should be delivered.

In our lab:
- Target Service: Object Storage
- Bucket: app-logs-bucket

## 3. Lab Architecture

```text
+-----------------------------+
|       OCI Compute           |
|        test-dg-os           |
|                             |
| /var/log/myapp/             |
| application.log             |
+--------------+--------------+
               |
               | Logging Agent
               v
+-----------------------------+
|        OCI Logging          |
|                             |
| Log Group:                  |
| Compute-App-Logs            |
|                             |
| Custom Log:                 |
| test-dg-application-log     |
+--------------+--------------+
               |
               v
+-----------------------------+
|   Service Connector Hub     |
|                             |
| Source: OCI Logging         |
| Task: Optional / Not Used   |
| Target: Object Storage      |
+--------------+--------------+
               |
               v
+-----------------------------+
|      Object Storage         |
|                             |
| Bucket: app-logs-bucket     |
+-----------------------------+
```

# 4. Step-by-Step Implementation

## Step 1: Create a Compute Instance

We created a Compute Instance in OCI.

Instance details:

| Parameter | Value |
|---|---|
| Instance Name | test-dg-os |
| Operating System | Oracle Linux Server 9.8 |
| Region | Ashburn (us-ashburn-1) |
| Subnet | Public Subnet |
| Compartment | Hub_Network_compartment |

We connected to the instance using PuTTY.

### Verify Operating System

Run:

```bash
cat /etc/os-release
```

Output confirmed:

```text
PRETTY_NAME="Oracle Linux Server 9.8"
```

Check Python:

```bash
python3 --version
```

Check curl:

```bash
curl --version
```

## Step 2: Create a Dynamic Group

Navigate to:

Identity & Security → Domains / Identity → Dynamic Groups

Create a Dynamic Group.

Details:

| Parameter | Value |
|---|---|
| Name | App-Compute-DG |
| Compartment | Tenancy |
| Matching Rule | Instance OCID-based rule |

We added our Compute Instance to this Dynamic Group using its Instance OCID.

Example matching rule:

```text
instance.id = 'YOUR_INSTANCE_OCID'
```

This Dynamic Group identifies the Compute Instance that will participate in the Logging Agent configuration.

## Step 3: Configure IAM Policy for OCI Logging

The Logging Agent needs permission to send application logs to OCI Logging.

Navigate to:

Identity & Security → Policies → Create Policy

Policy Compartment:

Hub_Network_compartment

Policy statement:

```text
Allow dynamic-group App-Compute-DG to use log-content in compartment Hub_Network_compartment
```

This permission allows the Compute Instance in the Dynamic Group to send log content to OCI Logging.

**Important:** This is the Logging permission. It is different from the Object Storage permission explained later.

## Step 4: Create an Application Log Directory and File

Connect to the Compute Instance using PuTTY.

Create a directory:

```bash
mkdir -p /var/log/myapp
```

Create the application log file and add initial entries:

```bash
cat > /var/log/myapp/application.log <<EOF
$(date) - Application started successfully
$(date) - Database connection successful
$(date) - Application health check passed
EOF
```

Verify the file:

```bash
cat /var/log/myapp/application.log
```

We successfully created three initial application log entries.

## Step 5: Generate Application Logs Continuously

Now we will create a shell script that generates a new log entry every 10 seconds.

Create the script:

```bash
cat > /root/generate-logs.sh <<'EOF'
#!/bin/bash

while true
do
  echo "$(date) - Application is running successfully" >> /var/log/myapp/application.log
  sleep 10
done
EOF
```

Give execute permission:

```bash
chmod +x /root/generate-logs.sh
```

Run the script in the background:

```bash
nohup /root/generate-logs.sh >/tmp/generate-logs.out 2>&1 &
```

Verify continuously generated logs:

```bash
tail -f /var/log/myapp/application.log
```

A new log entry should appear every 10 seconds.

Press Ctrl + C to exit the live log display.

Note: The background script will continue running.

## Step 6: Verify Logging Agent Configuration

Initially, the Logging Agent plugin was enabled, but the agent configuration for collecting our application log file had not yet been applied.

Enabling the plugin alone does not define which application log file should be collected.

We therefore needed to create a Logging Agent Configuration.

Navigate to:

Observability & Management → Logging → Agent Configurations

Create an Agent Configuration.

Configuration details:

| Parameter | Value |
|---|---|
| Configuration Name | App-Log-Agent-Config |
| Host Group Type | Dynamic Group |
| Host Group | App-Compute-DG |
| Input Type | Log Path |
| Log Path | /var/log/myapp/application.log |
| Destination Log Group | Compute-App-Logs |
| Destination Custom Log | test-dg-application-log |

The Host Group tells OCI which Compute Instances should use this configuration.

The Log Path tells the Logging Agent which application file to collect.

The destination identifies where the collected log records should be stored in OCI Logging.

## Step 7: Create a Log Group

Navigate to:

Observability & Management → Logging → Log Groups

Select the compartment:

Hub_Network_compartment

Create a Log Group:

```text
Name: Compute-App-Logs
Compartment: Hub_Network_compartment
```

A Log Group is a logical container used to organize multiple logs.

Every OCI Logging log must belong to a Log Group.

## Step 8: Create a Custom Log

Navigate to:

Observability & Management → Logging → Logs

Select the compartment:

Hub_Network_compartment

Click:

Create Custom Log

Configuration:

```text
Log Group: Compute-App-Logs

Log Name: test-dg-application-log

Compartment: Hub_Network_compartment
```

During the custom log creation workflow, we configured the Agent Configuration as well.

The Agent Configuration connects:

- Dynamic Group: App-Compute-DG
- Application Log Path: /var/log/myapp/application.log
- Destination Log Group: Compute-App-Logs
- Destination Custom Log: test-dg-application-log

This configuration tells the Logging Agent which instance to collect logs from, which file to monitor, and where to send the records.

## Step 9: Verify Agent Configuration Status

Navigate to:

Observability & Management → Logging → Agent Configurations

Select:

App-Log-Agent-Config

Check its status and configuration details.

We verified that the configuration was Active.

Important:

Active status confirms that the configuration is enabled. It does not, by itself, prove that application log records are being ingested.

We must also verify actual log ingestion.

## Step 10: Verify Logs in OCI Logging

Navigate to:

Observability & Management → Logging → Logs

Select the compartment:

Hub_Network_compartment

Open:

test-dg-application-log

Select:

Explore Log / Search

Set the time range:

Last 1 hour

We verified that the application log messages were appearing in OCI Logging.

Example:

```text
Application started successfully
Database connection successful
Application health check passed
Application is running successfully
```

At this point, the first part of our pipeline was working:

```text
Compute Instance
      |
      v
Application Log File
      |
      v
Logging Agent
      |
      v
OCI Logging
```

# 5. Configure Object Storage

## Step 11: Create an Object Storage Bucket

Navigate to:

Storage → Object Storage & Archive Storage → Buckets

Click Create Bucket.

Bucket details:

| Parameter | Value |
|---|---|
| Bucket Name | app-logs-bucket |
| Compartment | Hub_Network_compartment |
| Region | Ashburn |

Create the bucket.

This bucket will be the destination for our application logs.

# 6. Configure Service Connector Hub

## Step 12: Create a Service Connector

Navigate to:

Observability & Management → Logging → Connectors

Select the compartment:

Hub_Network_compartment

Click:

Create Connector

Configure the following:

### Source

```text
Source Service: Logging

Compartment: Hub_Network_compartment

Log Group: Compute-App-Logs

Log: test-dg-application-log
```

The source is the custom application log that is already receiving records from our Compute Instance.

### Task (Optional)

We left the Task section blank.

We did not need any additional filtering or transformation for this lab.

### Target

```text
Target Service: Object Storage

Compartment: Hub_Network_compartment

Bucket: app-logs-bucket
```

### Connector Settings

We left connector log tracking disabled for this test.

The connector's Batch Time was configured as:

```text
420000 milliseconds = 7 minutes
```

This means log delivery can happen in batches. Therefore, the object may not appear immediately after generating a new log entry.

Create the connector and verify that it is enabled.

## Step 13: Test the Complete Pipeline

Now we will generate a specific test message from the Compute Instance.

Run:

```bash
echo "$(date) - SERVICE CONNECTOR HUB TEST SUCCESS" >> /var/log/myapp/application.log
```

This writes a new message into our application log file.

### Verify in OCI Logging

Open:

Logging → Logs → test-dg-application-log → Explore Log

Verify that the new message appears:

```text
SERVICE CONNECTOR HUB TEST SUCCESS
```

### Verify in Object Storage

Wait for the connector batch delivery.

Navigate to:

Storage → Object Storage & Archive Storage → Buckets

Open:

app-logs-bucket → Objects

We verified that Service Connector Hub had delivered log objects to the bucket.

The bucket showed an object/prefix associated with the Service Connector and a test-log.txt object.

The Service Connector-generated objects contained our collected log records.

# 7. Download and Understand the Logs

## Step 14: Download the Log Object

Open:

Object Storage → app-logs-bucket → Objects

Select the log object and download it.

The downloaded data may be compressed or packaged in an archive.

We downloaded the ZIP file and extracted it.

After extraction, we found multiple JSON records.

These records contained the actual application messages along with OCI metadata.

## Step 15: Understand the JSON Log Structure

Example structure:

```json
{
  "id": "unique-log-record-id",
  "time": "2026-12-22T08:02:18.894Z",
  "oracle": {
    "compartmentid": "compartment-ocid",
    "instanceid": "instance-ocid",
    "loggroupid": "log-group-ocid",
    "logid": "log-ocid"
  },
  "source": "test-DG-OS",
  "subject": "/var/log/myapp/application.log",
  "type": "com.oraclecloud.logging.custom.Application-Log-Input",
  "data": {
    "message": "Application is running successfully",
    "tailed_path": "/var/log/myapp/application.log"
  }
}
```

### Important JSON Fields

| Field | Description |
|---|---|
| id | Unique identifier of the log record |
| time | Timestamp of the log event |
| oracle | OCI-related metadata |
| source | Name of the source instance |
| subject | Original application log file path |
| type | Type of log event |
| data.message | Actual application log message |
| data.tailed_path | Original log file path |

The actual application log message is available inside:

```text
data.message
```

The other fields provide useful metadata for troubleshooting, auditing, and tracing the source of the log.

### Why Are There So Many Repeated Messages?

In our lab, we intentionally created a shell script that generates the same success message every 10 seconds.

That is why we see multiple repeated entries.

In a real production environment, application logs contain different events such as:

- Application started
- Database connection established
- API request received
- Authentication failed
- Connection timeout
- Application error

Operations teams filter logs by timestamp, severity, application, and source to investigate issues.

# 8. Additional IAM Configuration – Direct Compute Access to Object Storage

During this lab, we also created a Dynamic Group and an IAM Policy for direct Compute Instance access to Object Storage.

Dynamic Group:

```text
App-Compute-DG
```

Policy:

```text
Allow dynamic-group App-Compute-DG to manage objects in compartment Hub_Network_compartment
```

This permission is intended for a separate use case:

Compute Instance → Object Storage directly using Instance Principal authentication.

It is not the permission that authorizes Service Connector Hub to move logs.

The two access paths are different:

**Logging Agent permission:**

```text
Allow dynamic-group App-Compute-DG to use log-content in compartment Hub_Network_compartment
```

**Direct Object Storage permission:**

```text
Allow dynamic-group App-Compute-DG to manage objects in compartment Hub_Network_compartment
```

The first allows the instance to send logs to OCI Logging.

The second allows the instance to access Object Storage directly.

Service Connector Hub also requires its own appropriate IAM permissions to read from the Logging source and write to the Object Storage target.

# 9. OCI CLI Installation (Additional Practice)

Initially, OCI CLI was not installed on our Compute Instance.

We checked:

```bash
oci --version
```

Initially, the output was:

```text
-bash: oci: command not found
```

We installed OCI CLI on Oracle Linux 9.8:

```bash
dnf -y install oraclelinux-developer-release-el9
dnf install -y python39-oci-cli
```

Verify installation:

```bash
oci --version
```

Output:

```text
3.99.0
```

OCI CLI was successfully installed.

We can test Instance Principal authentication separately:

```bash
oci os ns get --auth instance_principal
```

This command checks whether the Compute Instance can retrieve the Object Storage namespace using its instance identity.

# 10. Final Result

We successfully configured an end-to-end application logging pipeline.

```text
Compute Instance
      |
      v
Application Log File
      |
      v
OCI Logging Agent
      |
      v
OCI Logging
      |
      v
Service Connector Hub
      |
      v
Object Storage Bucket
(app-logs-bucket)
      |
      v
Download and Extract
      |
      v
JSON Log Records
```

### What We Achieved

- Created a Compute Instance.
- Created a Dynamic Group.
- Configured IAM permissions for Logging.
- Created an application log file.
- Generated application logs every 10 seconds.
- Configured the Logging Agent.
- Created a Log Group.
- Created a Custom Log.
- Verified log ingestion in OCI Logging.
- Created an Object Storage bucket.
- Configured Service Connector Hub.
- Configured Logging as the source.
- Configured Object Storage as the target.
- Verified log delivery in Object Storage.
- Downloaded and extracted the log data.
- Inspected the JSON records and identified the actual application message.

# 11. What is Apache Kafka?

Apache Kafka is an open-source distributed event-streaming platform.

It is used to publish, store, and consume large volumes of real-time events or messages.

For example, in an e-commerce application:

- Customer places an order.
- Payment is completed.
- Order is shipped.
- Order is cancelled.

These events can be published to Kafka and consumed by multiple applications.

### Main Kafka Components

**Producer:**

An application that sends messages or events to Kafka.

**Topic:**

A logical category where messages are stored.

**Broker:**

A Kafka server that stores and serves messages.

**Consumer:**

An application that reads messages from Kafka topics.

### Kafka Architecture

```text
Application
     |
     v
Producer
     |
     v
Kafka Topic
     |
     v
Kafka Broker
     |
     v
Consumer
```

### Service Connector Hub vs Kafka

| Service Connector Hub | Apache Kafka |
|---|---|
| OCI-managed service integration | Distributed event-streaming platform |
| Moves data between supported OCI services | Streams events between producers and consumers |
| Commonly used for log delivery | Commonly used for real-time event processing |
| Example: Logging → Object Storage | Example: Order events → Multiple consumers |

**In simple words:**

Service Connector Hub is used to move data between supported OCI services, whereas Kafka is used to stream and process real-time events at scale.
















<img width="1923" height="817" alt="image" src="https://github.com/user-attachments/assets/f7cfc948-6f9c-428b-b37c-2acd20a86a07" />

<img width="1677" height="730" alt="image" src="https://github.com/user-attachments/assets/ca0ab660-559f-447f-81c5-4e420a73fc27" />

<img width="1677" height="730" alt="image" src="https://github.com/user-attachments/assets/0a686989-754b-400d-b88b-534450dda413" />

This means the plugin is enabled, but the agent configuration for log collection has not been applied yet. Therefore, your application's log file is not currently being collected automatically in OCI Logging.

We now need to create a Logging Agent Configuration, in which we will specify which log file needs to be collected.

According to Oracle, in Custom Logs Monitoring, which machine and which file will be collected is defined in the Agent Configuration.


<img width="1922" height="692" alt="image" src="https://github.com/user-attachments/assets/0f83aa16-00cc-493c-be4f-b57d01fbd4bb" />

<img width="1917" height="751" alt="image" src="https://github.com/user-attachments/assets/1bfc64d2-2f4d-4140-8ac7-bf8adad2610a" />

After this, we will create a custom log and configure the Agent Configuration along with it. In this:

Host Group: App-Compute-DG

Log path: our application's log file

Destination: Compute-App-Logs

This configuration tells the agent which file to collect from which instance and send to OCI Logging.

Now we will create a Custom Log inside this same Log Group. This will be the place where the application logs coming from your Compute Instance are stored.

Step 2: Creating a Custom Log
In the OCI Console:

Open Logging → Logs.

Select the compartment Hub_Network_compartment.

Click Create custom log.

In Log Group, select Compute-App-Logs.

Set the Log Name to: test-dg-application-log

Compartment: Hub_Network_compartment

Click Next.

Later in this Oracle Console wizard, you will also get the option to create an Agent Configuration.

<img width="1921" height="587" alt="image" src="https://github.com/user-attachments/assets/80a75332-19d1-4959-a3fa-7cd2be822163" />

<img width="1917" height="775" alt="image" src="https://github.com/user-attachments/assets/69d23101-9907-467c-86c3-12f7b6850a85" />

<img width="1912" height="657" alt="image" src="https://github.com/user-attachments/assets/e9990f44-130e-4216-a2a2-fb857f1fa2ef" />

<img width="1910" height="262" alt="image" src="https://github.com/user-attachments/assets/7f191586-f62e-40f8-ba34-14d301254e7f" />

According to Oracle documentation, you select an existing Dynamic Group in the Agent Configuration; there is no need to create a new domain.

## One more important thing: the Logging Agent also needs permission to send logs. For this, we will need to add the following policy later:

<img width="1897" height="187" alt="image" src="https://github.com/user-attachments/assets/504ba997-82c1-40ae-baa9-e21c3396b720" />

<img width="1376" height="178" alt="image" src="https://github.com/user-attachments/assets/3ca2adad-7d82-44ff-b0f1-320c63aec1ca" />

<img width="1907" height="675" alt="image" src="https://github.com/user-attachments/assets/d7c10428-5709-4136-8d92-aef727550615" />


<img width="1917" height="652" alt="image" src="https://github.com/user-attachments/assets/4b9965a8-5618-4d03-95a0-22a08ba9b3e4" />

<img width="1917" height="606" alt="image" src="https://github.com/user-attachments/assets/80eca730-0ade-4d7a-8b05-aafbc1122186" />

<img width="1917" height="652" alt="image" src="https://github.com/user-attachments/assets/2ef44efb-b933-41a8-9a00-b4d6d5668052" />


Now the next task is to create a dummy application on our Compute Instance that continuously generates logs.

Step 1: Create a log file on the instance
In the OCI Console, the status of the test-dg-os instance should be Running.

Run these commands in its terminal:

~~~
mkdir -p /var/log/myapp

cat > /var/log/myapp/application.log <<EOF
$(date) - Application started successfully
$(date) - Database connection successful
$(date) - Application health check passed
EOF

cat /var/log/myapp/application.log
~~~


This will create the first three log entries for our dummy application.

For now, just do this much and send the output. After that, we will create a small script that writes a new log entry every 10 seconds. Then we will verify in OCI Logging whether the agent is collecting the logs or not.

<img width="802" height="356" alt="image" src="https://github.com/user-attachments/assets/f069351b-5143-4558-9b67-ea498be537ca" />

Three log entries have also been written successfully in this.

Step 2: Generate logs continuously
Now we will create a small shell script that will write a new entry to the application log every 10 seconds.

Run these commands in the same PuTTY terminal:

Create the script

~~~
cat > /root/generate-logs.sh <<'EOF'
#!/bin/bash

while true
do
  echo "$(date) - Application is running successfully" >> /var/log/myapp/application.log
  sleep 10
done
EOF
~~~

<img width="1232" height="266" alt="image" src="https://github.com/user-attachments/assets/1f241621-e763-487d-a3a2-6e90efeea33c" />

## 2. give Execute permission 

~~~
chmod +x /root/generate-logs.sh
~~~

## 3. Run in the Background 

~~~
nohup /root/generate-logs.sh >/tmp/generate-logs.out 2>&1 &
~~~

## 4. Check it

~~~
tail -f /var/log/myapp/application.log
~~~

<img width="1307" height="382" alt="image" src="https://github.com/user-attachments/assets/b477a02b-b2fa-467a-8d45-a9a233df4f7e" />


Now a new entry should appear every 10 seconds.

Press Ctrl + C to exit. This will not stop the background script. Then we will check in OCI Logging whether our Logging Agent is collecting these entries or not.


Step 3: Verify in the OCI Console

1. Open the OCI Console.

1. Go to Observability & Management → Logging → Agent Configurations.

1. Select the compartment Hub_Network_compartment.

1. Open App-Log-Agent-Config.

1. Check its Status and Details.

We need to verify that the configuration is Active and that the agent is collecting the logs.

<img width="1917" height="616" alt="image" src="https://github.com/user-attachments/assets/a68eb810-00be-4970-979b-33bc895d6e4f" />

But the Active status right now only means that the configuration is active. We also need to verify the actual log ingestion.

Step 4: Check logs in OCI Logging
In the OCI Console:

1. Open Observability & Management → Logging → Logs.

1. Select the compartment Hub_Network_compartment.

1. Find test-dg-application-log.

1. Open that log.

1. Open the Explore Log or Search option.

In the time range, select Last 1 hour.

<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/f52dfa0b-e454-499e-b8fc-e97c0d1aa2bd" />

<img width="1587" height="567" alt="image" src="https://github.com/user-attachments/assets/28f45c98-688b-4f80-ad6b-52c3833d12da" />


This means our first part is working completely:
Compute Instance → Log File → OCI Logging Agent → OCI Logging

Now we will build the second part: Service Connector Hub → Object Storage. With this, these logs will be sent to the bucket automatically.

## Step 5: Create Connector
Go to the OCI Console:

1. Observability & Management → Logging → Connectors

1. Select the compartment: Hub_Network_compartment

1. Click Create connector.


<img width="1917" height="637" alt="image" src="https://github.com/user-attachments/assets/55bed4d7-691b-4619-b0e5-11941b1f9ce8" />


<img width="1917" height="630" alt="image" src="https://github.com/user-attachments/assets/41368cee-5427-4d7c-9cc2-30d0bf9e8ade" />

<img width="1807" height="607" alt="image" src="https://github.com/user-attachments/assets/ad017418-1ff6-4899-92c4-3e6ef0db73d3" />

<img width="1917" height="612" alt="image" src="https://github.com/user-attachments/assets/d12c6024-f896-4a13-aaad-d8bd3c5d915c" />


We will leave Task (optional) blank for now. We don't need to do any filtering or transformation at the moment.

Enable logs: Leave Logs disabled for now. If needed later, we can enable connector tracking.

<img width="1917" height="415" alt="image" src="https://github.com/user-attachments/assets/c7ce932e-3e54-459e-9d56-9c61f674a1a9" />

<img width="1922" height="612" alt="image" src="https://github.com/user-attachments/assets/6305f8c3-dfbc-42fa-b6f9-27bb03017b8f" />

<img width="1670" height="810" alt="image" src="https://github.com/user-attachments/assets/c3a6dabb-495f-4dfb-af95-4afafcd20fb9" />

Now let's do the final practical test.

Step 1. Go to your Compute Instance in PuTTY and run this command:

~~~
echo "$(date) - SERVICE CONNECTOR HUB TEST SUCCESS" >> /var/log/myapp/application.log
~~~


Step 2. Go to OCI Logging, open Explore Log, and verify the new entry.

Step 3. Wait a little while. The Batch time in your Connector is 420000 ms, which is 7 minutes. Therefore, it may take some time to see the delivery in Object Storage.

Step 4. Open Object Storage → Buckets → app-logs-bucket → Objects.

You should see the new object/file there.

<img width="1917" height="755" alt="image" src="https://github.com/user-attachments/assets/218c3828-e368-4415-9921-37e0babad706" />

<img width="1660" height="652" alt="image" src="https://github.com/user-attachments/assets/ecaea1af-ab3e-4691-a8ce-68b6de1185d5" />

<img width="1667" height="716" alt="image" src="https://github.com/user-attachments/assets/01765d20-b3f2-492e-80f0-a4b76dbfafe7" />

logs are generating here in zip you can download and then extract the file then see the logs.

