# Replace oracle managed keys with vault(custom) keys

we will encrypt Object Storage(bucket) oracle managed keys with our vault keys that we have already created.

1. Open your bucket details page  and click on the option Assign next to Encryption key

<img width="1917" height="862" alt="image" src="https://github.com/user-attachments/assets/8c0e1536-f48e-4914-953e-671eee4415e5" />

2. Select created vault & vault key and click on assign

<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/c6cfc4a2-c60d-4777-9cd1-211205a28962" />


It's clear that we currently lack the necessary permissions to change keys in the volume.

Therefore, our first step should be to create a policy that grants the required permissions.

we got the below error because we don't have permission so click on cancel and create the policy first then assign the keys.

<img width="1543" height="190" alt="image" src="https://github.com/user-attachments/assets/e6149e82-8970-4394-b7cc-03c493eefba3" />

Next we add this policy

~~~

allow service objectstorage-us-ashburn-1 to use keys in compartment Hub_compute_and_storage_compartment

~~~


<img width="1917" height="752" alt="image" src="https://github.com/user-attachments/assets/3c888e34-d900-4bf4-b4a0-a8bd30b2ed37" />

I fogot to add the region identifier with the keyword object storage so editing the policy

<img width="1536" height="741" alt="image" src="https://github.com/user-attachments/assets/cd923dfd-b2d6-41ac-8104-56585f6836e6" />


<img width="1915" height="581" alt="image" src="https://github.com/user-attachments/assets/0716be08-7914-4918-a36b-3a886ac40088" />




Now we will try again to assign vault key in bucket

<img width="1912" height="732" alt="image" src="https://github.com/user-attachments/assets/e8fd7b46-970f-4817-aca0-0efa7589c88c" />

Finally, vault key has assigned to bucket

<img width="1591" height="767" alt="image" src="https://github.com/user-attachments/assets/70a6fdca-6bab-4fa6-bf5a-cff76a76c0b8" />









