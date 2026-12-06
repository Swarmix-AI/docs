# Connect an add-in and chat

Get an add-in from Studio's Marketplace, pair it with your Studio once, then pick an agent and chat.

Read this page at [docs.swarmix.ai/en/work/add-ins/connect-and-chat](https://docs.swarmix.ai/en/work/add-ins/connect-and-chat).

You set up an add-in once per device: get it from Studio, then pair it with your Studio. After that, you pick an agent and chat. To learn what happens behind the panel, see [How the add-ins work](./how-add-ins-work.md).

> [!NOTE]
> **Before you start**
> Studio is open on your computer, signed in to the same account as the add-in. Your organization's admin turns on the Hub for your organization, the connection the add-ins use to reach your Studio. See [Add-ins and Hub](../../run/add-ins-and-hub.md).

## Get an add-in

1. In Studio, open the **Features** menu and click **Marketplace**.
2. Open the add-in's page: **Swarmix for Office**, **Swarmix for Teams**, **Swarmix for Chrome and Edge** or **Swarmix for VS Code**.
3. Under **Where you can use it**, follow the add-in's step. Each add-in's page explains it.

Your organization's admin installs the Teams app for the organization. On the Teams page, Studio shows **Installed by your admin**.

## Connect the add-in to your Studio

You do this once per device and Studio.

1. Open the add-in and sign in with your Swarmix account.
2. If you belong to several organizations, choose one under **Select organization**.
3. Under **Connect to your workspace**, click your Studio. You can pick a Studio only when it is open and online.
4. The add-in shows a 6-character **Pairing code**. In Studio, a pairing form opens, for example **Pair Word with DESKTOP-ANA**. Enter the code in that form.
5. Select **I understand and want to proceed** and click **Confirm**.

The add-in says "Code accepted" and connects. Next time, it connects to the same Studio without a code. A pairing lasts 30 days after you last use it.

Away from your Studio computer? Swarmix emails you the pairing request. Open the link in the email, sign in, and enter the code on the web page.

## Pick an agent and chat

1. Choose a project. The list shows the projects with agents for this add-in.
2. Choose an agent.
3. Click **New chat**, or click one of the agent's chats to continue that chat.

The chat is the same one Studio shows. You can continue it in either place. In Teams, the browser and VS Code, each place keeps its own chat: a Teams channel or chat, a browser, a code workspace. When you come back, the add-in reopens it. To pick another chat, click **Switch** in the chat header.

You answer the agent's requests in the add-in, as in [Approving agent actions](../chats/approvals.md). A few requests, such as a sign-in or a folder connection, say "Answer this request in Studio."

To end a chat here, click **More** in the chat header, then **Close here**: the agent keeps working in Studio. **Stop in Studio**, in the same menu, stops the agent and closes its tab in Studio.

## Disconnect or unpair

In the chat header, click **More**:

- **Disconnect** leaves your Studio and keeps the pairing.
- **Unpair from**, followed by your Studio's name, removes the pairing. The add-in needs a new code next time. Your chats stay in Studio.

## See the connection in Studio

When your organization uses a Hub, Studio's status bar shows **Hub** with a coloured dot for its state, such as **Connected** or **Reconnecting…**. Click **Hub** to see the remote connections, connected external agents and plugins, and pending pairing requests. Click **Disconnect** next to an agent or plugin to end its connection.

To remove an add-in you don't recognize, open **Settings → Your devices** in Studio and remove it under [Paired add-ins](../settings/your-devices.md#paired-add-ins). Its connection ends at once.

## Best practices

- **Click Reject if you didn't ask for a code.** Studio's form shows the device, the document and where the request came from.
- **Keep Studio open while you work in an add-in.** The agent runs in your Studio. When Studio closes, the add-in waits and reconnects as soon as Studio is online.
- **Remove pairings you no longer use** in Your devices.

## FAQ

**My Studio is not in the list.**

Open Swarmix Studio on your computer and sign in with the same account, then click **Search again** or **Refresh**. **Offline** means that Studio isn't running or has no connection.

**My Studio says Not available: switch account or organization in Studio.**

Your Studio uses another account, or works in another organization. Switch to the add-in's account and organization in Studio, then pick it again.

**The code expired.**

A code works for 5 minutes. Click **Pair again** for a new one.

**The add-in says Too many pairing attempts.**

Wait the time it shows, or allow pairing again in Studio: **Settings → Your devices**, then **Allow again**.

**Why don't I see my agent?**

Agents in a crew are not listed. For the Office add-in and Teams, an admin turns on the add-in's switch on the agent's role. The browser extension and VS Code list each of your solo agents.

**The add-in says Your organization does not allow this app in Studio.**

Your organization's plugin policy does not include this add-in. Ask your organization admin.
