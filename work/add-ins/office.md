# Office add-in

Work with your Studio agents on the open document in Word, Excel and PowerPoint.

Read this page at [docs.swarmix.ai/en/work/add-ins/office](https://docs.swarmix.ai/en/work/add-ins/office).

The Office add-in opens a Swarmix panel in Word, Excel and PowerPoint. You chat with an agent next to your document, and the agent can read and change the open document: rewrite a section, build a table, restructure slides.

> [!NOTE]
> **Before you start**
> Your organization uses the Hub, and Studio is open on your computer. An admin turns on **Swarmix for Office** on the role of the agents you want to reach. See [Connect an add-in and chat](./connect-and-chat.md).

## Set up the add-in

On Windows and macOS, Studio sets up the add-in for the Office programs on your computer.

1. In Studio, open the **Features** menu, click **Marketplace**, and open **Swarmix for Office**.
2. Click **Set up on this computer**.
3. Close Word, Excel or PowerPoint, and reopen the program.

If the page says **Installed by your admin**, your organization deploys the add-in for you.

## Open Swarmix in a document

1. In Word, Excel or PowerPoint, open the document.
2. On the **Home** tab, click **Open Swarmix**. The panel opens beside the document.
3. Sign in, connect to your Studio and pick an agent, as in [Connect an add-in and chat](./connect-and-chat.md).

The first time, Studio's pairing form names the document that asks.

## What the agent can use in the document

The agent runs in your Studio. The add-in lends it tools for the **Office JavaScript API**, the programming interface that Word, Excel and PowerPoint offer to add-ins. With these tools, the agent:

- searches the API and reads how each part works, which leaves your document as it is;
- runs one API method at a time in the open document, for example to insert text, format a range of cells or add a slide.

The add-in offers only the parts of the API that your version of Office supports, and it tells the agent the name of the open document. Each run in the document is a high-risk action. Your organization's rules and your permission mode decide whether Studio asks for your approval. See [Approving agent actions](../chats/approvals.md).

## Work on the document

Ask for what you want done in the open document, for example "Make the summary shorter and keep the figures" or "Turn this table into a chart on a new sheet".

The agent also has your project's files, artifacts, Knowledge Center and tasks. To bring one in, type **@**, choose **Knowledge Center**, **Task** or **Artifact**, and choose the item. For example, pick the project brief in the Knowledge Center and ask "Write the introduction from this brief." See [How the add-ins work](./how-add-ins-work.md).

## Best practices

- **Name the part of the document.** "The second paragraph of the summary" or "column C of the Sales sheet" tells the agent where to work.
- **Keep a permission mode that asks before changes.** You approve each change before it reaches the document.

## FAQ

**I don't see Open Swarmix on the Home tab.**

After you set up the add-in, restart the Office program. On a computer Studio can't set it up on, ask your organization admin to deploy it.

**No agent is listed for Office.**

An admin turns on **Swarmix for Office** on an agent role in Studio. Agents in a crew are not listed.

**Studio says macOS may have blocked the change.**

Open **System Settings › Privacy & Security**, allow Studio to change the Office apps, then click **Set up on this computer** again.
