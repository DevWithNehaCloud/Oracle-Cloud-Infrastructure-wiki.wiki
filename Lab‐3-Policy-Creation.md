# Steps to Create a Policy

Log in to your OCI Console.

Open the Navigation Menu (top-left) and go to Identity & Security.

Under the Identity section, click on Policies.

<img width="1918" height="808" alt="image" src="https://github.com/user-attachments/assets/18cee1bc-f6c3-4f71-85e4-1748b58c9153" />


Select a Compartment: On the left side, under the List Scope, select the compartment where you want this policy to live. (Usually, policies are created in the Root compartment so they can govern everything below them).

<img width="1918" height="641" alt="image" src="https://github.com/user-attachments/assets/8f38bc51-2361-4954-9c93-1aacd3016167" />


Click the Create Policy button.

Enter Policy Details:

Name: Give it a clear name (e.g., Lab_Management_Policy).

Description: (Optional) e.g., "Allowing the training group to manage resources."

Policy Builder: You can use the "Show manual editor" switch to type the rule directly.

Enter the Policy Statement:
Type this standard rule (replace the bracketed words with your actual names):

**Syntax**:-Allow group [Your_Group_Name] to inspect instance-family in compartment [Your_Compartment_Name]

Click Create.