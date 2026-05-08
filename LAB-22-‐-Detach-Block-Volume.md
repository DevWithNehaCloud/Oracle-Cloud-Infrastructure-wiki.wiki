
# Detach Block Volume from Instance
Before detaching a block volume from an instance, it is important to safely unmount the file system from the operating system level.
Unmounting ensures that all pending read/write operations are completed and prevents data corruption or file system issues.
In this process, the volume was first unmounted from the Linux instance using PuTTY commands.
After confirming that the volume was no longer in use, the block volume was detached from the OCI Console.
This approach helps maintain data integrity and ensures the block volume can be safely reattached to another instance if required.



## Steps to Detach Block Volume
Before detaching the Block volume, Please use the steps below to confirm the block volume data on the new instance.

Step 1: Run commands in puTTY to confirm the block volume data on the new instance.

- Add a test file in the mounted folder /u01
- Display the total size of the current directory

<img width="820" height="281" alt="image" src="https://github.com/user-attachments/assets/f0a97d3b-8219-4917-9172-f203068dc6e7" />

Run below commands before unmounting block volume

~~~
lsblk
~~~
~~~
df -h
~~~
<img width="1015" height="546" alt="image" src="https://github.com/user-attachments/assets/b0c2cd3f-99ec-44f3-a220-6171092dc5a8" />

Now unmount block volume that is currently mounted at the /u01 directory

~~~
umount /u01
~~~
<img width="535" height="82" alt="image" src="https://github.com/user-attachments/assets/4062ae9a-b6fd-4ee5-a650-73a131be3655" />

Again, run the commands to check volume is unmounted or not?

<img width="815" height="242" alt="image" src="https://github.com/user-attachments/assets/6d7e5e5f-4f5d-41e9-bf8c-96b2ca7e7023" />

~~~
df -h
~~~
<img width="817" height="269" alt="image" src="https://github.com/user-attachments/assets/7cae4c3e-26e0-45d2-bf96-8de9f2cec532" />


Since the mounted folder is not visible, but the volume is still present, we will execute the iSCSI detach command in PuTTY.

Open that particular attached BV in OCI Go to three dots,

<img width="1917" height="662" alt="image" src="https://github.com/user-attachments/assets/feef8718-a9ff-453e-88b2-aeee317ded12" />


Select iSCSI commands & information and copy the detach commands and run in putty.

<img width="1537" height="752" alt="image" src="https://github.com/user-attachments/assets/aa7769b6-a8c7-4d17-817c-3cb3c3a9dbb1" />


~~~
sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:aab162f9-6a2a-480a-877c-ad8fd94c5a10 -p 169.254.2.2:3260 -u
sudo iscsiadm -m node -o delete -T iqn.2015-12.com.oracleiaas:aab162f9-6a2a-480a-877c-ad8fd94c5a10 -p 169.254.2.2:3260
~~~
<img width="1197" height="207" alt="image" src="https://github.com/user-attachments/assets/46f973ed-38a0-4073-9824-8072fdffc821" />

And again run lsblk command to check

~~~
lsblk
~~~
<img width="822" height="181" alt="image" src="https://github.com/user-attachments/assets/60b1de8f-91ad-4056-bdce-aac9c2162572" />

So, now the block volume is not showing.

Before detaching the volume in OCI, we'll remove the last line from the fstab file that was added during mounting by pressing esc i and then save by pressing esc:wq.

~~~
vi /etc/fstab
~~~
you can check that the last line is removed now by using command 
~~~
cat /etc/fstab
~~~

<img width="1530" height="682" alt="image" src="https://github.com/user-attachments/assets/dbe630f8-09e7-41b7-97a2-c5250a46b156" />

Step 2: Now detach BV using console

Now, we will detach block volume in OCI

<img width="1590" height="617" alt="image" src="https://github.com/user-attachments/assets/9469af6c-826a-4e1c-b66c-f417e5bc9153" />

<img width="747" height="647" alt="image" src="https://github.com/user-attachments/assets/2b911098-cec9-42b3-be9a-a3e969c31bdd" />

<img width="742" height="277" alt="image" src="https://github.com/user-attachments/assets/d942b1c5-b502-4d0b-b342-b37d6f5c811c" />

<img width="1587" height="642" alt="image" src="https://github.com/user-attachments/assets/e7bcf13c-ceef-4365-b879-69d6c045bb90" />

Now we can see, block volume has been detached.

<img width="1595" height="747" alt="image" src="https://github.com/user-attachments/assets/c5d2de1a-06d9-47c1-937b-44726b4b8bea" />






