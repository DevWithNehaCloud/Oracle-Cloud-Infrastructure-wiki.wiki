# CIDR and IP Subnetting Overview
## 1. What is CIDR?
CIDR (Classless Inter-Domain Routing) is a method used to create flexible groups of IP addresses. It replaced the old "Classful" system (Class A, B, C) to prevent IP address wastage.

A CIDR block looks like this: 192.168.1.0/24

IP Address: The starting point of the network.

Slash Notation ( / ): Represents the Subnet Mask, telling you how many bits are fixed for the network and how many are available for hosts.

2. What is Subnetting?
Subnetting is the process of breaking down a large CIDR block (like a VCN) into smaller, manageable pieces called Subnets. In OCI, you use subnets to isolate different tiers of your application (e.g., Web Subnet vs. Database Subnet).

### CIDR Reference Table
| CIDR Prefix | Total IPs | OCI Use Case |
| :--- | :--- | :--- |
| **/16** | 65,536 | Typical VCN Size |
| **/24** | 256 | Standard Subnet Size |
| **/30** | 4 | Point-to-point / FastConnect |
| **/32** | 1 | Individual Host IP |

How to Calculate IPsTo find the number of addresses in a CIDR block, use the power of 2 formula. Since an IPv4 address has 32 bits, you subtract the prefix ($n$) from 32.The Formula:$$2^{(32 - n)}$$Examples:/24 Prefix: $32 - 24 = 8$ bits for hosts.$2^8 = 256$ total addresses./16 Prefix: $32 - 16 = 16$ bits for hosts.$2^{16} = 65,536$ total addresses.[!IMPORTANT]OCI Reserved IPs: In every OCI subnet, 3 IP addresses are reserved for networking overhead and cannot be assigned to your instances:The first IP address (Network address).The second IP address (Default Gateway).The last IP address (Broadcast address).Example: In a /24 subnet, you have $256 - 3 = 253$ usable IP addresses.

### How to Calculate IPs

To find the number of addresses in a CIDR block, use the power of 2 formula. Since an IPv4 address has 32 bits, you subtract the prefix ($n$) from 32.

**The Formula:**
$$2^{(32 - n)}$$

#### Examples:
* **/24 Prefix:** $32 - 24 = 8$ bits for hosts.
  $2^8 = 256$ total addresses.
* **/16 Prefix:** $32 - 16 = 16$ bits for hosts.
  $2^{16} = 65,536$ total addresses.

> [!IMPORTANT]
> **OCI Reserved IPs:** In every OCI subnet, **3 IP addresses** are reserved for networking overhead and cannot be assigned to your instances:
> 1. The first IP address (**Network address**).
> 2. The second IP address (**Default Gateway**).
> 3. The last IP address (**Broadcast address**).
> 
> *Example: In a /24 subnet, you have 256 - 3 = 253 usable IP addresses.*

---------------------------------------------------------------------------------------------------------------------------------------------------------

## MXToolbox for Network Troubleshooting
MXToolbox is an essential third-party tool for OCI Administrators to verify DNS, IP health, and Subnetting.

Key Features for Networking:
Subnet Calculator: Helps you visualize the range of a CIDR block, including the broadcast address and mask.

DNS Lookup: Verifies if your Public IPs are correctly mapped to Domain Names.

Blacklist Check: Essential for Public IPs—ensure your assigned OCI Public IP isn't flagged for spam.

How to use the MXToolbox Subnet Calculator:
Navigate to [MXToolbox Subnet Calculator](https://mxtoolbox.com/SubnetCalculator.aspx).

Enter your VCN or Subnet CIDR (e.g., 10.0.0.0/24).

Review the Output: It will provide the IP Range, Netmask, and CIDR notation to ensure your OCI configuration matches your plan.

## CIDR & MXToolbox Integration Guide

### IP Calculation Logic
| CIDR | Total IPs | OCI Usable | Formula |
| :--- | :--- | :--- | :--- |
| /16 | 65,536 | 65,533 | 2^(32-16) |
| /24 | 256 | 253 | 2^(32-24) |

### External Tools: MXToolbox
When designing OCI networks, use **MXToolbox** to validate your IP planning.

* **Tool:** [MXToolbox Subnet Calculator](https://mxtoolbox.com/SubnetCalculator.aspx)
* **Purpose:** * Validate the start and end IP of a CIDR block.
    * Convert Subnet Masks (e.g., 255.255.255.0) to CIDR (/24).
    * Verify that your public-facing OCI resources are not on global blacklists.

> **Pro-Tip:** Before applying a CIDR block to a production OCI VCN, always run it through a calculator to ensure you have enough host bits for future growth.