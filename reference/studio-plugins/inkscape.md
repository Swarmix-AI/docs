# Inkscape tools

The tools the Inkscape plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/inkscape](https://docs.swarmix.ai/en/reference/studio-plugins/inkscape).

The Inkscape plugin gives agents 25 tools, and Studio adds two for long jobs. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [Inkscape](../../work/plugins/inkscape.md).

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool inkscape <command> --name=value`, for example `swarmix-tool inkscape inkscape_new`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__inkscape__<MCP name>`, for example `mcp__inkscape__inkscape_new`.

To block a tool for a role, add `mcp__inkscape__<tool>` under the role's **Denied Tools**, for example `mcp__inkscape__inkscape_new`. Hive matches that name on both ways of calling.

To let agents only read with Inkscape, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command and MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|
| `inkscape_guide` | How to work in Inkscape. | Yes |  | Low |
| `inkscape_assets` | List Inkscape files. | Yes |  | Low |
| `inkscape_document` | Describe the Inkscape drawing. | Yes |  | Low |
| `inkscape_context` | Inkscape context. | Yes |  | Low |
| `inkscape_api_search` | Search Inkscape's API. | Yes |  | Low |
| `inkscape_api_describe` | Describe an Inkscape API item. | Yes |  | Low |
| `inkscape_docs_search` | Search Inkscape's documentation. | Yes |  | Low |
| `inkscape_resources` | List the user's Inkscape palettes and symbols. | Yes |  | Low |
| `inkscape_new` | New Inkscape drawing. | No |  | Low |
| `inkscape_open` | Open a drawing in Inkscape. | No |  | Low |
| `inkscape_import` | Place a file in the drawing. | No |  | Low |
| `inkscape_run_script` | Run an Inkscape script. | No | Yes | High |
| `inkscape_actions` | Run Inkscape actions. | No |  | Medium |
| `inkscape_add` | Add objects to the Inkscape drawing. | No |  | Low |
| `inkscape_edit` | Edit or delete objects in the Inkscape drawing. | No | Yes | Medium |
| `inkscape_extension` | Run an Inkscape extension. | No | Yes | Medium |
| `inkscape_cut_fix` | Fix the Inkscape drawing for a cutter. | No | Yes | Medium |
| `inkscape_preview` | See the Inkscape drawing. | No |  | Low |
| `inkscape_save` | Save the Inkscape drawing. | No |  | Medium |
| `inkscape_save_user_file` | Save the user's own Inkscape file. | No | Yes | High |
| `inkscape_export` | Export from Inkscape. | No |  | Low |
| `inkscape_export_for_web` | Export the Inkscape drawing for the web. | No |  | Low |
| `inkscape_export_for_print` | Export the Inkscape drawing for print. | No |  | Low |
| `inkscape_export_for_cutting` | Export the Inkscape drawing for a cutter or plotter. | No |  | Low |
| `inkscape_batch` | Run the same steps over many Inkscape drawings. | No |  | High |
| `tasks_get` | Check a task. | Yes |  | Low |
| `tasks_cancel` | Stop a task. | Yes |  | Low |

Studio adds `tasks_get` and `tasks_cancel` for long jobs such as renders. A tool that starts a long job answers at once, and the agent checks the job with `tasks_get` or stops it with `tasks_cancel`. **Read only** keeps both.

## Related

- [Inkscape](../../work/plugins/inkscape.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
