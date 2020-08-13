The following guide will assist you in configuring your application to use Okta for authentication. 

## Configure a new application in Okta
1. Log into to the Okta admin console with administrative credentials, select `Applications` then `Applications`
2. Click `Add application`, then `Create new app`
3. Select `Web` as the platform, and `Open ID Connect` as the sign on method
3. Enter `Lithnet Access Manager` or another suitable application name and optionally provide a logo
4. For the login redirect URI, enter the base URL where your Lithnet Access Manager app is hosted followed by `/auth/` (eg `https://accessmanager.lithnet.local/auth/`)
5. On the general settings page, click `Edit`
6. Select the `Implicit (Hybrid)` click box under `Client acting on behalf of user`, and ensure `Allow ID token with implicit grant type` is selected. Click `Save`.
7. Set the logout URL to your base URL, and append `/Home/LogOut` to the end of it (eg `https://accessmanager.lithnet.local/Home/LogOut`)
8. Copy the `client ID` value for use later. The client secret is not required.
9. Assign the appropriate users to the app
10. Select `Directory` from the main menu bar, and select `Profile editor`. Find the `Lithnet Access Manager` app in the list, and click the `Profile` button
11. Click `Add attribute` and create a new attribute called `upn`, of data type `string`. Select both the `attribute required` and `User personal` check boxes
12. Click the `Map attributes` button. Find the UPN value, and map it to the okta attribute that contains the Active Directory UPN (eg aduser.userPrincipalName)

## Configure Lithnet Access Manager
1. Open the Lithnet Access Manager Service configuration tool
2. Go to the `Authentication` page and select `OpenID Connect` as the authentication provider
3. Enter the URL of your okta tenant in the `Issuer/Authority` field
4. Enter the client ID obtained from the Okta setup process
5. The secret field must be empty

![](images/ui-page-authentication-oidc.png)

## Enable multi-factor authentication
We strongly recommend to modify your application sign-on policy to require multi-factor authentication for the use of this app.