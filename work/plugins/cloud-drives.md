# Google Drive and Microsoft 365 Files

Let an agent work in a folder on Google Drive, OneDrive or SharePoint, signed in as you, or reference one file from a drive in a message.

Read this page at [docs.swarmix.ai/en/work/plugins/cloud-drives](https://docs.swarmix.ai/en/work/plugins/cloud-drives).

With the **Google Drive** and **Microsoft 365 Files** plugins, an agent works in a folder on Google Drive, or on OneDrive and SharePoint, signed in as you. You can also reference a single file or folder from a drive in a message.

| | Google Drive | Microsoft 365 Files |
|---|---|---|
| Reach | My Drive and shared drives | OneDrive, SharePoint and Teams files |
| Agents can | browse, search and read | browse, search, read, save files and create folders |
| Google Docs, Sheets, Slides | read as Office files | not applicable |

> [!NOTE]
> **Before you start**
> Install the plugin from the [Marketplace](./plugins-and-the-marketplace.md). You need a Google account or a Microsoft 365 account with access to the drives. Your organization admin sets up the sign-in for the plugin.

## Choose a drive folder as the working folder

1. Open the agent's settings and find **Working Directory**. For a crew, use the crew's settings.
2. Click the folder button and choose the drive, for example **Microsoft 365 Files**.
3. If the drive asks, click **Connect** and sign in in your browser. Your organization can ask for extra verification, which can take a minute.
4. Browse or search for the folder and click **Use this folder**.

The chat shows the drive folder next to the agent's working folder. Studio saves the account you chose with the folder.

To change the account, open the drive's pane and click **Switch account**. To remove the connection, click **Disconnect**.

## What happens when an agent reads or saves

- **Reading**: when an agent opens a file, Studio asks you how to hand it over: as text, or as the file itself.
- **Saving** (Microsoft 365 Files): the agent uploads files from its working folder and creates folders. With the default permission mode, Studio asks you before each save.
- **Teams files**: the agent finds the folder that holds a Teams channel's files.

## Reference one file or folder

1. In the chat, open the **+** menu and click **Remote file or folder…**.
2. Choose the drive, then the file or folder.
3. Click **Add to message**.

The agent gets the reference with your message, and its working folder stays as it is.

## When a folder needs attention

The folder shows a badge when something changed:

- **Re-authentication required**: click **Reconnect** and sign in again.
- **Access denied** or **Folder deleted**: choose another folder.
- **Cannot reach folder**: the service is down for a moment. Click **Re-check** later.

When a drive folder's account needs you during a chat, Studio shows a card in the chat. Connect the account, then restart the agent.

## Tools for agents

The Google Drive plugin gives agents 5 tools and the Microsoft 365 Files plugin 8. Studio's agents run a tool as a command, for example `swarmix-tool google-drive gdrive_read`. Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool, for example `mcp__google-drive__gdrive_read`. See [Google Drive tools](../../reference/studio-plugins/google-drive.md) and [Microsoft 365 Files tools](../../reference/studio-plugins/microsoft-365-files.md) for each tool, whether it only reads, and how to block it for a role.

## FAQ

**The plugin says "Not set up by your administrator".**

Your organization hasn't set up the sign-in for this plugin yet. Your organization admin sets it up under [API access](../../run/api-access.md).

**Can an agent change files on Google Drive?**

No. The Google Drive plugin reads only. Use Microsoft 365 Files, or have the agent save its work in its local working folder.

**Can I use these plugins in Web Studio?**

Yes. Both run in the desktop app and in Web Studio.

## Related

- [Set up an agent](../agents/set-up-an-agent.md)
- [Sign-in accounts](../settings/sign-in-accounts.md)
