# Work in the browser

Upload and download files, use API keys for your agents, choose plugins that run in Web Studio, and read your organization's settings.

**Limited availability.** Swarmix turns this on for each organization.

Read this page at [docs.swarmix.ai/en/work/web-studio/work-in-the-browser](https://docs.swarmix.ai/en/work/web-studio/work-in-the-browser).

Web Studio is the same Studio as the desktop app. Studio runs in your pod on Swarmix's servers, so files, AI providers, plugins and organization settings work a little differently in the browser.

## Add files

When Studio needs files from your computer, for example for a chat attachment or a folder import, your browser asks you to pick the files. If the notice "Studio needs files from this computer." appears, click **Choose files**.

Studio uploads the files to your Web Studio. The limits are 50 MB per file, and 100 MB and 1,000 files in one upload. Studio keeps an attachment in your artifacts once you send the message. Other uploaded files stay for one hour.

## Save files

When you save or export a file, your browser downloads the file. Pictures and videos show in the page. A link to a file in your Web Studio opens only in the browser where you signed in.

## Choose working folders

An agent works in a folder of your Web Studio's workspace. Studio refuses a folder outside the workspace, with the message "An agent's working folder must be inside the workspace". Choose a folder in the workspace in the agent's settings.

To let agents work in folders on your own computer, use Swarmix Bridge. See [Plugins](#plugins).

## Use AI providers

In Web Studio, agents use API keys:

- your own key, which you add in **Settings → AI providers**. Web Studio also uses the keys you added in the desktop app.
- your organization's key, if your organization admin set one.

Your organization's subscription works where Swarmix and your organization allow it for that AI provider. Signing in with your own subscription, such as a personal Claude plan, works only in the desktop app. See [AI providers](../settings/ai-providers.md).

## Plugins

Web Studio uses the plugins built for the browser. These run in Web Studio (each plugin has its page under [Plugins](../plugins/plugins-and-the-marketplace.md)):

| Plugin | In Web Studio |
|---|---|
| Document Tools, Knowledge Assistant, Microsoft Teams, Programs & Workflows, Witness | Yes |
| Google Drive, Microsoft 365 Files, Swarmix Drive | Yes |
| Terminal & Tasks | Yes, in your pod |
| Code Intelligence, Swarmix Goose | No: desktop app only |
| Blender, GIMP, Inkscape, Unreal Engine, DaVinci Resolve | No: they drive programs on your computer |

In the **Marketplace**, a plugin that can't run in Web Studio says "Needs the Studio desktop app". Witness watches web pages only in Web Studio.

**Swarmix Bridge** is a small app on your own computer. It lets your Web Studio's agents work in the folders you allow on your computer. A plugin marked "Needs the Swarmix bridge on your computer" needs this app. You connect the app in **Settings → Your devices**, under "Computers connected to your cloud Studio". See [Swarmix Bridge and Swarmix Drive](../plugins/swarmix-bridge-and-drive.md).

## Organization settings

If you're an organization admin, Web Studio shows the organization's settings with the banner "View only in the browser." Members, Policies, the AI provider settings for all members, Connections, Sharing, API access and external MCP servers are view only. Change them in the Studio desktop app.

## What needs the desktop app

These parts act on your own computer, and Web Studio doesn't offer them:

- opening files in your computer's programs;
- **Desktop control** and screen requests from agents;
- detached tabs and the in-app browser tabs;
- a terminal on your computer (Terminal & Tasks runs in your pod);
- installing add-ins: Studio shows "Set up in the Studio desktop app";
- adding, switching or removing accounts, and choosing another server.

## FAQ

**My agent says "In the browser, agents use API keys only."**

The agent's AI provider has no key you can use in Web Studio. Add your own API key in **Settings → AI providers**, or ask your organization admin to set the organization's key.

**Why is a plugin marked "Needs the Studio desktop app"?**

The plugin works with programs or files on your own computer. Use it in the desktop app.

**Can my agents work on files on my computer?**

Yes, through Swarmix Bridge. Install the app on your computer, connect it in **Settings → Your devices**, and allow the folders. Your organization has to allow the plugin.

**An uploaded file is gone.**

Studio keeps uploaded files for one hour. Attach the file to a message, or upload the file again.
