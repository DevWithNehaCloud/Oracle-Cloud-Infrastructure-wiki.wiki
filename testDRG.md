# LAB-68: Create Console Connection to Troubleshoot OPC Key Lost Issue

## Introduction

This lab demonstrates how to recover access to an Oracle Linux instance when the SSH private key for the `opc` user is lost.

Instead of creating a new instance, we use an OCI Serial Console Connection to access the server, enter GRUB recovery mode, boot into a Bash shell, generate a new SSH key pair, update the `authorized_keys` file, and regain SSH access using a new private key.

This is a common troubleshooting scenario used by OCI administrators in production environments.

---

# Lab Objective

In this lab, we will:

- Create a Console Connection
- Connect using OCI Cloud Shell
- Reboot the instance
- Access the GRUB boot menu
- Boot into recovery mode using `init=/bin/bash`
- Access the Bash recovery shell
- Generate a new SSH key pair
- Replace the old SSH public key
- Reboot the instance
- Log in using the new private key

---

# Environment Details

| Component | Value |
|------------|---------|
| Cloud Provider | Oracle Cloud Infrastructure (OCI) |
| Operating System | Oracle Linux 9.8 |
| Access Method | Serial Console Connection |
| User | opc |
| Recovery Method | GRUB + init=/bin/bash |

---

# Step 1: Open the OCI Instance

Navigate to:

```text
OCI Console
→ Compute
→ Instances
→ Select Target Instance
```

Verify:

- Instance State = Running
- Console Connection Permission Available

---

# Step 2: Launch Console Connection

Open:

```text
Resources
→ Console Connections
```

Click:

```text
Launch Cloud Shell Connection
```

> Note: Use Cloud Shell Connection instead of Local Connection for this lab.

---

# Step 3: Open Console Session

Cloud Shell opens automatically.

Press:

```text
Enter
Enter
Enter
```

until console output appears.

---

# Step 4: Reboot the Instance

Navigate to:

```text
Instance
→ More Actions
→ Reboot
```

Wait for the reboot process to begin.

---

# Step 5: Access the GRUB Boot Menu

As soon as the reboot starts:

Press:

```text
ESC
```

repeatedly until the GRUB menu appears.

Example:

```text
Oracle Linux Server 9.8
Advanced options for Oracle Linux
```

---

# Step 6: Edit the Boot Entry

Highlight the first boot entry.

Press:

```text
e
```

to edit the boot configuration.

---

# Step 7: Locate the Linux Boot Line

Scroll down until you find a line similar to:

```text
linux ($root)/vmlinuz-...
```

Example:

```text
linux ($root)/vmlinuz-0-rescue-xxxxxxxx
```

---

# Step 8: Boot into Recovery Mode

At the end of the Linux boot line add:

```text
init=/bin/bash
```

Example:

```text
linux ($root)/vmlinuz-0-rescue-xxxxxxxx init=/bin/bash
```

Boot using:

```text
Ctrl + X
```

---

# Step 9: Verify Recovery Shell Access

After booting, the system loads a Bash shell.

Expected output:

```bash
bash-5.1#
```

This confirms that the server has booted into recovery mode successfully.

---

# Step 10: Remount the Root Filesystem

Enable read-write access:

```bash
mount -o remount,rw /
```

Verify:

```bash
mount | grep " / "
```

---

# Step 11: Load SELinux Policy

Execute:

```bash
/usr/sbin/load_policy -i
```

---

# Step 12: Navigate to the OPC SSH Directory

Run:

```bash
cd /home/opc/.ssh
```

Verify the SSH key file:

```bash
ls -l
```

Example:

```text
authorized_keys
```

---

# Step 13: Backup the Existing Authorized Key

Create a backup:

```bash
cp authorized_keys authorized_keys.bak
```

Rename the original file:

```bash
mv authorized_keys authorized_keys.old
```

Verify:

```bash
ls -l
```

Expected:

```text
authorized_keys.bak
authorized_keys.old
```

---

# Step 14: Generate a New SSH Key Pair

Generate a new RSA key pair:

```bash
ssh-keygen -t rsa -b 4096
```

Press Enter for all prompts.

Example:

```text
Enter file in which to save the key:
/root/.ssh/id_rsa

Enter passphrase:
Enter

Confirm passphrase:
Enter
```

Output:

```text
Your identification has been saved in:

/root/.ssh/id_rsa

Your public key has been saved in:

/root/.ssh/id_rsa.pub
```

---

# Step 15: Replace the OPC Public Key

Copy the newly generated public key into the OPC user's authorized keys file:

```bash
cat /root/.ssh/id_rsa.pub > /home/opc/.ssh/authorized_keys
```

Verify:

```bash
cat /home/opc/.ssh/authorized_keys
```

---

# Step 16: Fix File Permissions

Apply the correct permissions:

```bash
chmod 600 /home/opc/.ssh/authorized_keys

chown opc:opc /home/opc/.ssh/authorized_keys
```

Verify:

```bash
ls -l /home/opc/.ssh
```

