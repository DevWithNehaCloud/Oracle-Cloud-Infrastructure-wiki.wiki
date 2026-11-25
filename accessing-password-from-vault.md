1. created vault and master encryption key in the same compartment where our instance is

<img width="1677" height="561" alt="image" src="https://github.com/user-attachments/assets/990de41d-b293-40d3-a201-c859cc115e93" />


<img width="1677" height="587" alt="image" src="https://github.com/user-attachments/assets/0fde78c8-7531-4125-9728-17a659559b7c" />

2. now creating secret in vault

<img width="1922" height="777" alt="image" src="https://github.com/user-attachments/assets/bd0f5c56-0ab9-4854-afeb-791825154f7b" />

<img width="1917" height="811" alt="image" src="https://github.com/user-attachments/assets/7d636f02-425f-4d7e-99f9-806131b549a1" />

<img width="1642" height="616" alt="image" src="https://github.com/user-attachments/assets/68f8f377-6c32-4f3d-b2bb-16d8c56dab51" />

After creating the Secret, copy and save its Secret OCID. It is required for the testing step.

3. now creating dynamic group

<img width="1917" height="797" alt="image" src="https://github.com/user-attachments/assets/2ead614b-289c-463a-aab5-8c2007eeaad5" />

<img width="1637" height="467" alt="image" src="https://github.com/user-attachments/assets/7201b27c-62c9-4db5-ac20-c1e108ceb2ec" />

 
<img width="1917" height="777" alt="image" src="https://github.com/user-attachments/assets/f5dd973a-f977-41f7-b340-e49d01ac601c" />

Replace <COMPARTMENT_OCID> with the OCID of the compartment where your instance is. 

This rule includes all matching Compute Instances in that compartment as members of the Dynamic Group.


<img width="1667" height="532" alt="image" src="https://github.com/user-attachments/assets/f87ea724-c1d2-4ffd-82ff-37841d8df042" />

4. now creating IAM policy

<img width="1919" height="555" alt="image" src="https://github.com/user-attachments/assets/8686dd5e-7388-455d-98f0-40d1d66c0d50" />


<img width="1911" height="752" alt="image" src="https://github.com/user-attachments/assets/fa316520-2e7f-46be-bcc6-e6df461325ed" />

<img width="1605" height="682" alt="image" src="https://github.com/user-attachments/assets/6b8da7f5-a0b4-466f-8e9a-a8116723e9d1" />

5. now login to the instance

after installing OCI CLI 

~~~
oci --version
~~~

<img width="457" height="76" alt="image" src="https://github.com/user-attachments/assets/3744a968-edb6-4989-a549-4b5e14fa13b6" />

6. Instance Principal Authentication Test

~~~
oci os ns get --auth instance_principal
~~~

<img width="716" height="107" alt="image" src="https://github.com/user-attachments/assets/32b652f0-e8aa-42b2-87a0-c4f82b7b59c0" />

7. Now Retrieve Vault Secret 

~~~
oci secrets secret-bundle get --secret-id '<YOUR_SECRET_OCID>' --stage CURRENT --auth instance_principal
~~~

<img width="1905" height="471" alt="image" src="https://github.com/user-attachments/assets/003039c7-48e2-4cb3-9749-c6cc45a58b1e" />


8. now Decode the Secret

~~~
echo 'VGVzdFBhc3N3b3JkQDEyMw==' | base64 --decode
~~~

<img width="1199" height="51" alt="image" src="https://github.com/user-attachments/assets/a6670126-9bad-4e21-a631-7f0dbe27980c" />



As an OCI Infrastructure Engineer, I was responsible for implementing secure credential management using OCI Vault.

First, I created an OCI Vault and a Master Encryption Key using AES-256 encryption.

Then, I stored the database credentials as a Secret in Vault.

I created a Dynamic Group for the Compute Instances and configured an IAM policy to allow them to read the specific Secret using Instance Principal authentication.

I also tested the access from the Compute Instance using OCI CLI to verify that the instance could successfully retrieve the Secret without storing any OCI API private keys.

After validating the access, I provided the Secret OCID, region, and authentication details to the Application Team so they could integrate OCI Vault with the application using OCI SDK.

I was also responsible for access control, monitoring, auditing, and coordinating secret rotation.
