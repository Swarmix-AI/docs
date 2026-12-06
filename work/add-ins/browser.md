# Browser extension

Chat with your Studio agent in a side panel of Chrome or Edge, and let it read and use the tabs you share.

Read this page at [docs.swarmix.ai/en/work/add-ins/browser](https://docs.swarmix.ai/en/work/add-ins/browser).

The browser extension adds a Swarmix side panel to Chrome, Edge and other Chromium browsers. You chat with a Studio agent next to the page. While the panel is open, the agent can read and use the tabs you share with it: read the page, click, type, fill forms, open and close tabs, and read the console and network log.

> [!NOTE]
> **Before you start**
> Your organization uses the Hub, Studio is open on your computer, and your organization allows **Swarmix for Chrome and Edge**. The panel lists each of your solo agents.

## Install the extension

Swarmix for Chrome and Edge comes from the Chrome Web Store and from Edge Add-ons.

1. In Studio, open the **Features** menu, click **Marketplace**, and open **Swarmix for Chrome and Edge**.
2. Click **Open store page**. The extension's page in the store opens in your browser.
3. Add the extension to your browser from the store page.
4. Open Swarmix from the browser's toolbar, sign in and connect to your Studio, as in [Connect an add-in and chat](./connect-and-chat.md).

Your browser keeps the extension up to date from the store.

## Share a tab with the agent

The agent sees only the tabs in the blue **Swarmix** tab group, and no other tab in your browser.

- Click **Share this tab** to add the tab in front.
- Or type an address in **Open a website…** to open it in a new tab of the group.

The bar above the chat says how many tabs the agent may use in this window. To take a tab back, open it and click **Stop sharing this tab**.

## What the agent gets from the panel

The agent runs in your Studio. With each message, the panel tells it which tabs you share: their titles and addresses, without the part after a **?**, up to 30 tabs, and whether you're looking at one of them. For a tab you look at that you don't share, the agent learns only that it isn't shared.

In the shared tabs, the panel lends the agent tools to:

- read a page's text and structure, find parts of the page, and check which part of the page is on your screen;
- click, type, fill forms and answer the page's dialogs;
- go to an address, go back or forward, open and close tabs in the Swarmix group, and wait for a page to change;
- read the console and the network log;
- ask you for a screenshot or a file upload.

The agent also has your project's files, artifacts, Knowledge Center and tasks. For example, type **@**, choose **Artifact**, pick the order list, and ask "Fill this form from the order list." See [How the add-ins work](./how-add-ins-work.md).

## Work in a page

Ask the agent what you want done in the shared tab, for example "Fill this order form with the quantities from the Q3 plan" or "Why does this page show an error?".

Actions such as clicking and typing are medium-risk. Your organization's rules and your permission mode decide whether Studio asks you before each one. See [Approving agent actions](../chats/approvals.md).

The agent works only while the Swarmix panel is open in the browser. One panel works at a time in your browser: in another window, the panel says **Swarmix is open in another window**. Click **Move here** to use the panel in that window.

## Screenshots and files

The agent asks you each time it wants a screenshot or a file, and the panel waits for your answer.

- **Screenshot**: the panel shows the exact image, the site and the agent's reason. Click **Send to agent** or **Don't send**. If you don't answer within 90 seconds, the panel sends no screenshot.
- **File upload**: choose the file in your browser's file dialog, or click **Don't upload**. The file goes into the page's field, not to the agent, which learns only its name and size. At most 10 MB.

A screenshot you send stays in the chat as an artifact.

If you decline three screenshots in a row, the panel pauses screenshots and tells the agent without asking you. Click **Allow again** to let the agent ask for screenshots.

## Best practices

- **Share only the tabs the task needs.** The agent can read the whole content of a shared tab.
- **Read the reason before you send a screenshot.** The exact image goes to the agent.
- **Stop sharing a tab when you finish the task.**

## FAQ

**The agent doesn't see my page.**

The tab is not in the Swarmix group. Click **Share this tab**.

**Can the agent use a browser settings page?**

No. The extension can't share browser pages such as settings or the extension store. Only http and https addresses open from the panel.