Expected:

```text
-rw------- authorized_keys
```

---

# Step 17: Reboot the Instance

Reboot the server:

```bash
reboot -f
```

or

```bash
/usr/sbin/reboot -f
```

The instance exits recovery mode and starts normally.

---

# Step 18: Save the New Private Key

Display the newly generated private key:

```bash
cat /root/.ssh/id_rsa
```

Copy the entire key and save it locally.

Example:

```text
-----BEGIN OPENSSH PRIVATE KEY-----
...
-----END OPENSSH PRIVATE KEY-----
```

Save it as:

```text
new-opc-key
```

---

# Step 19: Convert the Key to PPK Format

Open:

```text
PuTTYgen
```

Select:

```text
Conversions
→ Import Key
```

Import:

```text
new-opc-key
```

Leave Passphrase blank.

Click:

```text
Save Private Key
```

Save as:

```text
new-opc-key.ppk
```

---

# Step 20: Login Using the New Key

Open PuTTY.

Configure:

```text
Host Name = <Public IP>
User = opc
Private Key = new-opc-key.ppk
```

Connect to the server.

Successful login confirms that SSH access has been recovered.

---

# Result

Successfully recovered access to an Oracle Linux instance after losing the original SSH private key by using an OCI Serial Console Connection and GRUB recovery mode.

---

# Interview Question

### What would you do if the SSH key for an OCI Linux instance is lost?

**Answer:**

I would create a Serial Console Connection, reboot the instance, access the GRUB boot menu, modify the boot entry by adding `init=/bin/bash`, boot into recovery mode, generate a new SSH key pair, replace the `opc` user's `authorized_keys` file, reboot the instance, and then log in using the newly generated private key.

## STEPS - 

<img width="1607" height="516" alt="image" src="https://github.com/user-attachments/assets/2578359e-300a-49e4-8ecd-38fbc82ec784" />

### 1.click on instance

<img width="1595" height="717" alt="image" src="https://github.com/user-attachments/assets/1b921acf-5483-47b7-a72d-78b1b2b43e99" />

### 2.click enter 2 or 3 times you will get the login prompt

<img width="1917" height="826" alt="image" src="https://github.com/user-attachments/assets/a2e0a94f-8486-4e3d-b158-83ef2ae57a80" />

### 3.Duplicate the browser tab and keep the Cloud Shell session open. In the second tab, reboot the instance. Immediately return to the Cloud Shell console and press Esc repeatedly during startup until the GRUB boot menu appears.

<img width="1602" height="801" alt="image" src="https://github.com/user-attachments/assets/e3d34c3a-9a86-4e37-92bc-049817d0d3bf" />

<img width="1532" height="745" alt="image" src="https://github.com/user-attachments/assets/ff96681a-5f2e-492e-8105-5b5e05d87078" />



### Accessing the Correct GRUB Menu

Initially, after rebooting the instance and repeatedly pressing the **Esc** key, I was redirected to the **GRUB command prompt (`grub>`)** instead of the GRUB boot menu.

The `grub>` prompt does not allow editing the Linux boot entry required for recovery using `init=/bin/bash`.


> The below screen shows the GRUB command prompt (`grub>`), which is not the menu required for SSH key recovery.

<img width="1917" height="632" alt="image" src="https://github.com/user-attachments/assets/762d7074-1612-4c32-bd36-b17516ef8301" />

To access the correct GRUB boot menu, I rebooted the instance again. During the boot process, instead of continuously pressing **Esc**, I pressed the **Up Arrow** and **Down Arrow** keys repeatedly. This paused the automatic boot sequence and allowed me to capture the actual GRUB boot menu.

From this menu, I was able to select the Oracle Linux boot entry and press **`e`** to edit the boot configuration.


> The below screen shows the actual GRUB boot menu used for troubleshooting and recovery. From this menu, the boot entry can be edited by pressing **`e`** and adding **`init=/bin/bash`** to boot into recovery mode.


<img width="1392" height="717" alt="image" src="https://github.com/user-attachments/assets/c84257f0-dd36-428b-acbc-6f0c155d299a" />

Press **`e`** to edit the GRUB boot entry. Navigate to the Linux boot line, add **`init=/bin/bash`** at the end of the line, and press **`Ctrl + X`** to boot into recovery mode.

<img width="1407" height="650" alt="image" src="https://github.com/user-attachments/assets/01c3c79a-3042-4fe1-9b7b-4914033cd4b4" />

After pressing **`Ctrl + X`**, the instance booted using the modified GRUB configuration and entered recovery mode.

A Bash shell prompt appeared:

```bash
bash-5.1#
```

### This confirms that the instance has successfully booted into the recovery shell.

### From this recovery environment, administrative tasks such as resetting SSH keys, modifying system files, updating configurations, and troubleshooting boot issues can be performed without requiring normal SSH access.

bash-5.1#

<img width="1924" height="758" alt="image" src="https://github.com/user-attachments/assets/ad6d7dc8-386e-40b3-90d4-46af88ec1b6c" />

