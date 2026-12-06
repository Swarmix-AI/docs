# Add-ons

Install, activate and set up Swarmix Core's add-ons for your organization, and choose which plugins your members may use.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/add-ons](https://docs.swarmix.ai/en/run/add-ons).

Add-ons are optional features of Swarmix Core, such as the issue-tracker connectors, Program Plans or Webhooks. Each one stays off until an organization admin installs and activates it for the organization.

> [!NOTE]
> **Before you start**
> You need the organization admin role. Most add-ons need the Team plan or a higher one.

## Install and activate an add-on

1. In the Swarmix web dashboard, open **Add-ons**. The **Add-on Marketplace** opens on **Server Add-ons**.
2. Click the add-on. Its page shows **About** and, for some add-ons, a **Setup Guide**.
3. Click **Install**, then **Activate**.

The add-on's page then shows its date under "Activated". Some add-ons ask for settings under **Configuration**; enter them and click **Save Configuration**. Swarmix keeps a saved secret until you enter a new one.

## Set up an add-on

Some add-ons put their settings under **Plugin Settings**, below the main menu. The entry shows once such an add-on is active:

- **Connections**, for each issue-tracker connector. Add, test and remove the connections to your trackers here or in Studio. See [Connections](./connections.md).
- **Hub**, for the Hub Connector. See [Add-ins and Hub](./add-ins-and-hub.md).
- **Knowledge Intelligence**. See [Knowledge management](./knowledge.md).

Other add-ons have their own guide: [Programs and workflows](./programs/set-up-programs-and-workflows.md), [Webhooks](./webhooks.md), [Set up Web Studio](./web-studio-and-pods/set-up-web-studio.md).

## Deactivate or uninstall an add-on

1. Open **Add-ons**, then click **Installed Add-ons**.
2. Click **Deactivate** to turn the add-on off and keep its settings, or **Uninstall** to remove it.

> [!WARNING]
> **Uninstall** deletes the add-on's settings for your organization. It can't be undone: to use the add-on again, install it and enter its settings again.

## Choose which plugins members may use

**Plugin Policy**, above the tabs of the **Add-on Marketplace**, controls which plugins are available to your organization:

- **Allow All**: members may use any available plugin.
- **Allowlist Only**: members may use only the plugins you approve. Click **Manage Allowed Plugins** and set each plugin to **Approved** or **Not approved**.

**Client Plugins** lists the plugins that run in Studio on members' computers.

## See what changed

The **Activity** tab lists each change to an add-on or to the Plugin Policy, with its time, the action and the plugin.

## FAQ

**"This add-on requires the team plan or higher."**

Your plan doesn't include the add-on. Click **View plans** to change it. See [Usage and costs](./usage-and-costs.md).

**"This add-on is not yet available for installation."**

Swarmix marks the add-on as coming soon. You can't install it yet.

**Why can't I install an add-on?**

Some add-ons need another one first. The add-on's page lists them under **Dependencies**. Install those first.

**A member sees "Ask your organization admin to install this add-on."**

Only organization admins install add-ons. The member asks you, or another admin.

## Related

- [The web dashboard](./web-dashboard.md)
- [Experiments](./experiments.md)
