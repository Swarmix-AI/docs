# Agent policy settings

Each setting in a policy's Agents group: agents in projects, AI providers and models, Swarmix and external tools, external agents and crew templates.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/policies/agent-settings](https://docs.swarmix.ai/en/run/policies/agent-settings).

The **Agents** group of a policy sets what members can change about their agents, which AI providers and models they use, and which tools and external agents reach them. Open a draft policy in **Settings → Organization → Policies**, then its **Agents** tab: the headings below are its categories. The second line of each setting is its id. For how policies reach members and how strictly they apply, see [How policies work](./how-policies-work.md).

Studio stores the agent settings together: AI Providers, Agent Slots, External MCP Servers and Crew templates on this tab, and the Transform Pipeline on the **Security** tab. When several policies reach a member, the highest-priority policy that sets any of them supplies all of them. A lower-priority policy's agent settings then don't apply, its blocked external servers included.

A setting that no policy sets keeps the value in **No policy sets it**. **Several policies** says which value wins when more than one policy that reaches a member sets the setting. "Highest priority" means the value of the policy with the highest priority. "Whole section" means that the highest-priority policy that sets any setting of the section supplies all of the section's settings.

## AI Providers

Hive refuses an AI provider or model outside these lists under **Enforced**.

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Allowed AI providers**<br />`agents.vendors` | The AI providers members can use. See [AI provider and model rules in policies](../ai-providers/provider-rules-in-policies.md). | No limit | Highest priority, all agent settings |
| **AI provider Model Restrictions**<br />`agents.vendor_models` | For each AI provider you list, the models members can use. An AI provider you don't list keeps each of its models. | No limit | Highest priority, all agent settings |
| **Default AI provider**<br />`agents.session.default_vendor` | The AI provider new chats start with. | Your organization's Default AI Provider | Highest priority, all agent settings |
| **Default Model**<br />`agents.session.default_model` | The model new chats start with. | Your organization's default model | Highest priority, all agent settings |
| **Permission Mode**<br />`agents.session.permission_mode` | How agents' tool calls are approved: **Auto-approve**, **Confirm each call** or **Deny all**. | The member's choice | Highest priority, all agent settings |
| **AI provider Configuration**<br />`agents.vendor_config` | Settings for each AI provider: tool versions, paths and environment variables. | None | Highest priority, all agent settings |

## Agent Slots

Studio and Hive apply these rules under **Enforced**. See [Crew templates, agent roles, profiles and traits](./agent-configuration.md).

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Allow Manual Slot Creation**<br />`agents.slots.allow_create` | Members can add single agents to a project. Off: they apply a crew template instead. | On | Highest priority, all agent settings |
| **Allow AI provider/Model Override**<br />`agents.slots.allow_override_vendor` | Members can change an agent's AI provider and model, over the choice of its crew template or role. | On | Highest priority, all agent settings |
| **Allow Permission Mode Override**<br />`agents.slots.allow_override_permissions` | Members can change an agent's permission mode. | On | Highest priority, all agent settings |
| **Allow Tool Override**<br />`agents.slots.allow_override_tools` | Members can choose which MCP tools an agent has. | On | Highest priority, all agent settings |
| **Allow Working Directory Override**<br />`agents.slots.allow_override_cwd` | Members can change an agent's working folder. | On | Highest priority, all agent settings |

## MCP Tools

Hive refuses a blocked tool under **Enforced**, and records it under **Audit**. The lists of all policies that reach a member add up.

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Blocked MCP Tools**<br />`restrictions.agents.mcp.blocked_tools` | Swarmix tools that agents can't call. See [How agents use Swarmix tools](../../reference/mcp-tools/how-agents-use-tools.md). | None | Lists add up |

## External MCP Servers

See [Tools and external services](./tools-and-services.md).

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **External MCP Enabled**<br />`agents.ext_mcp.enabled` | Agents can use the external MCP servers your organization registers. | On | Highest priority, all agent settings |
| **Blocked External Servers**<br />`agents.ext_mcp.blocked_servers` | External servers that no agent can use, by slug. | None | Highest priority, all agent settings |
| **Allowed External Servers**<br />`agents.ext_mcp.allowed_servers` | Only these external servers are available, by slug. Empty: all of them. | No limit | Highest priority, all agent settings |
| **Blocked External Tools**<br />`agents.ext_mcp.blocked_tools` | Single external tools that no agent can use, written `ext:<server>:<tool>`. | None | Highest priority, all agent settings |

## External Agents

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **External Agents**<br />`features.ext_agents` | Whether Studio shows the **External Agents** panel, where developers connect tools such as Claude Code, Codex or Cursor. Hive's gateway for them runs on your organization's switch, **Enable External Agents** in the web dashboard. See [External agents and MCP](../external-agents.md). | Shown while the organization's switch is on | Off or hidden in any policy wins |
| **Block External Agents**<br />`restrictions.block_ext_agents` | Refuses each external agent, in each enforcement mode. | Off | Off in any policy wins |
| **Allowed Agent Types**<br />`settings.ext_agents.allowed_types` | Only these kinds of external agent can connect, such as `claude_code` or `codex_cli`. Applies in each enforcement mode. | No limit | Highest priority |

## Crew templates

Studio and Swarmix Core apply these rules under **Enforced**. See [Crew templates, agent roles, profiles and traits](./agent-configuration.md).

| Setting | What it does | No policy sets it | Several policies |
|---|---|---|---|
| **Browse Roles, Profiles, Traits**<br />`agents.kits.browse` | Members can browse the catalog of roles, profiles and traits. You can lock it. | On | Highest priority, all agent settings |
| **Allow Creation**<br />`agents.kits.allow_create` | Members can create crew templates, roles, profiles and traits. The setting doesn't limit organization admins. You can lock it. | Off | Highest priority, all agent settings |
| **Allow Modification**<br />`agents.kits.allow_modify` | Members can change and delete crew templates, roles, profiles and traits. The setting doesn't limit organization admins. You can lock it. | Off | Highest priority, all agent settings |
| **Disabled crew templates**<br />`agents.disabled_kits` | Crew templates that nobody in your organization can use. | None | Highest priority, all agent settings |

## Related

- [How policies work](./how-policies-work.md)
- [General policy settings](./general-settings.md)
- [Chat and session policy settings](./chat-and-session-settings.md)
- [Security policy settings](./security-settings.md)
