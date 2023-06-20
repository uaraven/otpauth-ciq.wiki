* Login to AWS Console, go to IAM, select the user you want the MFA enabled for and click "Manage" next to "Assigned MFA Device"

![image](https://user-images.githubusercontent.com/278908/221390478-867a3618-0398-49f8-8d40-31de2a44814d.png)

* Select Virtual MFA Device in the pop-up
  
![image](https://user-images.githubusercontent.com/278908/221390497-ce3d137f-518e-4018-8f8c-9a771eb71c2a.png)

* Scan the QR code with your authenticator app. Even if you already have MFA configured for your AWS Account, you will need to update the code so that the authenticator app on your phone and 2FA Codes will be in sync. After you've updated the account in the authenticator app, 
click "Show secret key" and copy the secret key that appears

![image](https://user-images.githubusercontent.com/278908/221390513-e53f0dd6-4f03-4455-ae07-efc20e9fe888.png)

* Paste the key into the "Secret Code #X" field in the Garmin Connect Mobile settings for `2FA Code`

![image](https://user-images.githubusercontent.com/278908/221390535-18681158-bb35-4a15-92e4-2ad1c9ad977c.png)
