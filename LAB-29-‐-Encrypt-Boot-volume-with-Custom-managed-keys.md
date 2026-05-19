# Replace oracle managed keys with vault(custom) keys

we will encrypt boot volume oracle managed keys with our vault keys that we have already created.

1. Open Boot volume details page  and click on the option Assign next to Encryption key

<img width="1917" height="845" alt="image" src="https://github.com/user-attachments/assets/05f9b9b1-7914-41ae-a56e-749a7622d785" />

2. Select created vault & vault key and click on assign


<img width="1532" height="750" alt="image" src="https://github.com/user-attachments/assets/37c6070b-610d-45c7-aa90-3010d86d153f" />

It's clear that we currently lack the necessary permissions to change keys in the volume.

Therefore, our first step should be to create a policy that grants the required permissions.

we got the below error because we don't have permission so click on close and create the policy first then assign the keys.

<img width="1538" height="281" alt="image" src="https://github.com/user-attachments/assets/ea834629-54cc-444f-a026-d6d36c1437ae" />

Next we add this policy

~~~

allow service blockstorage to use keys in compartment Hub_compute_and_storage_compartment

~~~

<img width="1917" height="827" alt="image" src="https://github.com/user-attachments/assets/de30797a-aecb-47c0-ac01-2f159d617d03" />

<img width="1917" height="655" alt="image" src="https://github.com/user-attachments/assets/4e00be8f-0618-47af-a2b3-c287d8ec4bed" />

Now we will try again to assign vault key in boot volume

<img width="1537" height="747" alt="image" src="https://github.com/user-attachments/assets/c2a0b52c-7fde-4989-8262-7d85b34fa4f2" />

Finally, vault key has assigned to boot volume

<img width="1917" height="767" alt="image" src="https://github.com/user-attachments/assets/243d5f77-0a82-4635-a643-be3778cf1f16" />










