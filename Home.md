- Kudos Deployment Guide
    - [Prerequisites](#prerequisites) 
    - [Steps](#Deployment-Steps)
        - [Register Azure AD application](#1-register-azure-ad-application)
        - [Deploy to Azure subscription](#2-deploy-to-your-azure-subscription)
        - [Set-up Authentication](#3-set-up-authentication)
        - [Add Permissions to your app](#4-add-permissions-to-your-app)
        - [Seed the Recognition Table](#5-seed-the-recognition-table)
        - [Secure the APIs](#6-secure-the-apis)
        - [Create the Teams app packages](#7-create-the-teams-app-packages)
        - [Install the apps in Microsoft Teams](#8-install-the-apps-in-microsoft-teams)
- - -

# Prerequisites

## Azure Subscription
To begin, you will need: 
* An Azure subscription where you can create the following kinds of resources:  
    * App Service
    * App Service Plan
    * Cosmos DB account
    * Bot Service
    * Managed Identity
    * Azure Function App
    * Service Bus Namespace
    
# Deployment Steps

## 1. Register Azure AD application

Register three Azure AD applications in your tenant's directory:

* One for the *Dashboard*.
* One for the *Notification* bot app.
* Another one for the *Graph* permissions.

Make sure to follow the necessary steps to register each application properly.

To get started, log in to the Azure Portal using your subscription credentials. Once you're in, navigate to the "App registrations" blade by clicking on the [App registrations blade](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).

### Kudos Dashboard Tab

1.  Click on the *New registration* button, which can be found in the top toolbar of the *App registrations* blade.

* **Name:** If you are using the default deployment template, we recommend naming your Teams App *Kudos Dashboard*. However, if you have customized your deployment, you may choose a different name that aligns with your organization's naming conventions..

* **Supported account types:** Under *Supported account types*, select **Accounts in this organizational directory (Default directory only - Single tenant)** as shown in the image below. This option allows only users in your organization's default directory to access the app.

* Leave the "Redirect URI" field blank for now.

![](images/register%20dashboard.png)

2. Click on the **Register** button to complete the registration process. 

3. After you have successfully registered the app, you will be redirected to the app's *Overview* page. Here, please copy the **Application (client) ID**, as it will be required for later steps in the process. Additionally, please verify that the 'Supported account types' is set to 'Single organization' to ensure that the app can only be accessed by users in your organization's default directory only.

![](images/app%20client%20id.png)

4. From the *Overview* page of the registered app, go to the side rail in the *Manage* section and select the **Certificates & secrets** section. Here, under *Client secrets*', click on **+ New client secret** to create a new secret for your app. Enter a description for the secret, and choose an expiration date based on your organization's security policies. Once you have filled out the necessary fields, click on **Add** to generate the new client secret. Client secrets are used to authenticate the app when making API calls to Azure services and should be treated as sensitive information.

![](images/add%20a%20client%20secret.png)

5. After creating the client secret, you will be redirected to the *Certificates & secrets* section where you should see the new secret listed under *Client secrets*. Here, **copy the value of the client secret** as it will be required for later steps in the process. The client secret is a confidential string that is used to authenticate the app when making API calls to Azure services. It should be kept secure and not shared with unauthorized individuals.

![](images/secret%20value.png)

### Kudos Notification Bot

6. To create the notification bot for your Teams app, you will need to create another Azure AD application in the **App registrations**' section of the Azure portal. To do this, follow the same steps as before (steps 2-5), ensuring that you provide a unique name for the app, select the appropriate supported account types, and create a client secret for authentication. 

* **Name:** Name of your Teams App - if you are following the template for a default deployment, we recommend "Kudos Notification".

* **Supported account types:** Select **"Accounts in any organizational directory (Any Azure AD directory - Multitenant)"**.

* Leave the "Redirect URI" field blank for now.


### Kudos Graph M365
This application registration is used by the Microsoft Graph service to get user information, like name and photo.

7. Go back to **"App registrations"**, then repeat steps **1-5** to create another Azure AD application for the notification bot.

* **Name:** Name of your Teams App - if you are following the template for a default deployment, we recommend "Kudos Graph".

* **Supported account types:** Select "Accounts in this organizational directory only".

* Leave the "Redirect URI" field blank for now.

At this point you should have the following 6 values:

i. Application (client) ID for the Kudos Dashboard app.
ii. Client secret for the Kudos Dashboard app.
iii. Application (client) Id for the Kudos Notification.
iv. Client secret for the Kudos Notification.
v. Application (client) Id for the Kudos Graph.
vi. Client secret for the Kudos Graph.

We recommend that you copy the values, we will need them later.

## 2. Deploy to your Azure subscription

1. Click on the **Deploy to Azure** button below.
   
   [![Deploy to Azure](images/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fluishdemetrio%2FMyKudosDashboard%2Fmaster%2Farmdeploy.json)

2. When prompted, log in to your Azure subscription.

3. Azure will create a "Custom deployment" based on the Kudos ARM template and ask you to fill in the template parameters.

    > **Note:** Please ensure that you don't use underscore (_) or space in any of the field values otherwise the deployment may fail.

4. Select a subscription and a resource group.
   * We recommend creating a new resource group.
   
5. Enter a **Base Resource Name**, which the template uses to generate names for the other resources.
   * The `[Base Resource Name]` must be available. For example, if you select `mykudos` as the base name, the name `mykudos` must be available (not taken); otherwise, the deployment will fail with a Conflict error.
   * Please make sure to limit the base resource name with maximum of 18 characters.
   * Remember the base resource name that you selected. We will need it later.

6. Update the following fields in the template:

    i. **Dashboard Client ID**: The application (client) ID of the Microsoft Teams Kudos Dashboard tab application. (from Step 1)
    
    ii. **Dashboard Client Secret**: The client secret of the Microsoft Teams Kudos Dashboard tab app. (from Step 1)
    
    iii. **Agent Client ID**: The application (client) ID of the Microsoft Teams Kudos Notification Bot app. (from Step 1)
    
    iv. **Agent Client Secret**: The client secret of the Microsoft Teams Kudos Notification Bot app. (from Step 1)
    
    v. **Graph Client ID**: The application (client) ID of the Microsoft Graph app. (from Step 1)
    
    vi. **Graph Client Secret**: The client secret of the Microsoft Graph app. (from Step 1)

8. Click on **Review + create** button to start the validation process.

![](images/review%20create.png)

9. Make sure that the validation passed. Click on Create to agree with the Azure terms and conditions and to start the deployment.

![](images/create%20deployment.png)

10. Wait for the deployment to finish.

![](images/deployment%20in%20progress.png)

You can also check the progress of the deployment from the "Notifications" pane of the Azure Portal. It may take **up to half hour** for the deployment to finish.

![](images/deployment%20completed.png)

11. Make sure that the deployment is successfully completed, and click on **Go to resource group**.


## 3. Set up Authentication

### Kudos Dashboard Tab

1. Go to **App Registrations** page [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps) and open the **kudos Dashboard**  app you created (in Step 1) from the application list.

2. Under **Manage**, click on **Authentication** to bring up authentication settings.

#### Add Web Platform

i. Click on **Add a platform** and then on **Web**:

![](images/add%20platform%20for%20redirect%20web.png)

ii. Add a new entry to **Redirect URIs**: Enter `https://%appDomain%/auth-end.html` for the URL e.g. `https://kudosdashboard.azurewebsites.net/auth-end.html`.

iii. Click **Configure** to commit your changes.

![](images/configure%20auth.png)

iv. Click on the **Add URI** link, for the Redirect URIs session, and add the following ones (replace the name kudos by your chosen domain :

    * https://kudosdashboard.azurewebsites.net/.auth/login/aad/callback
    * https://kudosgateway.azurewebsites.net/.auth/login/aad/callback
    * https://login.microsoftonline.com/TENANTID/adminconsent?client_id=CLIENTID_KUDOSBOT
    
    
    
![](images/web%20redirect%20uris.png)    

#### Add Single-page application Platform    

v. Click again on **Add a platform** and then on **Single-page application**:

![](images/add%20singlepage%20app.png)

vi. Add a new entry to **Redirect URIs**: Enter `https://%appDomain%/auth-end.html?clientId=%appClientId%` for the URL e.g. `https://kudosdashboard.azurewebsites.net/auth-end.html?clientId=d33c9dfd-a027-4914-8879-3a8d8cb902c6`, where %appDomain% is the URL for the Kudos Dashboard App Service and the %appClientId% the clientid of the Kudos Dashboard application

![](images/configure%20single%20app.png)

Click on Add URI for the Single-page aplication and add:

https://rangerkudosgateway.azurewebsites.net/auth-end.html?clientId=CLIENTID_KUDOSDASHBOARD

vii. Click **Configure** to commit your changes.

viii. Click on Add URI to add the `https://%appDomain%/blank-auth-end.html` for the URL e.g. `https://kudosdashboard.azurewebsites.net/blank-auth-end.html`.
    
![](images/save%20auth.png)
    
ix. Click **Save** to commit your changes.
    
3. Back under Manage, click on **Expose an API**.
    
i. Click on the Set link next to Application ID URI:
        
![](images/expose%20api%20set.png)
        
ii. Change the value to **api://%appDomain%/appclientid** e.g. **api://kudosdashboard.azurewebsites.net/d33c9dfd-a027-4914-8879-3a8d8cb902c6**.
      
  ![](images/expose%20api%20set%20save.png)
        
iii. Click **Save** to commit your changes.
    
iv. Click on Add a scope, under Scopes defined by this API. In the flyout that appears, enter the following values:
    
* **Scope name:** access_as_user
* **Who can consent?:** Admins and users
* **Admin and user consent display name:** Teams can access app’s web APIs
* **Admin and user consent description:** Allows Teams to call the app’s web APIs as the current user.
* **User consent display name:** Teams can access app’s web APIs and make requests on your behalf
* **User consent description:** Enable Teams to call this app’s web APIs with the same rights that you have

v. Click **Add scope** to commit your changes.
        
![](images/add%20scope.png)
        
vi. Click **Add a client application**, under **Authorized client applications**. In the flyout that appears, enter the following values:

* **Client ID**: `5e3ce6c0-2b1f-4285-8d4b-75ee78787346` (this value is fixed and it corresponds to the Microsoft Teams Web Client)
* **Authorized scopes**: Select the scope that ends with `access_as_user`. (There should only be 1 scope in this list.)
* Click **Add application** to commit your changes.

* **Client ID**: `1fec8e78-bce4-4aaf-ab1b-5451cc387264` (this value is fixed and it corresponds to the Microsoft Teams Desktop app)
* **Authorized scopes**: Select the scope that ends with `access_as_user`. (There should only be 1 scope in this list.)

* Click **Add application** to commit your changes.

 ![](images/expose%20api%20add%20clientid.png)
 
 
### Kudos Graph
 
1. Go to **App Registrations** page [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps) and open the **Kudos Graph**  app you created (in Step 1) from the application list.

2. Under **Manage**, click on **Authentication** to bring up authentication settings.

i. Click on **Add a platform** and then on **Web**:

![](images/add%20web%20plat%20graph.png)

ii. Add the URL of the **Kudos Notification** App Service  to **Redirect URIs**: Enter `https://%appDomain%/auth-end.html` for the URL e.g. `https://kudosnotification.azurewebsites.net/auth-end.html`.

iii. Click **Configure** to commit your changes.

![](images/configure%20auth%20agent.png)
    
3. Back under Manage, click on **Expose an API**.
    
i. Click on the Set link next to Application ID URI:
        
![](images/expose%20api%20set%20m365%202.png)
        
ii. Change the value to **api://botid-%botid%**, replacing the placeholder '%botid%' with the client ID of the **Kudos Notification** app, and use the resulting string 'api://botid-%botid%':

 **api://botid-7e177259-eb93-4908-8bd0-fd386dfd3eb3**.

  ![](images/expose%20api%20set%20save%20m365.png)

iii. Click Save to commit your changes.

You can find the bot id on:

![](images/botid%20agent.png)

iv. Click on Add a scope, under Scopes defined by this API. In the flyout that appears, enter the following values:
    
* **Scope name:** access_as_user
* **Who can consent?:** Admins and users
* **Admin and user consent display name:** Teams can access app’s web APIs
* **Admin and user consent description:** Allows Teams to call the app’s web APIs as the current user.
* **User consent display name:** Teams can access app’s web APIs and make requests on your behalf
* **User consent description:** Enable Teams to call this app’s web APIs with the same rights that you have

v. Click **Add scope** to commit your changes.
        
![](images/add%20scope%20graph.png)
        
vi. Click **Add a client application**, under **Authorized client applications**. In the flyout that appears, enter the following values (please use the same values as below):

* **Client ID**: `5e3ce6c0-2b1f-4285-8d4b-75ee78787346` (Teams web application)
* **Authorized scopes**: Select the scope that ends with `access_as_user`. (There should only be 1 scope in this list.)
* Click **Add application** to commit your changes.

![](images/expose%20api%20add%20clientid%20%01%20m365.png)

* **Client ID**: `1fec8e78-bce4-4aaf-ab1b-5451cc387264` (Teams mobile/desktop application)
* **Authorized scopes**: Select the scope that ends with `access_as_user`. (There should only be 1 scope in this list.)
* Click **Add application** to commit your changes.

![](images/expose%20api%20add%20clientid%2002%20m365.png)
 
 vii. Select **Token configuration** blade from the left hand side.
 
 viii. Click on **Add option claim**, select the token type **Access**, select the **idtyp** claim and click on Add.
 
 
 ![](images/optional%20claim.png)
 
 
 The additional claim idtyp to let the application needs to distinguish between app-only access tokens and access tokens for users.
     
## 4. Add Permissions to your app

### Kudos Graph

Continuing from the Kudos Dashboard app registration page where we ended Step 4.

1. Select **API Permissions** blade from the left hand side.

2. Click on **Add a permission** button to add permission to your app.

3. Under "Commonly used Microsoft APIs", select **Microsoft Graph**:

![](images/add%20api%20permissions.png)
    
* Select **Application permissions** and check the following permissions:

   - **User.Read.All**
   - **Directory.Read.All**
    
    ![](images/graph_api_permissions.png)
    
* Click on **Add Permissions** to commit your changes.
    
    

## 5. Seed the Recognition Table
In the upcoming session, we will be securing the application APIs to ensure that only the Kudos application has access to them.

Therefore, this is an excellent opportunity to seed the database with items for the Recognition table by making a POST call. To do this, open a prompt of your choice and execute the following command, replacing the domain with the base domain of your application, i.e.,'https://%APPDOMAIN%recognition.azurewebsites.net/recognition/':

```powershell
curl  -Method POST -Uri 'https://superkudoskudos.azurewebsites.net/recognition/'
```

![](images/curl.png)    

## 6. Secure the APIs
Navigate to the Kudos resource group that you have deployed the resources.

### Gateway

1. Find the App Service that ends with the gateway sufix and click on it.

2. Click on the Authentication item, from the settings session, and click on Add identity provider:

![](images/add%20identity%20provider.png)    

3. Select Microsoft as identity provider.

4. Select the second item, Pick an existing app registration in this directory.

5. Select the App registration (the first one that you created) for the Kudos Dashboard.

6. Click on save.

![](images/add%20identity%20provider2.png)    



### Kudos

1. Find the App Service that ends with the kudos sufix and click on it.

2. Repeat the steps from 2-6 from the previous Gateway session.

### Graph

1. Find the App Service that ends with the graph sufix and click on it.

2. Repeat the steps from 2-6 from the previous Gateway session.

### Gamification

1. Find the App Service that ends with the graph sufix and click on it.

2. Repeat the steps from 2-6 from the previous Gateway session.

### Notification

1. Find the App Service that ends with the graph sufix and click on it.

2. Repeat the steps from 2-6 from the previous Gateway session.

## 7. Create the Teams app packages

Kudos app comes with 2 applications – **Kudos Dashboard** Tab app and **Kudos Notification** bot app. The Tab application is intended for employees to send and visualize kudos and the Agent notification application is intended for employees who want to receive kudos messages notifications.

Make sure you have cloned the app repository locally.

### Create the Kudos Dashboard Tab package

1. Copy the `MyKudosDashboard\Templates\Dashboard\` folder to another folder.

![](images/manifest%20folder.png)

2. Open the manifest.json file and change the `<<kudosDashboardAppDomain>>` placeholder to be the `%appDomain%` of the kudos dashboard app service value e.g. "`kudosdashboard.azurewebsites.net`".

3. Change the `<<kudosDashboardClientId>>` placeholder to be the `%appClientId%` value - this is your Kudos Dashboard AD application's ID created in the first step, e.g. **d9446edc-6c52-4c38-968c-443a2c12535e**.

4. Save the `manifest.json`.

Follows my sample:

```json
{
    "$schema": "https://developer.microsoft.com/en-us/json-schemas/teams/v1.13/MicrosoftTeams.schema.json",
    "manifestVersion": "1.13",
    "version": "1.0.0",
    "id": "fb65077d-ee8e-4755-a0fa-e646e0109484",
    "packageName": "com.microsoft.teams.kudos.tabapp",
    "developer": {
        "name": "Luis Demetrio",
        "websiteUrl": "https://github.com/luishdemetrio/MyKudosDashboard",
        "privacyUrl": "https://github.com/luishdemetrio/MyKudosDashboard",
        "termsOfUseUrl": "https://github.com/luishdemetrio/MyKudosDashboard"
    },
    "icons": {
        "color": "color.png",
        "outline": "outline.png"
    },
    "name": {
      "short": "Kudos Dashboard",
      "full": "Allows employees to recognize and appreciate each other's efforts in the workplace."
    },
    "description": {
        "short": "Kudos Dashboard",
        "full": "Allows employees to recognize and appreciate each other's efforts in the workplace."
    },
    "accentColor": "#FFFFFF",
    "bots": [],
    "composeExtensions": [],
    "configurableTabs": [
        {
            "configurationUrl": "https://kudosdashboard.azurewebsites.net/config",
            "canUpdateConfiguration": true,
            "scopes": [
                "team",
                "groupchat"
            ]
        }
    ],
    "staticTabs": [
        {
            "entityId": "index",
            "name": "Personal Tab",
            "contentUrl": "https://kudosdashboard.azurewebsites.net/tab",
            "websiteUrl": "https://kudosdashboard.azurewebsites.net/tab",
            "scopes": [
                "personal"
            ]
        }
    ],
    "permissions": [
        "identity",
        "messageTeamMembers"
    ],
    "validDomains": [
        "https://kudosdashboard.azurewebsites.net"
    ],
    "webApplicationInfo": {
        "id": "d33c9dfd-a027-4914-8879-3a8d8cb902c6",
        "resource": "api://kudosdashboard.azurewebsites.net/d33c9dfd-a027-4914-8879-3a8d8cb902c6"
    }
}
```

5. Create a ZIP package with the `manifest.json`,`color.png`, and `outline.png`. The two image files are the icons for your app in Teams.
    * Name this package `kudosdashboard.zip`, so you know that this is the app for the Kudos Dashboard tab.
    * Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders. 
    
![](images/zipfile.png)

### Create the Kudos Notification package

1. Copy the `MyKudosDashboard\Templates\notification\` folder to another folder.

![](images/notificationTemplateFolder.png)


2. Change the `<<botId>>` placeholder to be the client id of the Kudos Notification bot app created on the step 1, e.g. "`74232144-cede-4a57-a813-b07a6553ab66`".

3. Add the validDomains setting to be the `%appDomain%` value of your bot web application, e.g. "`https://kudosnotification.azurewebsites.net`".

4. Save the `manifest.json`.

Follows my sample:

```json
{
  "$schema": "https://developer.microsoft.com/en-us/json-schemas/teams/v1.14/MicrosoftTeams.schema.json",
  "manifestVersion": "1.14",
  "version": "1.0.0",
  "id": "ae64e05c-e357-428a-8d04-e4c3b650cc56",
  "packageName": "com.microsoft.teams.extension",
  "developer": {
    "name": "Luis Demetrio",
    "websiteUrl": "https://github.com/luishdemetrio/MyKudosDashboard",
    "privacyUrl": "https://github.com/luishdemetrio/MyKudosDashboard",
    "termsOfUseUrl": "https://github.com/luishdemetrio/MyKudosDashboard"
  },
  "icons": {
    "color": "color.png",
    "outline": "outline.png"
  },
  "name": {
    "short": "Kudos",
    "full": "Allows employees to recognize and appreciate each other's efforts in the workplace."
  },
  "description": {
    "short": "Kudos",
    "full": "Allows employees to recognize and appreciate each other's efforts in the workplace."
  },
  "accentColor": "#FFFFFF",
  "bots": [
    {
      "botId": "74232144-cede-4a57-a813-b07a6553ab66",
      "scopes": [
        "personal",
        "team",
        "groupchat"
      ],
      "supportsFiles": false,
      "isNotificationOnly": false
    }
  ],
  "composeExtensions": [],
  "configurableTabs": [],
  "staticTabs": [],
  "permissions": [
    "identity",
    "messageTeamMembers"
  ],
  "validDomains": [
    "https://kudosnotification.azurewebsites.net"
  ]
}
```


5. Create a ZIP package with the `manifest.json`,`color.png`, and `outline.png`. The two image files are the icons for your app in Teams.
    * Name this package `kudosnotification.zip`, so you know that this is the bot for the Kudos Notification.
    * Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders. 
    

## 8. Install the apps in Microsoft Teams
    
### Install the Kudos Dashboard Tab app
    
1. Open Microsoft Teams, click on Apps, manage your Apps and Upload an App.

![](images/add%20custom%20app.png)

For more information, please check this post [https://learn.microsoft.com/en-us/microsoftteams/upload-custom-apps](https://learn.microsoft.com/microsoftteams/upload-custom-apps)

2. Click on the **Upload a custom app** item from the flyout that will appear:

![](images/upload%20a%20custom%20app.png)

3. Select the ZIP package that you have created in the previous step:

![](images/add%20zip%20package.png)

4. Click on Add:

![](images/add%20app%20to%20teams.png)
    


### Install the Kudos Notification Bot 
    
1. Repeat the steps of the previous session for the Kudos Notification Bot. 