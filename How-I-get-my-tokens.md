First [create your new page](https://www.facebook.com/pages/creation/?ref_type=pages_you_admin).
1. Choose your page category as Business page. 
2. Fill Page Name and **Select App Page as the Category**. 

If you've already made a page don't worry, you can change the page's Category to App Page from the page About section.

Now go to [Facebook for Developers Homepage](https://developers.facebook.com/)

My Apps > Add a new App
* fill Display Name and Contact Email and click Create app ID

You will be redirected to your new App dashboard.
Before posting we need some permissions and to request them your app must be eligible for submission.
This means you must:
* Upload an App Icon (with the right resolution)
* Fill your privacy policy (Ex: [ Creative Commons Privacy Policy (pre 2018-09-13)](https://creativecommons.org/privacy/privacy-policy-pre-2018-09-13/))
* Choose your app Category (I choose Entertainment)
* Choose one of the options of Business Use (I choose support my own business)
And save your changes.

Then in Settings > Advanced 
* Link your Page with your app. Select an existing page > Page Name you choose. 
Save your changes.

App Review > Permissions and Features
* Request the publish_pages and manage_pages scopes

Then go to the [Graph Api Explorer](https://developers.facebook.com/tools/explorer/)
1. Select your new app on the Application selector.
2. Click Get Token to display the other options.
3. Select Get Page Access Token. Your page **MUST** be in development mode at this point.
4. A new window will pop up, continue and grant you app access to manage your pages.
5. Now when you click Get Token the options displayed will be different.
6. Select Page Name under the Page Access Token submenu.
7. click Get Token once again, Request publish pages from the menu and grant access on the new window pop up.
8. Copy the access token given in Access Token field (the long string).
9. Go to [Access Token Debugger](https://developers.facebook.com/tools/debug/accesstoken) paste the token and click debug.

If the scopes list manage_pages and publish_pages you are done. 
I suggest you **extend your token so it won't expire in 1 hour** like regular tokens, this is done also in the Access token debugger.
1. Paste the token and debug.
2. click Extend Access Token and fill your password.
3. Save your new long lived token that will expire in 2 months.

Then you can create a **never expire** access token:
1. Go back to the Graph API explorer
2. Make a GET request to "me/?fields=access_token"
3. The access token returned is a never expire token
