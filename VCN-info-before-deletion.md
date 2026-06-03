<img width="1592" height="868" alt="image" src="https://github.com/user-attachments/assets/5596bc0b-3ae0-4e4b-bdab-e67dc54cdb0c" />

<img width="1593" height="758" alt="image" src="https://github.com/user-attachments/assets/7842ae52-fc53-453b-9a61-069d6a8f9bf8" />

<img width="1588" height="531" alt="image" src="https://github.com/user-attachments/assets/f52acdc1-bc6c-42a0-a88d-13bceb4e3f39" />

<img width="1602" height="801" alt="image" src="https://github.com/user-attachments/assets/6af93b00-3e75-49ec-953c-c9bc9e9665f7" />

public subnet info

<img width="1595" height="792" alt="image" src="https://github.com/user-attachments/assets/f17a265c-4b5b-4ad1-b327-aa9ed10099e0" />

<img width="1587" height="586" alt="image" src="https://github.com/user-attachments/assets/2cd4bbc1-8bdb-4367-88c3-88ea7888126b" />

<img width="1585" height="777" alt="image" src="https://github.com/user-attachments/assets/294b8f72-d4bd-4565-a365-8dfb5eb15bf5" />

<img width="1591" height="510" alt="image" src="https://github.com/user-attachments/assets/de7967ab-65b9-420c-a53a-ca8bcca02a1b" />

<img width="1595" height="608" alt="image" src="https://github.com/user-attachments/assets/44e2a364-3475-453d-a168-f274578782e3" />

<img width="1578" height="497" alt="image" src="https://github.com/user-attachments/assets/f89229a6-1086-476c-9378-da5b61a5e4f4" />
private subnet info

<img width="1606" height="762" alt="image" src="https://github.com/user-attachments/assets/6fa09de3-46c5-4edb-a950-02fad8d10a87" />

<img width="1576" height="308" alt="image" src="https://github.com/user-attachments/assets/5b60c7a4-4600-410e-9ef9-73401692bf59" />

<img width="1577" height="400" alt="image" src="https://github.com/user-attachments/assets/1c329e84-8e31-49b2-bb55-07e1225e1f23" />

<img width="1583" height="497" alt="image" src="https://github.com/user-attachments/assets/2e97f8a2-397c-4b87-bbc6-bfaaa1e81f6c" />

sl info

<img width="1592" height="650" alt="image" src="https://github.com/user-attachments/assets/f28aea76-e7f9-4a8a-9a7a-2f6f53bd4ed6" />


<img width="1601" height="802" alt="image" src="https://github.com/user-attachments/assets/987b68e1-d03e-4f35-b5cf-7a325b95581d" />

<img width="1590" height="613" alt="image" src="https://github.com/user-attachments/assets/a6326fb3-d5d3-4100-9848-d545acb4611e" />

IG info

<img width="1590" height="738" alt="image" src="https://github.com/user-attachments/assets/a1ef75b3-6909-48f8-832f-1ed92d9bd9f6" />

routing info

<img width="1591" height="770" alt="image" src="https://github.com/user-attachments/assets/d684424b-aed2-4a4f-8427-519724284d7a" />

1.now deleting both the instances first attach with this VCN

<img width="1596" height="587" alt="image" src="https://github.com/user-attachments/assets/eb3d2c6b-69e6-47b7-b3c7-fab07998c6f6" />

2. now deleted both subnets public and private

<img width="1596" height="790" alt="image" src="https://github.com/user-attachments/assets/1369d5f7-f8e5-47f6-bc0f-1b24bf3a78af" />

3. now delete your custom security list that you have created.

no custom security list is showing because i have deleted that

<img width="1587" height="660" alt="image" src="https://github.com/user-attachments/assets/9550ebcf-0a5a-4f94-ba73-b0a4a450f981" />

4. now delete your custom route table that you have created

no custom route table is showing because i have deleted that


<img width="1592" height="728" alt="image" src="https://github.com/user-attachments/assets/d6863c3f-0983-4dba-a0b8-dc850e424ce0" />

5. now delete your custom internet gateway that you have created



<img width="751" height="355" alt="image" src="https://github.com/user-attachments/assets/3efab5f3-7282-4d88-8a27-9ca8af219201" />


it is not allowing to delete because my custom ig is attached in Route Rules of default route table for HUB_NETWORK

<img width="1595" height="750" alt="image" src="https://github.com/user-attachments/assets/393f96d8-bcef-4430-bf8f-d22b7cb97c5a" />

so first i have to remove my custom ig from this route rule

as we can see below it is deleted now

<img width="1590" height="717" alt="image" src="https://github.com/user-attachments/assets/be6b6e3c-8796-4be9-87b8-b9452947c470" />

now we can delete our custom ig

no custom internet gateway is showing because i have deleted that


<img width="1592" height="547" alt="image" src="https://github.com/user-attachments/assets/9b631429-9ba6-4222-80ca-669bfe2afe1a" />

VCN Cleanup Verification: Selected the specific compartment containing the VCN (Hub Network) and initiated a resource scan to ensure all associated resources—such as Subnets, Security Lists, Route Tables, and Internet Gateways—were successfully deleted.

Final Destruction: Once the scan verified that no dependent resources remained, proceeded to safely terminate and permanently delete the VCN.

<img width="1532" height="767" alt="image" src="https://github.com/user-attachments/assets/0499a912-325a-405b-ab0b-6ecaee11e3cd" />


<img width="1533" height="753" alt="image" src="https://github.com/user-attachments/assets/0a5282b5-4a98-47e7-ae11-c843868dae40" />

Automated VCN Wizard Resource Cleanup: The VCN scan identified remaining infrastructure components (NAT Gateway, Service Gateway, Private Route Table, and Private Security List) that were automatically generated by Oracle's VCN Wizard during the initial setup.

Safe Termination: Since the private subnet was already deleted, these remaining wizard-created resources were unattached and posed no operational risk. Proceeded to click "Delete All" to safely purge these components along with the VCN itself, successfully achieving a clean slate.

<img width="1533" height="757" alt="image" src="https://github.com/user-attachments/assets/7057131e-6456-49c6-aa1c-f14894126947" />


6. our VCN has been successfully deleted now

<img width="1595" height="756" alt="image" src="https://github.com/user-attachments/assets/9abb5777-076b-4434-bd38-9ee82f25d0f2" />





































