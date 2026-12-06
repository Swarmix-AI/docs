# What Swarmix records

See which records Swarmix keeps about work with agents and about your organization, where each lives, who can read it and how long it stays.

Who can do this: **Org admin**, **Audit access**

Read this page at [docs.swarmix.ai/en/compliance/what-swarmix-records](https://docs.swarmix.ai/en/compliance/what-swarmix-records).

Swarmix keeps several records, each for its own purpose. They differ in where they live, who reads them and how long they stay. This page lists them so you can answer questions from a works council, a data protection officer or an auditor.

```mermaid
flowchart LR
st["Studio<br/>records the session"] --> hv["Hive on the computer<br/>masks and chains"]
hv -- "upload, in order" --> core["Swarmix Core<br/>audit database"]
core --> aa["Agent Audit<br/>in the web dashboard"]
core -. "after the retention period" .-> del["Deleted"]
```

*How an agent session becomes an audit record.*

## The records

| Record | What it holds | Where it lives | Who reads it | How long |
|---|---|---|---|---|
| **Agent audit trail** | Each agent session: the configuration it started with, each tool call with its masked input, the decision and who made it, the result's status and size, and the policies that applied | On the computer until uploaded, then Swarmix Core's audit database | Org admins and members with **Audit access**, in **Agent Audit** | 90 days by default; your organization can set up to 3,650 days |
| **Audit log** | Admin and account actions: members invited and removed, role and grant changes, policy changes, SCIM and SSO changes, sign-ins, exports, audit retention purges | Swarmix Core | Org admins and members with **Audit access**, through Swarmix Core's API | Kept with the organization's data |
| **Synced transcripts** | Full chat transcripts a person syncs with Transcript Sync | Swarmix Core, encrypted with the person's key and an escrow key your organization holds | The person; org admins through escrow, with a stated reason | The period Swarmix sets for your organization |
| **Chats on the computer** | Each chat | Hive on the person's computer, sealed with the person's key | The person | Until the person deletes them |
| **Project brain** | Project events and the chat summary items people approve | Swarmix Core | Project members, by project role | As long as the project |
| **Intelligence** | How the person works with agents | The person's computer | The person; organization admins see figures summed up | See [How Intelligence works](../work/intelligence/how-intelligence-works.md) |
| **Telemetry** | Studio's request traces and usage metrics | Swarmix | Swarmix | See [What the computer sends out](../security/what-the-computer-sends.md) |

The web dashboard and Studio have no page for the audit log. Org admins and **Audit access** holders read it through Swarmix Core's API when your organization has the **Advanced Analytics** plugin.

## The agent audit trail

The agent audit trail is the record built as evidence. It records each agent session, whatever the person's Intelligence level, and a person can't turn it off.

- **Masked before it leaves the computer.** Hive masks sensitive values in tool inputs, errors and answers with Data Shield before it records the event.
- **No tool results.** The trail records a result's status, size and duration, and a masked error. It doesn't record the result's content.
- **The person's own data stays out.** For a call that reads the person's own data on their computer, such as a search of their own chats, the trail records only the status and the duration.
- **Answers are optional.** The trail records a person's typed answers to an agent's questions only when your organization turns on **Record free-text answers**.
- **Protected against changes.** Each event carries the hash of the one before, and Swarmix Core's audit database refuses changes and deletions outside the retention period.

How to read and check it: [Audit trail](./audit-trail.md).

## What your organization can see of a person's work

| Record | What org admins and Audit access holders see |
|---|---|
| Agent audit trail | Tool calls, masked inputs, decisions and configuration |
| Chats | No chat text, unless the person syncs transcripts and an org admin opens them through escrow with a reason |
| Intelligence | Figures summed up by team, office or organization |

## FAQ

**Can a member turn off the audit trail?**

No. Studio says "Agent sessions are always recorded for auditing; this cannot be turned off." Your organization's settings decide what the trail adds, such as typed answers. See [Risk & Audit](./risk-and-audit.md).

**Is the audit trail the same as Intelligence?**

No. The audit trail goes to your organization for auditing. Intelligence stays on the person's computer, and the organization views show figures summed up.

**Can we read what a person wrote to an agent?**

The audit trail holds the masked input of each tool call, not the chat. A person's chats stay on their computer unless they sync transcripts.

## Related

- [Audit trail](./audit-trail.md)
- [Data ownership when a contract ends](./data-ownership.md)
- [What each part sends and stores](../security/what-each-part-sends-and-stores.md)
