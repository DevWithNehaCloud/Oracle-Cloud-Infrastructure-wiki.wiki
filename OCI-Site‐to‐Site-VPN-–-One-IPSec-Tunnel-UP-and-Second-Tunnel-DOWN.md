
# OCI Site-to-Site VPN Troubleshooting
## Scenario: One IPSec Tunnel is UP and the Second Tunnel is DOWN

---

# 1. Understand the Scenario

In OCI Site-to-Site VPN, Oracle provides two IPSec tunnels for high availability.

**Example:**

| Tunnel | Status |
|---|---|
| Tunnel 1 | UP |
| Tunnel 2 | DOWN |

Our objective is to troubleshoot the second tunnel and bring it UP without disturbing the working tunnel.

**Important:** We should not make unnecessary changes to Tunnel 1 because it is already working. First, we need to identify the root cause of Tunnel 2 failure.

---

# 2. Step-by-Step Troubleshooting from OCI Console

## Step 1 - Check IPSec Tunnel Status in OCI Console

First, we will check the status of both IPSec tunnels.

**Navigation:**

1. Log in to OCI Console.
2. Go to Networking.
3. Select Customer Connectivity.
4. Click Site-to-Site VPN.
5. Open the required IPSec connection.
6. Check the status of both tunnels.

**Example:**

| Tunnel | Status |
|---|---|
| Tunnel 1 | UP |
| Tunnel 2 | DOWN |

Now we need to investigate why Tunnel 2 is DOWN.

**What I will check:**

- Is the tunnel enabled?
- Is the tunnel configuration correct?
- Is the CPE public IP correct?
- Is the tunnel showing any error?
- Is the issue related to IKE Phase 1 or IPSec Phase 2?

---

## Step 2 - Enable and Check Tunnel Logging

Next, I will check the tunnel logs to identify the negotiation failure.

**Navigation:**

1. Open the IPSec connection.
2. Select the required tunnel.
3. Check the tunnel logging configuration.
4. If logging is disabled, enable it.
5. Configure the required logging level and log destination, where supported.
6. Generate or wait for a tunnel negotiation attempt.
7. Open the configured Logging service destination.
8. Review the logs for IKE and IPSec errors.

**Common errors to look for:**

- Authentication failed
- Pre-shared key mismatch
- IKE negotiation failed
- Proposal mismatch
- No matching Phase 1 or Phase 2 proposal
- Peer not responding
- Traffic selector mismatch

These logs help us identify whether the issue is related to IKE negotiation, encryption parameters, authentication, or peer connectivity.

---

## Step 3 - Verify IKE Phase 1 Configuration

IKE Phase 1 is responsible for establishing a secure communication channel between OCI and the on-premises VPN device.

We need to compare the OCI tunnel configuration with the on-premises firewall configuration.

**Check the following parameters:**

| Parameter | What to Verify |
|---|---|
| IKE Version | Both sides should use a compatible version |
| Authentication | Pre-shared key or certificate configuration |
| Pre-shared Key | Must match on both sides |
| Encryption Algorithm | Must be compatible |
| Integrity Algorithm | Must be compatible |
| Diffie-Hellman Group | Must be compatible |
| Lifetime | Should be compatible |

**Example:**

If OCI is configured with IKEv2 but the on-premises firewall is configured with an incompatible IKE version, Phase 1 negotiation may fail.

Similarly, if the pre-shared key is incorrect, authentication will fail.

**Action:**

I will compare the Phase 1 parameters on both sides and correct any mismatch after coordinating with the on-premises network team.

---

## Step 4 - Verify IPSec Phase 2 Configuration

After Phase 1, we need to verify IPSec Phase 2.

Phase 2 establishes the secure IPSec Security Associations used to protect actual network traffic.

**Check the following parameters:**

| Parameter | What to Verify |
|---|---|
| Encryption | Must be compatible on both sides |
| Integrity | Must be compatible |
| PFS | Perfect Forward Secrecy configuration |
| DH Group | Should match the configured PFS requirements |
| Lifetime | Should be compatible |
| Traffic Selectors | Local and remote network ranges must be correct |

**Example:**

