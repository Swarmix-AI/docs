# Knowledge Assistant

Ask a question and get an answer from the documents, decisions, tasks and chats you can read, with a link to each source.

Read this page at [docs.swarmix.ai/en/work/knowledge/knowledge-assistant](https://docs.swarmix.ai/en/work/knowledge/knowledge-assistant).

The **Knowledge Assistant** answers a question from what you can read in your organization: Knowledge Center documents, the decisions and findings on your projects' timelines, project chats, tasks and plans. The answer cites its sources by number, and the results under it open the documents, tasks and chats they come from.

> [!NOTE]
> **Before you start**
> The full search needs Knowledge Intelligence, which an organization admin turns on. Without it, the assistant searches the words of Knowledge Center documents only. The answer uses the AI provider and model of [Assistant](../settings/assistant.md).

## Install the Knowledge Assistant

1. Open the **Features** menu and click **Marketplace**.
2. Find **Knowledge Assistant** and click **Install**.

**Knowledge Assistant** appears in the side menu, and a question card appears on Home. The plugin's settings are in **Settings → Extensions → Knowledge Assistant**.

## Ask a question

1. On Home, enter your question in the card **Looking for something in particular?** Or click **Knowledge Assistant** in the side menu and enter the question in the tab.
2. Under the question, check **Search in**: **Company knowledge**, **Your chats**, or both.
3. Click **Ask**.

A line under the question says what is still searching, with **Stop**. Results from your organization appear first. Results from other services and the people who may know follow as each answers. The answer appears above the results once the assistant has written it.

A question has up to 500 characters. **Your chats** searches your own chats with agents. See [Search your own chats](./search-your-chats.md).

## Read the answer

The answer is a few sentences in the language of your question. Each statement carries a number. Click a number to open its source. Under the answer, the cited sources are listed with their project, or "Organization" for company documents.

The assistant answers from the results only. When the results don't answer the question, the answer says so. A follow-up question in the same tab carries the earlier questions and answers.

Data Shield masks your question and the results before the AI provider reads them, and puts the real values back in the answer for you. See [Data Shield](../settings/data-shield.md).

Your organization can give the assistant tools from other services, such as a company wiki. When one of them needs your sign-in, a sign-in card appears under the answer: sign in, then click **Retry**. When your organization wants a tool call approved, a card shows the service, the tool and the request, with **Allow once** and **Deny**.

## Open a result

Results come in groups: **Documents and files**, **Tasks**, **Project plans**, **Project timelines**, **Project chats**, then one group per other service, **People who may know** and **Your chats**. Each card shows what the result is, its title, where it belongs and the matching passage.

Click a result's title to open it:

| Result | What opens |
|---|---|
| Document | The document, at the section the passage comes from |
| Decision or another timeline item | The task, plan or chat post it refers to, or the project's timeline with the item first under **Opened item** |
| Project chat post or handoff | The project's chat, at the post |
| Task | The task |
| Plan item | The project plan, at the item |
| Result from another service | The file or message, in your browser |

A result in a project opens on the screen that shows the project, or on another screen. The Knowledge Assistant tab stays open with your results.

To see one kind of result, click its pill above the results, for example **Tasks**. Click **All** to see each kind again.

## Ask a question again

Before you ask, the tab lists your **Recent questions**. Click a question to ask it again, click × to remove it, or click **Clear**. Studio keeps your last 50 questions on this computer, and on your other devices when your organization syncs storage. Agents can't read them.

## Best practices

- **Ask the way you would ask a colleague.** With Knowledge Intelligence on, the search matches meaning as well as words, so "How do we handle large refunds?" finds a refund policy written in other words.
- **Open the source before you act.** The answer is a summary. The cited document holds the detail, its version and its review status.
- **Get key documents approved.** Approved documents come first in the results, deprecated ones last. See [Document review](./document-review.md).

## FAQ

**Why doesn't the assistant find a document I know exists?**

The assistant finds only what you can read, for example documents of projects you are a member of. A new document takes about a minute to be found by meaning. See [What the assistant searches](./what-the-assistant-searches.md).

**Why do I get results but no answer?**

The answer needs an AI provider and model for the assistant. Studio shows its setup card in place of the answer, with a button to the right settings. The results work without it.

**Why do the results show only documents?**

Knowledge Intelligence is off in your organization, so the search covers the words of documents only. Ask an organization admin to turn it on.

**Does Swarmix keep my questions?**

The Swarmix server keeps no question text and no results. Studio keeps your recent questions for you, and you can remove them.

## Related

- [What the assistant searches](./what-the-assistant-searches.md)
- [People who may know](./people-who-may-know.md)
- [Knowledge Center](./knowledge-center.md)
