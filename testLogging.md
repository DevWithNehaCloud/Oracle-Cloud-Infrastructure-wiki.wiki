
<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>OCI VCN Flow Logs – Configuration, Monitoring &amp; Network Troubleshooting</span></h1><h2><span>1. What are VCN Flow Logs in OCI?</span></h2><p><span>VCN Flow Logs are used to monitor and analyze network traffic flowing through Virtual Cloud Network (VCN) resources in Oracle Cloud Infrastructure (OCI).</span></p><p><span>They capture information about network traffic, such as:</span></p><ul><li><p><span>Source IP Address</span></p></li><li><p><span>Destination IP Address</span></p></li><li><p><span>Source Port</span></p></li><li><p><span>Destination Port</span></p></li><li><p><span>Network Protocol (TCP, UDP, etc.)</span></p></li><li><p><span>Traffic Disposition (ACCEPT or REJECT)</span></p></li><li><p><span>Number of Bytes</span></p></li><li><p><span>Number of Packets</span></p></li><li><p><span>Timestamp</span></p></li></ul><p><span>VCN Flow Logs help cloud administrators monitor network traffic, identify rejected connections, investigate suspicious connection attempts, and troubleshoot network connectivity issues.</span></p><p><strong><span>Example:</span></strong></p><p><span>If an application server cannot communicate with a database server, Flow Logs can help us investigate whether the traffic is being accepted or rejected at the monitored network point.</span></p><div><hr></div><h2><span>2. VCN Flow Logs Configuration – Practical Steps</span></h2><p><span>Before enabling VCN Flow Logs, we need to configure the following components:</span></p><ol start="1"><li><p><span>Flow Log Capture Filter</span></p></li><li><p><span>Log Group</span></p></li><li><p><span>Flow Log</span></p></li></ol><h3><span>Step 1: Create a Flow Log Capture Filter</span></h3><p><span>A Flow Log Capture Filter defines which network traffic should be captured in the Flow Logs.</span></p><p><span>It allows us to configure traffic filtering rules.</span></p><p><strong><span>Configuration options:</span></strong></p><ul><li><p><span>Sampling Rate: Defines the percentage of traffic to be sampled.</span></p></li><li><p><span>Rule Order / Sequence: Defines the order in which filtering rules are evaluated.</span></p></li><li><p><span>Traffic Disposition: Specifies whether to capture ACCEPT or REJECT traffic, depending on the available options.</span></p></li><li><p><span>Include / Exclude: Defines whether matching traffic should be included or excluded.</span></p></li><li><p><span>Source IPv4 CIDR / IPv6 Prefix: Specifies the source IP range.</span></p></li><li><p><span>Destination IPv4 CIDR / IPv6 Prefix: Specifies the destination IP range.</span></p></li><li><p><span>IP Protocol: Specifies the network protocol.</span></p></li></ul><p><strong><span>Lab Configuration:</span></strong></p><ul><li><p><span>Source IPv4 CIDR: </span><code><span>0.0.0.0/0</span></code></p></li><li><p><span>Destination IPv4 CIDR: </span><code><span>0.0.0.0/0</span></code></p></li><li><p><span>Rule Action: Include</span></p></li><li><p><span>Sampling Rate: 100%, where available</span></p></li><li><p><span>Protocol: All protocols, where available</span></p></li></ul><p><span>This configuration is intended to capture matching traffic from all IPv4 source and destination ranges.</span></p><h3><span>Step 2: Create a Log Group</span></h3><p><span>A Log Group is a logical container used to organize and manage logs in OCI Logging.</span></p><p><span>We created a Log Group named:</span></p><p><code><span>Logging-Lab-Group</span></code></p><p><span>The Flow Logs are stored inside this Log Group.</span></p><p><strong><span>Why do we need a Log Group?</span></strong></p><ul><li><p><span>To organize logs.</span></p></li><li><p><span>To manage related logs together.</span></p></li><li><p><span>To simplify log searching and monitoring.</span></p></li><li><p><span>To maintain a structured logging environment.</span></p></li></ul><h3><span>Step 3: Enable VCN Flow Logs</span></h3><p><span>After creating the Capture Filter and Log Group, we enable Flow Logs for the required VCN.</span></p><p><strong><span>Configuration:</span></strong></p><ul><li><p><span>Log Name: </span><code><span>My-VCN-FlowLog_1</span></code></p></li><li><p><span>Log Group: </span><code><span>Logging-Lab-Group</span></code></p></li><li><p><span>Capture Filter: Previously created Flow Log Capture Filter</span></p></li><li><p><span>Resource: Selected VCN</span></p></li></ul><p><span>After enabling Flow Logs, the log status becomes </span><strong><span>Active</span></strong><span>.</span></p><p><span>OCI starts collecting the configured network traffic records.</span></p><p><strong><span>Important:</span></strong><span> Flow Logs provide visibility into network traffic. They do not automatically block or allow traffic. Traffic enforcement is handled by network security configurations such as Security Lists and NSGs.</span></p><div><hr></div><h2><span>3. Generate ACCEPT Traffic Using PuTTY</span></h2><p><span>After enabling Flow Logs, we connected to the Compute Instance through PuTTY using SSH.</span></p><p><span>We generated outbound HTTPS traffic using the following command:</span></p><pre><code><span>curl -I https://www.oracle.com</span></code></pre><p><strong><span>Command Explanation:</span></strong></p><ul><li><p><code><span>curl</span></code><span>: Used to communicate with a remote server.</span></p></li><li><p><code><span>-I</span></code><span>: Retrieves HTTP response headers.</span></p></li><li><p><code><span>https://www.oracle.com</span></code><span>: Remote website accessed using HTTPS.</span></p></li></ul><p><strong><span>Output:</span></strong></p><pre><code><span>HTTP/2 200</span></code></pre><p><strong><span>What does HTTP 200 mean?</span></strong></p><p><span>HTTP 200 means the HTTP request was successful.</span></p><p><span>It indicates that:</span></p><ol start="1"><li><p><span>DNS resolution succeeded.</span></p></li><li><p><span>TCP connection was established with the remote server on destination port 443.</span></p></li><li><p><span>TLS handshake completed successfully.</span></p></li><li><p><span>The remote server returned a successful HTTP response.</span></p></li></ol><p><span>This confirms that outbound HTTPS connectivity from our Compute Instance was working.</span></p><h3><span>Understanding the Network Traffic</span></h3><p><span>Example Flow Log records:</span></p><pre><code><span>ACCEPT TCP 10.0.0.3 Port 57556 → 23.192.114.92 Port 443

