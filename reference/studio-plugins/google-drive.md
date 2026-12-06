# Google Drive tools

The tools the Google Drive plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/google-drive](https://docs.swarmix.ai/en/reference/studio-plugins/google-drive).

The Google Drive plugin gives agents 5 tools. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [Google Drive and Microsoft 365 Files](../../work/plugins/cloud-drives.md).

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool google-drive <command> --name=value`, for example `swarmix-tool google-drive gdrive_read`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__google-drive__<MCP name>`, for example `mcp__google-drive__gdrive_read`.

To block a tool for a role, add `mcp__google-drive__<tool>` under the role's **Denied Tools**, for example `mcp__google-drive__gdrive_read`. Hive matches that name on both ways of calling.

To let agents only read with Google Drive, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command and MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|
| `gdrive_roots` | List drives. | Yes |  | None |
| `gdrive_list` | List a folder. | Yes |  | None |
| `gdrive_stat` | Read file details. | Yes |  | None |
| `gdrive_search` | Search files. | Yes |  | None |
| `gdrive_read` | Read a file. | No |  | None |

## Related

- [Google Drive and Microsoft 365 Files](../../work/plugins/cloud-drives.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
