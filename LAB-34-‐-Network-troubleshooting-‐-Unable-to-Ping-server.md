<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Unable to Ping Server – Network Troubleshooting in OCI</h1><h2>Issue Description</h2><p>Sometimes in Oracle Cloud Infrastructure (OCI), servers are not reachable using <code inline="">ping</code>.</p><p>This issue usually occurs because ICMP traffic is blocked in the Security List or Network Security Group (NSG).</p><p>By default, OCI controls inbound and outbound traffic using Security Rules.<br>If the required ICMP rule is missing or deleted, the server will not respond to ping requests.</p><p>In this practical, we will troubleshoot the issue by creating a custom Security List and manually allowing ICMP traffic.</p><hr><h1>Steps to Create Custom Security List for Ping Access</h1><h2>Step 1: Login to OCI Console</h2><ul><li><p>Open OCI Console</p></li><li><p>Navigate to:</p></li></ul><pre><code class="language-text">Networking → Virtual Cloud Networks (VCN)
</code></pre><hr><h2>Step 2: Open the Required VCN</h2><ul><li><p>Select your VCN</p></li><li><p>Navigate to:</p></li></ul><pre><code class="language-text">Security → Security Lists
</code></pre><hr><h2>Step 3: Remove Existing ICMP Rule (Optional for Troubleshooting)</h2><ul><li><p>Open the default Security List</p></li><li><p>Delete the existing ICMP ingress rule if available</p></li></ul><p>This will simulate the issue where the server becomes unreachable through ping.</p><hr><h2>Step 4: Create a New Custom Security List</h2><p>Click:</p><pre><code class="language-text">Create Security List
</code></pre><h3>Provide Details</h3>
Field | Value
-- | --
Name | Custom-Ping-SL
Compartment | Select your compartment

<p>Click:</p><pre><code class="language-text">Add Ingress Rule
</code></pre><hr><h2>Step 6: Attach Security List to Subnet</h2><ul><li><p>Navigate to:</p></li></ul><pre><code class="language-text">Subnet → Security Lists
</code></pre><ul><li><p>Remove the old Security List if required</p></li><li><p>Attach the new custom Security List</p></li><li><p>Save the changes</p></li></ul><hr><h2>Step 7: Test Connectivity</h2><p>Run the following command from your local machine or another server:</p><pre><code class="language-bash">ping &lt;Public-IP&gt;
</code></pre><h3>Example</h3><pre><code class="language-bash">ping 129.x.x.x
</code></pre><p>If the ICMP rule is configured correctly, the server will respond successfully.</p><hr><h1>Expected Result</h1><ul><li><p>Server becomes reachable using ping</p></li><li><p>ICMP traffic is successfully allowed through the custom Security List</p></li></ul><hr><h1>Conclusion</h1><p>The server was not reachable because ICMP traffic was blocked in the Security List.</p><p>After creating a custom Security List and allowing ICMP ingress traffic, the ping issue was resolved successfully.</p><p>This troubleshooting is commonly used in OCI networking practicals and real-time cloud administration tasks.</p></body></html><!--EndFragment-->
</body>
</html>

Steps to create security list
1. Go to Networking click on VCN select the network compartment and click on security option

<img width="1918" height="530" alt="image" src="https://github.com/user-attachments/assets/cab34d00-1a06-4657-b8d0-7f627579cc41" />

<img width="1588" height="470" alt="image" src="https://github.com/user-attachments/assets/17603149-04b5-4cf7-8152-bcb0483d1b4f" />

<img width="1592" height="635" alt="image" src="https://github.com/user-attachments/assets/618ccd0e-cb48-44f1-b8a5-0e89c3810df8" />

<img width="1592" height="731" alt="image" src="https://github.com/user-attachments/assets/a8dceb98-fdea-430f-93a3-f4377370eed3" />

2. Click on 'create security list' and give the name of Security list and click on create security list

<img width="1918" height="753" alt="image" src="https://github.com/user-attachments/assets/5e5ac691-206d-4b85-86cc-2dcb29d00d22" />

3. A custom Security List (SL) has been created successfully.

<img width="1590" height="752" alt="image" src="https://github.com/user-attachments/assets/dfbe8e25-8a56-42d8-b26a-423daf77843c" />

4. Now attach the custom Security List (SL) to the public subnet and remove the default Security List. This helps avoid conflicts, as the subnet may otherwise have multiple security rules applied and it can become unclear which rules are allowing or blocking the traffic. Using only the required custom Security List makes the network configuration cleaner and easier to manage.

