# Network Troubleshooting Scenario

## Scenario

- Server A and Server B are located within the same subnet.
- Ping connectivity between both servers is successful.
- OCI Security List and NSG rules have already been verified and are correctly configured.
- However, specific ports such as **22 (SSH)**, **80 (HTTP)**, **443 (HTTPS)**, or **8080 (Application Port)** are not accessible.
- Since network connectivity and OCI-level security are working as expected, the issue may be related to the Linux firewall (**firewalld**) running on the target server.

---

## 1. Verify Basic Connectivity

The first step is to confirm that network communication between the servers is functioning properly.

From **Server A**, ping **Server B**:

```bash
ping <Server-B-IP>
```

Example:

```bash
ping 10.0.0.10
```

Successful output:

```bash
64 bytes from 10.0.0.10: icmp_seq=1 ttl=64 time=0.5 ms
```
<img width="820" height="427" alt="image" src="https://github.com/user-attachments/assets/3e1318b2-e4fd-4e2e-ae52-1e05bac0270d" />


The ping test is successful, indicating that the target host IP is reachable and Layer 3 network connectivity has been established between the source and destination servers.

2. Verify Port Connectivity

After confirming that the target server is reachable via ping, the next step is to verify whether the required application port is accessible from the source server.

Use tools such as Telnet or Netcat (nc) to test connectivity to the target port. This helps determine whether the service is reachable and listening on the expected port.

~~~
telnet <Server-B-IP> port
~~~
<img width="746" height="123" alt="image" src="https://github.com/user-attachments/assets/d39f0274-df32-453f-8202-4a999621cbe6" />

To check the current status of the firewalld service on the target server, run the following command:

~~~
systemctl status firewalld
~~~

<img width="1160" height="581" alt="image" src="https://github.com/user-attachments/assets/128313de-f812-4017-98d5-582c4f7c299f" />

To enable firewalld
~~~
systemctl enable firewalld
~~~
To start firewalld
~~~
Systemctl start firewalld
~~~
To disable firewalld
~~~
systemctl disable firewalld
~~~
To stop firewalld
~~~
systemctl stop firewalld
~~~













### What Does a Successful Ping Confirm?

- Network connectivity between the servers is working.
- Both servers are reachable within the subnet.
- Routing is functioning correctly.
- OCI Security Lists and NSGs are allowing ICMP traffic.
- Layer 3 (Network Layer) communication is established.

> **Note:** A successful ping only confirms basic network reachability. It does **not** guarantee that application ports are open or accessible.

### Possible Causes of Port Connectivity Issues

Even when ping works successfully, port connectivity may still fail due to:

- OCI Security List restrictions
- NSG restrictions
- Linux firewall (`firewalld`)
- Application/service not running
- Application not listening on the required port

Once basic connectivity is verified, proceed to **port-level testing** to identify where the communication is being blocked.




















<img width="817" height="387" alt="image" src="https://github.com/user-attachments/assets/5cd8aed0-dbff-4582-b2e2-8ee520265262" />

<img width="1602" height="672" alt="image" src="https://github.com/user-attachments/assets/8ae23f7d-a943-43b0-a81a-e691738f85af" />

<img width="621" height="71" alt="image" src="https://github.com/user-attachments/assets/198d9cf9-3865-4c07-af27-b31156f7309a" />

<img width="1131" height="302" alt="image" src="https://github.com/user-attachments/assets/ebde8e09-1d60-477c-a4f8-320672419684" />

<img width="822" height="103" alt="image" src="https://github.com/user-attachments/assets/ba6fdaaf-639c-4b2c-bb65-e341c274b429" />

<img width="932" height="82" alt="image" src="https://github.com/user-attachments/assets/a70b87b8-1d66-4758-8cfe-82f8708f1bea" />

<img width="612" height="58" alt="image" src="https://github.com/user-attachments/assets/d47ca2ef-28bd-496c-9d31-972be27d6785" />

<img width="926" height="92" alt="image" src="https://github.com/user-attachments/assets/8186f005-1b52-4eaa-8b67-ddcdd0d9a719" />







