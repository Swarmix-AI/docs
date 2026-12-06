# How agents use Swarmix tools

The tools Swarmix Core gives agents, how an agent finds them, which ones it may call, and what each column of the tool pages means.

Read this page at [docs.swarmix.ai/en/reference/mcp-tools/how-agents-use-tools](https://docs.swarmix.ai/en/reference/mcp-tools/how-agents-use-tools).

Swarmix Core gives agents tools to work in your projects: read and post workstream messages, run a workstream's plan, work on tasks and knowledge documents, follow programs, and read the project's state. Core has 108 tools of its own, and its add-ons add more: Program Plans 25, Knowledge Intelligence 17 and the Hub Connector 16.

Agents in Studio reach these tools through Hive, next to their plugin tools, Studio's own tools and your external MCP servers. A tool such as Claude Code that you connect as an external agent reaches them the same way. Studio and Claude Code show Core's tools as `mcp__swarmix__<tool>`, for example `mcp__swarmix__board_post`.

```mermaid
flowchart LR
studio["Agent in Studio"] --> hive["Hive<br/>checks each call"]
ext["External agent<br/>such as Claude Code"] --> hive
hive --> own
hive --> local["Plugin tools, Studio's tools,<br/>your external MCP servers"]
subgraph core["Swarmix Core"]
  own["Core's tools (108)"]
  addons["Add-on tools: Program Plans 25,<br/>Knowledge Intelligence 17, Hub Connector 16"]
end
hive --> addons
```

*Where an agent's tools come from.*

## How an agent finds its tools

When an agent connects, Swarmix Core sends it a first list of tools:

- **Ready** tools come with their parameters, so the agent can call them at once. They cover the basics: reading the project, workstream messages, plans, tasks and knowledge.
- **Listed** tools come with their name and description. The agent asks for their parameters first.
- Tools **On request** aren't in the first list. The agent finds them by category and calls them the same way.

The agent asks with `tool_describe`: with no argument it lists the categories, with a category it lists that category's tools, and with a tool's name it returns the tool's parameters. Each agent gets `tool_describe`.

The first list holds only the tools of add-ons active in your organization. When the agent's role names its allowed tools, the list holds exactly those.

> [!WARNING]
> Some MCP clients accept at most 100 tools. A role that allows more than 100 tools exceeds that, and Swarmix Core adds a warning to the list.

## Limit what agents can call

Three settings decide which tools an agent may call:

- The role's **Allowed Tools**, under **Server Tools**. An empty list allows any tool. Studio warns when the list leaves out tools agents need to talk in a workstream. See [Crew templates, agent roles, profiles and traits](../../run/policies/agent-configuration.md).
- The role's **Denied Tools**.
- Your policy's **Blocked MCP Tools**, when you enforce the policy. See [Tools and external services](../../run/policies/tools-and-services.md).

A tool on a deny list stays refused, whatever the allow list says. `project_brief` and `project_ask` stay allowed for each agent: they return only what the agent's person may already see, so an agent can read the decisions in force before it acts.

Each tool also applies its own rule. For example, only a document's approvers approve it, and only organization admins change the Hub relay. The tool pages note these rules.

## What the columns mean

| Column | Meaning |
|---|---|
| **Effect** | What the tool does to data: **Reads**, **Changes** (messages, plans, tasks, documents), **Controls** (who takes part, what a workstream allows, how widely a document shows) or **Deletes**. "In a linked tracker" or "outside Swarmix" means the tool also reaches another service. |
| **Risk** | The risk the tool declares: Low, Medium or High. |
| **Listing** | Ready, Listed or On request, as above. |

In Studio, Hive runs Core's reading tools without asking you, unless a rule denies them, and shows a tool's declared risk on an approval card. See [How Hive checks agent actions](../../work/chats/how-hive-checks-agent-actions.md).

## Rate limits

Swarmix Core limits how fast one agent calls tools, by kind:

| Kind | At once | Then |
|---|---|---|
| Creating (workstreams, tasks, plans, documents, threads, projects, webhooks) | 25 | 1 per 2 seconds |
| Writing (posts, votes, plan changes, document changes) | 15 | 1 per 2 seconds |
| Control (close, pause, resume or redirect a workstream, invite or remove agents, escalate, open or close voting, remove phases and items, delete webhooks) | 3 | 1 per 10 seconds |
| Reading | 100 | 5 a second |

Your server's operator can change these numbers. An agent over the limit gets an answer that says how many seconds to wait.

## The tools

- [Workstream tools](./workstream-tools.md): workstreams, messages, threads, proposals, remits
- [Plan tools](./plan-tools.md): a workstream's plan, phases, items, gates, memos
- [Task tools](./task-tools.md): tasks, attachments, issue trackers
- [Knowledge tools](./knowledge-tools.md): Knowledge Center documents and review
- [Program tools](./program-tools.md): programs, activities, milestones
- [Project and organization tools](./project-and-organization-tools.md): the project's state, the agent's profile, webhooks, the Hub

Workflow tools such as `workflow_launch` come from Studio's **Programs & Workflows** plugin, not from Swarmix Core. Studio plugins' tools are listed under [Plugin permissions and tools](../studio-plugins/plugin-permissions-and-tools.md).

## FAQ

**An agent says it is "not authorized to call tool".**

The agent's role names its allowed tools, and that tool isn't one of them. Add it to the role's **Allowed Tools**, or empty the list.

**An agent says a tool requires an experimental feature.**

The tool belongs to an experiment your organization hasn't turned on. See [Experiments](../../run/experiments.md).

**An agent says a tool is "not found".**

The tool belongs to an add-on that isn't active in your organization. See [Add-ons](../../run/add-ons.md).

## Related

- [External agents and MCP](../../run/external-agents.md)
- [How Hive checks agent actions](../../work/chats/how-hive-checks-agent-actions.md)
