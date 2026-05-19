# Replace oracle managed keys with vault(custom) keys

we will encrypt block volume oracle managed keys with our vault keys that we have already created.

1. Open block volume details page  and click on the option Assign next to Encryption key

<img width="1917" height="870" alt="image" src="https://github.com/user-attachments/assets/31b46c89-5e99-4897-83dc-e1d21a9984df" />

2. Select created vault & vault key and click on assign

<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/27a61367-8a5e-444d-ae72-4292d1502f9c" />

3. Now, vault key has assigned to block volume. 

<img width="1921" height="842" alt="image" src="https://github.com/user-attachments/assets/36ac9581-6077-4fb5-bdd4-126004899df0" />

> **Note:** 
> We successfully assigned the Vault Key (Custom Key) to the Block Volume without creating any new policies. This is because the required policy (`Allow service blockstorage to use keys`) was already created during the Boot Volume configuration. 
>
> Since both **Boot Volumes** and **Block Volumes** are part of the same **Block Storage** service backend in OCI, a single policy covers both. A new policy will only be required when we assign Custom Keys to a different service, such as **Object Storage (Buckets)**.