### ### Prepare the Recovery Environment

Execute the following commands to remount the root filesystem in read-write mode, load the required system policies, and access the SSH configuration directory for key recovery.

~~~
mount -o remount,rw /
~~~

~~~
mount | grep " / "
~~~

~~~
/usr/sbin/load_policy -i
~~~

~~~
cd /home/opc/.ssh
ls -l
~~~

<img width="1262" height="225" alt="image" src="https://github.com/user-attachments/assets/e3cb4ac9-deea-4c58-9988-5fa3238bf9b2" />

### taking the backup of the existing key

~~~
cp authorized_keys authorized_keys.bak
~~~

~~~
ls -l
~~~

<img width="852" height="130" alt="image" src="https://github.com/user-attachments/assets/81c39155-0348-4369-9fe9-d474ed49387e" />

### Generate a New SSH Key Pair

### Generate a new RSA SSH key pair from the recovery shell using the following command:

~~~
ssh-keygen -t rsa -b 4096
~~~

### press enter again enter

<img width="1307" height="426" alt="image" src="https://github.com/user-attachments/assets/5a8c7838-2b60-4462-8cb6-3aa907c7e8fc" />

### Copy the Public Key

Display and copy the newly generated public key:

~~~
cat /root/.ssh/id_rsa.pub
~~~

<img width="1917" height="122" alt="image" src="https://github.com/user-attachments/assets/20df8241-e74a-4cce-af88-122b857bc643" />

### Backup the Existing SSH Key

### Create a backup of the current `authorized_keys` file before replacing it with the new public key.

~~~
cd /home/opc/.ssh
cp authorized_keys authorized_keys.bak
mv authorized_keys authorized_keys.old
~~~

~~~
ls -l
~~~

<img width="720" height="167" alt="image" src="https://github.com/user-attachments/assets/d1a90228-177c-45aa-b278-6bdbe861a9cc" />


### Update the Authorized Keys File

Replace the existing SSH public key with the newly generated public key.

~~~
cat /root/.ssh/id_rsa.pub > /home/opc/.ssh/authorized_keys
~~~

now verify

~~~
cat /home/opc/.ssh/authorized_keys
~~~

<img width="1916" height="151" alt="image" src="https://github.com/user-attachments/assets/9e6dd6ed-dfd2-4fbc-a5e7-c53260ec7100" />

### Verify the Updated Public Key

Verify that the contents of the `authorized_keys` file match the newly generated public key.

The output should be identical to the contents of `/root/.ssh/id_rsa.pub`, confirming that the new public key has been successfully updated.

###  Permission Fix

~~~
chmod 600 /home/opc/.ssh/authorized_keys
chown opc:opc /home/opc/.ssh/authorized_keys
~~~


Interview Answer

### chmod 600

### Sets secure permissions on the authorized_keys file so that only the owner can read and modify it.

chown opc:opc

### Changes the ownership of the authorized_keys file to the opc user and group, ensuring SSH authentication works correctly for the OPC account.

### verify it

~~~
ls -l /home/opc/.ssh
~~~

<img width="1011" height="172" alt="image" src="https://github.com/user-attachments/assets/183bd258-c8fb-4cbf-ae59-3f6d0c7fbfd3" />

### Before Reboot

Run:

~~~
cat /root/.ssh/id_rsa
~~~

### copy the private key and save it to notepad

<img width="1192" height="507" alt="image" src="https://github.com/user-attachments/assets/2b5ebb6b-1f93-4cff-ab4d-9693c83dc7ad" />

### Convert the Private Key to PPK Format

Open **PuTTYgen** and select:

```text
Conversions → Import Key
```

Import the saved private key file and click **Save Private Key**.

Save the file as:

```text
new-opc-key.ppk
```

### No passphrase is required because no passphrase was configured during SSH key generation (Enter was pressed for all prompts).

### This creates a new `.ppk` file that can be used for PuTTY authentication.

now reboot the server

~~~
/usr/sbin/reboot -f
~~~

<img width="1917" height="701" alt="image" src="https://github.com/user-attachments/assets/f8203f88-bb69-49d7-a5b4-89dd09aa570a" />

### Verify SSH Key Recovery

### The previous PuTTY session will no longer work because it is still using the old private key.

### When attempting to reconnect, you may receive an error such as:

```text
Server refused our key
```

or

```text
Key mismatch
```

### Open a new PuTTY session and configure it to use the newly created:

```text
new-opc-key.ppk
```

### Connect using the new private key to regain SSH access to the instance.

### login successful with new opc private key

<img width="827" height="517" alt="image" src="https://github.com/user-attachments/assets/f71167e4-ba01-4f45-8a45-d8447ed58871" />

### Note to remember :- PuTTY uses the private key for authentication, but the corresponding public key must be present in the server's authorized_keys file. During SSH authentication, the server validates the private key against the stored public key. Therefore, after generating a new key pair, I updated the authorized_keys file with the new public key and used the matching private key in PuTTY.





