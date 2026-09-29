<img width="1607" height="516" alt="image" src="https://github.com/user-attachments/assets/2578359e-300a-49e4-8ecd-38fbc82ec784" />

click on instance

<img width="1595" height="717" alt="image" src="https://github.com/user-attachments/assets/1b921acf-5483-47b7-a72d-78b1b2b43e99" />

click enter 2 or 3 times you will get the login prompt

<img width="1917" height="826" alt="image" src="https://github.com/user-attachments/assets/a2e0a94f-8486-4e3d-b158-83ef2ae57a80" />

duplicate the tab and on another window reboot the instance and immediate come back to primary cloud shell screen and press esc esc esc and then you will get the grub menu

<img width="1602" height="801" alt="image" src="https://github.com/user-attachments/assets/e3d34c3a-9a86-4e37-92bc-049817d0d3bf" />

<img width="1532" height="745" alt="image" src="https://github.com/user-attachments/assets/ff96681a-5f2e-492e-8105-5b5e05d87078" />

<img width="1917" height="632" alt="image" src="https://github.com/user-attachments/assets/762d7074-1612-4c32-bd36-b17516ef8301" />

press up down up down key you will get the below screen

<img width="1392" height="717" alt="image" src="https://github.com/user-attachments/assets/c84257f0-dd36-428b-acbc-6f0c155d299a" />

add init=/bin/bash at the end and press ctrl+x

<img width="1407" height="650" alt="image" src="https://github.com/user-attachments/assets/01c3c79a-3042-4fe1-9b7b-4914033cd4b4" />

now you are in recovery shell 

bash-5.1#

<img width="1924" height="758" alt="image" src="https://github.com/user-attachments/assets/ad6d7dc8-386e-40b3-90d4-46af88ec1b6c" />

now run the below commands

~~~
mount -o remount,rw /
~~~

~~~
mount | grep " / "
~~~

~~~
/usr/sbin/load_policy -i
~~~

~~~
cd /home/opc/.ssh
ls -l
~~~

<img width="1262" height="225" alt="image" src="https://github.com/user-attachments/assets/e3cb4ac9-deea-4c58-9988-5fa3238bf9b2" />

taking the backup of the existing key

~~~
cp authorized_keys authorized_keys.bak
~~~

~~~
ls -l
~~~

<img width="852" height="130" alt="image" src="https://github.com/user-attachments/assets/81c39155-0348-4369-9fe9-d474ed49387e" />

Cloud Shell में नई SSH Key Generate करो

~~~
ssh-keygen -t rsa -b 4096
~~~

press enter again enter

<img width="1307" height="426" alt="image" src="https://github.com/user-attachments/assets/5a8c7838-2b60-4462-8cb6-3aa907c7e8fc" />

Step 3: Public Key Copy करो

~~~
cat /root/.ssh/id_rsa.pub
~~~

<img width="1917" height="122" alt="image" src="https://github.com/user-attachments/assets/20df8241-e74a-4cce-af88-122b857bc643" />

Step 2: OPC User की Existing Key का Backup

~~~
cd /home/opc/.ssh
cp authorized_keys authorized_keys.bak
mv authorized_keys authorized_keys.old
~~~

~~~
ls -l
~~~

<img width="720" height="167" alt="image" src="https://github.com/user-attachments/assets/d1a90228-177c-45aa-b278-6bdbe861a9cc" />


Step 3: नई Public Key Add करो

~~~
cat /root/.ssh/id_rsa.pub > /home/opc/.ssh/authorized_keys
~~~

now verify

~~~
cat /home/opc/.ssh/authorized_keys
~~~

<img width="1916" height="151" alt="image" src="https://github.com/user-attachments/assets/9e6dd6ed-dfd2-4fbc-a5e7-c53260ec7100" />

this is the exact same key as old one was


Step 4: Permission Fix

~~~
chmod 600 /home/opc/.ssh/authorized_keys
chown opc:opc /home/opc/.ssh/authorized_keys
~~~

verify it

~~~
ls -l /home/opc/.ssh
~~~

<img width="1011" height="172" alt="image" src="https://github.com/user-attachments/assets/183bd258-c8fb-4cbf-ae59-3f6d0c7fbfd3" />

Reboot करने से पहले

Run:

~~~
cat /root/.ssh/id_rsa
~~~

copy the private key and save it to notepad

<img width="1192" height="507" alt="image" src="https://github.com/user-attachments/assets/2b5ebb6b-1f93-4cff-ab4d-9693c83dc7ad" />

open puttygen click on conversions then import your file click on save private key give the name new-opc-key.ppk and save it

passphrase and confirm passphrase is not required because while key generation i have not given this I had only pressed enter enter


it will create the new .ppk file

now reboot the server

~~~
/usr/sbin/reboot -f
~~~

<img width="1917" height="701" alt="image" src="https://github.com/user-attachments/assets/f8203f88-bb69-49d7-a5b4-89dd09aa570a" />

now your old putty window will not work when you right click and restart session you got the error server refuse the key or key mismatch so now open new putty window with new .ppk key that you have saved now

login successful with new opc private key

<img width="827" height="517" alt="image" src="https://github.com/user-attachments/assets/f71167e4-ba01-4f45-8a45-d8447ed58871" />