OCI VCN CIDR:

```text
10.0.0.0/16
```

On-premises network:

```text
192.168.1.0/24
```

The traffic selectors or encryption domains must correctly represent the networks that should communicate, depending on the VPN configuration and device capabilities.

If there is a mismatch in Phase 2 parameters or traffic selectors, the IPSec tunnel may fail to establish.

**Action:**

I will compare the Phase 2 configuration on OCI and the on-premises firewall and correct any mismatch.

---

## Step 5 - Verify On-Premises Firewall / CPE Configuration

Now I will coordinate with the on-premises network team and check the Customer Premises Equipment (CPE), such as a firewall or VPN router.

**Verify the following:**

- Is the correct OCI tunnel public IP configured on the firewall?
- Is the correct OCI VPN peer IP configured?
- Is the pre-shared key correct?
- Are the IKE settings matching?
- Are the IPSec Phase 2 settings matching?
- Are the correct local and remote network ranges configured?
- Is NAT-T configured correctly, if required?
- Are there any firewall rules blocking VPN traffic?

**Important:** OCI provides two tunnel endpoints. The on-premises device must have the correct configuration for each tunnel.

We should verify that Tunnel 2 has the correct peer IP and corresponding configuration.

---

## Step 6 - Verify Required Firewall Protocols and Ports

Next, I will check whether the on-premises firewall allows the required VPN traffic.

| Protocol / Port | Purpose |
|---|---|
| UDP 500 | IKE negotiation |
| UDP 4500 | IPSec NAT Traversal (NAT-T) |
| ESP - IP Protocol 50 | IPSec encrypted traffic |
| TCP 179 | BGP, only if BGP is used |

**Important:**

ESP is IP Protocol 50. It is not TCP port 50 or UDP port 50.

If UDP 500 or UDP 4500 is blocked, IKE negotiation may fail.

If ESP traffic is blocked where required, IPSec traffic may not pass correctly.

**Action:**

I will ask the network team to verify the firewall rules and allow the required VPN traffic between the OCI tunnel endpoint and the on-premises VPN device.

---

## Step 7 - Verify DRG Attachments and Routing

Once the tunnel configuration is verified, I will check the routing configuration.

**Important:** Routing problems can cause traffic connectivity issues even when the IPSec tunnel is UP. A routing problem by itself does not necessarily mean the IKE/IPSec tunnel will show DOWN.

### A. Check DRG Attachments

**Navigation:**

1. Go to Networking.
2. Select Dynamic Routing Gateways (DRGs).
3. Open the DRG connected to the VCN.
4. Go to Attachments.
5. Verify that the required VCN and IPSec connection attachments are present and correctly configured.

### B. Check DRG Route Tables

1. Open the DRG.
2. Go to DRG Route Tables.
3. Open the route table associated with the relevant attachment.
4. Verify that the required destination CIDRs have the correct next-hop attachment.

**Example:**

| Destination CIDR | Expected Next Hop |
|---|---|
| 10.0.0.0/16 | VCN attachment |
| 192.168.1.0/24 | IPSec attachment |

The actual routes depend on the network architecture and attachment route-table associations.

### C. Check Route Distributions

1. Open the DRG.
2. Go to Route Distributions.
3. Check the import and export route distributions.
4. Verify that the required routes are being imported or exported.
5. Confirm that the correct attachment is included in the route distribution.

### D. Check VCN Route Table

1. Go to Networking.
2. Open Virtual Cloud Networks.
3. Select the required VCN.
4. Open the route table associated with the private subnet.
5. Verify that the on-premises network CIDR has a route to the DRG.

**Example:**

| Destination CIDR | Target |
|---|---|
| 192.168.1.0/24 | DRG |

**Action:**

I will verify the DRG attachments, DRG route tables, route distributions, and VCN route tables to ensure that the required routes are available.

---

## Step 8 - Verify BGP or Static Routing

The next step depends on whether the VPN uses dynamic routing or static routing.

### A. If BGP Is Configured

I will check:

- BGP peer IP addresses
- BGP ASN on both sides
- BGP neighbor status
- Advertised routes
- Received routes
- TCP 179 connectivity

