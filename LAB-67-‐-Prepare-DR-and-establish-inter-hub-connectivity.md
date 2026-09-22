
## create hub vcn in secondary(DR) region

<img width="1917" height="735" alt="image" src="https://github.com/user-attachments/assets/e0e733ff-76dc-4409-88bd-020198cf81d1" />

### create hub public subnet

<img width="1917" height="692" alt="image" src="https://github.com/user-attachments/assets/4cb08ccb-03e1-4d12-8eff-6b177576ab2d" />

<img width="1917" height="577" alt="image" src="https://github.com/user-attachments/assets/b31bd87f-3c0d-456d-804c-7c86ba0c454c" />

### create hub private subnet

<img width="1297" height="597" alt="image" src="https://github.com/user-attachments/assets/2936c3d7-c077-45a1-8e50-501c63adc5e4" />

<img width="1917" height="567" alt="image" src="https://github.com/user-attachments/assets/d71ae056-5d47-42ef-8ae5-c71a75294a48" />

<img width="1917" height="707" alt="image" src="https://github.com/user-attachments/assets/f42d8b0f-7e78-4494-bfc3-4bf14e1bd7e9" />

## now create spoke vcn in secondary(DR) region

<img width="1915" height="710" alt="image" src="https://github.com/user-attachments/assets/27ced27f-f623-4819-9b48-5733ceb3125d" />

### create spoke public subnet

<img width="1916" height="601" alt="image" src="https://github.com/user-attachments/assets/23d6f194-4201-43c9-87d9-ed04027d3185" />

<img width="1887" height="617" alt="image" src="https://github.com/user-attachments/assets/3b421db2-9ca4-4259-9b00-95419c5dccf5" />

### create spoke private subnet

<img width="1557" height="607" alt="image" src="https://github.com/user-attachments/assets/20e6986c-3ab2-4975-bf7a-79c44d6418c8" />

<img width="1911" height="612" alt="image" src="https://github.com/user-attachments/assets/93f9b707-1f3c-484f-9bfd-dcba39dc84e7" />

<img width="1672" height="712" alt="image" src="https://github.com/user-attachments/assets/643a4dd2-7434-411b-8c02-d28a1beed566" />

create DRG in secondary(DR) region to connect hub and spoke vcn

<img width="1672" height="537" alt="image" src="https://github.com/user-attachments/assets/7562a52a-b913-47de-8cce-238de82d934a" />

attach hub vcn to DRG

<img width="1917" height="707" alt="image" src="https://github.com/user-attachments/assets/fbfe6d15-bf93-4410-b7cd-d06edea73e9d" />

attach soke vcn to DRG

<img width="1917" height="697" alt="image" src="https://github.com/user-attachments/assets/6c219887-405a-447b-8d9c-f47b015eac0f" />

<img width="1657" height="592" alt="image" src="https://github.com/user-attachments/assets/e45f42da-9b32-4ef2-9cdd-e2b05ef2671b" />

create  RPC connection in both the region
primary region

<img width="1677" height="422" alt="image" src="https://github.com/user-attachments/assets/7802338e-f868-4ce8-80fe-e4db1c6bf8db" />

<img width="1566" height="53" alt="image" src="https://github.com/user-attachments/assets/bf2cd0d3-ef87-4cea-bb33-93f3ea4f0d4c" />

secondary region

<img width="1671" height="511" alt="image" src="https://github.com/user-attachments/assets/3710f2a4-aba6-4893-953a-ee0048e0a4be" />

Copy the OCID of RPC from secondary(DR) region

<img width="1662" height="557" alt="image" src="https://github.com/user-attachments/assets/36378904-98b3-4643-ab73-12913a607e40" />


Paste it in a primary region RPC

<img width="1660" height="490" alt="image" src="https://github.com/user-attachments/assets/bdca1508-0fb3-4d6d-beb8-3273252ca771" />

<img width="1530" height="552" alt="image" src="https://github.com/user-attachments/assets/17464417-54db-414a-8e1c-08eb339d4929" />
<img width="1527" height="77" alt="image" src="https://github.com/user-attachments/assets/35453c44-d8ce-4a54-b08d-32316bc8a30c" />

verify the peer status in both the region

<img width="1656" height="815" alt="image" src="https://github.com/user-attachments/assets/beea93fc-2a35-41e0-86cf-4e949849a601" />

<img width="1662" height="595" alt="image" src="https://github.com/user-attachments/assets/36ddfd14-3e46-4683-9a1c-6642cdb7e001" />


open ashburn primary region hub vcn route table and add the route for DRG and put the CIDR of DR(secondary) region Hub vcn

<img width="1917" height="702" alt="image" src="https://github.com/user-attachments/assets/0b87cd6b-c6f0-4418-b9d7-84051fac3cb6" />

now open hyd secondry region hub vcn route table and add the route for DRG and put the CIDR of primary region Hub vcn

<img width="1917" height="762" alt="image" src="https://github.com/user-attachments/assets/f44fc03c-fb7a-4851-853e-bd7949f5750a" />

create public vm in hub vcn in both the region 

<img width="1650" height="535" alt="image" src="https://github.com/user-attachments/assets/75ef458a-bac3-4187-9496-3a476359a8bd" />

<img width="1657" height="451" alt="image" src="https://github.com/user-attachments/assets/b05ebb83-5040-4af8-8d1c-ce4a9461a57f" />



login to primary region jump server

<img width="1080" height="156" alt="image" src="https://github.com/user-attachments/assets/9d15149c-8d1a-469a-be63-4e7811b2ddba" />

ping the private IP of secondary region server

ping is not working because no security list for ICMP is configured in both the region

<img width="862" height="67" alt="image" src="https://github.com/user-attachments/assets/2f2cc492-a177-44c6-b211-cc0496979c06" />



now configure the security rule in both the region

<img width="1657" height="530" alt="image" src="https://github.com/user-attachments/assets/1a1a8217-7636-41c0-8105-91bc9a08d932" />

<img width="1671" height="682" alt="image" src="https://github.com/user-attachments/assets/efa68450-80cf-4c1a-9112-a569b71ee9ed" />

now ping is working fine

<img width="1220" height="487" alt="image" src="https://github.com/user-attachments/assets/ef9d8e89-321d-444a-a6b4-bef464a08a4f" />


