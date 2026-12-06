# What the computer sends out

Every connection Studio and Hive open from a person's computer, what each carries, and what stays on the computer.

Read this page at [docs.swarmix.ai/en/security/what-the-computer-sends](https://docs.swarmix.ai/en/security/what-the-computer-sends).

From a person's computer, Swarmix connects to Swarmix Core, your organization's storage, the Hub, the AI providers your agents use, the external MCP servers your organization adds, and the npm registry when it installs an agent tool. Hive opens most of these connections, and each goes through the computer's proxy settings.

## Connections

| To | What goes | Opened by |
|---|---|---|
| **Swarmix Core** (`api.swarmix.ai`) | Sign-in, settings, projects, knowledge, tasks, plans, the project timeline, policies, agents' calls to Swarmix's tools, chat reports and approved summaries | Hive |
| **Swarmix Core's audit upload** | Audit events, masked | Hive |
| **Your organization's storage** | Encrypted chats, comments, project files and plugin data | Hive |
| **The Hub** | Add-in sessions, encrypted end to end | Hive, when your organization uses add-ins |
| **AI providers** | Agents' and assistants' model requests, with typed messages and tool results masked by [Data Shield](./data-shield.md) | Hive's local proxies |
| **External MCP servers** | Agents' tool calls, with real values; their answers are masked before the agent sees them | Hive |
| **Downloads** | App and plugin updates, Data Shield's model, from addresses Swarmix Core names | Hive |
| **npm registry** | Agent CLI packages, when one is installed or updated | Studio, with the computer's npm |
| **Telemetry** | See [Telemetry](#telemetry) | Studio |

Signing in to Microsoft 365 or Google for the Knowledge Assistant happens in the person's browser; the tokens stay on Swarmix's server.

## Through the computer's proxy

Hive uses the proxy the computer is set up with: the `HTTPS_PROXY`, `HTTP_PROXY`, `ALL_PROXY` and `NO_PROXY` variables, or the system settings on Windows and macOS. It reads them again at most once a minute. A proxy that needs a sign-in isn't supported. Connections on the computer itself stay direct. See [Network requirements](./network-requirements.md).

## Telemetry

When Swarmix's server turns telemetry on, Studio sends:

- traces of its own web requests, at a sampling rate the server sets;
- usage metrics: active agent sessions, the time to start a session and to answer a turn, connection latency and reconnects, MCP request time and errors.

Each comes with the person's account id, the organization id, the operating system and Studio's version, and a hash of the computer's name instead of the name. Message texts aren't part of it. Studio sends it to the address the server names.

Hive also records how people work with agents, at a capture level each person chooses, and keeps it on the computer. See [How Intelligence works](../work/intelligence/how-intelligence-works.md).

## What stays on the computer

- Chat transcripts, unless your organization uses Transcript Sync, which uploads them encrypted.
- A person's own chats searched by the [Knowledge Assistant](../work/knowledge/search-your-chats.md).
- The titles of chats that are summarized for the [project brain](./project-brain.md).
- Data Shield's vaults in clear: they sync only sealed.

## FAQ

**Does Studio listen for connections from other computers?**

No. Hive's ports are on 127.0.0.1 only. See [Hive on each computer](./hive.md).

**Does Studio send crash reports to a third party?**

No. Studio calls no third-party crash-reporting service.

**Do agents talk to AI providers directly?**

Agents send their model requests through Hive's local proxy for their AI provider, where Data Shield masks tool results first.

## Related

- [Network requirements](./network-requirements.md)
- [What each part sends and stores](./what-each-part-sends-and-stores.md)
- [Hive on each computer](./hive.md)
