# Blender tools

The tools the Blender plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/blender](https://docs.swarmix.ai/en/reference/studio-plugins/blender).

The Blender plugin gives agents 29 tools, and Studio adds two for long jobs. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [Blender](../../work/plugins/blender.md).

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool blender <command> --name=value`, for example `swarmix-tool blender blender_run_script`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__blender__<MCP name>`, for example `mcp__blender__blender_run_script`.

To block a tool for a role, add `mcp__blender__<tool>` under the role's **Denied Tools**, for example `mcp__blender__blender_run_script`. Hive matches that name on both ways of calling.

To let agents only read with Blender, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command and MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|
| `blender_guide` | How to work in Blender. | Yes |  | Low |
| `blender_assets` | List Blender files. | Yes |  | Low |
| `blender_scene` | Describe the Blender scene. | Yes |  | Low |
| `blender_context` | Blender's context. | Yes |  | Low |
| `blender_api_search` | Search Blender's API. | Yes |  | Low |
| `blender_api_describe` | Describe a Blender API item. | Yes |  | Low |
| `blender_docs_search` | Search Blender's documentation. | Yes |  | Low |
| `blender_run_script` | Run a Blender script. | No | Yes | High |
| `blender_add_object` | Add an object to the Blender scene. | No |  | Low |
| `blender_edit_objects` | Edit objects in the Blender scene. | No |  | Low |
| `blender_delete_objects` | Delete objects from the Blender scene. | No | Yes | Medium |
| `blender_set_material` | Set a material in Blender. | No |  | Low |
| `blender_modifier` | Modifiers in Blender. | No | Yes | Medium |
| `blender_keyframes` | Keys and frame range in Blender. | No |  | Low |
| `blender_render` | Render the Blender scene. | No |  | Low |
| `blender_render_estimate` | How long a render takes. | Yes |  | Low |
| `blender_render_animation` | Render the Blender animation. | No |  | Low |
| `blender_viewport` | See the open Blender window. | No |  | Low |
| `blender_open` | Open a Blender file. | No |  | Low |
| `blender_save` | Save the Blender file. | No |  | Medium |
| `blender_open_in_user_window` | Open a Blender file in the user's window. | No | Yes | Medium |
| `blender_save_user_file` | Save the user's own Blender file. | No | Yes | High |
| `blender_export` | Export the Blender scene. | No |  | Low |
| `blender_print_check` | Check a model for 3D printing. | No |  | Low |
| `blender_print_fix` | Fix a model for 3D printing. | No |  | Low |
| `blender_export_for_web` | Export for a browser game. | No |  | Low |
| `blender_preview` | Live 3D preview for the user. | No |  | Low |
| `blender_web_starter` | Start a browser game project. | No |  | Low |
| `blender_import` | Import into the Blender scene. | No |  | Low |
| `tasks_get` | Check a task. | Yes |  | Low |
| `tasks_cancel` | Stop a task. | Yes |  | Low |

Studio adds `tasks_get` and `tasks_cancel` for long jobs such as renders. A tool that starts a long job answers at once, and the agent checks the job with `tasks_get` or stops it with `tasks_cancel`. **Read only** keeps both.

## Related

- [Blender](../../work/plugins/blender.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
