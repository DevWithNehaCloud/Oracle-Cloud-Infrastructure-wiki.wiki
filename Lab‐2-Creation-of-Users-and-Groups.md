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

Under Identity, click on Groups.

Click Create Group.

Enter a Name (e.g., OCI_Learners_Group) and a Description.

Click Create.

# Part 2: Steps to Create a User
Now, create the individual identity.

In the same Identity & Security menu, click on Users.

Click Create User.

Select IAM User (this is the standard type).

Enter the details:

Name: This is usually an email or a unique ID (e.g., neha_dev).

Description: (Optional) e.g., "Developer account for training."

Email: Use a valid email if you want to receive password reset links.

Click Create.

# Part 3: Adding the User to the Group
This is the most important step to link them together.

On the User Details page of the user you just created, scroll down to the Groups section on the left sidebar.

Click Add User to Group.

Select the group you created in Part 1 (e.g., OCI_Learners_Group) from the list.

Click Add.
