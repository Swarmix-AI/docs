# Chat summaries

Review what your assistant found in a finished chat, and choose what joins the project brain and what stays with you.

Read this page at [docs.swarmix.ai/en/work/project-information/chat-summaries](https://docs.swarmix.ai/en/work/project-information/chat-summaries).

When you finish a project chat with an agent or crew, your assistant can draft a **chat summary**: the decisions, deliverables, handoffs, tasks, blockers, open questions and findings in it. You review the draft. Only what you approve joins the [project brain](../projects/project-brain.md), where each project member sees it.

> [!NOTE]
> **Before you start**
> An organization admin turns on **Project timeline** and **Chat summaries** in the Swarmix web dashboard; both start off. A project admin can turn summaries off for a project in [Project admin](../projects/project-admin.md), and a company policy can turn them on or off for you. Summaries run on your assistant, set up in [Assistant](../settings/assistant.md).

## When Studio makes a summary

Studio makes a summary when a project chat ends, or after 30 minutes without activity. It works in the background on your computer, one chat at a time, and skips a chat you are using. Chats with Studio's own assistants, such as Start a task, get no summary.

Your assistant reads a digest of the chat, not the chat itself: the messages without tool output, plus facts such as files written and handoffs. Data Shield masks the digest first. A crew chat is summarized on the computer of the person who ran the crew.

A chat with fewer than three messages from you and no changes gets no summary. Your organization limits how many summaries each member gets per day; the rest wait for the next day.

## What a summary records

Each item is one of seven kinds: **Decision**, **Deliverable**, **Handoff**, **Task**, **Blocker**, **Open question** or **Finding**. Each one quotes the messages it rests on.

- A decision needs your agreement in your own words, not only an agent's suggestion.
- When you changed your mind, the item records the final choice and what it changed from.
- Studio drops any item whose quote isn't in the chat, and any item the assistant is unsure about.
- How the chat ran (which agents or tools did what, retries, permissions) is left out.

## Open your summaries

To open the **Chat summaries** pane, click a red chat bubble above the **Timeline** line on the [project overview](../projects/project-overview.md), **Review** under **Waiting on someone** in the project brain, or a notification about the summary. The pane lists your summaries **To review**, then the chats **Not summarized**.

## Review a summary

1. In the **Chat summaries** pane, click the summary.
2. Read each item and the words it quotes.
3. Correct a title or a reason where the assistant got it wrong.
4. Click **Leave out** on each item the project shouldn't keep. **Put back** restores it.
5. Under **Your rating**, rate both questions from 1 to 5: the agent's work and the summary's accuracy.
6. Click **Add to timeline**.

The items you kept join the project brain, where each project member sees them. With each item left out, the summary is marked as reviewed and adds no items.

**Answers to open questions.** When an item answers one of the project's open questions, approving resolves that question in your name. If the chat didn't answer it, click **Remove link** first.

**A chat summarized before.** When you go on with a chat that has a summary, the next one lists only what changed: **Changed**, **New** and **No longer true**. Leaving out a change keeps the timeline as it was.

## Keep a summary off the timeline

1. Rate both questions.
2. Click **Keep off the timeline…**.
3. Enter why, for example "the chat was a test".
4. Click **Keep off the timeline**.

The chat adds no items to the project brain. Only you see the summary.

## Who sees your summary

- **Before you review it**, other project members see that a summary waits for you, with how many items and of which kinds. They don't see its text. The Swarmix server keeps the draft with masked values.
- **After Add to timeline**, each project member sees the items you kept, with their real values, and the agents started in the project receive them in their brief.
- **After Keep off the timeline**, only you see it.

You review a summary on the computer that holds the chat; another device says where.

## Chats not summarized

**Not summarized** lists chats waiting for an assistant or a sign-in, chats with no item worth recording, and failed ones. Click the button shown, or **Summarize anyway** to try again.

## Best practices

- **Review soon.** Your colleagues see a summary waiting on you, and agents receive the chat's items only after you approve them.
- **Leave out guesses.** An item the project can't rely on costs more than a missing one.

## FAQ

**Why don't I get any chat summaries?**

The project timeline or chat summaries are off for the organization, the project or you, or you have no assistant. The pane says "Waiting for an assistant: set one up in Settings > Assistant." when the assistant is missing.

**Why can't I send my review?**

Both actions need the two ratings: "Rate both questions to send your review." Keeping a summary off the timeline also needs a reason.

**What happens when I delete a chat?**

Studio deletes the chat on each of your devices, with its summary if it waits for review. Items you already approved stay in the project brain.

## Related

- [Project brain](../projects/project-brain.md)
- [Assistant](../settings/assistant.md)
- [Data Shield](../settings/data-shield.md)