The BGP neighbor should be established when the relevant tunnel and BGP configuration are working.

**Example:**

OCI ASN:

```text
31898
```

Customer ASN:

```text
65001
```

These are example values; the actual ASN values must be taken from the configured VPN.

### B. If Static Routing Is Configured

I will verify:

- Correct on-premises CIDR
- Correct VCN CIDR
- Static routes configured in the IPSec connection, where applicable
- Correct DRG route-table entries
- Correct VCN route-table entries

**Action:**

I will ensure that the required routes are correctly configured and that OCI and the on-premises network know how to reach each other's networks.

---

## Step 9 - Monitor Tunnel Metrics in OCI

After checking the configuration, I will monitor the tunnel metrics.

**Navigation:**

1. Go to Observability & Management.
2. Select Monitoring.
3. Open Metrics Explorer.
4. Select the `oci_vpn` metric namespace.
5. Select the relevant IPSec connection and tunnel dimensions.
6. Check the available tunnel metrics.

**What I will monitor:**

- Tunnel state
- Packets sent
- Packets received
- Bytes sent
- Bytes received

**How to interpret the metrics:**

| Observation | Possible Meaning |
|---|---|
| Tunnel state DOWN | Tunnel negotiation or connectivity issue |
| Tunnel UP, no packets | Routing, traffic, or firewall issue |
| Packets sent but no packets received | Possible return-path, firewall, or peer issue |
| Both sent and received packets increasing | Traffic is flowing |

The exact metric names and dimensions available depend on the OCI monitoring metric definitions.

---

## Step 10 - Perform Connectivity Testing

Once the tunnel is UP, I will test connectivity between the OCI VCN and the on-premises network.

### From an OCI Linux Instance

**A. Ping the on-premises server**

```bash
ping 192.168.1.10
```

**B. Check TCP connectivity**

```bash
nc -zv 192.168.1.10 22
```

**C. Check the network path**

```bash
traceroute 192.168.1.10
```

If traceroute is not installed:

```bash
sudo dnf install traceroute -y
```

**D. Check the route on the Linux instance**

```bash
ip route
```

**Important:**

Ping failure does not always mean that the VPN is down. ICMP may be blocked by the firewall or NSG.

We should also test the actual application port required by the workload.

---

## Step 11 - Restore Tunnel 2 and Validate

After identifying the root cause, I will coordinate with the on-premises network team and correct the issue.

**Possible corrective actions:**

- Correct the pre-shared key.
- Fix IKE Phase 1 parameter mismatch.
- Fix IPSec Phase 2 parameter mismatch.
- Correct the peer public IP.
- Allow UDP 500 and UDP 4500.
- Allow ESP IP Protocol 50 where required.
- Correct BGP or static routing.
- Fix DRG route-table or route-distribution configuration.
- Correct traffic selectors.

**After applying the required changes:**

1. Check Tunnel 2 status in OCI.
2. Confirm that Tunnel 2 is UP.
3. Verify BGP status if BGP is configured.
4. Check tunnel metrics.
5. Test connectivity between OCI and on-premises.
6. Confirm that traffic is flowing through the expected tunnel.
7. Monitor both tunnels to ensure high availability.

**Important:** I will avoid making unnecessary changes to the already working Tunnel 1. Any configuration change should be coordinated with the network team and performed with an appropriate change approval and rollback plan.

---

# 3. Complete Troubleshooting Flow

```text
One IPSec Tunnel UP and Second Tunnel DOWN
                    |
                    v
          Open OCI Console
                    |
                    v
       Networking → Site-to-Site VPN
                    |
                    v
          Check Both Tunnel Status
                    |
                    v
          Enable / Check Logs
                    |
                    v
          Check IKE Phase 1
                    |
                    v
          Check IPSec Phase 2
                    |
                    v
       Verify On-Premises CPE Settings
                    |
                    v
       Verify Firewall Ports and Protocols
                    |
                    v
       Check DRG Attachments and Routing
                    |
                    v
       Check BGP or Static Routing
                    |
                    v
          Monitor Tunnel Metrics
                    |
                    v
           Test Connectivity
                    |
                    v
        Fix the Identified Root Cause
                    |
                    v
          Tunnel 2 Status = UP
                    |
                    v
       Validate Traffic and HA Readiness
```

