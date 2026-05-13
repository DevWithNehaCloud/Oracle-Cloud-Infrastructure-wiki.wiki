🔥 Steps for Troubleshooting

1. Navigate to Networking and select the option Virtual Cloud Networks

<img width="1912" height="541" alt="image" src="https://github.com/user-attachments/assets/7350c5c9-4a4f-4c06-88f4-4f075bd0e964" />

2. Select the compartment where our network(VCN) is created

<img width="1597" height="617" alt="image" src="https://github.com/user-attachments/assets/3959a1df-7ec4-45b7-b9c9-83eb32bd28b1" />

3. Under HUB_NETWORK go to subnet tab and click on [public subnet-HUB_NETWORK], as our instance is hosted on it.

<img width="1596" height="795" alt="image" src="https://github.com/user-attachments/assets/9920947f-dfc1-45f4-a111-a75ad579e46a" />

4. Inside public subnet-HUB_NETWORK go to security tab which is equivalent to firewall and select the option [Default Security List for HUB_NETWORK]

<img width="1587" height="747" alt="image" src="https://github.com/user-attachments/assets/788e64ba-bea6-4267-af75-08e5dd9db5e3" />

5. Under Default Security List for HUB_NETWORK select the tab security rules

<img width="1596" height="567" alt="image" src="https://github.com/user-attachments/assets/8d6eb9a6-d938-4915-94a3-7b49bf89b3cb" />

<img width="1597" height="670" alt="image" src="https://github.com/user-attachments/assets/202b4479-e5e9-4b57-98a5-6e45c8b07637" />

<img width="1591" height="532" alt="image" src="https://github.com/user-attachments/assets/e6a96f01-b94a-4168-b49e-a66fbf70684e" />

6. To form a connectivity via putty this rule is mandatory

<img width="1587" height="600" alt="image" src="https://github.com/user-attachments/assets/cb944d4f-6c7f-4cfa-8b9b-70ccac7c53fc" />

7. As we can see "TCP traffic for ports: 22 SSH Remote Login Protocol" rule is there hence we can login to Putty.

<img width="821" height="180" alt="image" src="https://github.com/user-attachments/assets/32063ce5-7d65-4c4a-99ce-65272a539dff" />



8. What if we delete the rule "TCP traffic for ports: 22 SSH Remote Login Protocol" ?

<img width="1587" height="552" alt="image" src="https://github.com/user-attachments/assets/6d741f74-5523-43bd-a15c-57818197b63d" />

<img width="756" height="280" alt="image" src="https://github.com/user-attachments/assets/f250b792-1fb0-4d43-8648-d0150d895ce1" />


We'll not be able to login

<img width="822" height="512" alt="image" src="https://github.com/user-attachments/assets/fc8a3015-a2ab-47d8-bddd-1419bf3cfa57" />

9. To fix the issue lets add back the rule "TCP traffic for ports: 22 SSH Remote Login Protocol"

<img width="1596" height="681" alt="image" src="https://github.com/user-attachments/assets/d609f16f-5913-4402-a740-54bc5a28fab9" />

<img width="1917" height="745" alt="image" src="https://github.com/user-attachments/assets/e12ce678-4801-4c44-9601-a24709a2e399" />

Now, let's try to login again

<img width="820" height="202" alt="image" src="https://github.com/user-attachments/assets/6fb0096f-dbbc-4be2-bdb7-affb73928d2a" />


🔧 Troubleshooting Routes and Gateways

1. Inside public subnet-HUB_NETWORK, we'll see the route table

<img width="1590" height="742" alt="image" src="https://github.com/user-attachments/assets/6f0d3284-86ff-49ba-9fa9-442ebd2755ce" />

<img width="1585" height="417" alt="image" src="https://github.com/user-attachments/assets/da05e32a-a035-4fee-8712-08487a8404a2" />

<img width="1587" height="546" alt="image" src="https://github.com/user-attachments/assets/6773de12-1c9b-4ac7-8f0c-e3eea34d8925" />

<img width="1590" height="652" alt="image" src="https://github.com/user-attachments/assets/30f6cb6a-9b0c-4bfd-a7ea-a7553828ead3" />


If we delete the route rule, we'll not be able to connect to internet

<img width="1591" height="750" alt="image" src="https://github.com/user-attachments/assets/a4240cd0-021a-436d-9faf-9746a9f9b366" />

Now again we won't be able to login to putty.

<img width="821" height="511" alt="image" src="https://github.com/user-attachments/assets/1a665de0-96a5-4b04-88ea-4b496140d6a6" />

2. Navigate to HUB_NETWORK and select the gateway tab and scroll down to Internet Gateways

<img width="1585" height="752" alt="image" src="https://github.com/user-attachments/assets/1b96e88f-9f9f-43f8-ad4f-486638d6d2f3" />

<img width="1582" height="671" alt="image" src="https://github.com/user-attachments/assets/58470582-dd98-4d25-a849-c11f3829ddc8" />



lets terminate the internet gateway

<img width="1587" height="647" alt="image" src="https://github.com/user-attachments/assets/991800a2-e7c3-4470-a997-2995cd518cbc" />

<img width="742" height="272" alt="image" src="https://github.com/user-attachments/assets/5e2cc256-4ae0-4c10-85a2-bdc45caea00c" />


Now, again we cannot login to putty

<img width="821" height="512" alt="image" src="https://github.com/user-attachments/assets/14785338-4634-4d71-8f3f-0e6cf116cda0" />



3. Let's create the route table back

<img width="1590" height="742" alt="image" src="https://github.com/user-attachments/assets/912f33bc-5528-4715-9298-324a79323f8f" />

<img width="1915" height="740" alt="image" src="https://github.com/user-attachments/assets/7529d247-cd79-4f6b-bf7a-0f81eff6a3a3" />




As there is no gateway, we can't create route table.


4. As we know to land traffic, we need internet gateway, so let's create it

<img width="1590" height="612" alt="image" src="https://github.com/user-attachments/assets/3304fa12-5bf1-4c18-ad87-b92c2088a8d0" />

Scroll down for Internet Gateway and click on Create Internet Gateway

<img width="1587" height="657" alt="image" src="https://github.com/user-attachments/assets/9065209f-cce0-4729-9338-ba041305e9a9" />

<img width="1917" height="750" alt="image" src="https://github.com/user-attachments/assets/d12cbae9-bc8d-40f1-aca1-a82cc6809827" />



5. As we have internet gateway, let's create route

<img width="1590" height="707" alt="image" src="https://github.com/user-attachments/assets/ebb4bb6e-617c-46f8-ae2d-950be6027545" />

<img width="1917" height="746" alt="image" src="https://github.com/user-attachments/assets/586537e5-dad4-478a-9c0f-743793a9702c" />

<img width="1590" height="747" alt="image" src="https://github.com/user-attachments/assets/26081065-3d86-477e-95dd-5dce33b47442" />


6. Now let's try to reconnect via putty and it will be connected.

<img width="821" height="208" alt="image" src="https://github.com/user-attachments/assets/e2e941b5-5dd4-45e0-af49-eb81b8d801e8" />












 



