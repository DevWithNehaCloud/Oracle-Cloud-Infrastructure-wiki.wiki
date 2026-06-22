<img width="1917" height="812" alt="image" src="https://github.com/user-attachments/assets/e6419d5b-0a2d-4588-9dd1-de3fb8c840cd" />

<img width="1917" height="870" alt="image" src="https://github.com/user-attachments/assets/bffae482-ae61-45bd-93dd-73be31d5daaf" />


<img width="1917" height="748" alt="image" src="https://github.com/user-attachments/assets/1dd24530-3bde-4e7b-81a2-69662466ba5a" />

<img width="1917" height="812" alt="image" src="https://github.com/user-attachments/assets/fb3ab353-0e8c-4430-9474-4ab799eb7d3a" />

<img width="1917" height="557" alt="image" src="https://github.com/user-attachments/assets/7bb72a1e-2604-4c3f-b5c0-060f7a541845" />

<img width="1917" height="572" alt="image" src="https://github.com/user-attachments/assets/9fdfe2c5-8353-4350-9172-662ecb7dcdd1" />

Now open code editor within OCI

<img width="1917" height="540" alt="image" src="https://github.com/user-attachments/assets/56bb4e3c-215f-4a97-bb03-90458112b4a3" />

<img width="1917" height="780" alt="image" src="https://github.com/user-attachments/assets/016285e4-6ad9-4890-8647-b47e0f6a71b9" />

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/eab6f62b-ba77-4530-a63f-a90d450cca99" />

press ctrl+s, give the name instance.tf and click on save to save the file

<img width="656" height="566" alt="image" src="https://github.com/user-attachments/assets/b4640f5a-25d6-45b4-8e4b-8617d6667a39" />


now copy the entire content of main.tf

<img width="1917" height="977" alt="image" src="https://github.com/user-attachments/assets/b974a437-8cf4-4ffc-aeec-a1908a98509f" />

and paste it here in the code editor

<img width="1917" height="752" alt="image" src="https://github.com/user-attachments/assets/9df76d42-9835-4d2b-a497-a5ad641cbe49" />

now right click on the file name(instance.tf here) and then click on open in integrated terminal

<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/213f6c73-c8ce-4f26-9e90-d0f102a916e4" />

now in terminal type terraform init

<img width="1495" height="217" alt="image" src="https://github.com/user-attachments/assets/4e19bdab-60c6-45c0-8d0a-354b1af0200f" />

<img width="1497" height="222" alt="image" src="https://github.com/user-attachments/assets/97e04c98-8696-40f2-9d3b-15b9993a5cff" />

now in terminal type terraform plan

<img width="1552" height="250" alt="image" src="https://github.com/user-attachments/assets/a7f62d7f-0297-47b6-8d3c-57addb6d0e69" />

throwing error here

<img width="1495" height="251" alt="image" src="https://github.com/user-attachments/assets/8af8a012-1083-4063-adc9-9435bd9d6636" />

remove this line, save the file and run again terraform plan

<img width="1552" height="352" alt="image" src="https://github.com/user-attachments/assets/e985352e-ba91-4753-a8b1-58327292fced" />

again throwing an error

<img width="1512" height="222" alt="image" src="https://github.com/user-attachments/assets/67b28810-72ed-4919-9167-587b91f96fe5" />

add this provider block

<img width="1557" height="397" alt="image" src="https://github.com/user-attachments/assets/798d53fb-fb42-427f-ac9a-c6e7ea2283ca" />

again terraform plan command will stuck

Now add this line

<img width="1532" height="402" alt="image" src="https://github.com/user-attachments/assets/6fab8b53-8d18-4aad-85d1-feabd1e60b19" />


Terraform plan was hanging because the OCI Cloud Shell environment was defaulting to Instance Principal authentication. The OCI Provider ignored the API key credentials specified in the provider block. Explicitly setting auth = "APIKey" in the OCI provider configuration resolved the issue and Terraform was able to generate the execution plan successfully.

After adding this line terraform plan command willl work successfully

Now run the command terraform apply

type yes

Now check in console instance has been created successfully

<img width="1596" height="552" alt="image" src="https://github.com/user-attachments/assets/df11c798-2244-4dc9-9282-f8a62aadf65d" />


<img width="1557" height="250" alt="image" src="https://github.com/user-attachments/assets/ca5eb71f-3451-4c49-a04f-92ba445e6938" />


<img width="1596" height="522" alt="image" src="https://github.com/user-attachments/assets/47498fa4-07e9-4fa7-bf12-77789d4affe0" />












