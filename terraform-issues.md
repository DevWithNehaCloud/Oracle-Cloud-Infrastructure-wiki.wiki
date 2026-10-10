# OCI FastConnect to Azure ExpressRoute — Complete Step-by-Step Practical Lab

## 1. Lab Objective

The objective of this lab was to establish private network connectivity between Oracle Cloud Infrastructure (OCI) and Microsoft Azure using the Oracle–Azure Native Interconnect.

We configured OCI FastConnect, Azure ExpressRoute, BGP peering, DRG connectivity, route tables, security rules, and firewall settings. Finally, we verified connectivity by pinging the Azure private IP from OCI and the OCI private IP from Azure.

**Connectivity flow:**

OCI Compute Instance → OCI Subnet → OCI Route Table → DRG → FastConnect Virtual Circuit → Oracle–Azure Native Interconnect → ExpressRoute Circuit → Azure ExpressRoute Gateway → Azure VNet → Azure VM

> Important: BGP peering IP addresses are transit addresses used to establish routing sessions. They are different from the private IP addresses assigned to workload VMs.

---

## 2. Lab Architecture and IP Address Plan

### OCI Configuration

| Resource | Configuration |
|---|---|
| Region | US East (Ashburn), `us-ashburn-1` |
| OCI Compute Instance | `bastion-server` |
| OCI Private IP | `10.0.0.91` |
| OCI Workload Subnet | `10.0.0.0/25` |
| Subnet Gateway | `10.0.0.1` |
| Connectivity | FastConnect |
| Routing Component | Dynamic Routing Gateway (DRG) |
| Routing Protocol | BGP |

### Azure Configuration

| Resource | Configuration |
|---|---|
| Resource Group | `OCI-Azure-Migration-RG` |
| Region | East US |
| Virtual Network | `Azure-Hub-VNet` |
| Workload Subnet | `Workload-Subnet` |
| Workload Subnet CIDR | `10.10.1.0/24` |
| Gateway Subnet | `GatewaySubnet` |
| Gateway Subnet CIDR | `10.10.255.0/27` |
| Test VM | `Azure-Test-VM` |
| Test VM Private IP | `10.10.1.4` |
| NSG | `Azure-Test-VM-nsg` |
| ExpressRoute Circuit | `OCI-Azure-ExpressRoute` |
| ExpressRoute Gateway | `Azure-ExpressRoute-Gateway` |
| Gateway Connection | `OCI-Azure-Gateway-Connection1` |

**Note:** Verify the complete Azure VNet address space in the portal before reusing this lab. The workload and gateway subnet CIDRs above are the recorded subnet values.

### BGP Peering IP Addresses

These were the BGP IPv4 addresses entered for the FastConnect connection.

| Field | IP Address |
|---|---|
| Customer Primary BGP IPv4 Address | `192.168.100.2/30` |
| Oracle Primary BGP IPv4 Address | `192.168.100.1/30` |
| Customer Secondary BGP IPv4 Address | `192.168.100.6/30` |
| Oracle Secondary BGP IPv4 Address | `192.168.100.5/30` |

**Important:** These addresses belong to the BGP peering links. They are not the private IP addresses of either VM. The customer and Oracle ASNs must match the values configured in the actual circuit and provider setup; do not assume ASN values.

---

## 3. Step 1 — Sign In to the Azure Portal

1. Open the Azure portal: https://portal.azure.com
2. Sign in using your Microsoft account.
3. Select the correct Azure subscription.
4. Check whether an active subscription is available.
5. If you are using an Azure free account or trial, review the available credits, spending limits, and service eligibility.
6. Confirm that the selected subscription allows the required networking resources.

**Before starting:** Azure ExpressRoute and the Oracle–Azure interconnect may have service eligibility, region, subscription, and commercial requirements. Free credits do not automatically guarantee that every connectivity service is free.

---

## 4. Step 2 — Create an Azure Resource Group

1. In the Azure portal, search for **Resource groups**.
2. Click **Create**.
3. Select the appropriate subscription.
4. Enter the resource group name:

   `OCI-Azure-Migration-RG`

5. Select the region:

   `East US`

