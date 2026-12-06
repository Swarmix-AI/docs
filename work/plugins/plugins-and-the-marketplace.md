# Plugins and the Marketplace

Find, install, update and remove Studio plugins, and see where a plugin shows up once your agents can use it.

Read this page at [docs.swarmix.ai/en/work/plugins/plugins-and-the-marketplace](https://docs.swarmix.ai/en/work/plugins/plugins-and-the-marketplace).

A plugin adds tools and screens to Swarmix Studio: for example a way to work with PDF files, a terminal, or an app such as Blender. You install plugins from the **Marketplace**, and your agents use a plugin once their agent role has it switched on.

```mermaid
flowchart LR
m["Marketplace: you install it"] --> r["Agent role: the plugin is switched on"]
r --> a["Agent in a chat: tools, panels, tab"]
```

*How a plugin reaches your agents.*

## Find a plugin

1. In Studio, open the **Features** menu and click **Marketplace**.
2. Type in **Search plugins**, or choose **All plugins**, **Installed**, **Not installed** or **Updates available**.
3. Click a plugin to open its page.

The Marketplace shows the plugins your organization offers for your computer's system. **Recommended for you** marks plugins made for your job role, the **Company role** you choose in [Account and your key](../settings/account.md).

A plugin's page has these sections:

- **Overview**: what the plugin adds, such as tools for agents or an AI provider.
- **How to use**: the plugin's own guide.
- **Permissions**: what the plugin may use on this computer and in Swarmix.
- **What's New**: the release notes.

## Install a plugin

1. Open the plugin's page.
2. Click **Install**.
3. If the plugin has terms to accept, read them and accept.

Studio installs the plugin on your account and downloads its files to this computer. On another computer, the plugin shows "Installed on your account, but its files are not on this computer yet." Click **Install** there to get the files.

Some plugins ask for set-up steps the first time an agent that uses them starts a chat. Finish them, or click **Not now**. The agent starts after that.

## Let your agents use it

An installed plugin reaches an agent only when the agent's role has the plugin switched on. Your organization admin does this in **Agent Config**, under the role's **Plugins**. See [Crew templates, agent roles, profiles and traits](../../run/policies/agent-configuration.md).

Each plugin's permissions and agent tools are listed in [Plugin permissions and tools](../../reference/studio-plugins/plugin-permissions-and-tools.md).

Once your agent has the plugin, you find it in these places:

| Place | What you find |
|---|---|
| **Features** menu → **Plugins** | The plugin's own page, for plugins that have one |
| **Settings** → **Extensions** → the plugin | The plugin's settings on this computer |
| The agent's settings → **Plugins** | The plugin's settings for this agent |
| Chips above the chat's message box, and a tab beside the chat | The plugin's panels, for example **Terminal** or **Blender** |
| The status bar → **Plugins** | Each plugin's state |

## Update or remove a plugin

- To update one plugin, open its page and click **Update now**, or **Defer** to wait. Before an update, Studio shows what changed and whether the new version asks for new access.
- To update several at once, click **Update all** in the Marketplace.
- To remove a plugin, open its page, click **More actions**, then **Uninstall**, and confirm.

Studio can also download plugin updates by itself. See [Updates](../settings/updates.md).

## The plugins in this section

- [Document Tools](./document-tools.md): read, write and convert PDF, Word, Excel and PowerPoint files.
- [Code Intelligence](./code-intelligence.md) and [Terminal & Tasks](./terminal-and-tasks.md): for developers.
- [Witness](./witness.md): agents look at and operate web pages and desktop apps.
- [Swarmix Goose](./goose.md): an agent that runs on a local or cloud model of your choice.
- [Google Drive and Microsoft 365 Files](./cloud-drives.md), [Swarmix Bridge and Swarmix Drive](./swarmix-bridge-and-drive.md): folders outside the project.
- [Design and media apps](./design-and-media-apps.md): Blender, GIMP, Inkscape, Unreal Engine and DaVinci Resolve.

[Microsoft Teams](../add-ins/teams.md) describes the Microsoft Teams plugin, and [Knowledge Assistant](../knowledge/knowledge-assistant.md) the Knowledge Assistant.

## FAQ

**I can't find the Marketplace.**

Your organization's policy can turn off the Marketplace. Ask your organization admin.

**I installed a plugin, but my agent doesn't use it.**

The agent's role doesn't have the plugin switched on yet. Ask your organization admin to switch it on for the role.

**A plugin says "Not set up by your administrator".**

The plugin signs in to an outside service, such as Microsoft 365, and your organization hasn't set up that sign-in yet. Your organization admin sets it up under [API access](../../run/api-access.md).

**A plugin I need isn't listed.**

Your organization decides which plugins its members can install. See [Tools and external services](../../run/policies/tools-and-services.md) for what admins control.

## Related

- [Company plugins](../../run/company-plugins.md)
- [Set up an agent](../agents/set-up-an-agent.md)
