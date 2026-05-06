# Object Storage: API Connectivity using Compute (OCI CLI)

## Overview

Object Storage in Oracle Cloud Infrastructure (OCI) can be accessed not only via the Console but also programmatically using **API/CLI from a Compute instance**.

This approach is commonly used to upload backups, logs, or application data directly from servers to Object Storage.

---

## Concept

In this method:

- A **Compute Instance** is used as a client  
- Data is prepared on the server (e.g., compressed using `.tar` or `.zip`)  
- **OCI CLI (API-based)** is used to upload data  
- Data is stored in **Object Storage bucket**

---

## Architecture Flow

Compute Instance (Server)
↓
Prepare File (tar/zip)
↓
OCI CLI (API Call)
↓
Object Storage Bucket


---

## Real-Time Use Case

### Backup Upload using CLI

- Login to Compute instance using PuTTY  
- Convert data into archive file:

tar -cvf backup.tar /data
- Use OCI CLI to upload:

oci os object put --bucket-name my-bucket --file backup.tar


➡️ Backup is uploaded to Object Storage using API connectivity

---

## Key Components

- **Compute Instance** → Source of data  
- **OCI CLI** → Acts as API interface  
- **Object Storage Bucket** → Destination  
- **Archive File (.tar/.zip)** → Backup format  

---

## Why Use API/CLI Instead of Console?

- Automation (cron jobs, scripts)  
- Faster for large data transfers  
- No manual intervention required  
- Suitable for production environments  

---

## Example Scenario

You have application data on a server:

- Compress data into `backup.tar`  
- Use CLI to upload to bucket  
- Schedule daily backup using cron  

---

## Benefits

- Automated backups  
- Secure API-based transfer  
- Scalable storage  
- No manual upload required  

---

## Summary

Object Storage API connectivity using OCI CLI allows Compute instances to directly upload data to buckets, making it ideal for automated backups and real-time data transfer in production environments.

👉
“We can use OCI CLI from a compute instance to upload backup files to Object Storage using API calls, which helps in automation and real-time data transfer.”

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/0dd40707-d3fc-4a72-9c69-4a1ec8c2416f" />


# Steps to connect Object storage with compute

In below screen, we want to upload scripts file to bucket. so, first we have to convert this file in .tar format(we have created a file scripts and inside that we have a file called random.txt)

<img width="828" height="512" alt="image" src="https://github.com/user-attachments/assets/502f5d73-2558-4885-a382-f5ba6197e9b3" />

Now first we convert the scripts folder to tar(zip) folder before sending to the object storage by using the below command.

~~~
tar -cvf scripts05052026.tar scripts
~~~

In the screen below, you will find four tar files, which serve as backups for the scripts.

<img width="810" height="525" alt="image" src="https://github.com/user-attachments/assets/07cf5424-d9ed-4242-be7d-5317efc4b08c" />

Run this command to send file to bucket(here bucket name should be same as you have given in console ex. Test-bucket in my case)

~~~
oci os object put -bn Test-bucket --file scripts05052026.tar
~~~

However, we can observe an error indicating that the OCI command is not found.

<img width="1118" height="107" alt="image" src="https://github.com/user-attachments/assets/73982b6d-6806-4565-9fc5-fda938e739f3" />

# Step 2 : Download OCI cli package

Run below command to download OCI cli package

a)install Python 3 if not already installed:

~~~
sudo dnf install python3
~~~

press y to begin the installation

<img width="1900" height="752" alt="image" src="https://github.com/user-attachments/assets/1ea2fd9c-7486-44f5-8ae8-55ab6bc839a6" />

<img width="1918" height="426" alt="image" src="https://github.com/user-attachments/assets/3ade800a-5fe0-4798-977c-5047e8133816" />

b)Install pip (Python package installer):

~~~
sudo dnf install python3-pip
~~~
press y to begin the installation

<img width="1918" height="716" alt="image" src="https://github.com/user-attachments/assets/813f3727-747c-4c56-b313-4b0e3ce97b4f" />

c)Install OCI CLI using pip:

~~~
python3 -m pip install oci-cli --upgrade
~~~

<img width="1918" height="980" alt="image" src="https://github.com/user-attachments/assets/63d5e1e5-8b1c-41a3-abc9-9cd12addbfdb" />

The OCI cli package has been successfully downloaded.

d)Verify the version:

~~~
oci --version
~~~

<img width="501" height="74" alt="image" src="https://github.com/user-attachments/assets/6f1164e3-8639-4e25-8618-0f2f218a9e51" />

Again Run below command to send file in bucket

