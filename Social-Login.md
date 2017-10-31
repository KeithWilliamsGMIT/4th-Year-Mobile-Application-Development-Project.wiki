# Overview
The client application will allow users to login using different identity providers. This will be achieved using the OAuth Protocol.

# Configure Identity Provider
This section outlines the steps taken in order to configure an identity provider, in this case Google, to handle the authentication for the application.

## Create a Mobile App Service
1. Log into the Azure [portal](http://portal.azure.com).
2. Click App Services -> Add -> search and select Mobile App.
3. Click the Create button.
4. Enter the application name.

## Create a Google APIS Project
1. Log into the Azure [portal](http://portal.azure.com).
2. Navigate to the mobile app created above and copy the URL.
4. Navigate to the Google apis website and login.
5. Click Create Project, provide a Project name, then click Create.
6. Under Social APIs click Google+ API and then Enable.
7. In the left navigation, Credentials > OAuth consent screen.
8. Select your Email address, enter a Product Name, and click Save.
9. In the Credentials tab, click Create credentials > OAuth client ID, then select Web application.
10. Paste the app service URL copied earlier into Authorized JavaScript Origins
11. Paste your redirect URI into Authorized Redirect URI. (https://<app-service-url>/.auth/login/google/callback)
12. Click Create and note the values of the client ID and client secret.

## Mobile App Authentication/Authorization
1. In the Azure portal, navigate to your application.
2. Click Settings, and then Authentication/Authorization.
3. If the Authentication/Authorization feature is not enabled, turn the switch to On.
4. Click Google.
5. Paste in the App ID and App Secret values.
6. Click OK.
7. Click Save.

Now the mobile app service is configured to use Google an an identity provider for authentication. The next step is to configure the Xamarin Forms application to login using Google.

### References
+ [Add authentication to your Xamarin Forms app](https://docs.microsoft.com/en-us/azure/app-service-mobile/app-service-mobile-xamarin-forms-get-started-users)
+ [Create a Xamarin.Forms app](https://docs.microsoft.com/en-us/azure/app-service-mobile/app-service-mobile-xamarin-forms-get-started)
+ [How to configure your App Service application to use Google login](https://docs.microsoft.com/en-us/azure/app-service/app-service-mobile-how-to-configure-google-authentication)