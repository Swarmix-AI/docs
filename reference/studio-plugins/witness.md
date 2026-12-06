# Witness tools

The tools the Witness plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/witness](https://docs.swarmix.ai/en/reference/studio-plugins/witness).

The Witness plugin gives agents 38 tools. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [Witness](../../work/plugins/witness.md). The tools marked "Only with **Enable Playwright** on" reach agents while that setting is on in the plugin's settings. It is off by default.

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool witness <command> --name=value`, for example `swarmix-tool witness observe-screen`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__witness__<MCP name>`, for example `mcp__witness__witness:observe_screen`.

To block a tool for a role, add both of its names under the role's **Denied Tools**: `mcp__witness__<command>` and `mcp__witness__<MCP name>`, for example `mcp__witness__observe-screen` and `mcp__witness__witness:observe_screen`.

To let agents only read with Witness, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command | MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|---|
| `list-targets` | `witness:list_targets` | List open browser views. | Yes |  | None |
| `observe-dom` | `witness:observe_dom` | Read a web page. | Yes |  | None |
| `observe-page` | `witness:observe_page` | Read web page details. | Yes |  | None |
| `observe-console` | `witness:observe_console` | Read a web page’s console. | Yes |  | None |
| `observe-network` | `witness:observe_network` | Read a web page’s network requests. | Yes |  | None |
| `observe-screen` | `witness:observe_screen` | Take a screenshot to look at. | No |  | None |
| `list-windows` | `witness:list_windows` | List open app windows. | Yes |  | None |
| `observe-app` | `witness:observe_app` | Read an app window. | Yes |  | None |
| `click` | `witness:click` | Click on a web page. | No |  | None |
| `type` | `witness:type` | Type on a web page. | No |  | None |
| `select` | `witness:select` | Pick an option on a web page. | No |  | None |
| `scroll` | `witness:scroll` | Scroll a web page. | No |  | None |
| `navigate` | `witness:navigate` | Go to a web address. | No |  | None |
| `app-click` | `witness:app_click` | Click in an app. | No |  | None |
| `app-type` | `witness:app_type` | Type in an app. | No |  | None |
| `app-select` | `witness:app_select` | Pick an option in an app. | No |  | None |
| `app-find` | `witness:app_find` | Find something in an app. | Yes |  | None |
| `open-target` | `witness:open_target` | Open a browser tab. | No |  | None |
| `close-target` | `witness:close_target` | Close a browser tab. | No | Yes | None |
| `session-start` | `witness:session_start` | Start recording proof. | No |  | None |
| `session-finish` | `witness:session_finish` | Finish recording proof. | No |  | None |
| `session-verify` | `witness:session_verify` | Check the page during a recording. | No |  | None |
| `session-list` | `witness:session_list` | List proof recordings. | Yes |  | None |
| `office-apps` | `witness:office_apps` | List open Office apps. | Yes |  | None |
| `office-inspect` | `witness:office_inspect` | Read an open Office document. | Yes |  | None |
| `office-eval` | `witness:office_eval` | Run a script in a LibreOffice document. | No | Yes | None |
| `office-uno` | `witness:office_uno` | Change a LibreOffice document. | No | Yes | None |
| `office-com` | `witness:office_com` | Change an Office document. | No | Yes | None |
| `office-ae` | `witness:office_ae` | Change an Office document (Mac). | No | Yes | None |
| `screenshot` | `screenshot:capture` | Save a screenshot. | No |  | None |
| `walkthrough-generate` | `witness:walkthrough_generate` | Write a walkthrough report. | No |  | None |
| `web-fetch` | `witness:web_fetch` | Fetch a web page. | Yes |  | None |
| `web-search` | `witness:web_search` | Search the web. | Yes |  | None |
| `web-extract` | `witness:web_extract` | Extract data from a web page. | Yes |  | None |
| `web-inspect` | `witness:web_inspect` | Open a web page in a hidden browser. Only with **Enable Playwright** on. | No |  | None |
| `open-emulated-target` | `witness:open_emulated_target` | Open a page as a phone or tablet. Only with **Enable Playwright** on. | No |  | None |
| `close-emulated-target` | `witness:close_emulated_target` | Close a phone or tablet page. Only with **Enable Playwright** on. | No | Yes | None |
| `list-devices` | `witness:list_devices` | List phone and tablet profiles. Only with **Enable Playwright** on. | Yes |  | None |

## Related

- [Witness](../../work/plugins/witness.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
