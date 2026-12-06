# Project brain

See what a project decided, what waits on whom and who works on what, and what each agent is told about the project when it starts.

Read this page at [docs.swarmix.ai/en/work/projects/project-brain](https://docs.swarmix.ai/en/work/projects/project-brain).

The **project brain** is what a project knows about itself: a timeline of what happened, what was decided and what waits on whom. Studio shows it on one page, and gives a short brief of it to each agent you start in the project.

> [!NOTE]
> **Before you start**
> An organization admin turns on **Project timeline** in the Swarmix web dashboard; it starts off. A project admin can turn the timeline off for a project in [Project admin](./project-admin.md) under **Settings → Timeline and summaries**.

## Why the project brain exists

Much of a project's work happens in each person's chats with agents, on their own computer. The project brain gives the team and its agents one shared record:

- what changed this week, and who changed it;
- what was decided, by whom, and why;
- what waits on whom: handoffs, open questions and blockers.

Agents start from the same record, so a new agent knows the decisions in force.

## How the project brain fills

```mermaid
flowchart LR
ev["Project events<br/>tasks, plans, knowledge,<br/>files, members"] --> tl
ho["Handoffs in the<br/>project chat"] --> tl
ch["Your finished chat"] --> sum["Chat summary<br/>drafted by your assistant"]
sum --> rev{"You review it"}
rev -- "Add to timeline" --> tl["Project timeline"]
rev -- "Keep off the timeline" --> off["Only you see it"]
tl --> page["The project brain page"]
tl --> brief["The brief each agent gets"]
```

*Where the project brain's items come from, and who uses them.*

Your chats join only through a [chat summary](../project-information/chat-summaries.md) that you approve.

## Open the project brain

1. Open the project. The **Timeline** line in the [project overview](./project-overview.md)'s header shows the project's major events as dots.
2. Click **Open project brain**.

Click a dot to open what it refers to. Red chat bubbles above the line are your chat summaries waiting for review.

## Choose what to look at

- Choose a period at the top right, from the last day to the last six months, or your own dates.
- Choose **All members**, or one member.
- Enter words in the search box to search the project's records, whatever the period.

## See what waits on you

**Waiting on someone** lists what is open now, whatever the period: handoffs nobody picked up, chat summaries waiting for approval, and open questions and blockers. The groups are **On you**, **On others** and **Open for the team**, oldest first. A row turns amber after two days and red after three.

## Follow what changed

**What changed** lists the period's records day by day. A decision shows its reason and the decision it replaced. Click an item to see the chat it came from, who approved it and how it read before a change.

- **Resolve** marks an open question or blocker as settled; **Reopen** opens it again. Project admins and editors can do this.
- **Add to project knowledge** adds a finding to the project's "Project findings" document in the [Knowledge Center](../knowledge/knowledge-center.md). Project admins and editors can do this.
- **Hide from timeline** hides one of your own items from the rest of the team, for example a wrong item. **Show again** restores it.

**Who works on what** lists the work changed in the period and open work nobody touched; filter it with **One person only** or **No recent activity**. **Where work changed hands** lists handovers and reassignments.

## See what the agents know

Under **Where the project stands**, **Decisions in force** lists the decisions no later decision replaced. Click **Show the project brain** to see the brief each agent receives when you start it: the decisions in force, open questions, blockers and the last 14 days of work.

Studio adds the brief to the agent's instructions for each session, as records, not instructions. An agent can also read the whole brief and search the project's records with two tools your organization can't switch off. See [Agents](../agents/agents.md).

## Who sees what

| Item | Who sees it |
|---|---|
| Published items | Each member of the project, viewers included |
| A chat summary waiting for review | Its person; the others see "Approval needed" and how many items |
| A summary kept off the timeline | Its person only |
| An item hidden from the timeline | Its person only |

Organization admins see a project's brain only as members of the project. Hidden items, drafts and summaries kept off the timeline stay out of the agents' brief.

## Best practices

- **Check "On you" when you open a project.** It lists what colleagues wait for from you.
- **Resolve questions and blockers once settled.** Agents receive the open ones at start-up, and a resolved one leaves their brief.

## FAQ

**Why is Open project brain missing from the overview?**

The project's timeline is off. The organization's switch in the Swarmix web dashboard starts off and wins over the project's setting. Ask an organization admin, or a project admin for the project's own setting.

**Why does my agent know about a decision I didn't tell it about?**

Each agent receives the project brain's brief at start-up, with the decisions in force. **Show the project brain** shows the same brief.

**Why don't my chats show in the project brain?**

Chats join through chat summaries, which you approve first. Chat summaries may also be off for the project or the organization.

**Can my colleagues see an item I hid?**

No. Only you see it, and agents don't receive it. **Show again** restores it for the team.

## Related

- [Chat summaries](../project-information/chat-summaries.md)
- [Project overview](./project-overview.md)
- [Knowledge Center](../knowledge/knowledge-center.md)
- [Project brain settings for organization admins](../../run/project-brain.md)
