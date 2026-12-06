# Hand work to an agent

Pick up a colleague's handoff and pass it to one of your agents, which starts from what your colleague did.

Read this page at [docs.swarmix.ai/en/work/use-cases/hand-work-to-an-agent](https://docs.swarmix.ai/en/work/use-cases/hand-work-to-an-agent).

Anna finished the pricing table for the workstream "Q3 pricing", and the prices for Austria are still missing. Anna hands the work to Ben. Ben passes it to a pricing agent, which starts from Anna's handoff instead of from a blank chat.

```mermaid
flowchart LR
anna["Anna"] -->|"handoff: done, changed, left"| ben["Ben"]
ben -->|"Pick up"| agent["Ben's pricing agent"]
agent -->|"new chat, starting from the handoff"| ben
```

*A handoff goes from one person to another. The second person passes it to an agent.*

> [!NOTE]
> **Before you start**
> Both people need the project admin or editor role. The project needs an active [workstream](../projects/workstreams.md) for the handoff, and at least one agent or crew for the pickup.

## Anna writes the handoff

A handoff says what is done, what changed and what is left, for whom and in which workstream.

1. Open [Chat & handoffs](../chats/chat-and-handoffs.md) and click **New handoff** under **Handoffs**.
2. Under **For**, choose Ben.
3. Under **Workstream**, choose "Q3 pricing".
4. Under **What you hand over**, write the state of the work, for example "Pricing review: table done, Austria missing". Type **@** to link the pricing table.
5. Click **Post handoff**.

Ben gets a notification, and the handoff waits as **Not read yet**.

If an agent did Anna's part of the work, the agent can draft the handoff. See [Continue work an agent started](./continue-agent-work.md).

## Ben passes it to an agent

1. On the project overview, click the **Handoffs** card.
2. Click **Only handoffs for me**.
3. On Anna's handoff, click **Pick up**.
4. Under **Agent or crew**, choose the pricing agent.
5. Click **Start a new chat**.

The agent starts a new chat with the handoff as its first message. The handoff names the workstream, so the agent knows which work it belongs to. The handoff now shows **Picked up**.

If Ben already has a chat open with that agent, Studio puts the handoff in the chat's message box instead. Ben adds a line, such as "Start with Austria", and sends it.

## Ben follows the agent's work

The agent reads the linked documents, works on what is left, and asks before steps that need approval. Its requests wait in **Needs your input** above the message box. See [Chat with an agent](../chats/chat-with-an-agent.md) and [Approving agent actions](../chats/approvals.md).

When the work is done, Ben has two options:

- keep the result: files the agent saves for Ben land in Ben's [Artifacts](../project-information/artifacts.md);
- pass it on: in the agent's chat, open the **+** menu and click **Write a handoff**.

## What you have at the end

- a handoff that records what Anna did and what was left;
- an agent chat that started from it, with the workstream's name;
- the handoff marked **Picked up**, so the team sees that the work moved on.

## Best practices

- **Write what is left, not only what is done.** The agent that picks up the handoff starts from its text.
- **Choose the right workstream.** The agent receives the workstream's name with the handoff.
- **Link documents with @ instead of describing them.** The agent opens the linked documents itself.

## FAQ

**Why can't I write a handoff?**

The project has no active workstream. Studio says "This project has no active workstream. Start one first, then write the handoff."

**Why can't I pick up a handoff?**

The project has no agents or crews yet. A project admin adds them in [Project admin](../projects/project-admin.md).

**Can a crew pick up a handoff?**

Yes. Choose the crew under **Agent or crew**. The crew's lead gets the handoff and shares out the work. See [Crews](../agents/crews.md).

## Related

- [Chat & handoffs](../chats/chat-and-handoffs.md)
- [Continue work an agent started](./continue-agent-work.md)
