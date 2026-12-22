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

