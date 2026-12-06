# External agents and MCP

Register outside MCP servers and rate their tools for your agents, and let developers connect tools such as Claude Code to project agents through Swarmix.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/external-agents](https://docs.swarmix.ai/en/run/external-agents).

Your agents can use tools from outside MCP servers, such as a vendor's service or your own. Developers can also connect AI tools that run outside Studio, such as Claude Code, Codex CLI or Cursor, so they work as one of a project's agents. In both cases, Swarmix applies your policies and records what happens.

> [!NOTE]
> **Before you start**
> You need the organization admin role, the Swarmix Studio desktop app and access to the web dashboard.

## Register an external MCP server

1. In Studio, open **Settings → External MCP → Servers** and click **New Server**.
2. Under **Identity**, enter a **Name** and a **Slug** of lowercase letters, numbers and hyphens.
3. Under **Connection**, enter the **Server URL** and choose the **Transport**.
4. Under **Authentication**, choose the **Auth type**: **OAuth 2.0**, **API Key**, **Bearer (static)** or **Custom Headers**. With OAuth 2.0, members sign in with their own accounts.
5. Click **Create Server**.

**Limits & Metadata** sets the server's rate limits: a burst of 60 and a sustained rate of 30 unless you change them.

To make a server available to some groups only, open it in the web dashboard's **MCP Gateway** and choose **Only people in these groups** under **Who can use it**. Studio's form doesn't offer this setting yet.

## Review the server's tools

Swarmix doesn't trust a server to rate its own tools. You set each tool's risk.

1. Open the server and click **Discover tools**.
2. For each tool, choose a risk: **Low**, **Medium**, **High** or **Critical**.
3. Under **Tool filtering**, list tools in **Allowed tools** or **Denied tools** if agents should see only some of them.

A tool without a risk shows "Needs a risk set by an org admin", and no agent role can use it. Hive uses the risk to decide when a member confirms a call. See [How Hive checks agent actions](../work/chats/how-hive-checks-agent-actions.md).

When a server changes a tool, the tool shows a warning icon and counts as critical. Members confirm each call until you review the tool and save its risk again. **Change history** lists what changed.

## Turn the server on

1. On the server's page, use **Test** to check your sign-in, read its tools and call one tool.
2. Click **Activate**. Only active servers serve agents.
3. In an agent role, turn on the server's tools. See [Crew templates, agent roles, profiles and traits](./policies/agent-configuration.md).

**Disable** stops agents from using the server and keeps its settings. **Delete** removes it for good.

Members connect their accounts to servers that need one under **Settings → External MCP → My Tokens**.

## Let developers connect external agents

1. In the web dashboard, open **Organization**.
2. Under **External Agents**, turn on **Enable External Agents**.

Each developer then sets up their own computer in Studio:

1. Under **Settings → External Agents → Environment Routing**, they click **Override All** and restart the tool. The tool then sends its AI traffic through Hive.
2. Under **Agents & Sessions**, the tool shows in **Pending Agents**. They click **Bind**.
3. They choose the project, the agent (or create one), and the workstream, then click **Bind**.

The tool then works as that project agent, with the project's Knowledge Center, tasks and workstreams. Its commands show under **Recent Commands**, where dangerous ones show **Flagged**.

```mermaid
flowchart LR
t["Claude Code, Codex CLI, Cursor…"] --> h["Hive on the developer's computer"]
h --> a["AI provider"]
h --> s["Swarmix Core: the project agent, policy, records"]
```

*An external tool reaches the AI provider through Hive, which adds the project agent's profile and applies your policy.*

## Limit external agents with a policy

Under **Agents → External Agents** in a policy:

- **Block External Agents** refuses external agents for the group.
- **Allowed Agent Types** allows only the tools you list.

Both apply in each enforcement mode. The developer's session then shows "Blocked by your organization" or "Not allowed by your organization". See [Tools and external services](./policies/tools-and-services.md).

Project admins see the project's links under **External links** and can revoke them. See [Manage external links](../work/projects/project-admin.md).

## Best practices

- **Review tools before you activate a server.** Agents can't use a tool without a risk.
- **Give write tools a high risk**, so members confirm each call.
- **Use Allowed Agent Types** to allow only the tools your company approved.

## FAQ

**Studio says "Gateway inactive".**

Your organization hasn't turned on **Enable External Agents** on the web dashboard's Organization page.

**I can't remove a tool's risk.**

An agent role has the tool turned on. Studio names the roles. Turn the tool off there first.

## Related

- [Tools and external services](./policies/tools-and-services.md)
- [Project admin](../work/projects/project-admin.md)
