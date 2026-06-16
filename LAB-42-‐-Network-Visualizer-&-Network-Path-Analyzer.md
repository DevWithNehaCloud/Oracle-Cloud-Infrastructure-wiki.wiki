# Network Visualizer vs Network Path Analyzer in OCI

Both tools are available under OCI Networking and help with network troubleshooting, but they serve different purposes.

| Feature | Network Visualizer | Network Path Analyzer |
|----------|-------------------|----------------------|
| Purpose | Visualize network topology | Troubleshoot connectivity issues |
| Focus | Understand the network design | Identify why traffic is not reaching the destination |
| Output | Graphical network diagram | Detailed path analysis report |
| Traffic Required | No | No |
| Checks Routing | Shows routes visually | Validates routing decisions |
| Checks Security Rules | Limited visibility | Identifies exact Security List or NSG blocks |
| Best For | Understanding architecture | Troubleshooting connectivity |

## Network Visualizer

Network Visualizer provides a graphical view of your OCI network resources and their relationships.

It can display:

- VCNs
- Subnets
- DRGs
- LPGs
- Internet Gateways
- NAT Gateways
- Service Gateways
- Route relationships

### Example Topology

```text
On-Premises
      |
     DRG
      |
    Hub VCN
   /       \
Spoke1    Spoke2
```

Using Network Visualizer, you can easily see how all components are connected and understand the overall network architecture.

### Common Use Cases

- Understanding Hub-and-Spoke architectures
- Reviewing network design
- Verifying VCN connectivity
- Creating network documentation
- Exporting topology diagrams

## Network Path Analyzer (NPA)

Network Path Analyzer is a troubleshooting tool that validates network connectivity between a source and destination without sending actual traffic.

It analyzes:

- Route Tables
- Security Lists
- Network Security Groups (NSGs)
- Gateways
- VCN Routing
- DRG Routing

### Example Scenario

Suppose you cannot SSH from a Jump Server to an Application Server.

```text
Jump Server (10.0.1.10)
        |
        X
        |
App Server (10.0.2.10)
```

Create an NPA test with:

- Source: Jump Server
- Destination: App Server
- Protocol: TCP
- Port: 22

### Sample Result

```text
Path Found
↓
Route Table: Allowed
↓
NSG Rule: Denied
↓
Connectivity Failed
```

This immediately identifies the component blocking the traffic, reducing troubleshooting time.

### Common Use Cases

- SSH (Port 22) connectivity issues
- HTTP (Port 80) connectivity issues
- HTTPS (Port 443) connectivity issues
- Connectivity between subnets
- Hub-and-Spoke troubleshooting
- OCI to On-Premises connectivity validation
- Security List and NSG validation

## When to Use Which?

### Use Network Visualizer When

- You want to understand the network architecture.
- You need a graphical representation of network resources.
- You are documenting the environment.
- You want to verify how VCNs and gateways are connected.

### Use Network Path Analyzer When

- A connection is failing.
- SSH, HTTP, or HTTPS traffic is not working.
- You need to identify blocked routes or security rules.
- You want to validate end-to-end connectivity.

## Quick Summary

> **Network Visualizer** helps you understand **how the network is designed** by displaying a graphical topology.
>
> **Network Path Analyzer** helps you understand **why connectivity is failing** by analyzing the complete network path between a source and destination.




<img width="1902" height="770" alt="image" src="https://github.com/user-attachments/assets/fbd05a76-b163-4a36-8e37-43efb2bf42b6" />

<img width="1917" height="756" alt="image" src="https://github.com/user-attachments/assets/e3b90947-419e-45c7-99a8-4555b7a8f442" />

Error because there is no network in hub-compute-and-storage-compartment

<img width="1882" height="735" alt="image" src="https://github.com/user-attachments/assets/37b87d55-97ef-4579-ae4a-b3751e4809a0" />

<img width="1917" height="767" alt="image" src="https://github.com/user-attachments/assets/0980c6e4-a502-43d8-8e9f-123680bd83cc" />

<img width="1592" height="746" alt="image" src="https://github.com/user-attachments/assets/5d3f655f-9ad0-47e8-b379-8510370db1f0" />

<img width="1917" height="752" alt="image" src="https://github.com/user-attachments/assets/fa5a1d04-070d-453e-996f-a516cd8302ee" />

Policy has been updated now click on Create path analysis

<img width="1590" height="556" alt="image" src="https://github.com/user-attachments/assets/d4a5ce27-0422-47b9-8fa9-8b96c087bc50" />

<img width="1917" height="612" alt="image" src="https://github.com/user-attachments/assets/4daa34e0-84ff-4056-aa33-fb9a0615d4e5" />

<img width="1917" height="580" alt="image" src="https://github.com/user-attachments/assets/b9feb6b7-9544-4501-ac02-8ac7a8111d78" />

<img width="1917" height="692" alt="image" src="https://github.com/user-attachments/assets/8ee18a2b-9a8b-4fe8-aa1c-908658f2cf20" />

<img width="1917" height="670" alt="image" src="https://github.com/user-attachments/assets/4fd9e6eb-b242-4196-a390-1829299cc2fa" />

<img width="1912" height="432" alt="image" src="https://github.com/user-attachments/assets/c501e505-248b-497c-9419-6579c09aef62" />

<img width="1600" height="687" alt="image" src="https://github.com/user-attachments/assets/20d7977c-9090-4511-b6c9-1f9076024fb9" />

<img width="1702" height="786" alt="image" src="https://github.com/user-attachments/assets/d394c170-44bf-4ab0-86bf-48a353e9ba7d" />










