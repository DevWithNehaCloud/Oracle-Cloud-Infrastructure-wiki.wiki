# Step 1 : Explore the Object Storage

Click on the Burger Menu in left side, select storage than go to the object storage & archive storage.

<img width="1918" height="607" alt="image" src="https://github.com/user-attachments/assets/489c81da-4580-4ef5-a1c6-0c891310217d" />



Click on create Bucket, Fill in all the details required to create a bucket

**A bucket in Oracle Cloud Infrastructure (OCI) is like a folder in the cloud where you can store your files — things like photos, videos, documents, or backups. **

<img width="1918" height="387" alt="image" src="https://github.com/user-attachments/assets/13d8aaac-7040-4788-b603-6a64cae80ec7" />

<img width="1918" height="657" alt="image" src="https://github.com/user-attachments/assets/f789b978-bee2-43fe-a1e2-7116903c96e6" />

<img width="1911" height="366" alt="image" src="https://github.com/user-attachments/assets/146949f9-bf21-4009-b318-cd6b79869ee4" />

Now Bucket is created .

<img width="1918" height="640" alt="image" src="https://github.com/user-attachments/assets/f350c2d2-f39e-4be9-b24d-0738b823240f" />

<img width="1918" height="731" alt="image" src="https://github.com/user-attachments/assets/ddcc6403-9e0c-41f0-8438-818cdfa7d390" />

# Step 2 : Upload objects in bucket

Scroll down to the left side of the bucket. Under Resources, select Objects, and then click Upload

<img width="1592" height="761" alt="image" src="https://github.com/user-attachments/assets/105cddb2-e08e-4de8-8d79-eb53a0d46223" />

<img width="1591" height="392" alt="image" src="https://github.com/user-attachments/assets/1016af48-642e-477f-9c07-d3daa6764196" />

<img width="1910" height="752" alt="image" src="https://github.com/user-attachments/assets/f28ab492-4fcb-4a8a-bdda-6a7e7ce1e2cd" />

<img width="1918" height="745" alt="image" src="https://github.com/user-attachments/assets/e89d7f6a-69b9-4825-9ba7-cd2f5f5cc7dc" />

<img width="1590" height="627" alt="image" src="https://github.com/user-attachments/assets/1df7b352-4f18-49a0-a230-f8e727817b5b" />

And your object(file) is now uploaded.

# Step 3 . Create Pre-Authenticated request

pre-authenticated request (PAR) for a bucket in Oracle Cloud Infrastructure (OCI), you're basically giving someone a special link that lets them interact with that bucket — without needing to log in.

Under Resources, select Pre-Authenticated request, and then click Create Pre-Authenticated request

<img width="1587" height="701" alt="image" src="https://github.com/user-attachments/assets/ca504d5a-24c6-421b-be2a-dd2a4ff37046" />

<img width="1592" height="593" alt="image" src="https://github.com/user-attachments/assets/88d213f7-bc5a-4f2b-9cbe-07e85ce2d852" />

<img width="1918" height="843" alt="image" src="https://github.com/user-attachments/assets/efb200a2-9f13-4163-8e4e-63b75a898a46" />

"After clicking on Create Pre-Authenticated Request, a tab will appear on the screen containing a Pre-Authenticated Request URL address. You need to copy and save that URL because it will not be shown again.

Just share this URL with the person you want to give access to for that particular object. They only need to copy that address and paste it into Google to open the object. They can execute read/write actions depending on the access type given to them

<img width="1532" height="747" alt="image" src="https://github.com/user-attachments/assets/8d29729a-3005-48e5-b8f5-9ea29bf0cc0a" />

<img width="1601" height="60" alt="image" src="https://github.com/user-attachments/assets/b3bc304d-5a9f-42e6-b5a5-fd5f413739a0" />

file will open

<img width="945" height="562" alt="image" src="https://github.com/user-attachments/assets/b1518ece-3e8f-4819-9624-cf9c03412a47" />

# Step 4 : Lifecycle Rule

A lifecycle rule in a bucket (like in Oracle Cloud Infrastructure) is a way to automatically manage your files over time — kind of like setting up a cleaning schedule for your digital storage.

This could be:

 - Move to archive (for long-term, cheaper storage)
 - Delete (to free up space)
 - Move to infrequent access (if you don’t use the file often)
In the screen below, you can see that Auto-Tiering is enabled

<img width="1588" height="521" alt="image" src="https://github.com/user-attachments/assets/7b445291-87a3-4345-8877-eb2606d544b9" />

<img width="1593" height="512" alt="image" src="https://github.com/user-attachments/assets/b03c8d14-49d9-4bab-9c4d-8a3a424842de" />

<img width="1918" height="655" alt="image" src="https://github.com/user-attachments/assets/ed1be9fc-0712-44d7-be4f-76a3beae9f29" />

<img width="1416" height="478" alt="image" src="https://github.com/user-attachments/assets/61c58ab0-33b7-41a3-98b3-ba19d39204b7" />

<img width="1918" height="752" alt="image" src="https://github.com/user-attachments/assets/4898cfc3-e617-44ae-928d-e86c6076b564" />

<img width="1907" height="302" alt="image" src="https://github.com/user-attachments/assets/971300ef-3d13-488d-bdc6-349db54ea7fb" />

<img width="1593" height="451" alt="image" src="https://github.com/user-attachments/assets/299ce9de-5dfb-4661-8ec6-2d3c29b6a267" />

# Step 5 : Create Retention rule

A retention rule in an OCI bucket is like putting a “do not delete or change” sticker on your files — for a set amount of time.

- During that time, nobody can delete or change those files — not even admins.

- You can choose between: (a) Time-bound rules (e.g. keep for 90 days) (b) Indefinite rules (keep forever until you remove the rule) And if you lock the rule, it becomes permanent — even Oracle Support can’t undo it. So it’s powerful, but you’ve got to use it carefully.

Under Resources, select Retention rule, and then click Create rule. fill all the details and click create

<img width="1592" height="496" alt="image" src="https://github.com/user-attachments/assets/d1db39a3-980d-4af0-ae86-16f9db9c07dd" />

<img width="1918" height="736" alt="image" src="https://github.com/user-attachments/assets/8f5542c3-a88e-4805-b5ee-fcc637903f05" />

Now Retention rule is created

<img width="1588" height="476" alt="image" src="https://github.com/user-attachments/assets/d3b4c68b-a443-401a-aff6-5dda5925e78d" />




























