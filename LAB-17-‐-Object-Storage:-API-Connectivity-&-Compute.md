# Steps to connect Object storage with compute

In below screen, we want to upload scripts file to bucket. so, first we have to convert this file in .tar format

<img width="828" height="512" alt="image" src="https://github.com/user-attachments/assets/502f5d73-2558-4885-a382-f5ba6197e9b3" />

Now first we convert the scripts folder to tar(zip) folder before sending to the object storage by using the below command.

~~~
tar -cvf scripts05052026.tar scripts
~~~

In the screen below, you will find four tar files, which serve as backups for the scripts.

<img width="810" height="525" alt="image" src="https://github.com/user-attachments/assets/07cf5424-d9ed-4242-be7d-5317efc4b08c" />

Run this command to send file to bucket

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





















