A connected app integrates an application with Salesforce using APIs. Connected apps allow Salesforce admins to set various security policies and have explicit control over who can use the corresponding apps. Workbench is a standard connected app and must be allowed in each Salesforce Organization.

In order to install Workbench in your organization complete the following steps.

1. Navigate to [https://workbench.developerforce.com](https://workbench.developerforce.com/)
2. Accept the terms and conditions
3. When you click “Login with Salesforce” you will be asked to allow the *new* connected app. You need to have the right permissions for this. See the [documentation for details on these permissions](https://help.salesforce.com/articleView?id=connected_app_monitor.htm&type=5).
4. Once the connected app is allowed in your org, you can authorize and use it.


You may wish to manage the app’s policies to restrict who in your organization can use the app. After the application is installed, navigate to **Setup** > **Apps** > **Connected Apps OAuth Usage**. From there you can set IP or other restrictions.

If you see the error `OAUTH_APP_BLOCKED: this app is blocked by admin` you must contact your org's administrator for them to follow the above instructions.