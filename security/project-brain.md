# Project brain and chat summaries

What the project brain keeps, where chat content goes when a chat is summarized, who can read it, and the controls your organization has.

Read this page at [docs.swarmix.ai/en/security/project-brain](https://docs.swarmix.ai/en/security/project-brain).

The project brain turns a project's events and its members' approved chat summaries into a shared record that people and agents read. This page says what it keeps, what leaves a member's computer, who can read it and what your organization controls. For the settings, see [Project brain](../run/project-brain.md) in Run Swarmix.

```mermaid
flowchart LR
subgraph pc["Member's computer"]
  tr["Chat transcript<br/>sealed with the member's key"] --> dg["Digest<br/>masked by Data Shield"]
  ck["Studio checks<br/>the answer"]
  rv["Review: the member<br/>approves or keeps off"]
end
dg -- "masked digest" --> ai["Assistant's AI provider"]
ai -- "answer, masked" --> ck
ck -- "draft, masked" --> core["Swarmix Core"]
core -- "draft" --> rv
rv -- "approved items,<br/>real values" --> core
core -- "brief in the<br/>system prompt" --> ag["Agents started<br/>in the project"]
```

*Where chat content goes when a chat is summarized.*

## What stays on the member's computer

- **The chat transcript.** Hive keeps it in its vault, sealed with the member's key. Swarmix Core doesn't receive it.
- **The chat's title.** Studio shows it in the review and keeps it on the computer.
- **The digest** that Studio builds for the summary: the chat's messages without tool output, plus the facts Studio records, such as files written and handoffs. Data Shield masks it with the chat's own vault before anything leaves Studio.
- **A small file of pending reports** in the member's Swarmix folder, so a summary resumes after a restart.

## What goes to the assistant's AI provider

The masked digest goes to the AI provider of the member's assistant, through Hive, in one assistant session. The organization's chat limits and policies apply, and the audit trail records the session as a chat summary.

The assistant's AI provider can differ from the agent's. Your organization can set the assistant's provider and model in a policy and lock it.

## What Swarmix Core stores

| Data | Form |
|---|---|
| Reports about each project chat: the project, the chat's kind and id, start and end times, the device's name, the agent's AI provider and model, a crew's name and size | No title, no text |
| Draft summaries | Masked values |
| Approved items and the chat's paragraph | Real values, resolved on the member's computer when they approve |
| Reviews | The two ratings, an optional comment, and the reason for keeping a summary off the timeline |
| Project events: tasks, plans, proposals, knowledge, files, members, project status, handoffs | The event and a label; the record stays where it is |

Each table is isolated by organization in the database. The project timeline is a separate record from the audit trail.

## Who can read it

| What | Who reads it |
|---|---|
| Published items | The project's members, viewers included |
| A draft summary | Its member; others see that it waits, with how many items and of which kinds |
| A summary kept off the timeline | Its member |
| An item its member hid from the timeline | Its member, and the receiver of a hidden handoff |
| Items in projects you aren't in | Nobody outside the project; organization admins read a project only as its members |

## What agents receive

Each agent started in the project receives a brief built from the published items: decisions in force, open questions, blockers and recent work. It goes into the agent's instructions and reaches the agent's AI provider with them. Approved items carry their real values, so the brief does too, and Data Shield doesn't mask the agent's instructions: the AI provider reads the brief as written. Drafts, summaries kept off the timeline and hidden items stay out of it.

## What your organization controls

- **Whether it runs.** The project timeline and chat summaries start off; an organization admin turns them on. A project admin can turn them off for a project.
- **Who gets summaries.** A locked policy value turns summaries on or off for chosen members, whatever the project sets.
- **Where chat content goes.** A locked policy sets the assistant's AI provider and model.
- **How much.** A daily limit of summaries per member, from 1 to 500.

Members control their own content. Their chats add items to the timeline only after they approve them. They can leave out any item, keep a whole summary off the timeline, and hide their own items later.

## Deletion

- Deleting a chat deletes its draft summary. Items already approved stay on the timeline.
- An item a member hides stays in the record, marked, and visible to that member.
- Turning the timeline off stops new events. Items already recorded stay readable.

## FAQ

**Does Swarmix store our members' chats?**

No. The transcript stays on the member's computer. Swarmix Core stores the items a member approves, with the words they quote, and masked drafts until then.

**Can an organization admin read a member's draft summary?**

No. A draft is visible to its member only. An organization admin sees a project's brain only as a member of that project.

**Which AI provider reads our chats?**

The provider of each member's assistant reads a masked digest of the chat. Set and lock the assistant in a policy to choose it for your organization.

## Related

- [Project brain](../run/project-brain.md)
- [Chat summaries](../work/project-information/chat-summaries.md)
- [Data Shield](../work/settings/data-shield.md)
