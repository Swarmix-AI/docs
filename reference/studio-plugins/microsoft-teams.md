# Microsoft Teams plugin tools

The tools the Microsoft Teams plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/microsoft-teams](https://docs.swarmix.ai/en/reference/studio-plugins/microsoft-teams).

The Microsoft Teams plugin gives agents 12 tools. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [Microsoft Teams](../../work/add-ins/teams.md).

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool microsoft-teams <command> --name=value`, for example `swarmix-tool microsoft-teams post_message`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__microsoft-teams__<MCP name>`, for example `mcp__microsoft-teams__post_message`.

To block a tool for a role, add `mcp__microsoft-teams__<tool>` under the role's **Denied Tools**, for example `mcp__microsoft-teams__post_message`. Hive matches that name on both ways of calling.

To let agents only read with Microsoft Teams, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command and MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|
| `list_teams` | List teams. | Yes |  | Low |
| `list_channels` | List channels. | Yes |  | Low |
| `list_chats` | List chats. | Yes |  | Low |
| `read_channel` | Read a channel. | Yes |  | Low |
| `read_thread` | Read a thread. | Yes |  | Low |
| `read_chat` | Read a chat. | Yes |  | Low |
| `post_message` | Post a message. | No |  | Medium |
| `reply_in_thread` | Reply in a thread. | No |  | Medium |
| `search_messages` | Search messages. | Yes |  | Low |
| `graph_search` | Find Graph operations. | Yes |  | Low |
| `graph_describe` | Describe a Graph operation. | Yes |  | Low |
| `graph_get` | Read from Graph. | Yes |  | Low |

## Related

- [Microsoft Teams](../../work/add-ins/teams.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
