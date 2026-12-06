# Unreal Engine tools

The tools the Unreal Engine plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/unreal-engine](https://docs.swarmix.ai/en/reference/studio-plugins/unreal-engine).

The Unreal Engine plugin gives agents 22 tools, and Studio adds two for long jobs. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [Unreal Engine](../../work/plugins/unreal-engine.md).

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool unreal <command> --name=value`, for example `swarmix-tool unreal unreal_project`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__unreal__<MCP name>`, for example `mcp__unreal__unreal_project`.

To block a tool for a role, add `mcp__unreal__<tool>` under the role's **Denied Tools**, for example `mcp__unreal__unreal_project`. Hive matches that name on both ways of calling.

To let agents only read with Unreal Engine, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command and MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|
| `unreal_guide` | Unreal Engine guide. | Yes |  | Low |
| `unreal_context` | Unreal Engine context. | Yes |  | Low |
| `unreal_api_search` | Search Unreal's Python API. | Yes |  | Low |
| `unreal_api_describe` | Describe part of Unreal's Python API. | Yes |  | Low |
| `unreal_docs_search` | Search Epic's Python API reference. | Yes |  | Low |
| `unreal_assets` | List Unreal Engine files. | Yes |  | Low |
| `unreal_project` | Unreal Engine project. | No |  | Medium |
| `unreal_level` | Describe the Unreal level. | Yes |  | Low |
| `unreal_sequence` | Read an Unreal sequence. | Yes |  | Low |
| `unreal_place` | Place in the Unreal level. | No |  | Low |
| `unreal_edit_actors` | Change actors in the Unreal level. | No | Yes | Medium |
| `unreal_material` | Give Unreal actors a colour or a picture. | No |  | Low |
| `unreal_edit_sequence` | Make or change an Unreal sequence. | No | Yes | Medium |
| `unreal_motion_design` | Motion Design in Unreal. | No |  | Low |
| `unreal_run_script` | Run Python in Unreal. | No | Yes | High |
| `unreal_import` | Import into Unreal. | No |  | Low |
| `unreal_preview` | Look at the Unreal level. | No |  | Low |
| `unreal_render` | Render an Unreal frame. | No |  | Low |
| `unreal_render_estimate` | Time an Unreal render. | Yes |  | Low |
| `unreal_render_movie` | Render an Unreal sequence to a movie. | No |  | Low |
| `unreal_package` | Package an Unreal project as a program. | No |  | Medium |
| `unreal_save_user_work` | Save the user's work in Unreal. | No | Yes | High |
| `tasks_get` | Check a task. | Yes |  | Low |
| `tasks_cancel` | Stop a task. | Yes |  | Low |

Studio adds `tasks_get` and `tasks_cancel` for long jobs such as renders. A tool that starts a long job answers at once, and the agent checks the job with `tasks_get` or stops it with `tasks_cancel`. **Read only** keeps both.

## Related

- [Unreal Engine](../../work/plugins/unreal-engine.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
