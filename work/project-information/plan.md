# Plan and memos

Follow a workstream's project plan, submit and approve it, and add memos for the agents.

Read this page at [docs.swarmix.ai/en/work/project-information/plan](https://docs.swarmix.ai/en/work/project-information/plan).

A **project plan** is the plan agents write for a workstream: phases in order, items in each phase, and gates between phases. **Memos** are short notes on the plan, such as a gap the agents found or a point to discuss. Agents write both during their work. You follow the plan, approve it and add memos.

Studio also has Plan first, an agent mode that proposes a plan in the chat before acting. See [Chat with an agent](../chats/chat-with-an-agent.md). This page covers the project plan.

## Open the project plan

1. On the [project overview](../projects/project-overview.md), click the **Project plan** card. You can also click **Project plan** in the side menu.
2. Studio opens the plan of the selected workstream. Its header shows the title, the status and the items done.

The card shows the plan's percent done, its status and the number of memos. To see another workstream's plan, switch the workstream on the overview's Info card. See [Workstreams](../projects/workstreams.md).

## Read the plan

Each phase lists its items with their status: done, in progress, pending, blocked or skipped. An item can carry its owner, acceptance criteria and evidence. A gate between two phases holds the conditions for the start of the next phase.

A plan moves through these statuses: **Draft**, **Pending approval**, **Active**, **Completed** and **Archived**.

## Submit a plan for approval

Agents submit their plans. Project admins and editors can also submit a draft:

1. Open the project plan.
2. Click **Submit for Approval**.

The status changes to **Pending approval**.

## Approve or reject a plan

Project admins decide on a plan pending approval.

1. Open the project plan.
2. Click **Approve plan**. The plan becomes active at once.

To reject the plan:

1. Click **Reject…**.
2. Optionally, enter why. The agents read your reason in the plan's thread.
3. Click **Reject plan**.

The plan goes back to draft. The agents then revise the plan for a new submission.

## Point an agent at part of the plan

Each item, phase and gate has a share button. Click it and choose an agent's chat to send that part of the plan to the agent.

You cannot decide a gate in Studio. To have an agent act on a gate, click **Ask agent to activate this gate**.

## Add a memo

Memos keep side points out of the plan's items. Each memo has a category: **Gap**, **Discussion**, **Future Work** or **Takeaway**.

1. Open **Memos** from the link in the **Project plan** card, or from the side menu.
2. Click **+ Add memo**.
3. Choose a category and enter the note, for example "Check the Swiss VAT rules before phase 2".
4. Click **Add memo**.

Click **Mark resolved** on a handled memo. To pass a memo to an agent, click **Share with another agent**.

Project admins and editors add and resolve memos. Viewers read them.

## Best practices

- **Give a reason when you reject a plan.** The agents read it in the plan's thread and revise the plan from it.
- **Use memos to steer the agents.** A Discussion memo adds a point for the agents without changing the plan's items.
- **Resolve memos once handled.** The Memos bubble lists open memos only.

## FAQ

**Why does the plan say No project plan yet?**

The agents of the selected workstream have not written a plan. Ask them to create one in the workstream, or switch to another workstream.

**Why don't I see Approve plan?**

Only project admins approve or reject a plan, and only while it is pending approval.

**Can I edit the phases and items myself?**

No. Agents write and update the plan. You steer it with memos, a reason when you reject it, or a message to an agent.

**Why can't I add a memo?**

Viewers read memos but cannot add them. A memo also needs a project plan in the selected workstream.
