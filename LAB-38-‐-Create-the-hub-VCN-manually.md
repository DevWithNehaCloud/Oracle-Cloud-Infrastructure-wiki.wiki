

# VCN Manual Setup: Public Subnet, Security Configuration, Internet Gateway, Route Table, and Instance Deployment

### This lab demonstrates how to manually configure a VCN from scratch by creating and integrating all the required networking components, including a Public Subnet, Security List, Internet Gateway, Route Table, and Compute Instance. Once the setup is complete, connectivity tests are performed to validate the network configuration and ensure the instance is accessible.



### 📌 Important Architectural Note: Resource Lifecycle Management

* **Deletion (Bottom-Up Approach):** When destroying the infrastructure, always follow a **bottom-up approach** (delete from the most dependent resource to the independent one). 
  * *Sequence:* Compute Instance ➡️ Subnets ➡️ Custom Security Lists / Route Tables ➡️ Internet Gateway ➡️ VCN.
* **Creation (Top-Down Approach):** When provisioning the infrastructure from scratch, always follow a **top-down approach** (create independent foundational resources first so they can be attached to subsequent ones).
  * *Sequence:* VCN ➡️ Internet Gateway ➡️ Custom Security List ➡️ Custom Route Table (with rules) ➡️ Public Subnet ➡️ Compute Instance.


# Create a Custom VCN

Since the VCN that was automatically created by OCI has been deleted, we will now create our own custom VCN.

1. Navigate to Networking → Virtual Cloud Networks (VCN) and click Create VCN.

<img width="1588" height="640" alt="image" src="https://github.com/user-attachments/assets/c4fbdabd-62b5-411a-be4d-ea9b265d22d6" />

2. Enter the VCN Name and IPv4 CIDR Block, then click Create VCN to provision the Virtual Cloud Network.

<img width="1918" height="757" alt="image" src="https://github.com/user-attachments/assets/d2290245-3068-4e55-9745-40046eea2e5a" />

Add tag also

<img width="1918" height="757" alt="image" src="https://github.com/user-attachments/assets/ec692ad2-a43a-4cbd-a0bc-c619e0ad7478" />

3. As shown below, the hub-network VCN has been successfully created.

<img width="1591" height="797" alt="image" src="https://github.com/user-attachments/assets/92b34b50-87f3-4003-8b83-5763fbf85e9e" />

4. Now, we will add all the networking components required for the server to communicate within and outside the VCN.

Create Networking Components
Create a Custom Internet Gateway
Create a Custom Route Table (RT)
Create a Custom Security List (SL)
Create a Custom Internet Gateway


5. The first step is to create a custom Internet Gateway, which will enable internet connectivity for resources deployed within the VCN.
<img width="1588" height="428" alt="image" src="https://github.com/user-attachments/assets/3b9340f9-0abe-4ad1-858a-785dc1e7345b" />

<img width="1918" height="747" alt="image" src="https://github.com/user-attachments/assets/14927e54-0dd0-4985-80c2-2bc56b21016c" />

<img width="1592" height="707" alt="image" src="https://github.com/user-attachments/assets/e3b4b296-905c-459c-b990-fb6b2d0b641b" />

6. After creating the Internet Gateway, the next step is to create a Custom Security List (SL). The Security List acts as a virtual firewall and controls the inbound (Ingress) and outbound (Egress) traffic for resources within the subnet.

Navigate to Networking → Virtual Cloud Networks (VCN) → hub-network → Security Lists, and click Create Security List. Enter the required details and create the Security List.

<img width="1587" height="673" alt="image" src="https://github.com/user-attachments/assets/b37bfd50-4365-42c2-a918-0b35fd99e3e6" />

<img width="1918" height="827" alt="image" src="https://github.com/user-attachments/assets/a25dfd19-af81-49d3-bf8a-d3db2c304a56" />

Create a Custom Route Table (RT)

After creating the Custom Security List, the next step is to create a Custom Route Table (RT). A Route Table defines how traffic is routed from the subnet to destinations inside or outside the VCN.

7. Navigate to Networking → Virtual Cloud Networks (VCN) → hub-network → Route Tables, and click Create Route Table. Provide the required details and create the Route Table. 

