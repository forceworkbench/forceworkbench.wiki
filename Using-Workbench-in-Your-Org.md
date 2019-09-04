A connected app integrates an application with Salesforce using APIs. Connected apps allow Salesforce admins to set various security policies and have explicit control over who can use the corresponding apps. Workbench is a standard connected app and must be allowed in each Salesforce Organization.

You may wish to manage the app’s policies to restrict who in your organization can use the app. After the application is installed, navigate to **Setup** > **Apps** > **Connected Apps OAuth Usage**. From there you can set IP or other restrictions.

If you see the error `OAUTH_APP_BLOCKED: this app is blocked by admin` you must contact your org's administrator for them to follow the above instructions.