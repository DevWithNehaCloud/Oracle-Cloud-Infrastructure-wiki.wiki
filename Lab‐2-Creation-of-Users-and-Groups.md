In Oracle Cloud Infrastructure (OCI), Users and Groups are the building blocks of Identity and Access Management (IAM). They define who can access your cloud and what they are allowed to do.

Think of it like a Company Office Building:

1. ##  Users (The Individuals)
A User is an individual person or an application that needs to log in to OCI.

Each user has their own credentials (password or API keys).

Important: In OCI, a user has zero permissions by default. Just because they have an ID card doesn't mean they can enter any room.

2. ## Groups (The Teams)
A Group is a collection of users who all need the same type of access.

Instead of giving permissions to every person one by one, you put them into a "bucket" or "team."

For example, you might have a group called Network_Admins and another called Storage_Users.

How They Work Together
In OCI, you don't give permissions directly to a User. Instead, you follow this flow:

Create Users: Add "ABC" and "XYZ" as users.

Create a Group: Create a group called Cloud_Architects.

Add Users to Group: Put "ABC" and "XYZ" into the Cloud_Architects group.

Apply a Policy: Write a rule (Policy) that says: "Allow group Cloud_Architects to manage all resources in the tenancy."


Analogy Users:-An individual employee.
        Groups:-A specific department (HR, IT, Finance).

# Part 1: Steps to Create a Group
In OCI, you should always create the Group first so you have a place to put your User.

Log in to your OCI Console.

Open the Navigation Menu (top-left) and go to Identity & Security.

Under Identity, click on Domains.

<img width="1897" height="817" alt="image" src="https://github.com/user-attachments/assets/6b593792-9236-413c-a841-d1d50d8dda12" />


Click on your domain name (usually Default).

<img width="1918" height="643" alt="image" src="https://github.com/user-attachments/assets/8e91d3a7-508b-4206-b9c4-f8d98fb152a7" />


Click on User management tab.

<img width="1918" height="562" alt="image" src="https://github.com/user-attachments/assets/3096b815-4939-46de-b8f0-8fcbeb01f4e0" />


Click the Create group button.

<img width="1918" height="620" alt="image" src="https://github.com/user-attachments/assets/03ecee37-4cc9-4a8a-976f-64e1cab5e64b" />


Fill in the details:

Name: Give it a clear, functional name (e.g., Storage_Admins or App_Developers).

Description: (Optional) Briefly explain what this group will do.

Add Users (Optional but recommended): You can search for and select the users you want to add to this group right now, or you can skip this and add them later.

Click Create.

<img width="1918" height="872" alt="image" src="https://github.com/user-attachments/assets/af95dd35-cc70-487b-b2af-21ee2adeaf83" />

# Part 2: Steps to Create a User
Now, create the individual identity.

Open the Navigation Menu (top-left) and go to Identity & Security.

Under the Identity section, click on Domains.

<img width="1897" height="817" alt="image" src="https://github.com/user-attachments/assets/6b593792-9236-413c-a841-d1d50d8dda12" />

You will likely see a domain named Default. Click on the name Default.

click on the user management tab.

<img width="1918" height="562" alt="image" src="https://github.com/user-attachments/assets/3096b815-4939-46de-b8f0-8fcbeb01f4e0" />

Click the Create button under Users.

<img width="1916" height="767" alt="image" src="https://github.com/user-attachments/assets/0b6b9240-0ac9-4285-845e-fafd5326f086" />


Enter a Name (e.g., OCI_Learners_Group) and a Description.

<img width="1918" height="827" alt="image" src="https://github.com/user-attachments/assets/862edebc-60df-4091-921f-fc1c470d650a" />


Click Create.

# Part 3: Adding the User to the Group
This is the most important step to link them together.

On the User Details page of the user you just created, scroll down to the Groups section on the left sidebar.

Click Add User to Group.

Select the group you created in Part 1 (e.g., OCI_Learners_Group) from the list.

Click Add.