ACCEPT TCP 23.192.114.92 Port 443 → 10.0.0.3 Port 57556</span></code></pre><p><strong><span>Explanation:</span></strong></p><ul><li><p><code><span>10.0.0.3</span></code><span>: Private IP address of our Compute Instance.</span></p></li><li><p><code><span>57556</span></code><span>: Ephemeral source port used by the Compute Instance.</span></p></li><li><p><code><span>23.192.114.92</span></code><span>: Destination IP address of the remote server.</span></p></li><li><p><code><span>443</span></code><span>: HTTPS destination port.</span></p></li><li><p><code><span>ACCEPT</span></code><span>: Traffic was accepted at the monitored network point.</span></p></li></ul><p><span>The first record represents outbound HTTPS traffic, and the second represents the response traffic.</span></p><p><strong><span>Important:</span></strong><span> We did not configure an HTTPS Load Balancer or install an SSL certificate on our Compute Instance for this test.</span></p><p><span>The Compute Instance acted as an HTTPS client. The remote Oracle.com server provided its server certificate during the TLS handshake.</span></p><p><span>Also, inbound port 443 was not required for this outbound HTTPS connection. Outbound connectivity depends on the applicable Egress rules, and response traffic is handled according to the connection state and network security rules.</span></p><div><hr></div><h2><span>4. Generate REJECT Traffic Using PuTTY</span></h2><p><span>Next, we generated another network connection attempt using:</span></p><pre><code><span>curl --connect-timeout 5 -I http://www.oracle.com:8080</span></code></pre><p><strong><span>Command Explanation:</span></strong></p><ul><li><p><code><span>curl</span></code><span>: Sends a request to a remote server.</span></p></li><li><p><code><span>--connect-timeout 5</span></code><span>: Waits a maximum of 5 seconds to establish the connection.</span></p></li><li><p><code><span>http://www.oracle.com:8080</span></code><span>: Attempts to connect to the remote server on port 8080.</span></p></li></ul><p><strong><span>Output:</span></strong></p><pre><code><span>curl: (28) Failed to connect to www.oracle.com port 8080: Connection timed out</span></code></pre><p><span>This means the connection was not established within the configured timeout.</span></p><p><strong><span>Important:</span></strong><span> A connection timeout does not automatically mean OCI rejected the traffic. The remote server may not be listening on port 8080, or the traffic or response may have been filtered somewhere along the network path.</span></p><p><span>We then checked the Flow Logs to investigate the corresponding traffic records.</span></p><div><hr></div><h2><span>5. View ACCEPT and REJECT Records in OCI Logging</span></h2><p><span>After generating network traffic, we navigated to:</span></p><p><strong><span>OCI Console → Observability &amp; Management → Logging → Logs</span></strong></p><p><span>Then:</span></p><ol start="1"><li><p><span>Opened the Log Group containing our Flow Log.</span></p></li><li><p><span>Selected </span><code><span>My-VCN-FlowLog_1</span></code><span>.</span></p></li><li><p><span>Checked the required time range.</span></p></li><li><p><span>Opened the log records using the available log exploration/search option.</span></p></li></ol><p><span>We observed multiple ACCEPT and REJECT records.</span></p><h3><span>A. ACCEPT Records</span></h3><p><span>Example:</span></p><pre><code><span>ACCEPT TCP 10.0.0.3 Port 57556 → 23.192.114.92 Port 443

