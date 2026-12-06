# What each part sends and stores

For each part of Swarmix, what it keeps, where, and what it sends to the other parts and to outside services.

Read this page at [docs.swarmix.ai/en/security/what-each-part-sends-and-stores](https://docs.swarmix.ai/en/security/what-each-part-sends-and-stores).

Swarmix has five parts that hold or carry data: Studio and Hive on each computer, Swarmix Core, your organization's storage, the Hub, and, for Web Studio, a pod per person. This page lists what each keeps and sends. The pages linked from each row go into detail.

```mermaid
flowchart LR
subgraph pc["Each computer"]
  st["Studio"] <--> hv["Hive"]
end
hv -->|"projects, settings,<br/>audit events"| core["Swarmix Core"]
hv -->|"sealed objects"| sto[("Your organization's storage")]
hv <-->|"encrypted sessions"| hub["Hub"] <--> ad["Add-ins"]
hv -->|"masked requests"| ai["AI providers"]
core --> svc["Embedding model, email,<br/>Microsoft 365, Google Drive"]
```

*The parts and what moves between them.*

## Studio and Hive, on each computer

| Keeps | Sends |
|---|---|
| Chat transcripts and Data Shield vaults, sealed with the person's key; artifacts in the projects folder; settings; the audit outbox until uploaded | To Swarmix Core: projects, settings, tool calls, audit events (masked). To the storage: sealed objects. To AI providers: model requests, with typed messages and tool results masked. To the Hub: encrypted add-in sessions. |

See [Hive on each computer](./hive.md) and [What the computer sends out](./what-the-computer-sends.md).

## Swarmix Core

| Keeps | Sends |
|---|---|
| Your organization's shared work and settings: members, projects, agents, conversations, plans, tasks, knowledge, policies, the project timeline. The agent audit trail, in its own database. People's keys, wrapped by Google Cloud KMS. | To each signed-in Hive: what the person may see, and their keys. To an embedding model it runs itself, for search. To Microsoft 365 and Google Drive, live, with each person's sign-in, for the [Knowledge Assistant](../work/knowledge/what-the-assistant-searches.md). Email through Resend. Its own operational telemetry to Grafana Cloud. |

- Each organization's data is separated in the database by row-level security.
- The audit trail is append-only: each event carries the hash of the one before, and the tables refuse changes. It is kept 90 days by default; your organization can keep it up to 3,650 days.
- Swarmix Core calls no AI model except the embedding model for search.
- Secrets in its database, such as your organization's AI provider keys, are encrypted with AES-256.

## Your organization's storage

| Keeps | Sends |
|---|---|
| Encrypted chats, Data Shield vaults, comments, project files and plugin data, in each person's own folder; knowledge files and task attachments | To the person's devices, on request with short-lived credentials or signed links |

The storage provider sees ids and sizes, not names or contents. See [Encryption and keys](./encryption-and-keys.md).

## The Hub

| Keeps | Sends |
|---|---|
| Short-lived session and pairing state | Add-in sessions between the add-in and the person's Hive, encrypted end to end |

The Hub can't read the sessions it relays. See [How the add-ins work](../work/add-ins/how-add-ins-work.md).

## Web Studio pods

| Keeps | Sends |
|---|---|
| A disk per person, with their Studio and Hive data, sealed with keys the disk alone can't open | The same as Studio and Hive on a computer |

See [Security and isolation](../run/web-studio-and-pods/security-and-isolation.md).

## AI providers

The AI providers your organization and members choose receive the agents' and assistants' model requests: the instructions as written, the conversation with typed messages and tool results masked by [Data Shield](./data-shield.md). What a provider keeps follows your agreement with it.

## Feature pages with their own data flows

- [Project brain and chat summaries](./project-brain.md)
- [Search your own chats](../work/knowledge/search-your-chats.md)
- [Transcript Sync](../work/settings/transcript-sync.md)

## Related

- [Encryption and keys](./encryption-and-keys.md)
- [Answers for security reviews](./security-review-answers.md)