6. Click **Review + create**.
7. Click **Create**.
8. Open the resource group after deployment.

This resource group was used to organize the Azure resources for the lab.

---

## 5. Step 3 — Create the Azure Virtual Network

1. Search for **Virtual networks**.
2. Click **Create**.
3. Select the resource group:

   `OCI-Azure-Migration-RG`

4. Enter the VNet name:

   `Azure-Hub-VNet`

5. Select the region:

   `East US`

6. Configure an address space that does not overlap with the OCI network.
7. Create the VNet.

### Create the workload subnet

Inside the VNet, create the workload subnet with these recorded values:

- Subnet name: `Workload-Subnet`
- Subnet CIDR: `10.10.1.0/24`

This subnet hosts the Azure test VM.

### Why must CIDRs not overlap?

If both cloud networks use overlapping IP ranges, routing between them becomes ambiguous. Separate, non-overlapping address spaces are required for normal private-IP communication.

---

## 6. Step 4 — Create the Azure Test Virtual Machine

1. Search for **Virtual machines**.
2. Click **Create → Azure virtual machine**.
3. Select the resource group:

   `OCI-Azure-Migration-RG`

4. Enter the VM name:

   `Azure-Test-VM`

5. Select the region:

   `East US`

6. Select an available Linux image and an appropriately sized VM for the lab.
7. Configure authentication using an SSH public key or another supported method.
8. Under **Networking**, select:

- Virtual network: `Azure-Hub-VNet`
- Subnet: `Workload-Subnet`

9. Configure a public IP only if it is needed for administration. The cross-cloud ping test uses private IP addresses.
10. Review the estimated cost and click **Create**.
11. Wait for the deployment to finish.
12. Open the VM and go to **Networking** or **Network settings**.
13. Verify its private IP.

The recorded Azure VM private IP was:

`10.10.1.4`

### Record the VM networking details

- VM private IP
- NIC name
- Subnet
- Network Security Group (NSG)
- Operating system
- VNet name

The Azure VM is the endpoint used to test connectivity from Azure to OCI.

---

## 7. Step 5 — Configure the Azure Network Security Group

The NSG used in this lab was:

`Azure-Test-VM-nsg`

The NSG was associated with the Azure VM's network interface.

### Verify the NSG association

1. Open **Azure-Test-VM**.
2. Select **Networking**.
3. Open the network interface.
4. Check the **Network security group** field.
5. Confirm that `Azure-Test-VM-nsg` is associated with the NIC.

The recorded NSG overview showed zero associated subnets and one associated network interface. This means the NSG was attached to the VM NIC rather than directly to the subnet.

### Add an inbound ICMP rule

1. Open `Azure-Test-VM-nsg`.
2. Select **Inbound security rules**.
3. Click **Add**.
4. Configure the rule to allow ICMP traffic from OCI.

Recorded rule name:

`Allow-ICMP-From-OCI`

Recorded priority:

`310`

Configure or verify the rule as follows:

| Setting | Value |
|---|---|
| Source | IP Addresses |
| Source IP | `10.0.0.91/32` for the least-privilege test |
| Source port ranges | `*` |
| Destination | Azure VM or its private IP |
| Destination port ranges | `*` |
| Protocol | ICMP, if available as a selectable protocol |
| Action | Allow |
| Priority | `310` |
| Name | `Allow-ICMP-From-OCI` |

**Important:** The recorded source range was initially `10.0.0.0/25`. Verify the final rule in Azure. The `/32` value above limits the rule to the OCI test VM's private IP, `10.0.0.91`.

If the NSG interface does not offer ICMP as a selectable protocol, use the supported protocol option and rule configuration appropriate to the Azure portal. Do not assume that allowing TCP or UDP automatically allows ICMP.

---

## 8. Step 6 — Create the Azure GatewaySubnet

An ExpressRoute virtual network gateway requires a dedicated subnet named exactly:

`GatewaySubnet`

### Create the subnet

1. Open **Azure-Hub-VNet**.
2. Select **Subnets**.
3. Click **+ Subnet**.
4. Enter the subnet name:

   `GatewaySubnet`

