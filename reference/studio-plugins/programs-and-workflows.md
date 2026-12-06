# Programs & Workflows tools

The tools the Programs & Workflows plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/programs-and-workflows](https://docs.swarmix.ai/en/reference/studio-plugins/programs-and-workflows).

The Programs & Workflows plugin gives agents 8 tools. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [Workflows](../../work/workflows/workflows.md). The tools marked "Only with **Enable Agent Tools** on" reach agents while that setting is on in the plugin's settings. It is on by default.

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool workflows <command> --name=value`, for example `swarmix-tool workflows workflow-import`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__workflows__<MCP name>`, for example `mcp__workflows__workflow_import`.

To block a tool for a role, add both of its names under the role's **Denied Tools**: `mcp__workflows__<command>` and `mcp__workflows__<MCP name>`, for example `mcp__workflows__workflow-import` and `mcp__workflows__workflow_import`.

To let agents only read with Programs & Workflows, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command | MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|---|
| `workflow-guide` | `workflow_guide` | Read the workflow guide. Only with **Enable Agent Tools** on. | Yes |  | None |
| `workflow-search` | `workflow_search` | Find workflow templates. Only with **Enable Agent Tools** on. | Yes |  | None |
| `workflow-import` | `workflow_import` | Load a workflow. Only with **Enable Agent Tools** on. | No |  | None |
| `workflow-launch` | `workflow_launch` | Start a workflow. Only with **Enable Agent Tools** on. | No |  | None |
| `workflow-status` | `workflow_status` | Check a workflow. Only with **Enable Agent Tools** on. | Yes |  | None |
| `workflow-decide` | `workflow_decide` | Answer a workflow decision. Only with **Enable Agent Tools** on. | No |  | None |
| `workflow-hydrate` | `workflow_hydrate` | Prepare a workflow template. Only with **Enable Agent Tools** on. | No |  | None |
| `workflow-complete` | `workflow_complete` | Finish a workflow step. Only with **Enable Agent Tools** on. | No |  | Low |

## Related

- [Workflows](../../work/workflows/workflows.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
