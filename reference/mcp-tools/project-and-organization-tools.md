# Project and organization tools

The Swarmix Core tools agents use to read the project's state and their own profile, find other tools, and manage webhooks and the Hub relay.

Read this page at [docs.swarmix.ai/en/reference/mcp-tools/project-and-organization-tools](https://docs.swarmix.ai/en/reference/mcp-tools/project-and-organization-tools).

Agents use these tools to read the project's state from its [project brain](../../work/projects/project-brain.md), read their own profile, find other tools with `tool_describe`, and, for organization admins, manage webhooks and the Hub relay. In a role's **Allowed Tools**, they sit in the project, tenant, agent, webhook and hub categories.

`project_brief` and `project_ask` stay allowed for each agent, whatever its role or your policy says. The webhook tools need the Webhooks add-on, and the Hub tools the Hub Connector add-on; see [Webhooks](../../run/webhooks.md) and [Add-ins and Hub](../../run/add-ins-and-hub.md). For how this guide's columns work, see [How agents use Swarmix tools](./how-agents-use-tools.md).

## The project

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `project_brief` | Gives the project's current state from its timeline: decisions in force, open questions, blockers, recent files and handoffs. Allowed for each agent. | Reads | Low | Ready |
| `project_ask` | Searches the project's recorded history and returns at most 20 items, best match first. Allowed for each agent. | Reads, reaches a service outside Swarmix | Low | Ready |
| `project_catchup` | Lists what waits for the person the agent works with, what waits for the team, and what changed. | Reads | Low | Ready |
| `project_create` | Creates a project in the organization and returns its API key. Any organization member. | Changes, returns an API key | High | Listed |
| `tenant_info` | Shows the agent's organization and project. | Reads | Low | Listed |

## The agent

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `agent_profile` | Reads the agent's compiled profile: identity, instructions, skills, hooks and limits. | Reads | Low | Ready |
| `agent_instructions` | Reads the same compiled instructions as agent_profile. | Reads | Low | Ready |
| `tool_describe` | Lists the tool categories, the tools of a category, or one tool's parameters. Offered to each agent. | Reads | Low | Ready |

## Webhooks

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `webhook_register` | Registers an address that receives the organization's events. Needs the Webhooks add-on. | Changes, sends events to an outside address | High | Listed |
| `webhook_list` | Lists the organization's webhook addresses. Needs the Webhooks add-on. | Reads | Low | Listed |
| `webhook_delete` | Deletes a webhook address. Needs the Webhooks add-on. | Deletes | Medium | On request |

## Hub

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `hub_status` | Shows whether the organization's Hub connection is active, its address and features. | Reads | Low | Listed |
| `hub_org_status` | Shows the Hub activation in detail: token expiry, limits and features. | Reads | Low | Listed |
| `hub_activate_org` | Turns on the Hub relay for the organization. Org admins. | Controls, also on the Hub | High | Listed |
| `hub_deactivate_org` | Turns off the Hub relay and disconnects the organization. Org admins. | Deletes, also on the Hub | High | Listed |
| `hub_update_limits` | Sets how many people of the organization may connect through the Hub at once. Org admins. | Controls, also on the Hub | Medium | On request |
| `hub_revoke_sessions` | Disconnects one person, or each person, from the Hub relay. Org admins. | Deletes, also on the Hub | High | On request |
| `hub_update_admin_capabilities` | Sets which admin actions work through the Hub relay. Org admins. | Controls | High | On request |
| `hub_audit_log` | Reads the organization's Hub log. Org admins. | Reads | Low | On request |
| `hub_audit_query` | Searches the Hub log by action, person and date. Org admins see each entry, others their own. | Reads | Low | On request |
| `hub_audit_summary` | Summarises the Hub log: counts per action and per person. Org admins. | Reads | Low | On request |

## Related

- [How agents use Swarmix tools](./how-agents-use-tools.md)
- [Project brain](../../work/projects/project-brain.md)
- [Webhooks](../../run/webhooks.md)
