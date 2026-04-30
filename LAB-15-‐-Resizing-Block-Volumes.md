# Resizing Block Volumes (OCI)

In Oracle Cloud Infrastructure, block volumes can be resized to increase storage capacity without recreating the volume or losing data.

This feature allows you to: 

- Expand storage as your data grows

- Avoid downtime in most cases

- Dynamically scale your infrastructure

👉 After resizing the block volume in OCI, you must also extend the partition/LVM and file system at the OS level to use the additional space.


# Steps to Resize Block Volumes

## 1.Increase size via console

<img width="1897" height="691" alt="image" src="https://github.com/user-attachments/assets/02fc9e27-a9b1-4182-a1c9-186143aaf288" />

<img width="1917" height="687" alt="image" src="https://github.com/user-attachments/assets/45be747b-0eed-4711-95ba-de346c54e14d" />

<img width="1535" height="748" alt="image" src="https://github.com/user-attachments/assets/4180c20b-225d-41d9-bcc8-c18590c092a9" />

When you click on copy then copy the both rescan command in your notepad because we will use it later.

<img width="748" height="438" alt="image" src="https://github.com/user-attachments/assets/3bd46d22-c0f4-48e9-9c4c-cbcd35aacd9d" />




## Increase the size of Disk

Next, we will use a rescan command that needs to be run in PuTTY to increase the size of the block volume.

Before running this command, we will check the size of block volume
~~~
lsblk
~~~

<img width="817" height="515" alt="image" src="https://github.com/user-attachments/assets/767e9188-e20f-4cfe-bf85-339ab90a19e9" />

To check the current size of the specific disk we want to increase
~~~
lsblk -ap /dev/sdb | head -2
~~~

<img width="697" height="107" alt="image" src="https://github.com/user-attachments/assets/60a15652-ac54-4f5d-ab4a-763dac31ed88" />

Now, Edit the copied rescan command (that you have copied from the OCI console) according to the current requirement (i.e., which disk we want to upgrade ex. /dev/sdb because sdb is the disk here)

~~~
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
~~~

~~~
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
~~~

<img width="823" height="211" alt="image" src="https://github.com/user-attachments/assets/f98374ba-4986-4827-8e0d-f908015c0719" />

and then run lsblk command to check disk size is increased or not
~~~
lsblk
~~~
<img width="818" height="243" alt="image" src="https://github.com/user-attachments/assets/e2d1b262-a501-463a-a747-22ed3f4c36b4" />

~~~
lsblk -ap /dev/sdb | head -2
~~~

<img width="802" height="88" alt="image" src="https://github.com/user-attachments/assets/f4bbe50c-1a8e-4200-873c-5ad28d4ec479" />

## To Verify whether the partition exists

~~~
sudo parted /dev/sdb print
~~~

<img width="823" height="221" alt="image" src="https://github.com/user-attachments/assets/b37d343e-3374-4cb4-9e2e-690be9b1709f" />

## Increase the partition to new size
~~~
sudo growpart /dev/sdb 1
~~~

<img width="906" height="93" alt="image" src="https://github.com/user-attachments/assets/08dc9008-bfe1-4a3c-8755-c268cbb4d834" />

Again run the partition command and check the size of part
~~~
sudo parted /dev/sdb print
~~~

Now size of the partition is increased 

<img width="913" height="222" alt="image" src="https://github.com/user-attachments/assets/802d4543-f8eb-49e1-be2f-326bd29841d2" />


Run lsblk command and check size of disk and partition
~~~
lsblk
~~~
As we can see, the size has increased 

<img width="920" height="252" alt="image" src="https://github.com/user-attachments/assets/8fd413e6-7eaf-4284-9575-2c8cc903f25e" />


Now, run the command to display detailed information about a specific logical volume (lv_u01) in a volume group (vg_u01)

~~~
sudo su - root
~~~

~~~
lvdisplay -am /dev/mapper/vg_u01-lv_u01
~~~

The logical volume is still the same as before; it has not increased yet

<img width="1080" height="568" alt="image" src="https://github.com/user-attachments/assets/73a11f4f-30bf-4476-aec9-aa1ea2aadcc6" />

next, we Resize the Physical Volume
~~~
pvresize /dev/sdb1
~~~
~~~
pvdisplay /dev/sdb1
~~~

Physical volume still display the old volume in allocated PE

<img width="918" height="345" alt="image" src="https://github.com/user-attachments/assets/6797fdc0-09ce-4475-97ad-6cce2920b51d" />

we can check volume group allocated PE also
~~~
vgdisplay vg_u01
~~~
<img width="917" height="477" alt="image" src="https://github.com/user-attachments/assets/fe78aaac-e92e-4527-83c0-e98e9062820d" />

As we can see below, Logical volume is still not increased
~~~
df -h
~~~
<img width="915" height="292" alt="image" src="https://github.com/user-attachments/assets/cabe2f42-3767-4d5d-80f1-ea03fb4548b7" />

~~~
lsblk
~~~

<img width="917" height="237" alt="image" src="https://github.com/user-attachments/assets/cfbd37ac-6dc0-42de-96ff-305a509d54ed" />

Now, we Extend the Logical volume
~~~
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
~~~

<img width="917" height="103" alt="image" src="https://github.com/user-attachments/assets/8e360034-0155-4e14-a5cf-9f30467b11bc" />

Logical volume is increased now
~~~
lsblk
~~~
<img width="916" height="245" alt="image" src="https://github.com/user-attachments/assets/b06dde9a-36b4-438a-9ff2-9462fe78ec6b" />

But df –h still shows the old value
~~~
df -h
~~~
<img width="917" height="287" alt="image" src="https://github.com/user-attachments/assets/300480f0-a33b-4f68-9318-d070d069342d" />

The last step is to resize the file system to extended 10 gb with right file format
~~~
resize2fs /dev/mapper/vg_u01-lv_u01
~~~

<img width="912" height="141" alt="image" src="https://github.com/user-attachments/assets/ab7ca9ab-21ba-4efa-bb22-b84f70aee9c5" />

Finally, as shown in the screen below, running df -h confirms that the logical volume has been extended to the required size

<img width="920" height="291" alt="image" src="https://github.com/user-attachments/assets/396c06f7-bc50-4a70-839a-c6b77e54b432" />


## Resize Block Volume – Verify in OCI Console

After resizing a block volume (e.g., from 50 GB to 60 GB), you can verify the updated size directly in the OCI Console.

🔎 Steps to Check Block Volume Size

- Login to Oracle Cloud Infrastructure Console
- Open Navigation Menu (☰)
- Go to Storage → Block Storage → Block Volumes

<img width="1858" height="597" alt="image" src="https://github.com/user-attachments/assets/ba612c20-fa63-42a9-b083-58b2b9116ece" />

- Select your resized volume
On the Volume Details page, check:

<img width="1592" height="651" alt="image" src="https://github.com/user-attachments/assets/b043638c-e1f3-4d69-b406-64a1a9a31738" />

👉 If resize is successful, it should show 60 GB (previously 50 GB)

- Open Attached Instances section to confirm correct instance

<img width="1918" height="561" alt="image" src="https://github.com/user-attachments/assets/66e081a2-8e24-4dad-96f5-5f065399bf05" />

<img width="1587" height="586" alt="image" src="https://github.com/user-attachments/assets/042cdee8-5d5e-4413-a893-479698e0f25c" />




