# # Steps to connect Object storage with compute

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

# # Step 2 : Download OCI cli package

Run below command to download OCI cli package

a)install Python 3 if not already installed:

~~~
sudo dnf install python3
~~~

write y to begin the installation