5. Enter the recorded CIDR:

   `10.10.255.0/27`

6. Save the subnet.

### Important checks

- The name must be exactly `GatewaySubnet`.
- The subnet must be inside the VNet address space.
- It must not overlap with the workload subnet.
- Confirm that the CIDR is valid for the VNet and meets the current gateway deployment requirements.

The gateway subnet is reserved for the virtual network gateway; do not deploy workload VMs into it.

---

## 9. Step 7 — Create the Azure ExpressRoute Circuit

The ExpressRoute circuit configured for the lab was:

`OCI-Azure-ExpressRoute`

### Create the circuit

1. In the Azure portal, search for **ExpressRoute circuits**.
2. Click **Create**.
3. Select the resource group:

   `OCI-Azure-Migration-RG`

4. Enter the circuit name:

   `OCI-Azure-ExpressRoute`

5. Select the required region and supported peering location.
6. Select the appropriate provider and circuit configuration.
7. Choose a bandwidth supported by the service and approved for the lab.
8. Review the provider and pricing details.
9. Click **Review + create**.
10. Click **Create**.
11. Wait for deployment to complete.
12. Open the circuit and inspect its overview.

### Recorded circuit details

| Setting | Recorded value |
|---|---|
| Circuit name | `OCI-Azure-ExpressRoute` |
| Provider | Oracle Cloud FastConnect |
| Peering location | Washington DC |
| Bandwidth | 1000 Mbps |
| Circuit status | Enabled |
| Provider status | Provisioned |

These are the values recorded during the lab. Provider status and circuit status are different fields.

**Important:** ExpressRoute and FastConnect are provider-backed connectivity services. A circuit showing as created in the portal does not, by itself, establish end-to-end connectivity. The provider-side interconnect and routing configuration must also be provisioned correctly.

---

## 10. Step 8 — Configure the ExpressRoute Circuit's BGP Peering

BGP (Border Gateway Protocol) exchanges routes between the connected networks.

### Open the ExpressRoute circuit

1. Open `OCI-Azure-ExpressRoute`.
2. Go to **Peerings**.
3. Open the appropriate private peering configuration.
4. Review the IPv4 peering settings and ASN fields.
5. Configure the values supplied by the Oracle–Azure interconnect setup.

### BGP IP address plan

| Field | Value |
|---|---|
| Customer Primary BGP IPv4 Address | `192.168.100.2/30` |
| Oracle Primary BGP IPv4 Address | `192.168.100.1/30` |
| Customer Secondary BGP IPv4 Address | `192.168.100.6/30` |
| Oracle Secondary BGP IPv4 Address | `192.168.100.5/30` |

### What do the primary and secondary addresses mean?

- **Primary BGP peering:** The first BGP session.
- **Secondary BGP peering:** The second BGP session, providing an additional peering path where supported.
- **Customer BGP IP:** The address assigned to the customer/provider-facing side as defined by the interconnect configuration.
- **Oracle BGP IP:** The corresponding Oracle-side peering address.

The exact customer/Oracle assignment must match the service configuration. The IP addresses and subnet masks must agree on both sides.

### ASN configuration

The customer ASN and Oracle ASN are required for BGP peering. Retrieve them from the actual circuit, provider instructions, and OCI configuration.

Do not copy arbitrary ASN values from another lab. A BGP session can fail if the local ASN, remote ASN, or peering IP information does not match.

### Save and verify

1. Save the peering configuration.
2. Open the BGP/peering status.
3. Confirm that the relevant peering session is established.
4. Check the received and advertised routes if the portal exposes them.

**Recorded result:** The BGP session was reported as **Up** on both OCI and Azure.

---

## 11. Step 9 — Create the Azure ExpressRoute Virtual Network Gateway

The gateway connects the Azure VNet to the ExpressRoute circuit.

### Create the gateway

1. Search for **Virtual network gateways**.
2. Click **Create**.
3. Select the resource group:

   `OCI-Azure-Migration-RG`

4. Enter the gateway name:

   `Azure-ExpressRoute-Gateway`

5. Select the region matching the VNet.
6. Select the appropriate gateway type:

   `ExpressRoute`

