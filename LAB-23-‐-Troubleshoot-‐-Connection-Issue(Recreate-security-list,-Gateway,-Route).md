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


8. What if we delete the rule "TCP traffic for ports: 22 SSH Remote Login Protocol" ?


We'll not be able to login

9. To fix the issue lets add back the rule "TCP traffic for ports: 22 SSH Remote Login Protocol"



Now, let's try to login again

🔧 Troubleshooting Routes and Gateways

1. Inside public subnet-HUB_NETWORK, we'll see the route table


If we delete the route rule, we'll not be able to connect to internet



2. Navigate to HUB_NETWORK and select the gateway tab



lets terminate the internet gateway


Now, we cannot login to putty


3. Let's create the route table back


As there is no gateway, we can't create route table.


4. As we know to land traffic, we need internet gateway, so let's create it



5. As we have internet gateway, let's create route


6. Now let's try to reconnect via putty











 



