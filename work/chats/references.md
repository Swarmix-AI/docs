# References (@)

Point an agent or a colleague at a document, a task, a file or a plan item by typing @ in a message.

Read this page at [docs.swarmix.ai/en/work/chats/references](https://docs.swarmix.ai/en/work/chats/references).

A **reference** points at something in the project from inside a message: a Knowledge Center document, a task, a file, a part of the project plan. Type **@** in a message box to add one. The agent or colleague gets the reference with your message instead of a description you typed.

## Add a reference

1. In a message box, type **@**. Studio opens the **@ Reference** menu.
2. Choose a kind, for example **Knowledge Center** or **Task**.
3. Choose the item from the list, or type part of its name to narrow the list.
4. Finish your message and send it.

The reference shows as a chip in the message. Click a chip in the chat to open the document, task or file it points at.

To go straight to a kind, type its prefix after **@**: **@kb:** for the Knowledge Center, **@ticket:** for tasks, **@plan:**, **@memo:**, **@artifact:** or **@file:**.

## What you can reference

In an agent or crew chat:

| Kind | What it points at | What the agent receives |
|---|---|---|
| **File** | A file in the agent's working folder | The file's path |
| **Knowledge Center** | A document of the project's Knowledge Center | A reference the agent opens with its knowledge tools |
| **Project plan** | A phase or an item of the project plan | The phase's or item's text |
| **Task** | A task on the project's board | A reference the agent opens with its task tools |
| **Memo** | A memo on the project plan | The memo's text |
| **Artifact** | One of your artifacts | A reference with the file's location |

When the chat works in a remote folder, the menu also offers **Remote file**. Plugins can add their own kinds to the menu.

In [Chat & handoffs](./chat-and-handoffs.md), the menu offers **Member**, **Agent**, **Workstream**, **Knowledge Center** and **Task**. A member reference tags that colleague.

## Best practices

- **Reference instead of pasting.** A reference gives the agent the current document or task. A pasted text stops at the version you copied.
- **Reference plan items when you ask about the plan.** The agent receives the item's text with your question.

## FAQ

**Why doesn't the @ menu show File or Artifact in Chat & handoffs?**

Files and artifacts are on one person's computer, and plans and memos belong to one workstream. The project chat offers people, agents, workstreams, documents and tasks.

**Why can't I type in the message box?**

Viewers can read agent chats but cannot send messages. Ask a project admin to make you an editor.

**Why is the item I want missing from the list?**

The list shows the items of the project in view. Open the right project, or type more of the item's name.