7. Select the supported gateway SKU.
8. Select the VNet:

   `Azure-Hub-VNet`

9. Select the previously created `GatewaySubnet`.
10. Configure the required public IP or gateway IP configuration if requested by the portal.
11. Review the estimated cost.
12. Click **Review + create**.
13. Click **Create**.
14. Wait for the gateway deployment to complete.

### Verify the gateway

Open `Azure-ExpressRoute-Gateway` and confirm:

- Provisioning state is successful.
- The gateway is associated with the correct VNet.
- The gateway type is ExpressRoute.
- The gateway subnet is correct.

**Note:** Gateway deployment can take a significant amount of time. The gateway and the ExpressRoute circuit are separate resources.

---

## 12. Step 10 — Connect the ExpressRoute Circuit to the Azure Gateway

The ExpressRoute circuit and virtual network gateway must be connected.

### Create the connection

1. Open **Virtual network gateways**.
2. Select `Azure-ExpressRoute-Gateway`.
3. Open **Connections**.
4. Click **Add**.
5. Enter the connection name:

   `OCI-Azure-Gateway-Connection1`

6. Select the connection type **ExpressRoute**.
7. Select the ExpressRoute circuit:

   `OCI-Azure-ExpressRoute`

8. Select the appropriate subscription and resource information as requested by the portal.
9. Save or create the connection.
10. Wait for deployment to finish.

### Verify the connection

Open the connection and check its status.

**Recorded result:**

`OCI-Azure-Gateway-Connection1` — **Succeeded**

A successful Azure connection status is a useful checkpoint, but it does not prove that all expected routes are being exchanged or that the workload firewall allows ping.

---

## 13. Step 11 — Configure OCI Networking

The OCI side requires a workload VCN/subnet, a route table, a DRG, and a FastConnect virtual circuit. The exact resource names can differ by tenancy, so verify the actual names in your OCI console.

### 11.1 Sign in to OCI

1. Open the OCI Console.
2. Sign in to your tenancy.
3. Select the Ashburn region:

   `us-ashburn-1`

4. Open the compartment containing the OCI networking resources and test server.

### 11.2 Verify the OCI workload subnet

The recorded OCI workload subnet CIDR was:

`10.0.0.0/25`

The test instance was:

`bastion-server`

Its private IP was:

`10.0.0.91`

Open the VCN and subnet and verify:

- The subnet CIDR.
- The route table associated with the subnet.
- The security list or Network Security Group associated with the instance.
- The instance's private IP.

The subnet's recorded default gateway was `10.0.0.1`.

### 11.3 Create or verify the Dynamic Routing Gateway (DRG)

1. In the OCI Console, open **Networking → Customer connectivity → Dynamic routing gateways** (the exact navigation label may vary).
2. Select the correct compartment.
3. Click **Create DRG** if a suitable DRG does not already exist.
4. Enter a meaningful name.
5. Create the DRG.
6. Wait until its lifecycle state becomes **Available**.

The DRG is OCI's routing component for connectivity to external networks, including FastConnect.

### 11.4 Attach the DRG to the VCN

1. Open the DRG.
2. Open its attachments.
3. Create a VCN attachment.
4. Select the VCN containing the workload subnet.
5. Save the attachment.
6. Wait for the attachment to become available.

If the DRG was already attached to the VCN, verify the existing attachment rather than creating a duplicate.

---

## 14. Step 12 — Create or Verify the OCI FastConnect Virtual Circuit

FastConnect provides private connectivity between OCI and the external/provider network.

### Create or verify FastConnect

1. In OCI, open **Networking → Customer connectivity → FastConnect**.
2. Select the appropriate compartment.
3. Choose the option for the Oracle–Azure Native Interconnect/provider-backed connection, if available for the tenancy and region.
4. Select or associate the appropriate DRG.
5. Enter the provider/circuit details supplied by the Oracle–Azure setup.
6. Configure the BGP peering addresses using the values from the agreed IP plan.
7. Configure the customer and Oracle ASN values exactly as required by the circuit.
8. Configure primary and secondary peering information where supported.
9. Submit the configuration.
10. Wait for provisioning and verify the virtual circuit status.