ACCEPT TCP 23.192.114.92 Port 443 → 10.0.0.3 Port 57556</span></code></pre><p><strong><span>Meaning:</span></strong></p><ul><li><p><span>The Compute Instance initiated an HTTPS connection to the remote server.</span></p></li><li><p><span>The remote server sent response traffic back.</span></p></li><li><p><span>The traffic was recorded as ACCEPT.</span></p></li></ul><p><span>This helped us verify the network traffic associated with our successful HTTPS request.</span></p><h3><span>B. REJECT Records</span></h3><p><span>Examples from our lab:</span></p><pre><code><span>REJECT TCP 79.124.59.82 Port 49890 → 10.0.0.3 Port 8083

REJECT TCP 69.5.169.204 Port 36151 → 10.0.0.3 Port 23377

REJECT TCP 40.80.204.134 Port 34463 → 10.0.0.3 Port 514</span></code></pre><p><strong><span>Meaning:</span></strong></p><ul><li><p><span>Different external public IP addresses attempted to connect to our Compute Instance.</span></p></li><li><p><span>They attempted to access different destination ports.</span></p></li><li><p><span>These traffic records were marked as REJECT.</span></p></li></ul><p><span>Such attempts may represent unsolicited connection attempts or Internet scanning activity.</span></p><p><span>We should not automatically classify every rejected connection as a confirmed security attack.</span></p><h3><span>ACCEPT vs REJECT</span></h3>
ACCEPT | REJECT
-- | --
Traffic was accepted at the monitored network point. | Traffic was rejected at the monitored network point.
Helps identify accepted network communication. | Helps identify rejected connection attempts.
Example: Outbound HTTPS traffic on port 443. | Example: Unwanted inbound connection attempts to different ports.
Useful for monitoring successful network-level traffic. | Useful for investigating network restrictions and suspicious attempts.

