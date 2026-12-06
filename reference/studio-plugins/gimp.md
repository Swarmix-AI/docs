# GIMP tools

The tools the GIMP plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/gimp](https://docs.swarmix.ai/en/reference/studio-plugins/gimp).

The GIMP plugin gives agents 23 tools, and Studio adds two for long jobs. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [GIMP](../../work/plugins/gimp.md).

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool gimp <command> --name=value`, for example `swarmix-tool gimp gimp_run_script`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__gimp__<MCP name>`, for example `mcp__gimp__gimp_run_script`.

To block a tool for a role, add `mcp__gimp__<tool>` under the role's **Denied Tools**, for example `mcp__gimp__gimp_run_script`. Hive matches that name on both ways of calling.

To let agents only read with GIMP, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command and MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|
| `gimp_guide` | How to work in GIMP. | Yes |  | Low |
| `gimp_assets` | List GIMP files. | Yes |  | Low |
| `gimp_image` | Describe the GIMP image. | Yes |  | Low |
| `gimp_context` | GIMP's context. | Yes |  | Low |
| `gimp_api_search` | Search GIMP's API. | Yes |  | Low |
| `gimp_api_describe` | Describe a GIMP API item. | Yes |  | Low |
| `gimp_docs_search` | Search GIMP's documentation. | Yes |  | Low |
| `gimp_run_script` | Run a GIMP script. | No | Yes | High |
| `gimp_preview` | See the GIMP image. | No |  | Low |
| `gimp_new` | New GIMP image. | No |  | Low |
| `gimp_open` | Open a picture in GIMP. | No |  | Low |
| `gimp_import` | Add a picture as a layer. | No |  | Low |
| `gimp_layer` | Change GIMP layers. | No | Yes | Medium |
| `gimp_select` | Select in GIMP. | No |  | Low |
| `gimp_transform` | Scale, crop or turn the GIMP image. | No |  | Low |
| `gimp_filter` | Apply a GIMP filter. | No |  | Low |
| `gimp_text` | Add text in GIMP. | No |  | Low |
| `gimp_save` | Save the GIMP image. | No |  | Medium |
| `gimp_save_user_file` | Save the user's own GIMP file. | No | Yes | High |
| `gimp_export` | Export the GIMP image. | No |  | Low |
| `gimp_export_for_web` | Export GIMP pictures for the web. | No |  | Low |
| `gimp_export_for_print` | Export the GIMP image for print. | No |  | Low |
| `gimp_batch` | Run the same GIMP steps over many pictures. | No |  | High |
| `tasks_get` | Check a task. | Yes |  | Low |
| `tasks_cancel` | Stop a task. | Yes |  | Low |

Studio adds `tasks_get` and `tasks_cancel` for long jobs such as renders. A tool that starts a long job answers at once, and the agent checks the job with `tasks_get` or stops it with `tasks_cancel`. **Read only** keeps both.

## Related

- [GIMP](../../work/plugins/gimp.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