### Verify the BGP peering values

| OCI FastConnect field | Value |
|---|---|
| Customer Primary BGP IPv4 Address | `192.168.100.2/30` |
| Oracle Primary BGP IPv4 Address | `192.168.100.1/30` |
| Customer Secondary BGP IPv4 Address | `192.168.100.6/30` |
| Oracle Secondary BGP IPv4 Address | `192.168.100.5/30` |

These are the values recorded during the lab. Enter them only in the matching fields and verify that the Azure/provider side uses the same peering arrangement.

### Verify the circuit state

Check the FastConnect virtual circuit lifecycle state and the BGP session status. The recorded lab result was that BGP was **Up** on both sides.

**Important:** Creating a DRG alone does not create a working FastConnect connection. The circuit, provider/interconnect provisioning, BGP parameters, DRG attachment, route propagation, and security configuration must all be correct.

---

## 15. Step 13 — Configure the OCI Route Table

The OCI workload subnet needs a route toward the remote Azure network.

### Open the route table

1. Open the OCI VCN.
2. Select **Route Tables**.
3. Open the route table associated with the workload subnet.
4. Review the existing rules.
5. Add or verify a route rule for the Azure workload network.

### Route rule

| Setting | Required configuration |
|---|---|
| Destination type | CIDR block |
| Destination | Azure VNet/workload network CIDR, verified from Azure |
| Target type | Dynamic Routing Gateway |
| Target | The DRG attached to the workload VCN |

The recorded Azure workload subnet CIDR was:

`10.10.1.0/24`

Therefore, a route specifically for that workload subnet would use destination `10.10.1.0/24`. A broader Azure VNet route can be used where appropriate, but it must match the actual Azure address space and the intended routing design.

6. Save the rule.
7. Confirm that the correct route table is associated with the OCI workload subnet.

### Why is this route needed?

When `bastion-server` sends traffic to `10.10.1.4`, the OCI network must know that the destination is reachable through the DRG and interconnect, rather than treating it as an ordinary local destination.

**Important:** A route entry in the OCI route table does not, by itself, prove that the remote route is advertised or that the provider path is working.

---

## 16. Step 14 — Verify the Azure Return Route

For a ping to work, the response must return to the original source.

1. Open the Azure VNet.
2. Inspect the route tables and effective routes applicable to the workload VM.
3. Confirm that the OCI network prefix is learned or routed through the ExpressRoute gateway as expected.
4. Check whether any user-defined route overrides the intended route.
5. Confirm that the OCI prefix does not overlap with an Azure local prefix.

The OCI source address was:

`10.0.0.91`

The OCI workload subnet was:

`10.0.0.0/25`

The return path must direct traffic for the OCI network toward the interconnect. The precise advertised prefix depends on the actual BGP configuration and routing design.

### Verify route propagation

Where available, inspect:

- Azure VM effective routes.
- ExpressRoute learned routes.
- OCI DRG route tables and route distributions.
- OCI VCN route table rules.
- BGP learned and advertised routes.

**Important:** Do not add a static route pointing to an arbitrary next-hop IP. Use the gateway/DRG and route propagation model supported by the actual interconnect configuration.

---

## 17. Step 15 — Configure the OCI Security List or Network Security Group

OCI network routing does not override OCI security rules. The OCI workload must permit inbound ICMP from the Azure test VM.

### Open the OCI security configuration

1. Open the OCI VCN.
2. Select **Security Lists** or **Network Security Groups**, depending on which one is associated with `bastion-server`.
3. Open the relevant security configuration.
4. Inspect the ingress rules.
5. Add an inbound ICMP rule if one does not already exist.

### Required ingress rule

| Setting | Value |
|---|---|
| Direction | Ingress |
| Source type | CIDR |
| Source CIDR | `10.10.1.4/32` for the test VM |
| IP protocol | ICMP |
| ICMP type | 8 |
| ICMP code | 0 |
| Action | Allow |

ICMP type 8/code 0 is an IPv4 echo request, which is the request sent by the ping command.

### Egress rules

