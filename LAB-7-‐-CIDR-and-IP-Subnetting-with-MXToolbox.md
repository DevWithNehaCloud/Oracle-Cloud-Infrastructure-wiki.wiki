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



<hr data-path-to-node="4" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h3 data-path-to-node="5" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="5" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">How to Calculate IPs</b></h3><p data-path-to-node="6" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">To find the number of addresses in a CIDR block, use the power of 2 formula. Since an IPv4 address has 32 bits, you subtract the prefix (<span class="math-inline" data-math="n" data-index-in-node="137" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">$n$</span>) from 32.</p><p data-path-to-node="7" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="7" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The Formula:</b></p><div data-path-to-node="8" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div class="math-block" data-math="2^{(32 - n)}" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">$$2^{(32 - n)}$$</div></div><h4 data-path-to-node="9" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="9" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Examples:</b></h4><ul data-path-to-node="10" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="10,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="10,0,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/24 Prefix:</b> <span class="math-inline" data-math="32 - 24 = 8" data-index-in-node="12" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">$32 - 24 = 8$</span> bits for hosts.</p><p data-path-to-node="10,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="math-inline" data-math="2^8 = 256" data-index-in-node="40" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">$2^8 = 256$</span> total addresses.</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="10,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="10,1,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/16 Prefix:</b> <span class="math-inline" data-math="32 - 16 = 16" data-index-in-node="12" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">$32 - 16 = 16$</span> bits for hosts.</p><p data-path-to-node="10,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="math-inline" data-math="2^{16} = 65,536" data-index-in-node="41" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">$2^{16} = 65,536$</span> total addresses.</p></li></ul><blockquote data-path-to-node="11" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="11,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">[!IMPORTANT]</p><p data-path-to-node="11,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="11,0" data-index-in-node="13" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">OCI Reserved IPs:</b> In every OCI subnet, <b data-path-to-node="11,0" data-index-in-node="52" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">3 IP addresses</b> are reserved for networking overhead and cannot be assigned to your instances:</p><ol start="1" data-path-to-node="11,1" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="11,1,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The first IP address (Network address).</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="11,1,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The second IP address (Default Gateway).</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="11,1,2,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The last IP address (Broadcast address).</p></li></ol><p data-path-to-node="11,2" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><i data-path-to-node="11,2" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Example: In a /24 subnet, you have <span class="math-inline" data-math="256 - 3 = 253" data-index-in-node="35" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">$256 - 3 = 253$</span> usable IP addresses.</i></p></blockquote><hr data-path-to-node="12" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></body></html><!--EndFragment-->
</body>
</html>
</div>
<br>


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