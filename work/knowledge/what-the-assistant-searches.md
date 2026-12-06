# What the assistant searches

See what the Knowledge Assistant searches and who finds what, add Microsoft 365, Teams and Google Drive, and learn why a result can be missing.

Read this page at [docs.swarmix.ai/en/work/knowledge/what-the-assistant-searches](https://docs.swarmix.ai/en/work/knowledge/what-the-assistant-searches).

The Knowledge Assistant searches what you can read in your organization today, the services you connect, and your own chats when you turn that on. A search shows you only what you could open yourself.

## What it searches

| Where | What it finds | Who finds it |
|---|---|---|
| Knowledge Center | Company documents and the documents of your projects | The people who can read them |
| Project timelines | Published decisions, findings, open questions and other items, approved chat summaries included | The project's members who see them on the timeline |
| Project chats | Posts in the project chat and in handoffs | The project's admins and editors |
| Tasks | Titles, descriptions and comments | The project's members |
| Project plans | Plan items, with their descriptions and acceptance criteria | The project's members |
| Other services | Microsoft 365 files, Teams messages, Google Drive | You, with your own sign-in |
| Your chats | Your chats with agents | You, once you turn it on. See [Search your own chats](./search-your-chats.md) |

For projects you are not a member of, the assistant names the project and the people who may know, without their content. See [People who may know](./people-who-may-know.md).

## How results are ordered

With Knowledge Intelligence on, the search matches words and meaning. A question in one language can find a document written in another.

Status moves results up or down:

- Approved documents come first.
- Deprecated and archived documents come lower.
- Replaced decisions, closed tasks and done plan items come lower but stay findable.
- When a decision replaced another, the decision in force comes first.

## Search other services

> [!NOTE]
> **Before you start**
> An organization admin sets up each service. A service your organization doesn't offer doesn't appear.

1. Open **Settings → Extensions → Knowledge Assistant**.
2. Under **Services you can search**, find the service: **Microsoft 365 files**, **Teams messages** or **Google Drive**.
3. In the service's card, sign in with your work account.
4. If you have several accounts for the service, choose one under **Search with**.

Your next questions include the service. Its results appear under its name, up to 10 for each question, and open in your browser. The Swarmix server searches the service live with your sign-in and keeps no copy of what it finds.

You can also sign in from the results. When a service shows its sign-in card there, sign in and click **Search again**. When a service shows "No answer in time.", click **Try again**.

## What it doesn't search

- The content of projects you are not a member of.
- The text inside uploaded files, such as PDF, Word, Excel and PowerPoint files. A document's own text is searched.
- Files shared in the project chat, and task attachments, labels and fields.
- A project plan's own description and its phase descriptions. Plan items are searched.
- PDF and Office files in Google Drive come back with their title only.

## Best practices

- **Write findings down where the assistant looks.** A decision on the project timeline or a Knowledge Center document helps the next person who asks. A file attached to a chat post doesn't.
- **Connect the services where your team works.** If your team keeps its files in SharePoint, connect **Microsoft 365 files** once, and each question searches it.

## FAQ

**Why can't I find a document a colleague wrote a minute ago?**

New and changed records reach the search by meaning within about a minute. Until then, the search finds documents by their words.

**Why don't I see posts from the project chat?**

The project chat is for the project's admins and editors. Viewers don't see its posts, so the search doesn't show them either.

**A service says "An organization admin must set this up first." What do I do?**

Your organization offers the service but hasn't finished its set-up. Ask an organization admin.

**Does Swarmix copy my SharePoint, Teams or Drive content?**

No. The Swarmix server searches each service live, with your own sign-in, and keeps none of the results.

## Related

- [Knowledge Assistant](./knowledge-assistant.md)
- [Project brain](../projects/project-brain.md)
- [Chat & handoffs](../chats/chat-and-handoffs.md)
