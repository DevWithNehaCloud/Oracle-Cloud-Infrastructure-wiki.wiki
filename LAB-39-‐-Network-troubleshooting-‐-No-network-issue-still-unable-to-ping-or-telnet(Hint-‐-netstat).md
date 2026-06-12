---

## 📋 1. Scenario Overview
The lab environment consists of two cloud instances configured to test network connectivity and application accessibility:

* **Source Server (User App Server):** Used to access the application and initiate connectivity tests.
* **Destination Server (Prod App Server):** Hosts the web application and services requests on Port 80.

---

## ❌ 2. Issue Description
* **Problem:** The User App Server is unable to establish a connection to the Prod App Server over **Port 80**.
* **Initial Symptom:** Running a `telnet` command from the source server resulted in a **"Connection Refused"** error:
    ```bash
    telnet <Destination_IP> 80
    # Output: Connection refused
    ```

---

## 🔍 3. Troubleshooting Workflow & Root Cause Analysis
To resolve the issue, a systematic troubleshooting approach was followed to identify whether the blocker was at the **Application layer**, **OS Firewall layer**, or **Network/Cloud Security layer**.

### Summary of Actions Taken:
1.  **Service Verification:** Checked if any application was actively listening on Port 80 using the `netstat` command.
2.  **Service Remediation:** Discovered no web service was running; installed and started **Apache Web Server (HTTPD)** to listen on Port 80.
3.  **Cloud Security Alignment:** Configured OCI **Ingress and Egress Security Rules** to permit traffic over Port 80.
4.  **OS-Level Firewall Update:** Added Port 80 to the Linux host firewall (`firewalld`) to allow incoming connections.
5.  **Final Validation:** Verified that the `telnet` connection successfully established from the source to the destination server.

---

## 🚀 4. Step-by-Step Implementation & Commands

                   
<img width="1408" height="381" alt="image" src="https://github.com/user-attachments/assets/652e148d-58e5-459c-a522-493093e03f8f" />



In this scenario, the user is unable to connect to the application server using its IP address on port 80.



<img width="711" height="417" alt="image" src="https://github.com/user-attachments/assets/b7114f04-bf9d-4142-8af0-2228163a6a3e" />




Note: Before performing any troubleshooting steps, check the Network Path Analyzer to identify where the connectivity issue is occurring.

There are three main steps to resolve this issue:



# Step 1: Verify Application Status

First, check whether the application is running and actively listening on port 80 on the server. This confirms that the service is available and ready to accept incoming connections.




~~~
netstat -plan | grep -i 80
~~~

As we can see, the application is not running and is not listening on port 80.

<img width="965" height="799" alt="image" src="https://github.com/user-attachments/assets/08a32f18-ed91-471e-a7e0-672ca4221504" />

<img width="976" height="847" alt="image" src="https://github.com/user-attachments/assets/e2506990-40fa-4708-aa86-d768acd80a41" />



Next, we will check whether the application service is running and functioning correctly.




~~~
systemctl status httpd
~~~

If not, we will start the application.
<img width="1020" height="130" alt="image" src="https://github.com/user-attachments/assets/21b07a6d-11ef-4edb-a102-ce56f8ea335a" />


~~~
systemctl start httpd
~~~
~~~
systemctl status httpd
~~~

Now application is active.

<img width="1276" height="452" alt="image" src="https://github.com/user-attachments/assets/16d96208-26c9-48a6-89ae-f1fe8b22aeb7" />


Now, verify again whether the application is listening on port 80.


~~~
netstat -plan | grep -i 80
~~~

application is now listening on port 80.

<img width="1637" height="629" alt="image" src="https://github.com/user-attachments/assets/91f7a124-2245-4cd5-b113-14f272fefdda" />



This completes the first troubleshooting step. Now run the Telnet command again to verify whether the application server's IP address is reachable on the specified port.


~~~
telnet 10.0.0.126 80
~~~

<img width="550" height="91" alt="image" src="https://github.com/user-attachments/assets/51becef2-a5e8-4f6d-af1a-ad6595cd502a" />


If not, proceed to the next step.

# Step 2: Verify Network Firewall Rules

Check the subnet's Security List and confirm that an ingress rule for TCP port 80 exists on the destination server.

If the rule is missing, add:

An Ingress Rule on the destination subnet allowing TCP port 80 from the source subnet CIDR.
An Egress Rule on the source subnet allowing traffic to the destination subnet on TCP port 80.

<img width="1586" height="445" alt="image" src="https://github.com/user-attachments/assets/4bc7f6a1-0940-4ac0-b205-f4c52801ac41" />
<img width="1586" height="379" alt="image" src="https://github.com/user-attachments/assets/8b44b009-e138-4bb6-b48d-b36a16a80b9b" />



This ensures that traffic is permitted in both directions.

This completes the second troubleshooting step. Ask the user to run the Telnet command again to verify whether the application server's IP address is now reachable on the specified port.

<img width="671" height="92" alt="image" src="https://github.com/user-attachments/assets/a45760e3-d629-42b8-b5c7-2b6425ea1226" />



If not, proceed to the next step


# Step 3: Review the Application Server Firewall

Run the following command to verify whether port 80 is allowed through the server firewall.


~~~
firewall-cmd --list-ports
~~~

As we can see, 80 port is not added

<img width="591" height="66" alt="image" src="https://github.com/user-attachments/assets/879f0fdc-7345-4401-9e80-4e1fd891753c" />



Now, add port 80 to firewall and reload the firewall configuration.

~~~
firewall-cmd --permanent --zone=public --add-port=80/tcp
~~~
<img width="1006" height="77" alt="image" src="https://github.com/user-attachments/assets/54db32f3-b5ac-4c5f-9448-9d4f2c88b01d" />


~~~
systemctl reload firewalld
~~~

<img width="574" height="66" alt="image" src="https://github.com/user-attachments/assets/f050f389-3535-416a-b4be-ec0aa291e1cb" />

Now, run the firewall status command again to verify that port 80 has been successfully added and is allowed.

~~~
firewall-cmd --list-ports
~~~

<img width="631" height="68" alt="image" src="https://github.com/user-attachments/assets/e8f6eae7-5f60-4fcd-bea2-e089ae54fffa" />


Finally, run the telnet command again to confirm that the application server's IP address is reachable on port 80.

~~~
telnet 10.0.0.126 80
~~~

Now successfully connect to the destination server's application on port 80.


<img width="759" height="130" alt="image" src="https://github.com/user-attachments/assets/828ca2d6-3a52-4a96-88fe-d57d89757f91" />