Confirm that the applicable OCI security configuration also permits the required outbound traffic and response traffic. OCI stateful rules typically allow response traffic for permitted connections, while stateless rules require explicit handling of return traffic.

### Least-privilege note

For this lab, allowing only `10.10.1.4/32` is more restrictive than allowing the entire `10.10.1.0/24` subnet. In production, use the narrowest source and protocol rules that meet the approved requirement.

---

## 18. Step 16 — Verify the Azure Linux Firewall

Even when the Azure NSG allows ICMP, the Linux operating system may block ping.

The lab used `firewalld` on the Azure VM.

### Connect to the Azure VM

Use the supported SSH or Azure management access method available for the VM.

### Check the firewall state

Run:

```bash
sudo systemctl status firewalld
```






## STEPS

<img width="1917" height="815" alt="image" src="https://github.com/user-attachments/assets/27722e8d-2321-452b-bf28-ba5d0c6256f1" />

enter your personal information and credit card details to sign in.

<img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/2bcd9d11-71b3-47ad-9e70-051f9a7d7a46" />

<img width="1915" height="882" alt="image" src="https://github.com/user-attachments/assets/363f0ccb-14c6-4f02-a2a1-601e84ec1440" />

<img width="1917" height="622" alt="image" src="https://github.com/user-attachments/assets/bca88f9d-55ae-46e2-bafb-3d149516975e" />

creating Resource group

<img width="886" height="831" alt="image" src="https://github.com/user-attachments/assets/b3d16443-69fd-4383-9619-7519747ab436" />

creating VCN
<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/ec591d9f-c529-4c50-9258-7c1da732a4d1" />

<img width="1917" height="817" alt="image" src="https://github.com/user-attachments/assets/7e01c0ac-9d6e-4f06-8763-2da22596c152" />

<img width="1902" height="865" alt="image" src="https://github.com/user-attachments/assets/2e1282d5-cfd7-4c27-86b4-d71935a7a1f6" />

<img width="1917" height="737" alt="image" src="https://github.com/user-attachments/assets/24035a59-b67a-4b2d-a0ec-3c9d33d532ae" />

<img width="987" height="830" alt="image" src="https://github.com/user-attachments/assets/4d9d9dc6-e9d4-4a26-81e8-dddcd8bdfe97" />

<img width="1917" height="827" alt="image" src="https://github.com/user-attachments/assets/c981e915-0dc1-40fd-9576-dae7769f0e4a" />

<img width="1917" height="662" alt="image" src="https://github.com/user-attachments/assets/e6e9a637-3c91-4ff0-95a6-2955fe261538" />

<img width="1610" height="407" alt="image" src="https://github.com/user-attachments/assets/2e031c25-9a12-4dce-a72a-c791cc26563e" />

now creating subnet for Gateway

<img width="1345" height="826" alt="image" src="https://github.com/user-attachments/assets/b0edb48c-7048-43c2-9b03-0684244b9aa8" />

<img width="861" height="831" alt="image" src="https://github.com/user-attachments/assets/d52b50cb-8d26-4379-8ac1-1da9edff0ee7" />

<img width="1091" height="532" alt="image" src="https://github.com/user-attachments/assets/424d889b-8297-4d74-810f-9e66d1f2638c" />

now creating virtual network gateway

<img width="1917" height="827" alt="image" src="https://github.com/user-attachments/assets/caaf71a0-e57e-4fbf-a697-3d372a5491b6" />

<img width="701" height="827" alt="image" src="https://github.com/user-attachments/assets/1a3f4f4b-4c32-49bc-bdf9-24a63fa574ce" />

now creating virtual machine

<img width="1917" height="707" alt="image" src="https://github.com/user-attachments/assets/ec78f699-f162-48cd-9fa4-bc8c4299b1d9" />

<img width="1290" height="707" alt="image" src="https://github.com/user-attachments/assets/d27108b9-cc79-47fc-b6d7-9462cf20dc48" />

<img width="1341" height="780" alt="image" src="https://github.com/user-attachments/assets/1a30dc50-9108-4a44-a76f-fca94778ea60" />


<img width="902" height="397" alt="image" src="https://github.com/user-attachments/assets/3d66f12e-fce3-4304-8609-a11fdd996f7a" />