<h3><span>Simple Explanation</span></h3><p><strong><span>Network Path Analyzer (NPA):</span></strong></p><p><span>Checks whether connectivity is possible based on the configured network path and rules.</span></p><p><strong><span>VCN Flow Logs:</span></strong></p><p><span>Show the observed network traffic and whether it was recorded as ACCEPT or REJECT.</span></p><h3><span>Important Interview Point</span></h3><p><span>Both tools are complementary. They are not replacements for each other.</span></p><p><span>NPA helps us investigate the expected connectivity based on network configuration, while Flow Logs help us investigate actual observed traffic records.</span></p><div><hr></div><h2><span>8. Interview Questions and Answers</span></h2><h3><span>Q1. What are VCN Flow Logs in OCI?</span></h3><p><span>VCN Flow Logs are used to monitor and analyze network traffic in OCI. They capture details such as source IP, destination IP, ports, protocol, traffic disposition, bytes, and packets.</span></p><p><span>They help us troubleshoot network connectivity and investigate rejected traffic.</span></p><h3><span>Q2. How do you enable VCN Flow Logs?</span></h3><p><span>First, we create a Flow Log Capture Filter to define which traffic should be captured.</span></p><p><span>Next, we create a Log Group to organize the logs.</span></p><p><span>Then, we enable Flow Logs for the required VCN by selecting the Log Group and Capture Filter.</span></p><p><span>After enabling, we can view the network traffic records in OCI Logging.</span></p><h3><span>Q3. What is a Flow Log Capture Filter?</span></h3><p><span>A Capture Filter defines which network traffic should be captured.</span></p><p><span>We can configure source and destination CIDRs, protocol, traffic disposition, include/exclude rules, and sampling rate.</span></p><h3><span>Q4. What is the difference between ACCEPT and REJECT in Flow Logs?</span></h3><p><span>ACCEPT means the traffic was accepted at the monitored network point.</span></p><p><span>REJECT means the traffic was rejected at the monitored network point.</span></p><p><span>We use these records to investigate network communication and connectivity issues.</span></p><h3><span>Q5. How did you test VCN Flow Logs in your lab?</span></h3><p><span>I enabled VCN Flow Logs and generated outbound HTTPS traffic from my Compute Instance using:</span></p><pre><code><span>curl -I https://www.oracle.com</span></code></pre><p><span>I received HTTP 200, confirming successful HTTPS communication.</span></p><p><span>Then I checked OCI Logging and observed ACCEPT records for the HTTPS traffic.</span></p><p><span>I also observed REJECT records for connection attempts from different external IP addresses to various ports on my instance.</span></p><h3><span>Q6. What is the difference between Network Path Analyzer and VCN Flow Logs?</span></h3><p><span>Network Path Analyzer checks the configured network path and identifies possible connectivity issues based on routing and security configurations.</span></p><p><span>VCN Flow Logs monitor observed network traffic and show whether traffic is recorded as ACCEPT or REJECT.</span></p><p><span>Both tools are useful for network troubleshooting and complement each other.</span></p><h3><span>Q7. If an Application Server cannot connect to a Database Server, how will you troubleshoot?</span></h3><p><span>First, I will use Network Path Analyzer to check the expected connectivity between the Application Server and Database Server using their private IP addresses and the database port.</span></p><p><span>I will check the route tables, Security Lists, and NSGs for possible network configuration issues.</span></p><p><span>Next, I will check VCN Flow Logs to investigate the actual traffic records and see whether the traffic is ACCEPT or REJECT.</span></p><p><span>If the traffic is accepted but the application still cannot connect, I will check the database listener, database service, operating system firewall, and application/database logs.</span></p><h3><span>Q8. Does ACCEPT in Flow Logs mean the application is working successfully?</span></h3><p><span>No. ACCEPT means the network traffic was accepted at the monitored network point.</span></p><p><span>It does not guarantee that the application request or database query was successful. We also need to check application and database logs.</span></p><h3><span>Q9. Do we need an HTTPS Load Balancer or SSL certificate to run curl against Oracle.com?</span></h3><p><span>No. In this scenario, our Compute Instance acts as an HTTPS client and connects to the remote Oracle.com server on port 443.</span></p><p><span>The remote server provides its certificate during the TLS handshake. We do not need to configure an HTTPS Load Balancer or install a server certificate on our instance for this outbound request.</span></p><h3><span>Q10. Does removing Ingress port 80 affect outbound HTTPS connectivity?</span></h3><p><span>No. Ingress rules control incoming traffic to the instance.</span></p><p><span>Outbound HTTPS connectivity depends on the applicable Egress rules and DNS connectivity.</span></p><p><span>Therefore, removing the Ingress TCP port 80 rule does not by itself prevent the instance from initiating an outbound HTTPS request to port 443.</span></p><div><hr></div><h2><span>9. Practical Summary</span></h2><p><span>In this lab, we completed the following activities:</span></p><ol start="1"><li><p><span>Created a Flow Log Capture Filter.</span></p></li><li><p><span>Created a Log Group.</span></p></li><li><p><span>Enabled VCN Flow Logs.</span></p></li><li><p><span>Generated outbound HTTPS traffic from the Compute Instance using PuTTY.</span></p></li><li><p><span>Verified the HTTP 200 response from Oracle.com.</span></p></li><li><p><span>Generated another connection attempt to port 8080.</span></p></li><li><p><span>Opened the Flow Logs in OCI Logging.</span></p></li><li><p><span>Identified ACCEPT records for HTTPS traffic.</span></p></li><li><p><span>Identified REJECT records for external connection attempts.</span></p></li><li><p><span>Understood how Flow Logs help in real-world network troubleshooting.</span></p></li><li><p><span>Compared Network Path Analyzer with VCN Flow Logs.</span></p></li></ol><p><strong><span>Key Takeaway:</span></strong></p><p><span>Both Network Path Analyzer and VCN Flow Logs are useful for network troubleshooting, but they serve different purposes.