Under the Hub Network, go to the Subnets tab and select the subnet named Public Subnet Hub-Network

<img width="1592" height="762" alt="image" src="https://github.com/user-attachments/assets/eda25908-aa77-4a7a-85e8-059d6c0ab0b9" />

<img width="1593" height="741" alt="image" src="https://github.com/user-attachments/assets/eea20598-b2d6-4026-bcaa-49f0685d59de" />

5. Under Public Subnet Hub-Network select the tab security and click on add security list

<img width="1597" height="760" alt="image" src="https://github.com/user-attachments/assets/6af8bcff-8ac7-4097-8908-f9196a523775" />

6. Now from the dropdown select the custom security list that you have created and click on add security list

<img width="1912" height="751" alt="image" src="https://github.com/user-attachments/assets/10674009-d814-4a9a-b11d-26b722944f99" />

7. Now Custom security list has been added to the public subnet

<img width="1595" height="752" alt="image" src="https://github.com/user-attachments/assets/572d2a03-3ee0-4979-8c5b-46795a5c0310" />

8. Now remove the default Security list

<img width="1577" height="685" alt="image" src="https://github.com/user-attachments/assets/e589c8f0-a51c-42cc-b146-854bedeb158b" />

<img width="1592" height="713" alt="image" src="https://github.com/user-attachments/assets/e3898353-f9b7-41cd-b9ec-189a6b6e2dcc" />

9. Default security list has been removed now

<img width="1591" height="732" alt="image" src="https://github.com/user-attachments/assets/cf061656-3c64-4c8a-a48b-b868874936bd" />

10. Let's try to establish PuTTY connectivity.

As shown below, the connectivity is not working because the default Security List associated with the Public Subnet `Hub-Network` was deleted, and the newly attached Security List does not contain the required ingress rules.

<img width="812" height="511" alt="image" src="https://github.com/user-attachments/assets/8edf3b0c-5ecf-4ced-8e62-ecac5a710805" />

11. Now we will add an ingress rule to allow incoming traffic.

Navigate to the custom Security List (SL) and add the required ingress rule.

12. Navigate to security rules and click on add Ingress rule

<img width="1585" height="747" alt="image" src="https://github.com/user-attachments/assets/41994459-e983-47b0-99ef-8b6d81a7949a" />

13. The Source CIDR should be the IP address or network range from which access to the server needs to be allowed. Select the TCP protocol and specify Port 22, which is used to establish an SSH connection.

<img width="1917" height="620" alt="image" src="https://github.com/user-attachments/assets/0e196d7e-84fe-4297-9116-40c4ed14681f" />

<img width="1912" height="756" alt="image" src="https://github.com/user-attachments/assets/006d812c-2a92-4821-a3f7-d3dc5c87a887" />

14. Now, let's try reconnecting using PuTTY. As shown below, the connectivity is working successfully.

<img width="813" height="511" alt="image" src="https://github.com/user-attachments/assets/2eef0dd7-7880-44ac-b945-0472991e249a" />


15. Let's try to ping Google. As shown below, the request is failing because only inbound traffic has been allowed, while outbound traffic is still blocked.

<img width="816" height="517" alt="image" src="https://github.com/user-attachments/assets/449a3442-a863-46e2-a4f5-2a173092acce" />


16. Now, let's add an egress rule to allow outgoing traffic.

Set the Destination CIDR to `0.0.0.0/0` to allow traffic to all IP addresses, and select the ICMP protocol to permit ping traffic.

<img width="1590" height="742" alt="image" src="https://github.com/user-attachments/assets/44005eb1-d9f8-4592-b8aa-5bb2fbf0d3f8" />

<img width="1918" height="750" alt="image" src="https://github.com/user-attachments/assets/633f2dc2-19f0-44ac-a0fd-96fedcb61473" />


17. Now, let's try pinging Google again. As shown below, the connectivity is working successfully. However, some packet loss can be observed because the network connection was temporarily interrupted when outbound traffic was blocked.

<img width="817" height="518" alt="image" src="https://github.com/user-attachments/assets/89de3bad-9b87-4f05-b52f-2669fd86a82b" />


18. Now, let's try pinging again. As shown below, there is no packet loss because outbound traffic is already allowed, resulting in uninterrupted network connectivity.

<img width="1660" height="908" alt="image" src="https://github.com/user-attachments/assets/af9b5e28-6b84-4963-b650-d165b2733808" />






























