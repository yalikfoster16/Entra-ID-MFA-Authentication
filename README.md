# Entra-ID-MFA-Authentication
Hands-on Microsoft Entra ID lab: configuring MFA and authentication for the fictional Foster Technologies, including authentication methods, user registration, Conditional Access, phishing-resistant authentication strength, and break-glass account design.

---

### Tools and Technology

- Microsoft Entra ID (cloud-native tenant)
- Microsoft Entra Admin Center
- Microsoft Authenticator
- Entra ID Authentication Methods Policy
- Entra ID Conditional Access
- Entra ID Authentication Strengths
- Entra ID Sign-in Logs

---

### Part 1: Pilot Group

MFA should be rolled out to a small test group first, then expanded. This limits risk if a setting is wrong.

1: In the Entra ID dropdown select Groups then New Group

2: Create a group with the following information then select Create:

- Group Type: Security
- Group Name: MFA-Pilot
- Members: Bruce Wayne, Peter Parker

<img width="1905" height="980" alt="1-pilot-group" src="https://github.com/user-attachments/assets/6c5b36a5-161e-4515-9baa-cd44db42bce0" />


---

### Part 2: Authentication Methods Policy

The Authentication Methods policy controls which sign-in methods users are allowed to use, and for whom.

1: In the Entra ID dropdown select Authentication methods then Policies

2: Select Microsoft Authenticator

3: Set Enable to on, choose Select groups, then add MFA-Pilot

4: Press Save

<img width="1907" height="976" alt="2-authenticator-policy" src="https://github.com/user-attachments/assets/36c5e79b-e3bc-4716-943e-6dd4bd7b1d0d" />


---

### Part 3: User MFA Registration

Users must register a second factor before MFA can challenge them.

1: In a private browser window sign in as Bruce Wayne

2: Select Add sign-in method then Authenticator app

3: Scan the QR code with the Microsoft Authenticator app and approve the test prompt

4: In the admin center open Users then Bruce Wayne then Authentication methods

5: Confirm the Authenticator app is listed

<img width="1898" height="992" alt="3-registered-methods" src="https://github.com/user-attachments/assets/510f2ec5-a579-4c31-8ed6-21ece180533f" />

<img width="1897" height="983" alt="3 Part 2 -  Confirming the authentication method is there" src="https://github.com/user-attachments/assets/9812755e-c890-4109-bfa5-602c899014d3" />


---

### Part 4: Conditional Access for IT Staff

Conditional Access policies decide when MFA is required. Report-only mode lets you test the policy without blocking anyone.

1: In the Entra ID dropdown select Conditional Access then Policies then New policy

2: Create a policy with the following information:

- Name: CA-Require-MFA-IT-Staff
- Users: Include DG-IT-Department, exclude the break-glass account
- Target resources: All resources
- Grant: Require multifactor authentication
- Enable policy: Report-only

3: Press Create

<img width="1905" height="1022" alt="4-ca-policy-settings" src="https://github.com/user-attachments/assets/511f10ab-48fb-4925-ba03-098589eda353" />


4: Open the policy and select the What If tool

5: Select Bruce Wayne and confirm the policy applies

<img width="1902" height="992" alt="5-what-if" src="https://github.com/user-attachments/assets/56126d3d-7560-42bb-ab2a-d5ff7d4e4a73" />


6: Change Enable policy to On and press Save

<img width="1895" height="1026" alt="6-policy-on" src="https://github.com/user-attachments/assets/1f55e4bf-f6fd-4331-a82a-d13becb9bb92" />


7: Sign in as Bruce Wayne in a private window and confirm the MFA prompt appears

<img width="1877" height="987" alt="7-mfa-prompt" src="https://github.com/user-attachments/assets/f94d0806-8676-432a-b71f-45c0ac8699ea" />


---

### Part 5: Phishing-Resistant Policy for Admins

Admin accounts hold the most power, so they need stronger authentication than standard MFA.

1: Create a new Conditional Access policy named CA-Require-PhishingResistant-Admins

2: Include the group RG-Helpdesk-Admins and exclude the break-glass account

3: Under Grant select Require authentication strength then Phishing-resistant MFA

4: Leave Enable policy set to Report-only because the admin group members have not registered a security key or passkey

<img width="1916" height="991" alt="8-admin-policy" src="https://github.com/user-attachments/assets/6ea42038-fee8-4666-9be5-8aa7d347cc09" />


---

### Part 6: Break-Glass Account

A break-glass account is an emergency account that keeps access to the tenant if MFA or Conditional Access fails.

1: Create a cloud-only user named breakglass01 with a long, unique password

2: Assign the Global Administrator role

3: Exclude the account from both Conditional Access policies

<img width="1897" height="983" alt="9-breakglass-exclusion" src="https://github.com/user-attachments/assets/679ccb78-6dfb-4a0e-99c7-b260e4526fd5" />


---

### Part 7: Verify in Sign-in Logs

Sign-in logs show exactly how each sign-in was authenticated and which policies applied.

1: In the Entra ID dropdown select Monitoring & health then Sign-in logs

2: Select Bruce Wayne's sign-in

3: Review the Authentication Details and Conditional Access tabs

<img width="1897" height="983" alt="10-signin-log" src="https://github.com/user-attachments/assets/700f753d-9987-4b30-8aee-56c98cd6b7f8" />

<img width="1893" height="1022" alt="10-signin-log part 2" src="https://github.com/user-attachments/assets/98d853a4-914a-43c6-8ef4-80b8d41c946d" />


---

### Key Takeaways

- MFA adds a second factor so a stolen password alone is not enough
- Report-only mode allows safe testing before enforcement
- Admins need stronger, phishing-resistant authentication
- A break-glass account prevents tenant lockout