Network Path Analyzer checks the configured network path and identifies possible connectivity issues based on route tables, security lists, and NSGs.

VCN Flow Logs help us monitor observed network traffic and identify whether traffic is recorded as ACCEPT or REJECT.

In real-time troubleshooting, I can use Network Path Analyzer to check the expected connectivity and Flow Logs to investigate the actual traffic records.</span></p></body></html><!--EndFragment-->
</body>
</html>







## STEPS

<img width="892" height="285" alt="image" src="https://github.com/user-attachments/assets/cfb21a56-7164-4740-a8af-780f91c5db06" />

<img width="1534" height="609" alt="image" src="https://github.com/user-attachments/assets/79634b0b-eeee-4fb0-950d-57f467efc090" />

first create capture filter

<img width="1534" height="386" alt="image" src="https://github.com/user-attachments/assets/e4dff8de-c7bc-4737-abab-ee43c2a8f695" />

<img width="1450" height="426" alt="image" src="https://github.com/user-attachments/assets/69a105f3-eab9-4d8a-8ffb-e33d886b0f57" />

<img width="1534" height="529" alt="image" src="https://github.com/user-attachments/assets/29f5fda5-36e3-47f6-9efb-514509b78072" />

<img width="1534" height="422" alt="image" src="https://github.com/user-attachments/assets/31666585-f934-4af1-bf4b-e224e2bcc32d" />


click on enable flow log

<img width="1534" height="474" alt="image" src="https://github.com/user-attachments/assets/b3252a3c-1b2d-4685-b41e-8a5e0e4e06ed" />

<img width="1018" height="456" alt="image" src="https://github.com/user-attachments/assets/7517d7a3-3edb-40e2-8aa8-44bffc50323c" />

<img width="1226" height="637" alt="image" src="https://github.com/user-attachments/assets/3f018250-af34-492a-9798-35dc0bd30f99" />

<img width="1522" height="450" alt="image" src="https://github.com/user-attachments/assets/280cbe8b-a217-4895-8df1-f524ce650f6b" />

<img width="1534" height="633" alt="image" src="https://github.com/user-attachments/assets/4806b359-f603-4ded-ae24-77377939542a" />

<img width="1534" height="314" alt="image" src="https://github.com/user-attachments/assets/1712a089-6f49-43ca-abac-168e4d850e3e" />

