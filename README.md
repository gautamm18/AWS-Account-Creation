 # CREATE AN  ACCOUNT IN AWS SET UP A ROOT USER AND AN IAM USER 
  ## AIM
       To Create an Account in AWS Set up a Root user and an IAM user.
## PROBLEM STATEMENT
    Explain about the Experiment.

## ALGORITHM
 ### Steps 1:Sign Up for an AWS Account (Root User Creation)
 Go to the AWS Management Console homepage and click Create an AWS Account.

Enter your Root user email address and choose an AWS account name.

Click Verify email address, check your inbox for the verification code, and enter it to proceed.

Create and confirm a strong password for your root user.
 ### Steps 2:Provide Contact and Billing Information
 Select your account type (Personal or Professional) and fill in your contact details (name, phone number, address, country).

Read and accept the AWS Customer Agreement, then click Continue.

Enter your valid credit or debit card details for identity verification and billing. (AWS has a Free Tier, but a small temporary authorization charge may apply to verify the card).

Complete the phone verification step (SMS or voice call) to confirm your identity and activate your account. Choose the Basic Support (Free) plan when prompted.
 ### Steps 3:Secure Your Root User with MFA
 Log in to the AWS Management Console as the Root user.

Click on your account name in the top-right corner and select Security credentials.

Scroll down to the Multi-factor authentication (MFA) section and click Assign MFA device.

Choose an authenticator app (such as Google Authenticator, Authy, or a hardware token), scan the QR code, and enter two consecutive sequential MFA codes to complete activation. Note: Never use the root user for daily operational tasks; use it only for initial setup and billing.
 ### Steps 4:Navigate to the IAM Dashboard
 In the top search bar of the AWS Console, type IAM and select IAM (Identity and Access Management) from the services list.

Look at the left-hand navigation pane to manage access, users, and security tools.


 ### Steps 5:Create an IAM User for Daily Use
 In the IAM dashboard, click on Users in the left menu, then click Create user.

Enter a User name (e.g., admin-user or your name) and check the box for Provide user access to the AWS Management Console if you need console access.

Select I want to create an IAM user, choose a custom password, and uncheck the password reset requirement if preferred. Click Next.

Set permissions by choosing Attach policies directly, search for and select AdministratorAccess (or another specific policy depending on your needs), and click Next.

Review your settings and click Create user. Save the console sign-in URL and credentials securely.
## COMMANDS
Include the commands used in the Experiment.

## OUTPUT

<img width="1670" height="898" alt="image" src="https://github.com/user-attachments/assets/bee0f195-2192-445a-b4be-4a00daf46025" />
<img width="1672" height="924" alt="image" src="https://github.com/user-attachments/assets/42e1f51e-72d6-471e-ae72-8c41cfe652d7" />
<img width="1670" height="902" alt="image" src="https://github.com/user-attachments/assets/93319ad3-9685-4f5f-94d2-beff53d599eb" />
<img width="1672" height="870" alt="image" src="https://github.com/user-attachments/assets/19730e20-3462-4fa2-afd7-5c268758a945" />
<img width="1670" height="952" alt="image" src="https://github.com/user-attachments/assets/37dfb428-0b83-4bdf-b6c8-1c7e5f0dff42" />
<img width="1664" height="916" alt="image" src="https://github.com/user-attachments/assets/fd72aa87-4cf3-41b9-a19a-860e1a3ffe88" />


### REG NUMBER:212225230073
### NAME:GAUTAM P
 
 Include your Screenshots Here.
## RESULT
 The AWS account was successfully created, with set up for the root user . Additionally, an IAM user was created with specified permissions, allowing for secure, controlled access to AWS resources without the use of the root account.



  


