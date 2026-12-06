# Workflows

Find a saved workflow in Studio, run it in a chat with your agent, and read how its runs went.

Read this page at [docs.swarmix.ai/en/work/workflows/workflows](https://docs.swarmix.ai/en/work/workflows/workflows).

A workflow is a saved sequence of steps that an agent and you run together: tasks for the agent, questions and choices for you, checks and repeats. You run it in a chat, and it gives the same result each time, with the values you pass in.

> [!NOTE]
> **Before you start**
> Install **Programs & Workflows** from the [Marketplace](../plugins/plugins-and-the-marketplace.md). Hive runs on your computer. Your organization admin turns on workflows first: see [Set up programs and workflows](../../run/programs/set-up-programs-and-workflows.md).

## Find a workflow

1. Click **Workflows** in the icon rail.
2. Choose a list:
   - **Published**: the workflows each member of your organization can run, and those Swarmix provides, such as **Analyze a file**;
   - **My drafts**: the workflows you're writing;
   - **Submitted**: workflows waiting for an admin to publish them (organization admins only);
   - **Program templates**: the structures programs start from, to read only.
3. Type in **Search** to narrow the list, and click a workflow to open it.

The workflow shows its steps as a graph. Its badges show who it belongs to and its state:

| Badge | Meaning |
|---|---|
| **All companies** | Swarmix provides it to each organization. Only Swarmix changes it |
| **Company** | Published in your organization. Each member sees and runs it, and organization admins change it |
| **Personal** | Yours: a draft, or submitted and waiting. Only you see it, and organization admins once you submit it |
| **Draft**, **Returned**, **Submitted**, **Published** | Its state. **Returned** means an admin sent it back with a reason |

## Run a workflow

1. Open a chat with an agent.
2. In the **Workflows** tab, open the workflow and click **Run in chat**.

You can also type **@** in the chat, choose the workflow and send the message without other text. The run shows in the chat as it goes. Steps that need you, such as a choice or a value, wait in **Needs your input**. See [Chat with an agent](../chats/chat-with-an-agent.md) for the run in the chat, and [Crews](../agents/crews.md) for workflows a crew's lead starts.

To stop a run, click **Cancel workflow** on its progress card. Steps that are already running finish; the steps after them don't start. At the end, the chat shows **Workflow completed**, **Workflow cancelled** or **Workflow failed**.

## Read how its runs went

Open the workflow and look under **Runs**. Each run shows its outcome, the steps traced, the tokens used, the average model time and the total time.

Who sees a run follows the workflow: each member sees the runs of a published workflow, and only you see the runs of your draft. The web dashboard lists the same runs for the whole organization: see [Workflow runs](../../run/programs/workflow-runs.md).

## Make your own version

Click **Duplicate** on any workflow you can see. Studio opens a copy named "Copy of …" as your draft. To build one from scratch, click **New workflow**. See [Build a workflow](./build-a-workflow.md).

**Versions** lists each saved version of a workflow. Click one to see its steps at that time.

## Tools for agents

The Programs & Workflows plugin gives agents 8 tools. Studio's agents run a tool as a command, for example `swarmix-tool workflows workflow-launch`. Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool, for example `mcp__workflows__workflow_launch`. See [Programs & Workflows tools](../../reference/studio-plugins/programs-and-workflows.md) for each tool's two names, whether it only reads, and how to block it for a role.

## FAQ

**"No solo chat is open. Open a chat with an agent first."**

**Run in chat** runs the workflow in an open chat with one agent. Open one, then click **Run in chat** again.

**The Workflows button is missing.**

Studio shows it after you install **Programs & Workflows**, while Hive runs on your computer.

**"Workflows are turned off for your organization."**

Your organization admin turns workflows on in the web dashboard.

**Can I change a published workflow?**

Organization admins can. Duplicate it to make your own version, then submit it.

## Related

- [Build a workflow](./build-a-workflow.md)
- [Publish a workflow](./publish-a-workflow.md)