<img width="1520" height="482" alt="image" src="https://github.com/user-attachments/assets/d564270c-8458-404b-8b10-a97f5b2c1f4d" />

now login to putty

and run the below command

~~~
curl -I https://www.oracle.com
~~~

<img width="965" height="578" alt="image" src="https://github.com/user-attachments/assets/f9b7b31c-6303-4a79-af38-072fe5753e3b" />

<img width="1010" height="274" alt="image" src="https://github.com/user-attachments/assets/f26b104f-ca09-468f-aa3b-2fc270d981f5" />

<img width="728" height="46" alt="image" src="https://github.com/user-attachments/assets/ab0d31f6-89ec-4488-a72a-8f83aa76017e" />

now checking the flow log in oci console

<img width="1534" height="472" alt="image" src="https://github.com/user-attachments/assets/723bf8fb-81d5-4f86-acdd-c7edd58d93ff" />

<img width="1340" height="653" alt="image" src="https://github.com/user-attachments/assets/f8946da2-3e0b-4551-9fa2-97ead4eff6ec" />


## Note: Real-Time Network Troubleshooting Scenario

Suppose the Application Team reports:

"Our application server is unable to connect to the database server on port 1521."

As an OCI Administrator, I would follow these troubleshooting steps:

### 1. Check Network Path Analyzer (NPA)

First, I will use OCI Network Path Analyzer to check whether connectivity is possible between the Application Server and Database Server.

I will provide the following details:

- Source IP: Application Server private IP
- Destination IP: Database Server private IP
- Destination Port: 1521
- Protocol: TCP

I will check the configured network path, route tables, Security Lists, and Network Security Groups (NSGs) to identify possible connectivity issues.

### 2. Check VCN Flow Logs

Next, I will check VCN Flow Logs for the relevant source IP, destination IP, destination port, and time range.

I will investigate whether the traffic is recorded as **ACCEPT** or **REJECT**.

- **ACCEPT:** Traffic was accepted at the monitored network point.
- **REJECT:** Traffic was rejected at the monitored network point.

This helps me investigate the actual network traffic and identify possible network security or connectivity issues.

### 3. Perform Server-Side Troubleshooting

If the traffic is ACCEPT but the application is still unable to connect, I will perform additional server-side checks.

I will verify:

- Whether the database listener is running.
- Whether the database service is available.
- Whether the database port 1521 is listening.
- Whether the operating system firewall allows the connection.
- Whether the application is using the correct database IP and port.
- Whether database logs show any connection errors.

**Conclusion:**

Network Path Analyzer helps me check the expected connectivity based on the configured network path and security rules, while VCN Flow Logs help me investigate the actual observed network traffic records.

Both tools are complementary and useful for real-time network troubleshooting in OCI.

<html>
<body>
<!--StartFragment--><html><head></head><body><h2><span>Note: OCI Load Balancer Access Logs and Error Logs</span></h2><h3><span>1. Load Balancer Logging</span></h3><p><span>When we create an OCI Load Balancer, we can enable two types of logs:</span></p><h4><span>A. Access Logs</span></h4><p><span>Access Logs capture information about client requests received by the Load Balancer.</span></p><p><span>They help us understand:</span></p><ul><li><p><span>Which HTTP/HTTPS requests reached the Load Balancer.</span></p></li><li><p><span>Client IP address.</span></p></li><li><p><span>Requested URL and HTTP method.</span></p></li><li><p><span>Which backend server handled the request.</span></p></li><li><p><span>HTTP response status code.</span></p></li><li><p><span>Request and response details, depending on the available log fields.</span></p></li></ul><p><span>Access Logs are useful for monitoring client requests, backend traffic distribution, and HTTP response status codes.</span></p><h4><span>B. Error Logs</span></h4><p><span>Error Logs capture Load Balancer-related errors and troubleshooting information.</span></p><p><span>They help us investigate issues such as:</span></p><ul><li><p><span>Backend communication errors.</span></p></li><li><p><span>Request processing errors.</span></p></li><li><p><span>Load Balancer-related connection issues.</span></p></li><li><p><span>Other errors reported by the Load Balancer.</span></p></li></ul><p><span>These logs are useful for identifying and troubleshooting Load Balancer issues.</span></p><h3><span>2. Use the Same Log Group</span></h3><p><span>In our lab, we have already created a Log Group named:</span></p><p><code><span>Logging-Lab-Group</span></code></p><p><span>When configuring Load Balancer Access Logs and Error Logs, we can select the same existing Log Group.</span></p><p><span>Both types of Load Balancer logs can be stored in this Log Group.</span></p><h3><span>3. Can We View VCN Flow Logs and Load Balancer Logs in the Same Log Group?</span></h3><p><span>Yes. We can use the same Log Group to organize different types of logs.</span></p><p><span>For example:</span></p>
Log Type | Information Available
-- | --
VCN Flow Logs | Network traffic disposition, such as ACCEPT and REJECT
Load Balancer Access Logs | Client requests, backend routing, and HTTP response details
Load Balancer Error Logs | Load Balancer-related errors and troubleshooting information