~~~
oci os object put -bn Test-bucket --file scripts05052026.tar
~~~

<img width="1128" height="67" alt="image" src="https://github.com/user-attachments/assets/11a83912-5082-45ba-b5f3-ed3b806f6be1" />

Say no to creating through browser.

We will create through CLI.

Always enter default location to save config file

Enter user's OCID

<img width="967" height="440" alt="image" src="https://github.com/user-attachments/assets/54e3f64b-fd3f-419b-aafc-38acba70bdb0" />

<img width="1602" height="762" alt="image" src="https://github.com/user-attachments/assets/9f6e92eb-9a25-4011-a5d3-d6711c06e81a" />

<img width="1412" height="621" alt="image" src="https://github.com/user-attachments/assets/7fcaf528-1d6f-48fe-8786-24f4b496ad16" />

Enter tenancy's OCID

<img width="1596" height="695" alt="image" src="https://github.com/user-attachments/assets/6cb2070d-679b-4ac2-b470-5121ce0de94e" />

<img width="1418" height="716" alt="image" src="https://github.com/user-attachments/assets/1a26b6aa-3000-46bb-abe7-8c508e00539b" />

<img width="928" height="408" alt="image" src="https://github.com/user-attachments/assets/1154f5ab-7bcd-4129-8bd7-1e4ecf1d3ea1" />

Enter default in below screen

write **default password (N/A) **

<img width="1513" height="452" alt="image" src="https://github.com/user-attachments/assets/5d50f64e-8db8-412e-b47b-6614c3902a61" />

Open .oci folder

view config file using cat command

Ensure that all the details are accurate and match what you initially entered while creating the configuration file.

<img width="678" height="152" alt="image" src="https://github.com/user-attachments/assets/180b35fb-36b3-4504-af87-90674a332601" />

<img width="782" height="190" alt="image" src="https://github.com/user-attachments/assets/aa514e71-f2d3-4674-ae51-2af6aea698fd" />

Use the cat command to view the API public key and copy it into Notepad for later use.

<img width="601" height="229" alt="image" src="https://github.com/user-attachments/assets/de9ac7b3-2ee5-4a64-8866-eaa424585a3a" />

# Step 3 : Setting Up API Key for OCI User

Now in OCI console navigate to the user section within the default domain under Identity & Security

<img width="1918" height="608" alt="image" src="https://github.com/user-attachments/assets/2dad273b-d550-4ca8-b442-a17a359ba770" />

<img width="1591" height="738" alt="image" src="https://github.com/user-attachments/assets/7ca8303a-a351-4d63-b144-fb5245d4c861" />

<img width="1591" height="433" alt="image" src="https://github.com/user-attachments/assets/192c4547-2291-4e4b-81d1-02fbd536b142" />

<img width="1587" height="467" alt="image" src="https://github.com/user-attachments/assets/3a22add1-2626-4f3b-8137-0f2131b0580f" />

<img width="1503" height="578" alt="image" src="https://github.com/user-attachments/assets/139d2aed-159b-4e69-8bf2-07e97952619a" />

<img width="1130" height="172" alt="image" src="https://github.com/user-attachments/assets/9b46c1cb-74c4-4d78-ab92-b4cebfb6eeb3" />

The following screen will appear after adding the API key

You can now verify that all the details in the tab match the ones we entered while creating the configuration file in putty

<img width="1538" height="752" alt="image" src="https://github.com/user-attachments/assets/79bed0fb-3a5c-41be-811d-a00fb7856948" />

<img width="895" height="112" alt="image" src="https://github.com/user-attachments/assets/51981bc5-376e-46e3-982e-6bc0eb30a259" />


The bucket is now successfully linked to the instance, allowing us to transfer the backup from the instance to the bucket.

Run below command to transfer file to bucket

~~~
oci os object put -bn Test-bucket --file scripts01012025.tar
~~~

<img width="1112" height="195" alt="image" src="https://github.com/user-attachments/assets/4d5f3783-5617-4779-a2c3-a7b10076f2f1" />

As the user was an administrator, I had already created a policy to manage all resources in the tenancy.

However, if you encounter an error while uploading a file, it might be due to a lack of permissions. To address this, we created a policy that allows the user/group to manage objects in Compartment.

~~~
allow service objectstorage-us-ashburn-1 to manage object-family in compartment hub-compute-and-storage-compartment where target.bucket.name = 'Test-bucket'
~~~



Now as we can see, file is transferred in bucket successfully.

<img width="1597" height="792" alt="image" src="https://github.com/user-attachments/assets/90b49d96-fc9b-47e7-a196-23c639c8084a" />


































