<img width="1918" height="647" alt="image" src="https://github.com/user-attachments/assets/ba013c3b-341a-459b-b3d0-d0fa660dd0ee" />

give the name and leave all the default things and click create

<img width="1917" height="692" alt="image" src="https://github.com/user-attachments/assets/d371ecfc-d4b8-455c-a5a4-49b077561248" />

<img width="1667" height="782" alt="image" src="https://github.com/user-attachments/assets/8558a66e-0e1f-4852-891c-fa32ab80fe6f" />

<img width="1663" height="552" alt="image" src="https://github.com/user-attachments/assets/b21eca48-5c75-487d-99a2-969b81859e6e" />

<img width="1661" height="805" alt="image" src="https://github.com/user-attachments/assets/d6ab74b2-3a80-4aa1-a862-a161ae2fe2de" />

Mount Target IP  : 10.0.0.212
Mount Target     : hub-private-subnet

VM1              : hub-public-subnet
VM2              : hub-public-subnet


यह कोई problem नहीं है। ✅

अगर दोनों subnets same VCN (hub-vcn) में हैं, तो public subnet और private subnet एक-दूसरे से internal private IP पर communicate कर सकते हैं, बशर्ते Security Rules allow हों।

login to vm1 and run this command

~~~
sudo dnf install -y nfs-utils
~~~

~~~
showmount -e 10.0.0.212
~~~

<img width="613" height="115" alt="image" src="https://github.com/user-attachments/assets/8a5c86a4-bc8d-4104-9065-2a7a9ec07695" />

इसका मतलब:

✅ VM → Mount Target connectivity working है
✅ NFS service working है
✅ Export visible है
✅ Security Rules ठीक हैं

अब अगला step: FSS को mount करना

now run the commands

~~~
sudo mkdir /fss-share
~~~

~~~
sudo mount -t nfs 10.0.0.212:/FileSystem-20260815-1125-22 /fss-share
~~~

~~~
df -h | grep fss
~~~

<img width="1243" height="162" alt="image" src="https://github.com/user-attachments/assets/7adf1e40-4575-47c3-9694-c61a1c6bb288" />


मतलब OCI ने तुम्हें 8 Exabytes logical capacity दिखाई है (FSS dynamically scalable है)।

अब VM1 पर file बनाओ

~~~
sudo su -
~~~

~~~
echo "Hello from VM1" > /fss-share/test.txt
~~~
Check:
~~~
cat /fss-share/test.txt
~~~
Output:

Hello from VM1


<img width="770" height="103" alt="image" src="https://github.com/user-attachments/assets/b70ab301-116d-4626-a0cc-45b3d390460d" />

now go to VM2 and do the same steps

<img width="887" height="181" alt="image" src="https://github.com/user-attachments/assets/d959d133-b62f-4983-90e7-aaeb226fa2e5" />

~~~
cat /fss-share/test.txt
~~~
Output:

it should be Hello from VM1

<img width="532" height="75" alt="image" src="https://github.com/user-attachments/assets/11722c00-8e49-4951-a625-d779698acdae" />


Now it is proved that

VM1 → File Create
      ↓
OCI File Storage Service
      ↓
VM2 → Same File Read

यानी दोनों VMs एक ही shared storage use कर रहे हैं।

extra verification on VM2
~~~
sudo su -
~~~
फिर:
~~~
echo "Hello from VM2" > /fss-share/test2.txt
~~~

फिर check करो:
~~~
cat /fss-share/test2.txt
~~~

<img width="972" height="198" alt="image" src="https://github.com/user-attachments/assets/0efefba4-8057-4bd4-be0c-af857b8925e5" />

now again in VM1 run

~~~
cat /fss-share/test2.txt
~~~
<img width="598" height="81" alt="image" src="https://github.com/user-attachments/assets/a7c1421a-2a4b-4af6-a606-d47b96fce92d" />

✅ Same FSS mount दोनों VMs पर है
✅ VM1 की file VM2 को दिख रही है
✅ VM2 की file VM1 को दिख रही है
✅ Shared Storage successfully working

Interview Answer (Real Practical Experience)

"I configured OCI File Storage Service by creating a File System and Mount Target. I mounted the same NFS file system on two Compute Instances and verified shared access by creating files from one VM and accessing them from the other. This demonstrated shared storage across multiple servers."


OCI FSS Architecture

                OCI File Storage Service
                         |
                  Mount Target
                    10.0.0.212
                         |
         ---------------------------------
         |                               |
         |                               |
     App-Server-01                  App-Server-02
      /fss-share                     /fss-share
         |                               |
         -------- Same Files ------------


Interview Question: What is Mount Target?

"A Mount Target is an NFS endpoint that provides network access to an OCI File Storage Service file system. Compute Instances use the Mount Target IP address to mount and access the shared file system."

Block Volume = Storage for one server
FSS = Shared storage for multiple servers