---

# 4. Complete Interview Answer - Simple English

**Question: In OCI Site-to-Site VPN, one IPSec tunnel is UP and the second tunnel is DOWN. How will you troubleshoot this issue?**

**Answer:**

If one IPSec tunnel is UP and the second tunnel is DOWN, first I will open the OCI Console and navigate to Networking → Customer Connectivity → Site-to-Site VPN.

I will open the IPSec connection and check the status of both tunnels.

Since Tunnel 1 is already working, I will focus on troubleshooting Tunnel 2 without disturbing the working tunnel.

First, I will enable or check tunnel logging and review the logs to identify any IKE or IPSec negotiation errors.

Then I will verify the IKE Phase 1 configuration, including the IKE version, authentication method, pre-shared key, encryption algorithm, integrity algorithm, Diffie-Hellman group, and lifetime.

After that, I will verify IPSec Phase 2 parameters, including encryption, integrity, PFS, lifetime, and traffic selectors.

Next, I will coordinate with the on-premises network team and verify the CPE firewall configuration, peer public IP, pre-shared key, and required firewall rules.

I will also ensure that UDP port 500, UDP port 4500, and ESP IP Protocol 50 are allowed wherever required.

After that, I will verify DRG attachments, DRG route tables, route distributions, and VCN route tables to ensure that the required routes are available.

If BGP is configured, I will check the BGP peer IP, ASN, neighbor status, and advertised and received routes. If static routing is configured, I will verify the static routes.

I will also monitor the tunnel metrics in OCI Monitoring to check tunnel state, packets sent, packets received, and traffic flow.

Once I identify the root cause, I will coordinate with the network team, fix the configuration issue, and bring Tunnel 2 UP.

Finally, I will validate the tunnel status, BGP connectivity if applicable, and end-to-end communication between OCI and the on-premises network.

**My main focus will be to restore the second tunnel while keeping the already working tunnel unaffected.**

---

# 5. Quick Interview Revision

| Checkpoint | What to Check |
|---|---|
| 1. Tunnel Status | Verify both tunnel states |
| 2. Tunnel Logs | Check IKE/IPSec errors |
| 3. IKE Phase 1 | Version, PSK, encryption, integrity, DH group |
| 4. IPSec Phase 2 | Encryption, integrity, PFS, lifetime, selectors |
| 5. CPE Configuration | Peer IP, PSK, firewall configuration |
| 6. Firewall | UDP 500, UDP 4500, ESP Protocol 50 |
| 7. DRG | Attachments and route tables |
| 8. Route Distribution | Import and export routes |
| 9. BGP / Static Routing | Neighbor state or static routes |
| 10. Monitoring | Tunnel state, packets, bytes |
| 11. Connectivity | Ping, nc, traceroute |
| 12. Validation | Restore second tunnel and verify traffic |

---

# 6. Important Technical Points to Remember

- OCI provides two IPSec tunnels for VPN high availability.
- If one tunnel is UP and the other is DOWN, troubleshoot the failed tunnel independently.
- IKE Phase 1 establishes the secure negotiation channel.
- IPSec Phase 2 establishes the security associations for protected traffic.
- UDP 500 is used for IKE.
- UDP 4500 is used for NAT Traversal.
- ESP is IP Protocol 50, not TCP/UDP port 50.
- TCP 179 is used for BGP.
- BGP is relevant only when dynamic routing is configured.
- DRG routing issues can prevent traffic from flowing even if the VPN tunnel is UP.
- A tunnel can be UP while application traffic is still failing.
- Ping failure alone does not prove that the VPN tunnel is DOWN.
- Do not unnecessarily modify the working tunnel during troubleshooting.

---

# 7. Final One-Line Interview Summary

**I will check tunnel status and logs, verify IKE Phase 1 and IPSec Phase 2 parameters, validate the on-premises firewall and CPE configuration, check DRG routing and BGP or static routes, monitor tunnel metrics, and restore the failed tunnel without disturbing the working tunnel.**
