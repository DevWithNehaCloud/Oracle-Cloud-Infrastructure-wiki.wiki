# Lab: Network Configuration for Bi-directional Traffic Connectivity

## Objective
The main goal of this lab is to establish **bi-directional traffic connectivity** between an instance located in a Public Subnet (acting as a Jump Server) **bastion-server** and an instance located in a Private Subnet (acting as an Application Server) **app-server** within the **same Virtual Cloud Network (VCN)**.

---

## Architecture Overview
In a secure cloud architecture, production workloads (like Application Servers or Databases) are isolated inside a **Private Subnet** to protect them from direct internet access. To manage, configure, or troubleshoot these private instances safely, we use a bridge known as a **Jump Server** located in a **Public Subnet**.



---

## Key Concepts

### What is a Jump Server (Bastion Host)?
A **Jump Server** (sometimes referred to as a Bastion Host) is a hardened, public-facing virtual machine deployed in a Public Subnet. 

* **Purpose:** It acts as a single, controlled entry point to access instances located inside private subnets.
* **How it works:** Instead of exposing your Private Application Server directly to the internet, you first SSH/RDP into the Jump Server (which has a Public IP). From inside the Jump Server, you then connect to the Private Server using its Private IP.
* **Security Benefit:** It minimizes the attack surface. You only need to open security ports (like Port 22 for SSH) for one public instance rather than all your internal servers.

---

## Lab Components

| Component | Subnet Type | IP Address Type Allowed | Role |
| :--- | :--- | :--- | :--- |
| **VCN** | N/A | Internal CIDR Block | Network Boundary |
| **Jump Server VM** | Public Subnet | Public & Private IP | Gateway for Admins |
| **Application Server VM** | Private Subnet | Private IP Only | Hosts Secure Workloads |

---

## Prerequisites
Before starting the configuration, ensure you have:
* A registered Oracle Cloud Infrastructure (OCI) Account.
* A VCN created with both a Public and a Private Subnet.
* SSH Key pairs generated for instance access.

---

First we will create private subnet as public subnet has been already created for the Jump Server(bastion-server)

Note: Before creating a private subnet, we will first create a dedicated Security List(sl-private-subnet) and Route Table(rt-private-subnet) specifically for it, ensuring complete isolation from the public subnet's configurations.

<img width="1917" height="687" alt="image" src="https://github.com/user-attachments/assets/4d52e7a4-a547-49d4-bea5-c02de213e8c6" />

<img width="1917" height="710" alt="image" src="https://github.com/user-attachments/assets/36782ae6-266f-455b-bf08-dd14499eabbd" />

<img width="1590" height="750" alt="image" src="https://github.com/user-attachments/assets/2df689c9-7ef9-4a1b-8772-c7503150153a" />

<img width="1656" height="775" alt="image" src="https://github.com/user-attachments/assets/4b1bcd20-d6c2-4266-8218-5009c2fee937" />



Now we can see our Public and Private subnets are created, we can see the Jump Server(bastion-server) is already running in the public subnet

<img width="1591" height="727" alt="image" src="https://github.com/user-attachments/assets/a32eeb87-1976-4e07-8e52-21f9836d70db" />
<img width="1592" height="562" alt="image" src="https://github.com/user-attachments/assets/41f3dc5d-0402-4448-9182-af985e6f71fe" />

and we will now create the Application Server in the private subnet.

<img width="1592" height="488" alt="image" src="https://github.com/user-attachments/assets/3d1ebb6a-52e5-4cd6-994c-2e757ec01c54" />

As we can see, the app-server has been successfully created in the Private Subnet, with only a Private IP address assigned and no Public IP address.



## Configuration Steps
## Step 1 : Check connectivity

First, we login to jump server (bastion-server) via public key

Ingress and Egress security rule of public subnet(hub-custom-sl)
<img width="1672" height="812" alt="image" src="https://github.com/user-attachments/assets/9e3c1f40-7715-463b-97dd-1bea6a7ce6bd" />

<img width="822" height="100" alt="image" src="https://github.com/user-attachments/assets/64856077-5d3b-45b2-8b22-1927f4186133" />

Now for ping from jump server to application server first we define Ingress and Egress security rule of private subnet(sl-private-subnet)

In Ingress rule we have given the IPv4 CIDR Block of public subnet with the protocol ICMP

Note-(Here if we don't define anything in egress rule still ping will work)

<img width="1675" height="815" alt="image" src="https://github.com/user-attachments/assets/9d1e9000-41a2-4a02-b79e-bb4708ce8c87" />

Now, attempt to ping the application server from the jump server using the command ping

<img width="737" height="382" alt="image" src="https://github.com/user-attachments/assets/de5c1c93-5202-4547-ad95-cd233cbdda6e" />

as we can see ping is working means connection is established

Now for telnet to connect on port 22 we need to add just one Ingress rule in private subnet(sl-private-subnet)

here we have given the source CIDR as IPv4 CIDR Block of public subnet with the protocol TCP and destination port 22

<img width="1592" height="692" alt="image" src="https://github.com/user-attachments/assets/5baa1b55-7c2c-4b89-930a-d50afb4cf50e" />


As we can see telnet on port 22 is working now means connection is established to an application server

<img width="593" height="130" alt="image" src="https://github.com/user-attachments/assets/0c08716f-f5e0-49bd-8041-a3463f3254ca" />

## Step 2 : Generating keys

Now create a directory named Keys

~~~
mkdir keys
~~~

~~~
ls -lrth
~~~

<img width="601" height="110" alt="image" src="https://github.com/user-attachments/assets/d2352898-3fe8-4d7c-bca2-9ab5174f0000" />

go to the Keys directory

~~~
cd keys
~~~
<img width="437" height="47" alt="image" src="https://github.com/user-attachments/assets/13b2454f-b806-47d9-8a84-cf4386b3ac40" />

now create a file named private key in pem format (like privatekey.pem)

~~~
vi privatekey.pem
~~~
press esc i then paste the private key content(that we have downloaded earlier in pem format before converting into .ppk) then save and exit

<img width="900" height="607" alt="image" src="https://github.com/user-attachments/assets/364a9864-9bdf-4eda-9469-1a9885e68052" />

again press esc then type :wq! and press enter for save and exit

<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/4e24f51e-f0d6-46c3-b922-cfac42eaf1aa" />

<img width="851" height="85" alt="image" src="https://github.com/user-attachments/assets/fb6f7c65-5b0c-48a1-9cd0-00440029bf1b" />

next change the access permissions of privatekey.pem file

~~~
chmod 600 privatekey.pem
~~~

<img width="562" height="42" alt="image" src="https://github.com/user-attachments/assets/edc5ae11-242f-4889-ae74-63d6280a158b" />

first check the path where your key is?
~~~
pwd
~~~

<img width="381" height="66" alt="image" src="https://github.com/user-attachments/assets/3bb4f90f-31fd-4926-9ec7-95fcff86ba4c" />

Now, attempt to access the private application server(app-server) by executing the following command.

~~~
ssh -i /home/opc/keys/privatekey.pem opc@10.0.0.158
~~~

As we can see, we have successfully configured and established connectivity between the public(jump server) to  private server(app-server).

<img width="1200" height="173" alt="image" src="https://github.com/user-attachments/assets/95dbf815-5024-4b78-8941-b7720bbb9a5c" />

<img width="396" height="27" alt="image" src="https://github.com/user-attachments/assets/c598cdd2-15cd-4429-954e-cf5128fb4a04" />









