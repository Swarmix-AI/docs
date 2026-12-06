# Add-ins and Hub

Turn on the Hub for your organization, allow the add-ins, choose which agents they list, and deploy the Teams app.

Read this page at [docs.swarmix.ai/en/run/add-ins-and-hub](https://docs.swarmix.ai/en/run/add-ins-and-hub).

The add-ins reach each person's Studio through the **Hub**, Swarmix's cloud relay. Before people can use them, an organization admin turns on the Hub, allows the add-ins' plugins and chooses which agents the Office add-in and Teams list. The Teams app also needs your Teams admin.

The agent runs in each person's Studio, and Hive checks each call to an add-in's tool against your plugin policy and the agent's role. The add-in and Hive encrypt what passes through the Hub. See [How the add-ins work](../work/add-ins/how-add-ins-work.md).

> [!NOTE]
> **Before you start**
> You need the organization admin role in Swarmix. For Teams, you also need to manage apps in the Microsoft Teams admin center, or work with your Teams admin.

## Turn on the Hub

1. In the Swarmix web dashboard, open **Plugin Settings**, then **Hub**.
2. Under **Hub instance**, choose a Hub.
3. Set **Max concurrent users**: the number of people who can connect at the same time.
4. Click **Activate Hub**.

**Hub Settings** then lists the members connected through the Hub, with their client and when they were last seen. You change the limit with **Save Limits**.

If the page says "No hub instances available", Swarmix has no Hub ready for your organization. Contact Swarmix.

> [!WARNING]
> **Deactivate Hub** disconnects each user and external client of your organization at once.

## Allow the add-ins

If your organization's **Plugin Policy** is **Allowlist Only**, approve the add-ins people should use. In the web dashboard, open **Add-on Marketplace**, then **Manage Allowed Plugins**, and approve:

| For | Plugins |
|---|---|
| Office add-in | **Swarmix for Office** |
| Teams | **Swarmix for Teams**, **Microsoft Teams** (the agent's Teams tools), **Microsoft 365 Files** (files shared in Teams) |
| Browser extension | **Swarmix for Chrome and Edge** |
| VS Code | **Swarmix for VS Code** |

Without it, the add-in can't connect and says "Your organization does not allow this app in Studio."

## Choose which agents the add-ins list

The browser extension and VS Code list each person's solo agents. The Office add-in and Teams list only the solo agents with the add-in's switch on their role.

1. In Studio, open **Settings → Agent Config → Agent Roles**.
2. Open a role and edit it.
3. Turn on **Swarmix for Office** or **Swarmix for Teams** ("Solo agents with this role can be used from" the app).
4. Save the role.

Agents in a crew are not listed in the add-ins. See [Crew templates, agent roles, profiles and traits](./policies/agent-configuration.md).

## Deploy the Teams app

1. In the web dashboard, open **Add-on Marketplace → Client Plugins**, and on the **Swarmix for Teams** card click **Download the Teams package**.
2. In the Microsoft Teams admin center, open **Teams apps → Manage apps** and choose **Upload new app**. Select the package.
3. Open the uploaded app, go to **Users and groups → Availability**, and choose who can use it. A new upload can take a few hours before you can set availability.

People then add Swarmix from **Apps → Built for your org** in Teams. If **Upload new app** is missing, turn on **Upload custom apps** in **Teams apps → Setup policies**. To update the app, open it and use **Upload file** under **New version** with the newer package.

The agent's Teams and file access also needs the Microsoft Teams and Microsoft 365 Files plugins set up with your organization's Microsoft 365 sign-in. Each person's tab shows what is missing above the chat. See [Microsoft Teams](../work/add-ins/teams.md).

## The Office add-in

On Windows and macOS, each person sets the add-in up from Studio's Marketplace. See [Office add-in](../work/add-ins/office.md).

## Best practices

- **Turn on the add-in switches on a few roles first.** People then see the agents meant for that app.
- **Allow Microsoft Teams and Microsoft 365 Files together with Swarmix for Teams.** The tab needs the three plugins to read and post.

## FAQ

**People see No Hub next to our organization.**

The Hub is not active for your organization. Turn it on in **Plugin Settings → Hub**.

**People say no agent is set up for Office or Teams.**

No role has the add-in's switch on, or the agents with that role are in a crew. Turn the switch on for a role whose solo agents people use.

**Can we deploy the Office add-in to the whole organization?**

People set it up from Studio on their own Windows or Mac computer today. Ask Swarmix about a deployment for your whole organization.