<p><strong><span>Important:</span></strong><span> These are separate log resources with different log formats and purposes. Storing them in the same Log Group does not combine them into one log or make their formats identical.</span></p><p><span>We can select the relevant log resource and search its records in OCI Logging.</span></p><h3><span>4. Real-Time Troubleshooting Scenario – HTTP 502 Bad Gateway</span></h3><p><span>Suppose the Application Team reports:</span></p><p><span>"Our application is returning HTTP 502 Bad Gateway."</span></p><p><span>As an OCI Administrator, I would follow these troubleshooting steps:</span></p><h4><span>Step 1: Check Load Balancer Access Logs</span></h4><p><span>I will check:</span></p><ul><li><p><span>Whether the client request reached the Load Balancer.</span></p></li><li><p><span>Which backend server received the request.</span></p></li><li><p><span>What HTTP response status was returned.</span></p></li><li><p><span>Whether requests are being distributed to the expected backend servers.</span></p></li></ul><h4><span>Step 2: Check Load Balancer Error Logs</span></h4><p><span>I will investigate whether any backend communication errors, connection issues, or request processing errors are recorded.</span></p><h4><span>Step 3: Check VCN Flow Logs</span></h4><p><span>I will check the relevant traffic between the Load Balancer and backend servers.</span></p><p><span>I will investigate whether the traffic is recorded as ACCEPT or REJECT and verify the source IP, destination IP, and backend port.</span></p><h4><span>Step 4: Perform Backend Server Troubleshooting</span></h4><p><span>I will verify:</span></p><ul><li><p><span>Whether the application service is running.</span></p></li><li><p><span>Whether the backend server is listening on the configured port.</span></p></li><li><p><span>Whether the operating system firewall allows the required traffic.</span></p></li><li><p><span>Whether the application is responding correctly.</span></p></li><li><p><span>Whether application logs show any errors.</span></p></li></ul><p><span>This approach helps us troubleshoot HTTP 502 issues at both the network level and the Load Balancer level.</span></p><h3><span>5. Important Configuration Point</span></h3><p><span>Enabling a Log Group alone does not automatically collect Load Balancer logs.</span></p><p><span>We must separately enable Access Logs and Error Logs in the Load Balancer logging configuration and select the appropriate Log Group.</span></p><p><span>Once enabled, the Load Balancer starts sending the respective log records to the selected Log Group.</span></p><p><strong><span>Key Takeaway:</span></strong></p><p><span>VCN Flow Logs help us investigate network traffic and identify ACCEPT or REJECT records.</span></p><p><span>Load Balancer Access Logs help us monitor client requests and backend responses.</span></p><p><span>Load Balancer Error Logs help us investigate Load Balancer-related errors.</span></p><p><span>Using all three together provides better visibility and helps us troubleshoot network and application connectivity issues in OCI.</span></p></body></html><!--EndFragment-->
</body>
</html>




# VTAP


<img width="1534" height="564" alt="image" src="https://github.com/user-attachments/assets/2aab39d8-448e-47aa-9c3b-6555a990f546" />


