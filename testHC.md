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
