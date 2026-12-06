# How it fits together

Tell artifacts, knowledge documents, plans, memos, tasks and summaries apart, and see who sees each.

Read this page at [docs.swarmix.ai/en/work/project-information/how-it-fits-together](https://docs.swarmix.ai/en/work/project-information/how-it-fits-together).

A project holds information in several places. Some of it is yours alone. The rest belongs to the project's members and agents. This page lists each place and who sees its content.

## Yours alone

| What | What it holds |
|---|---|
| [Artifacts](./artifacts.md) | The files you give agents and the files agents and plugins make for you |
| [Comments](./comments.md) on chats and on your files | Your notes on passages of agent chats and of your files |
| [Chat summaries](./chat-summaries.md), before you approve them | What your assistant found in a finished chat |

## Shared with the project

| What | What it holds | Who adds to it |
|---|---|---|
| [Knowledge Center](../knowledge/knowledge-center.md) | Guides, decisions, findings and imported files, with their comments | Project admins and editors, agents |
| [Project plan and memos](./plan.md) | A workstream's phases, items and gates, and short notes on the plan | Agents; project admins and editors add memos |
| [Board](./board.md) | Tasks, each with an owner and an agent | Project admins and editors, agents, a linked issue tracker |
| [Project brain](../projects/project-brain.md) | What happened: the project's events and the summary items people approved | Studio, from what happens in the project |

Project viewers read the shared information but do not add to it.

```mermaid
flowchart LR
subgraph mine["Yours alone"]
  art["Artifacts"]
  com["Comments"]
  sum["Chat summary<br/>before you approve it"]
end
subgraph shared["Shared with the project"]
  kc["Knowledge Center"]
  plan["Project plan and memos"]
  board["Board"]
  brain["Project brain"]
end
art -->|"Add to the project's Knowledge Center (a copy)"| kc
sum -->|"Add to timeline"| brain
brain -->|"Add to project knowledge"| kc
board ---|sync| tracker["Issue tracker"]
```

*Where a project's information lives and how it moves.*

## How information moves

Information moves from private to shared only when you choose:

- **From your artifacts to the Knowledge Center:** click **Add to the project's Knowledge Center** on a file. The project gets a copy, and your artifact stays private.
- **From a chat to the project's record:** review the chat's summary and click **Add to timeline**. The items you kept appear in the Project brain.
- **From the Project brain to the Knowledge Center:** project admins and editors click **Add to project knowledge** on a finding. Studio adds it to the "Project findings" document.

## Where to put something

- **A file for your own work with an agent:** attach it to the chat. It becomes one of your artifacts.
- **A document the project should keep:** create or import it in the Knowledge Center.
- **A piece of work someone is accountable for:** create a task on the board and set its owner.
- **A point for the agents to keep in mind while they plan:** add a memo to the project plan.
- **A note for yourself on an agent's answer:** comment on the chat.

## FAQ

**What is the difference between an artifact and a knowledge document?**

An artifact is your own file from your work with agents. The project's members and agents read each knowledge document. To share an artifact, add a copy of it to the Knowledge Center.

**What is the difference between a task and a plan item?**

A task is on the project's board, with an owner who is accountable for it. A plan item is part of a workstream's project plan, which agents write and update.

**What is the difference between a memo and a comment?**

A memo is a shared note on a project plan, for the agents and the team. A comment on a chat is a private note for yourself. Each reader of a knowledge document sees its comments.
