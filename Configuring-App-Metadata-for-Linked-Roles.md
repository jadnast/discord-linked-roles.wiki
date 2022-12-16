Linked roles are a type of role in Discord that requires a user to connect to 3rd-party services and meet defined criteria. A role's criteria could just include the user connecting to that service, but it's often more narrow—like having a verified account, having certain stats, or having more than a certain number of followers.

Apps can define their own [role connection metadata](https://discord.com/developers/docs/resources/application-role-connection-metadata), which admins can use to configure linked roles in servers where that app is installed. Apps must also set up an [OAuth2 flow](https://discord.com/developers/docs/topics/oauth2) to allow users to authenticate and grant the required `role_connections.write` scope.

This tutorial walks through building a Discord app in JavaScript with linked roles support.

All of the sample code used in this tutorial can be found in the [discord-linked-roles Github repo](https://github.com/jadnast/discord-linked-roles)

## Creating an app
The first thing we’ll do is create an app through the [developer dashboard](https://discord.com/developers/applications).

Basic steps to create an app are outlined below, but a more detailed walkthrough is in the [Getting Started guide](https://discord.com/developers/docs/getting-started).

* Navigate to the [developer dashboard](https://discord.com/developers/applications)
* Click New Application in the upper right corner, then select a name and create your app
* Click on the Bot tab on the left sidebar, then the Add Bot button
* After the bot is created, click Reset Token and store the token somewhere safe (like in a password manager)

Bot tokens are used to authorize API requests and carry your bot's permissions, making them highly sensitive. Never share your token or check it into any kind of version control.

## Adding scopes
Apps need approval from installing users to perform actions inside of Discord. So before installing your app, let's add some scopes to request during installation.

* Click on OAuth2 in the left sidebar, then URL generator
* Check the bot scope
* After the scope is selected, you should see a Generated URL which can be used to install your app

See a list of all [OAuth2 scopes](https://discord.com/developers/docs/topics/oauth2#shared-resources-oauth2-scopes), or read more on [user permissions](https://discord.com/developers/docs/topics/permissions) in the documentation.

## Installing your app
Copy the Generated URL from above, and paste it into your browser. You’ll be guided through the installation flow, where you should make sure you’re installing the app on a server where you can develop and test.

After installing your app, you can head over to your server and see that it has joined

## Running your app
All of the code used in the example app can be found in the [Github repository](https://github.com/jadnast/discord-linked-roles).

## Configure your app
There's already some code in your `main.py` file, but you’ll need your app’s token and ID to make requests. All of your credentials can be stored directly in the `config.py` file.


First, copy your bot user’s token from earlier and paste it in the DISCORD_TOKEN variable in your `config.py` file.

Next, navigate to your app settings in the developer portal, and navigate to OAuth2 -> General. Copy the Client ID and Client Secret for your application, and paste the values as DISCORD_CLIENT_ID and DISCORD_CLIENT_SECRET in your `config.py`.
![](https://i.imgur.com/n66qlYq.png)

Now, we need to set the Redirect URL that will be used for our OAuth2 flow. If you are using a local network, then specify ```localhost```, if you are using hosting, then specify the `hosting ip` or the `domain` itself.

**Go back to the OAuth2** -> General tab in the Discord developer portal, and add a new redirect for your app using the Redirecth URL and the /discord-oauth-callback route. Copy this URL, then paste it as DISCORD_REDIRECT_URI in your `config.py`.

Go to the General Information tab in the developer portal, and scroll down to the Linked Roles Verification Url field. Paste the base URL to your app, add the /linked-role route, then save.

![](https://i.imgur.com/BAvyMpr.png)

## Registering your metadata schema
As a one-time step, you must tell Discord which metadata fields you are going to allow admins to use for linked roles associated with your app.

To configure connection metadata for your app, you'll call the [PUT /users/@me/applications/<application_id>/role-connection](https://discord.com/developers/docs/resources/application-role-connection-metadata#update-application-role-connection-metadata-records) method with [application connection role metadata](https://discord.com/developers/docs/resources/application-role-connection-metadata#application-role-connection-metadata-object). In this app, this is handled in [register.py](https://github.com/jadnast/discord-linked-roles/blob/main/register.py), and can be run via the command line.

Go back to Console and run the following command:
```
python register.py
```

## Trying it out
Now that you've built your app, let's give it a try both from the server owner and the user's perspective.

Creating the linked role
To try out the app, we'll create a linked role in a server where you have admin permissions. Open up the Server Settings, select Roles, and click on Create Role.

Give the role a name, save it, then click on Links. Click the Add requirement button, and you should see your bot in the list of available Apps. Click on it, and you will see a setup screen where you can configure specific criteria for your role.

![](https://i.imgur.com/8VppbrN.png)

## Acquiring the role
To acquire your newly created role, click the server name in the upper left corner of the screen, and select Linked Roles. Click on your role, and it will present the opportunity to connect your account.

When you connect your account, one of the scopes requested in the OAuth flow is `role_connections.write`, which is required for an app to update a user's role connection information.
![](https://i.imgur.com/Vpv6Viu.png)

Click on the linked role criteria. This should lead to the Discord OAuth2 consent screen. Click `Authorize`, and then return to Discord.
![](https://discord.com/assets/fcadd16c7fbabd2321d9f33bc3130a3e.png)

After returning to Discord, you should see your account granted the linked role.
![](https://i.imgur.com/rcyV2mq.png)

Finally, create a new private channel, and add the new linked role.

## Tips & Tricks
**Token storage**
This app largely relies on Discord's [OAuth2](https://discord.com/developers/docs/topics/oauth2) implementation to obtain access tokens. This model of user based authentication relies on storing refresh tokens, and using them to acquire access tokens. The example code in [modules/storage.py](https://github.com/jadnast/discord-linked-roles/blob/main/modules/storage.py) uses in-memory storage to manage these tokens, but for any production deployment a database with persistent storage should be used.