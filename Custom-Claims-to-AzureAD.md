Requirements:
Windows desktop with admin rights
Global Admin rights in Azure AD

Open Powershell as admin
Run this command:  
Install-Module -Name AzureADPreview -RequiredVersion 2.0.2.149 
![image](https://user-images.githubusercontent.com/43736908/161194044-d1ca5349-3a97-4a2f-874a-9562caf4927a.png)
![image](https://user-images.githubusercontent.com/43736908/161194052-016d9352-043c-419d-8f21-e2c870fc9b6b.png)

Click Yes
![image](https://user-images.githubusercontent.com/43736908/161194059-5b6ea281-4f57-42a0-a200-16cb8abcb39b.png)

Click Yes

2. Download this script from GitHub and run in powershell as admin.
https://github.com/kylejericson/JAMF/blob/master/Scripts/AzureADClaim.ps1

3. Download the Jamf Connect app manifest file from Azure AD.
![image](https://user-images.githubusercontent.com/43736908/161194075-63862fc2-0169-47ff-9ef8-66d2c2cf1012.png)



4. Open this .json file in a text editor like BBEdit and change this line.
"acceptMappedClaims": true,
![image](https://user-images.githubusercontent.com/43736908/161194094-d2579119-a0f7-4d32-8336-41d20d54243a.png)

5. Test Jamf Connect Login via the Jamf Connect Configuration app and see if you see this claim in the token.

6. If all is good then make sure to set this value in your Jamf Connect Login config
<key>OIDCShortName</key>
    <string>onpremisessamaccountname</string>
![image](https://user-images.githubusercontent.com/43736908/161194112-e4ff5042-fb36-4e78-9379-27e3dda5c472.png)



Further Reading:

This guide is for doing the onpremisessamaccountname but you can add other values from Azure Graph API located here:

https://docs.microsoft.com/en-us/graph/api/resources/user?view=graph-rest-1.0

Jamf Connect Menubar: 
The menubar can’t use this value from a claim so one thing you can do is map this to a Jamf variable like $ROOM and in your Azure AD IDP mappings where the Room is mapped to onPremisesSamAccountName


Like this: 
<img width="202" alt="image" src="https://user-images.githubusercontent.com/43736908/161194132-b1f51f55-dd45-4c42-91be-781809036a00.png">






Then make sure to not include the Jamf Connect Menubar config in the pre-stage and make a smart group that looks like this.
![image](https://user-images.githubusercontent.com/43736908/161194143-c4c33f1e-c965-4369-b9a4-b4ff933ba46a.png)

Smartgroup Name: Room Not Assigned
 Then set the scope for the Jamf Connect Menubar config profile to:

All Computers | Excluded: Room Not Assigned






Thanks to Sean Rabbitt for helping to create this guide.