<img width="1077" height="545" alt="image" src="https://github.com/user-attachments/assets/ecfae2d8-66fd-4cee-9f52-5cd85fb14360" />

<img width="1145" height="617" alt="image" src="https://github.com/user-attachments/assets/c64c89e8-a048-4994-b3ec-4f4d0dc4433a" />

<img width="1352" height="620" alt="image" src="https://github.com/user-attachments/assets/e79775e3-c3a2-445a-ae69-0f5d378dbae7" />

<img width="1660" height="762" alt="image" src="https://github.com/user-attachments/assets/3c079ab4-3999-46d7-917e-c8aae4fb1fd3" />

<img width="1087" height="716" alt="image" src="https://github.com/user-attachments/assets/3e48d181-99d8-41f6-98f2-1adb6b8de0da" />

<img width="1907" height="760" alt="image" src="https://github.com/user-attachments/assets/7b611f41-084e-47b2-a8a5-8f8b6f7c8692" />

<img width="1716" height="705" alt="image" src="https://github.com/user-attachments/assets/326763fe-24c2-47fe-9478-eabddeed6a5c" />

<img width="1916" height="627" alt="image" src="https://github.com/user-attachments/assets/e0dc5370-76e2-4298-9b02-ace6736efbb1" />

<img width="1585" height="326" alt="image" src="https://github.com/user-attachments/assets/ad4c1bab-3e80-4fed-87f4-94a2e60c6c3d" />

now creating express route

<img width="1916" height="822" alt="image" src="https://github.com/user-attachments/assets/609ea7b6-e837-4cbb-a690-c21d6c3a78e3" />

<img width="1497" height="757" alt="image" src="https://github.com/user-attachments/assets/3205233b-1366-407a-9810-821087371544" />

<img width="851" height="467" alt="image" src="https://github.com/user-attachments/assets/b8d1eda6-e593-406c-9319-6c73926ee3c6" />


<img width="1585" height="812" alt="image" src="https://github.com/user-attachments/assets/bdd0065e-3fb1-47fa-86c5-bbe9d62ac2d3" />

<img width="965" height="590" alt="image" src="https://github.com/user-attachments/assets/9972f330-a9b5-429d-bf1d-c792c20f72a2" />

<img width="1657" height="317" alt="image" src="https://github.com/user-attachments/assets/0dee5d19-6a87-4665-9628-0c0a7e5a0f9d" />


now everything is done from Azure side so now we have to go to OCI and create fast connect

<img width="1917" height="677" alt="image" src="https://github.com/user-attachments/assets/5140e475-fd5f-44b0-825b-ee3417aa4ea8" />

<img width="1676" height="402" alt="image" src="https://github.com/user-attachments/assets/e3479be6-7eff-4113-9728-e821ae4e1e92" />

<img width="1916" height="763" alt="image" src="https://github.com/user-attachments/assets/d92c5ae6-db8b-49a0-9129-b6086eb1fa7f" />

<img width="1401" height="706" alt="image" src="https://github.com/user-attachments/assets/7ad11501-8172-4298-8c01-244f9aaaeb18" />

copy the service key from Azure

<img width="1380" height="567" alt="image" src="https://github.com/user-attachments/assets/943f1100-9586-49fc-82ad-d1e4abf69f33" />


<img width="1397" height="607" alt="image" src="https://github.com/user-attachments/assets/deccb4d7-f200-4880-9742-8220ccfb6ff7" />

<img width="1906" height="570" alt="image" src="https://github.com/user-attachments/assets/db65e7ef-e3b0-4da8-8669-746017f7b43f" />


<img width="1917" height="771" alt="image" src="https://github.com/user-attachments/assets/c60af1eb-4ee3-4d8f-9215-5626c9d5b47e" />

<img width="1917" height="762" alt="image" src="https://github.com/user-attachments/assets/1e6949f9-f809-4ad1-a526-9511e0e152b1" />

<img width="1650" height="660" alt="image" src="https://github.com/user-attachments/assets/0b910d88-9eaf-4ce3-866a-0e7d91fda12c" />

