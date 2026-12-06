# Tools and external services

Use a policy to block tools and plugins, narrow external MCP servers, apps, the Hub and connections, and route external agents through Swarmix.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/policies/tools-and-services](https://docs.swarmix.ai/en/run/policies/tools-and-services).

A policy decides which tools and services your members' agents and Studio can reach: Swarmix's own tools, your organization's external MCP servers, plugins, other apps on the computer, the Hub, connections, and external AI tools. Each is a category in the policy editor.

> [!NOTE]
> **Before you start**
> Policies apply only when the organization is **Managed**. Blocks refuse only under Enforcement **Enforced**, and **Audit** records them in the audit log. See [How policies work](./how-policies-work.md).

To change any of these, open a draft policy in **Settings → Organization → Policies**, then the tab and category named below.

## Block Swarmix tools for agents

**Agents → MCP Tools → Blocked MCP Tools** lists Swarmix tools that agents can't call. When an agent calls a blocked tool, Hive refuses the call and names the policy. See [How Hive checks agent actions](../../work/chats/how-hive-checks-agent-actions.md). Each Swarmix tool, with what it does and the risk it declares, is listed under [How agents use Swarmix tools](../../reference/mcp-tools/how-agents-use-tools.md).

## Control external MCP servers

Your organization registers external MCP servers in Studio or in the web dashboard (**MCP Gateway**). See [External agents and MCP](../external-agents.md). Under **Agents → External MCP Servers**:

- **External MCP Enabled** lets agents use those servers. It starts on.
- **Blocked External Servers** blocks servers by name.
- **Allowed External Servers** makes only the listed servers available.
- **Blocked External Tools** blocks single tools, written as `ext:<server>:<tool>`.

In the web dashboard's **MCP Gateway**, you can also limit a server to groups of people.

## Block plugins

**Security → Restrictions → Blocked Plugins** lists plugins that members can't install or load. Your organization's plugin policy in the web dashboard (**Add-on Marketplace**, **Allowlist Only**) decides which plugins members may install. Blocked Plugins narrows that list for the members a policy reaches.

## Limit the Swarmix servers members sign in to

**Security → Restrictions → Allowed Server Addresses** lists the Swarmix servers members can sign in to. Studio signs a member out of a server that is not on the list.

The same category holds **Block Data Export** (no exporting data to the computer), **Block Clipboard** (no copying content out of Studio) and **Hidden UI Sections** (navigation sections hidden from members).

## Control other apps on the computer

Some plugins read and operate other applications on the computer. Under **Security → Desktop Automation**:

- **Read Other Apps** and **Operate Other Apps** allow plugins to read or drive other apps. Both start on.
- **Synthesized Input**, **COM Automation (Windows)** and **Apple Events (macOS)** allow the ways plugins drive them.
- **Allowed COM ProgIDs** and **Allowed Mac Apps** limit which apps plugins drive. **Blocked Apple Events Commands** lists commands no plugin sends.

## Control the Hub and connections

- **Security → Hub Access → Hub Enabled** decides whether Hive connects to the Hub, which links Swarmix in other apps to a member's Hive. **Allowed Hub Endpoints** limits the Hub addresses. See [Add-ins and Hub](../add-ins-and-hub.md).
- **Security → Connectors → Allowed Connections** limits which of your organization's connections a member sees. With none checked, members see each connection.

## Route external agents through Swarmix

External agents are AI tools such as Claude Code, Codex or Cursor that run outside Studio. Your organization turns them on with **Enable External Agents** on the web dashboard's Organization page. See [External agents and MCP](../external-agents.md). Under **Agents → External Agents**, a policy narrows them for a group:

- **Block External Agents** refuses them.
- **Allowed Agent Types** allows only some of them.

Both apply in each enforcement mode, **None** included. The policy's **External Agents** switch doesn't decide whether Hive's gateway runs. The organization switch decides.

## When several policies set these

Block lists add up: a Swarmix tool or plugin blocked in any of a member's policies stays blocked. Allow lists narrow: a member gets only the Hub endpoints, connections and apps that each of their policies allows. The switches of the Hub and of desktop automation are off when any policy turns them off.

The **External MCP Servers** settings are agent settings: the highest-priority policy that sets any agent setting supplies all of them, its blocked servers and tools included. For **Block Data Export**, **Block Clipboard** and **Block External Agents**, a policy that sets the switch off wins over one that sets it on. See [Agent policy settings](./agent-settings.md) and [Security policy settings](./security-settings.md).

## Best practices

- **Try a block under Audit first.** The audit log shows which members' work it would stop.
- **Block a tool for the group that shouldn't use it.** Put the block in a policy that targets that group, and leave the base policy open.
- **Set Allowed Server Addresses on company computers.** Members then can't sign in to another Swarmix server from them.

## FAQ

**I blocked a tool, but agents still call it. Why?**

The organization's Enforcement is **None** or **Audit**. Under Audit, Hive records the call and lets it run. Switch to **Enforced** in the web dashboard.

**Why can't a member see a connection?**

A policy that reaches the member sets **Allowed Connections** without it. With several policies, the member sees only connections that each of them allows.

**Can I block a tool for one project only?**

Policies target members. To limit the tools of the agents in a project, give those agents an agent role that denies the tool. See [Crew templates, agent roles, profiles and traits](./agent-configuration.md).
