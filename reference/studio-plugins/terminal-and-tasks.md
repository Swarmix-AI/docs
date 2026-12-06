# Terminal & Tasks tools

The tools the Terminal & Tasks plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/terminal-and-tasks](https://docs.swarmix.ai/en/reference/studio-plugins/terminal-and-tasks).

The Terminal & Tasks plugin gives agents 29 tools. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [Terminal & Tasks](../../work/plugins/terminal-and-tasks.md). Its tools reach agents while **Enable MCP Tools** stays on under **Settings** → **Extensions** → **Terminal & Tasks**, the default.

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool terminal <command> --name=value`, for example `swarmix-tool terminal run`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__terminal__<MCP name>`, for example `mcp__terminal__terminal_run_command`.

To block a tool for a role, add both of its names under the role's **Denied Tools**: `mcp__terminal__<command>` and `mcp__terminal__<MCP name>`, for example `mcp__terminal__run` and `mcp__terminal__terminal_run_command`.

To let agents only read with Terminal & Tasks, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command | MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|---|
| `run` | `terminal_run_command` | Run a command. | No | Yes | None |
| `run-project` | `terminal_run_project_command` | Run a project command. | No | Yes | None |
| `get-output` | `terminal_get_output` | Read a command’s output. | Yes |  | None |
| `list-processes` | `terminal_list_processes` | List running commands. | Yes |  | None |
| `kill` | `terminal_kill_process` | Stop a command. | No | Yes | None |
| `open` | `terminal_open_session` | Open a terminal. | No |  | None |
| `send` | `terminal_send_input` | Type in a terminal. | No | Yes | None |
| `read` | `terminal_read_output` | Read a terminal. | Yes |  | None |
| `close` | `terminal_close_session` | Close a terminal. | No | Yes | None |
| `list-sessions` | `terminal_list_sessions` | List open terminals. | Yes |  | None |
| `wait` | `terminal_wait_for_output` | Wait for terminal output. | Yes |  | None |
| `detect` | `terminal_detect_commands` | Find a project’s commands. | Yes |  | None |
| `list-slots` | `terminal_list_slots` | List terminal folders. | Yes |  | None |
| `debug-start` | `debug_start` | Start debugging. | No |  | None |
| `debug-stop` | `debug_stop` | Stop debugging. | No | Yes | None |
| `debug-status` | `debug_status` | Read the debugger’s state. | Yes |  | None |
| `debug-detect` | `debug_detect` | Check for a debugger. | Yes |  | None |
| `debug-breakpoints` | `debug_set_breakpoints` | Set breakpoints. | No |  | None |
| `debug-continue` | `debug_continue` | Continue the program. | No |  | None |
| `debug-step-over` | `debug_step_over` | Step over a line. | No |  | None |
| `debug-step-in` | `debug_step_in` | Step into a call. | No |  | None |
| `debug-step-out` | `debug_step_out` | Step out of a function. | No |  | None |
| `debug-pause` | `debug_pause` | Pause the program. | No |  | None |
| `debug-threads` | `debug_threads` | List the program’s threads. | Yes |  | None |
| `debug-stack` | `debug_stack_trace` | Read the call stack. | Yes |  | None |
| `debug-scopes` | `debug_scopes` | List variable scopes. | Yes |  | None |
| `debug-vars` | `debug_variables` | Read variables. | No |  | None |
| `debug-eval` | `debug_evaluate` | Evaluate an expression. | No | Yes | None |
| `debug-output` | `debug_output` | Read the program’s output. | Yes |  | None |

## Related

- [Terminal & Tasks](../../work/plugins/terminal-and-tasks.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