now both side it is showing provisioned

<img width="1657" height="542" alt="image" src="https://github.com/user-attachments/assets/c78ecc07-e4d4-4f0b-a6ce-18233f74c3d2" />

<img width="1662" height="472" alt="image" src="https://github.com/user-attachments/assets/47fa4573-34ca-403e-9224-8be8aa8c321d" />

<img width="1377" height="352" alt="image" src="https://github.com/user-attachments/assets/4a7cb098-ec1c-4b33-9ff3-8267deaba536" />

<img width="1132" height="275" alt="image" src="https://github.com/user-attachments/assets/3d7f1825-8478-4af2-83e6-1fb72833b31f" />

now it is showing configuration match after 2 to 4 minutes

<img width="1657" height="481" alt="image" src="https://github.com/user-attachments/assets/8ffb79f9-30bb-4dd1-9504-72c4105d42da" />

now go to Azure express route select your expressroute and click on setting -> connection and create connection

<img width="1377" height="665" alt="image" src="https://github.com/user-attachments/assets/e229178d-0687-4037-a484-b80f0d4f5816" />

<img width="1207" height="832" alt="image" src="https://github.com/user-attachments/assets/4ae414ce-98af-4db0-af70-40262b4a38c1" />

<img width="1295" height="827" alt="image" src="https://github.com/user-attachments/assets/47d1abbf-5758-47a5-8f88-9a0ab86f805d" />

uncheck enable connection monitor

<img width="1287" height="760" alt="image" src="https://github.com/user-attachments/assets/44ce9c1d-f693-4210-8bdd-62d9dc188a24" />

<img width="1901" height="827" alt="image" src="https://github.com/user-attachments/assets/8aba3969-72e1-4ca2-9b00-a150000c4bc8" />


<img width="1656" height="807" alt="image" src="https://github.com/user-attachments/assets/c0ee4f16-cc85-4973-b75b-46b0bc617ee0" />

<img width="935" height="805" alt="image" src="https://github.com/user-attachments/assets/21deecc8-c93c-4b80-b03f-f62fc343164c" />

<img width="1951" height="506" alt="image" src="https://github.com/user-attachments/assets/45c5caa3-ea5e-408f-afb4-fee9c1f2494f" />

<img width="1916" height="865" alt="image" src="https://github.com/user-attachments/assets/326ec249-9fc3-4ab8-9865-dfbfe9611af3" />

now open both the vm oci and azure and check ping

<img width="1226" height="825" alt="image" src="https://github.com/user-attachments/assets/8e478fe0-7e6e-48e8-8470-1a08d7fd3e22" />

<img width="1922" height="873" alt="image" src="https://github.com/user-attachments/assets/43700e28-5a55-466d-9c0e-cc347cdba285" />

<img width="1918" height="706" alt="image" src="https://github.com/user-attachments/assets/686e6936-12a8-4d76-8a56-cb66d52d8a31" />












<img width="552" height="752" alt="image" src="https://github.com/user-attachments/assets/720e3a67-1682-445e-9d18-d2c624ddb983" />


<img width="511" height="430" alt="image" src="https://github.com/user-attachments/assets/11c4ab86-9c8d-4f73-8c0a-92a9a774280a" />

<img width="1372" height="545" alt="image" src="https://github.com/user-attachments/assets/edb3f99d-8081-40e2-a22c-7c76fa85bbd5" />

add route rule to DRG and security list(ICMP) in OCI


<img width="1702" height="551" alt="image" src="https://github.com/user-attachments/assets/cc4fac5d-66fd-44e8-8da5-f840483f7a0c" />

<img width="1696" height="576" alt="image" src="https://github.com/user-attachments/assets/cbd9afb0-240d-492f-a65c-61f37ac8830b" />

now pinging from OCI to Azure

<img width="810" height="367" alt="image" src="https://github.com/user-attachments/assets/8f66959a-c75b-4d9c-9393-0fcfb5360baf" />

now pinging from Azure to OCI

<img width="970" height="432" alt="image" src="https://github.com/user-attachments/assets/b443cda6-a10f-4384-b507-dda6b96f90cd" />