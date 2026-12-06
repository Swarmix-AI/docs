# DaVinci Resolve tools

The tools the DaVinci Resolve plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/davinci-resolve](https://docs.swarmix.ai/en/reference/studio-plugins/davinci-resolve).

The DaVinci Resolve plugin gives agents 41 tools, and Studio adds two for long jobs. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [DaVinci Resolve](../../work/plugins/davinci-resolve.md).

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool davinci-resolve <command> --name=value`, for example `swarmix-tool davinci-resolve resolve_frame`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__davinci-resolve__<MCP name>`, for example `mcp__davinci-resolve__resolve_frame`.

To block a tool for a role, add `mcp__davinci-resolve__<tool>` under the role's **Denied Tools**, for example `mcp__davinci-resolve__resolve_frame`. Hive matches that name on both ways of calling.

To let agents only read with DaVinci Resolve, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command and MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|
| `resolve_guide` | How to work in DaVinci Resolve. | Yes |  | Low |
| `resolve_assets` | List DaVinci Resolve files. | Yes |  | Low |
| `resolve_context` | DaVinci Resolve context. | Yes |  | Low |
| `resolve_api_search` | Search DaVinci Resolve's scripting API. | Yes |  | Low |
| `resolve_api_describe` | Describe a DaVinci Resolve call or tool. | Yes |  | Low |
| `resolve_docs_search` | Search DaVinci Resolve's developer docs. | Yes |  | Low |
| `resolve_whats_new` | What's new in DaVinci Resolve scripting. | Yes |  | Low |
| `resolve_projects` | DaVinci Resolve projects. | Yes |  | Low |
| `resolve_timeline` | Read a DaVinci Resolve timeline. | Yes |  | Low |
| `resolve_media_pool` | Read the DaVinci Resolve media pool. | Yes |  | Low |
| `resolve_frame` | See a DaVinci Resolve frame. | No |  | Low |
| `resolve_transcript` | Read a DaVinci Resolve transcript. | Yes |  | Low |
| `resolve_audio_levels` | Measure DaVinci Resolve loudness. | Yes |  | Low |
| `resolve_extras` | DaVinci Resolve's extras packages. | Yes |  | Low |
| `resolve_describe_grade` | Read a DaVinci Resolve grade. | Yes |  | Low |
| `resolve_luts` | DaVinci Resolve LUTs. | Yes |  | Low |
| `resolve_fusion_comp` | Read a DaVinci Resolve Fusion composition. | Yes |  | Low |
| `resolve_render_presets` | What DaVinci Resolve can render. | Yes |  | Low |
| `resolve_open_project` | Open or make a DaVinci Resolve project. | No |  | Medium |
| `resolve_import_media` | Import media into DaVinci Resolve. | No |  | Low |
| `resolve_new_timeline` | Make a DaVinci Resolve timeline. | No |  | Medium |
| `resolve_duplicate_timeline` | Duplicate a DaVinci Resolve timeline. | No |  | Medium |
| `resolve_edit_timeline` | Edit a DaVinci Resolve timeline. | No | Yes | Medium |
| `resolve_restore_version` | Bring back a DaVinci Resolve version. | No |  | Medium |
| `resolve_markers` | DaVinci Resolve markers. | No | Yes | Medium |
| `resolve_titles` | Add a DaVinci Resolve title. | No |  | Medium |
| `resolve_audio` | Set DaVinci Resolve sound. | No |  | Medium |
| `resolve_analyze` | Analyse in DaVinci Resolve. | No |  | Medium |
| `resolve_apply_look` | Apply a DaVinci Resolve look. | No |  | Medium |
| `resolve_color_version` | DaVinci Resolve colour versions. | No | Yes | Medium |
| `resolve_stills` | DaVinci Resolve stills. | No |  | Medium |
| `resolve_write_lut` | Write a DaVinci Resolve LUT. | No |  | Medium |
| `resolve_delete_lut` | Delete a DaVinci Resolve LUT of yours. | No | Yes | Medium |
| `resolve_fusion_edit` | Edit a DaVinci Resolve Fusion composition. | No | Yes | Medium |
| `resolve_render` | Render a DaVinci Resolve timeline. | No |  | Medium |
| `resolve_deliver_set` | Deliver a DaVinci Resolve edit in several shapes. | No |  | Medium |
| `resolve_project_settings` | DaVinci Resolve project settings. | No |  | Medium |
| `resolve_run_script` | Run a DaVinci Resolve script. | No | Yes | High |
| `resolve_save_project` | Save your DaVinci Resolve project. | No |  | Medium |
| `resolve_install_extras` | Install a DaVinci Resolve extras package. | No |  | High |
| `resolve_change_user_project` | Change the user's DaVinci Resolve project. | No | Yes | High |
| `tasks_get` | Check a task. | Yes |  | Low |
| `tasks_cancel` | Stop a task. | Yes |  | Low |

Studio adds `tasks_get` and `tasks_cancel` for long jobs such as renders. A tool that starts a long job answers at once, and the agent checks the job with `tasks_get` or stops it with `tasks_cancel`. **Read only** keeps both.

## Related

- [DaVinci Resolve](../../work/plugins/davinci-resolve.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
