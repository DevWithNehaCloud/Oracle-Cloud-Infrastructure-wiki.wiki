# Port Reachability Within Subnet (Telnet)

The URL uses the HTTPS protocol, which runs on the default port 443.

1. Let's try to perform a telnet test on IP address 142.251.128.238 to check port connectivity on port 443.

<img width="1923" height="414" alt="image" src="https://github.com/user-attachments/assets/9422ddbe-9ae9-4edb-bf4b-15039f12b274" />

2. As we can see, the command does not work because the Telnet software/client is not installed on the system.

Now first switch to root then install telnet
~~~
sudo su - root
~~~
~~~
yum install telnet
~~~

3. As we can see, we're unable to download the package because the TCP protocol is not allowed in the egress security rule. So, let's add a TCP egress rule to allow the traffic.(to download packets we need TCP protocol)

<img width="1918" height="245" alt="image" src="https://github.com/user-attachments/assets/ebd6704d-bb36-4395-b635-4017ea250bd5" />

4. Click on Add Egress Rule, then set the destination CIDR to 0.0.0.0/0 and select the protocol as TCP to allow outbound traffic on TCP ports.

<img width="1533" height="750" alt="image" src="https://github.com/user-attachments/assets/a9addfd1-a32d-4d12-a627-531bdbc4c4ec" />

5. Now we can see that the software is downloading successfully.

<img width="1923" height="827" alt="image" src="https://github.com/user-attachments/assets/cdbc70f5-1f49-4df6-8599-9d0a7672d78e" />

6. Now let's run the Telnet command again to check port connectivity after exit from the root, and this time it works successfully.

<img width="888" height="167" alt="image" src="https://github.com/user-attachments/assets/7265e36d-c84b-4725-886c-2d72b0e8bede" />

7. Let's make the rule more restrictive by adding an egress rule with the CIDR 0.0.0.0/0 and allowing only port 443 instead of allowing all ports.

<img width="1532" height="741" alt="image" src="https://github.com/user-attachments/assets/620d55c4-7962-4424-a020-58adc3d43088" />

its connected.

<img width="958" height="107" alt="image" src="https://github.com/user-attachments/assets/e697b6e1-bbfc-42f1-9ba2-f614b9b8fa53" />

## Now we will connect two instances(bastion-server to bastion-test-server) over a private network.

Let's create another temporary test instance.

<img width="1593" height="582" alt="image" src="https://github.com/user-attachments/assets/bb3cea1e-acb1-49f4-9243-16739f08698c" />

1. Run the ping command using the private IP address of the new instance.

<img width="1205" height="74" alt="image" src="https://github.com/user-attachments/assets/1874e5c2-aad7-4290-bc5f-dbd3869d23c6" />

2. Since the ping command is not getting any response, it means the network traffic is being blocked by the security rules. To allow ICMP traffic between the instances, we first need to add an ingress rule.

<img width="1918" height="737" alt="image" src="https://github.com/user-attachments/assets/e9e507aa-e8aa-466a-9ee0-2c4d1e9fee7f" />

<img width="1573" height="395" alt="image" src="https://github.com/user-attachments/assets/af006b22-dcbd-494b-b54c-25cf5a592832" />

3. The ping command still will not work because we also need an egress rule. Outbound traffic must be allowed so that the instance can send ICMP request packets to the destination instance.


<img width="575" height="70" alt="image" src="https://github.com/user-attachments/assets/64f2eaac-eed1-44a7-b962-969c285f2c21" />

adding egress rule now

<img width="1913" height="747" alt="image" src="https://github.com/user-attachments/assets/bcf2345f-b652-4a3a-b47a-b9261756008f" />

<img width="1578" height="475" alt="image" src="https://github.com/user-attachments/assets/19fca9cf-4ad5-4288-8332-eb01c84ed7b9" />

Now the ping command is working successfully, which means the instances can communicate with each other over the private network.

<img width="1918" height="732" alt="image" src="https://github.com/user-attachments/assets/fa456aae-3f8f-4c83-8ebe-0798e82e7b20" />

### Now that the ping test is working and basic network connectivity between the instances has been verified, let's check application-level connectivity using Telnet.

## Now We will perform a Telnet test from bastion-server to bastion-test-server to verify private connectivity and confirm that the required application port is reachable.

1. Let's try to perform a Telnet test on {target_server_ip} to check port connectivity. As we can see, the connection fails because the required ingress rule has not been added yet to allow inbound traffic on that port.


<img width="551" height="67" alt="image" src="https://github.com/user-attachments/assets/c0bdc931-558d-41cb-8147-2e4b71e531fb" />

2. Let's add an ingress rule by specifying the source CIDR as the source server IP and allowing the TCP protocol on destination port 22 to permit SSH connectivity.

<img width="1918" height="753" alt="image" src="https://github.com/user-attachments/assets/871578ba-bfae-4024-9776-986a03749b7c" />

3. We can see the connection still does not work because the target IP has not been allowed in the egress rule. Outbound traffic from the source instance must also be permitted, 

<img width="602" height="65" alt="image" src="https://github.com/user-attachments/assets/53a1c484-a50f-4071-845d-d70cc0886a0a" />

so let's add the target IP to the egress rule.

<img width="1918" height="752" alt="image" src="https://github.com/user-attachments/assets/f8e1e897-d674-4fe7-bd2d-9caefce4e10f" />

4. Now we can see that the Telnet command works successfully using the target IP, which validates both the IP reachability and port connectivity.

<img width="752" height="131" alt="image" src="https://github.com/user-attachments/assets/cf589f6e-7bb1-4fdd-bf85-3e452f8ac753" />
















