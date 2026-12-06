# Continue work an agent started

Carry an agent's work over to a colleague's agent, with a handoff the agent drafts or by sharing the agent's chat.

Read this page at [docs.swarmix.ai/en/work/use-cases/continue-agent-work](https://docs.swarmix.ai/en/work/use-cases/continue-agent-work).

Anna has worked with a pricing agent for two days on the "Q3 pricing" workstream. Anna is going on leave, and Ben takes over. Anna can pass on the agent's work in two ways, so Ben's agent starts from Anna's results.

| | A handoff the agent drafts | A shared chat |
|---|---|---|
| Ben's agent gets | a summary: what is done, what changed, what is left | the whole earlier chat, as a file |
| Who sees it | the colleagues it is for, under **Handoffs** | Anna and the people Anna tags |
| Fits when | the next person needs the state of the work | the next person needs the full reasoning and history |

```mermaid
flowchart LR
a["Anna's agent chat"] -->|"Write a handoff"| h["Handoff for Ben"]
a -->|"Share a chat"| p["Post that tags Ben"]
h -->|"Pick up"| b["Ben's agent, new chat"]
p -->|"Continue from this"| b
```

*Two ways from Anna's agent chat to Ben's agent.*

> [!NOTE]
> **Before you start**
> Both people need the project admin or editor role. A handoff needs an active [workstream](../projects/workstreams.md). Your organization can turn off file sharing in project chats, which stops sharing a chat.

## Let the agent draft the handoff

1. In Anna's chat with the agent, open the **+** menu and click **Write a handoff**.
2. Under **For**, choose Ben.
3. Under **Guidance**, add what matters to Ben, for example "focus on what is left for the EU tax line".
4. Click **Ask for the handoff**. The agent replies with a handoff form.
5. Check and edit the text and the people it is for.
6. Click **Publish**, or **Reject** to drop it.

Studio posts the handoff under Anna's name, written with the agent. The project sees the handoff only after Anna clicks **Publish**.

To turn an earlier answer of the agent into a handoff, click **Make a handoff from this** on that answer.

## Ben continues from the handoff

1. Open [Chat & handoffs](../chats/chat-and-handoffs.md) and click **Only handoffs for me**.
2. Click **Pick up** on Anna's handoff.
3. Under **Agent or crew**, choose the agent that continues.
4. Click **Start a new chat**.

The agent starts with the handoff as its first message. See [Hand work to an agent](./hand-work-to-an-agent.md).

## Share the chat instead

When Ben needs the whole conversation, Anna shares the chat:

1. In **Chat & handoffs**, open **Chat** and write a post. Type **@** and tag Ben.
2. Under the message box, click **Share a chat** and choose the agent chat.
3. Send the post.

Only Anna and the people tagged in the post see it.

## Ben continues from the shared chat

1. Click the shared chat in Anna's post. Studio adds it to Ben's chat history, read-only.
2. Read it, then click **Continue from this**.
3. Choose one of the project's agents or crews and start a new chat.

The new chat gets Anna's chat as an attached file. Ben's first message can say what to do next, for example "Finish the Austrian prices in the table".

## What you have at the end

- Ben's agent works from Anna's results instead of starting over;
- with a handoff, a record under **Handoffs** of what Anna passed on;
- with a shared chat, the full earlier conversation in Ben's new chat.

## Best practices

- **Ask the agent that did the work for the handoff.** It drafts the handoff from its own chat.
- **Use Guidance for what the next person needs.** The agent shapes the handoff around it.
- **Check the draft before you publish.** Edit the text and the people it is for. Nobody sees it before **Publish**.

## FAQ

**Why can't I share a chat?**

Your organization can turn off file sharing in project chats. Studio also refuses files over 50 MB, and a full storage quota for chats and shared files stops new files.

**Can Ben change Anna's chat?**

No. A shared chat opens read-only. **Continue from this** starts a new chat that has the old one as an attached file.

**Why can't I write a handoff?**

The project has no active workstream. Start one first, then write the handoff.

## Related

- [Chat & handoffs](../chats/chat-and-handoffs.md)
- [Chat with an agent](../chats/chat-with-an-agent.md)