<img width="1591" height="720" alt="image" src="https://github.com/user-attachments/assets/23017029-7915-43ba-9ec8-1d602555c237" />

<img width="1911" height="756" alt="image" src="https://github.com/user-attachments/assets/0275d6bc-95cb-41b6-9615-edc4402c3254" />

custom RT has been created.

<img width="1590" height="712" alt="image" src="https://github.com/user-attachments/assets/c2336da9-553d-474e-ad80-c61095819831" />

Once created, you can add route rules to direct traffic through the appropriate gateway, such as the Internet Gateway.

<img width="1590" height="707" alt="image" src="https://github.com/user-attachments/assets/da00c334-0aa0-4e94-ab19-c62bd3f5280f" />

<img width="1918" height="751" alt="image" src="https://github.com/user-attachments/assets/2421cd47-6f4c-4028-b54c-bcdf092617fb" />

The route rule has been successfully added to the custom route table, and the custom route table is now configured to route traffic according to the specified destination and target.

<img width="1587" height="752" alt="image" src="https://github.com/user-attachments/assets/59b6d3b9-120f-4d1a-acc5-9096de7955ee" />

## Create a Public Subnet

After creating the Internet Gateway, Security List, and Route Table, the next step is to create a Public Subnet.

8. Navigate to hub-network VCN → Subnets, and click Create Subnet. Provide the required subnet details and proceed with the subnet creation. Once created, the subnet can be associated with the appropriate Route Table and Security List to enable public connectivity.


<img width="1592" height="696" alt="image" src="https://github.com/user-attachments/assets/63001edc-a004-444d-825b-a573b5506f4e" />

<img width="1916" height="655" alt="image" src="https://github.com/user-attachments/assets/3c274936-9c74-4906-acf5-8db535eecc54" />

<img width="1912" height="550" alt="image" src="https://github.com/user-attachments/assets/d063d8d0-0f6a-44fb-af22-5363773d82c2" />

<img width="1918" height="545" alt="image" src="https://github.com/user-attachments/assets/91f0735b-35a9-400a-b572-64f2a2670716" />

<img width="1913" height="642" alt="image" src="https://github.com/user-attachments/assets/fe1ae379-3a63-4a96-b510-c5fa9c20ebb7" />

public subnet has been created successfully now.

<img width="1587" height="748" alt="image" src="https://github.com/user-attachments/assets/a2ddcffe-0378-4d25-b362-b5e47791d165" />

Configure Security Rules and Validate the VCN

Next, we need to add the required Ingress and Egress security rules to the Security List so that traffic from the source can reach the server and the server can communicate with external networks.

9. Adding Ingress and Egress security rules

<img width="1532" height="630" alt="image" src="https://github.com/user-attachments/assets/91d73d04-d040-4ba9-b435-934958ac4f12" />

<img width="1918" height="645" alt="image" src="https://github.com/user-attachments/assets/f11df37b-d821-485c-b555-3b6c33ef6c74" />

<img width="1910" height="737" alt="image" src="https://github.com/user-attachments/assets/51d33690-83ec-4b89-b22b-b7dca6ff34d9" />

Ingress and Egress security rules has been defined

<img width="1585" height="392" alt="image" src="https://github.com/user-attachments/assets/8005c181-27b6-42e4-84ae-63b7a600ca1b" />
<img width="1507" height="57" alt="image" src="https://github.com/user-attachments/assets/b57d69e0-f3c3-46d9-bf93-821004786645" />


<img width="1222" height="367" alt="image" src="https://github.com/user-attachments/assets/dc81b279-93b1-48e8-93bc-f44d958ac1df" />


Once the security rules are configured:

Create a compute instance in the public subnet.
Verify that the instance is associated with the correct Security List and Route Table.
Test network connectivity to validate that the VCN has been configured correctly.

This validation can be performed using connectivity tests such as ping, SSH, or telnet (for specific ports), depending on the security rules that have been configured.

<img width="1595" height="632" alt="image" src="https://github.com/user-attachments/assets/a6b5d5dd-e600-4734-bede-8fd373ab31d6" />

<img width="867" height="640" alt="image" src="https://github.com/user-attachments/assets/83530b90-d000-477b-9d18-08f8352a6fa8" />

We have successfully completed the VCN setup, created an instance, and verified the configuration by logging in to the server.

























