# Plugin permissions and tools

What each Swarmix Studio plugin lists that it uses on your computer, where it runs, the tools it gives agents, and how a role limits those tools.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/plugin-permissions-and-tools](https://docs.swarmix.ai/en/reference/studio-plugins/plugin-permissions-and-tools).

Each Swarmix Studio plugin comes with a manifest: a file that lists what the plugin uses on your computer, where it runs, and the tools it gives agents. The **Marketplace** shows the first part before you install a plugin. This page and the tool pages list each part, for IT and organization admins who decide which plugins and tools agents get.

## What a plugin lists

The **Marketplace** shows a plugin's list under **On this computer**, with this note: "Only plugins approved by Swarmix can be installed. Each one runs inside Swarmix Studio, with the same access to this computer that Studio has." The list says what the plugin uses. It doesn't limit the plugin.

| Permission | What it means | Highlighted |
|---|---|---|
| Read files | Read files and folders on this computer. | |
| Write files | Create, modify, and delete files on this computer. | |
| Local network | Connect to services running on this computer. | |
| Internet access | Send and receive data over the internet. | |
| Run commands | Execute shell commands on this computer. | Yes |
| Connect an external account | Sign in to another service on your behalf and access data held there, such as files in SharePoint or Google Drive. | Yes |
| See other apps | Read the windows of other apps, including the text and values shown in them. | |
| Control other apps | Click, type and choose options in other apps' windows on your behalf. | Yes |
| Automate Office documents | Read and change open documents in Windows applications the plugin names, such as Word and Excel. | Yes |
| Automate apps on your Mac | Read and change open documents in the Mac apps the plugin names. | Yes |
| Open apps | Open the desktop apps the plugin names, such as Blender. | |

The **Marketplace** highlights the permissions that act on your behalf. On macOS, a plugin that sees or controls other apps needs Swarmix Studio allowed in **Accessibility**, and a plugin that automates Mac apps needs it in **Automation**, once for each app. macOS asks the first time.

## The plugins

| Plugin | Id | Where it runs | What it lists | Agent tools |
|---|---|---|---|---|
| Code Intelligence | `code` | Desktop | Read files, Write files, Local network, Internet access, Run commands | [40](./code-intelligence.md) |
| Terminal & Tasks | `terminal` | Desktop, Web Studio | Run commands, Read files, Write files, Local network, Internet access | [29](./terminal-and-tasks.md) |
| Document Tools | `documents` | Desktop, Web Studio | Read files, Write files, Local network, Internet access, Run commands | [17](./document-tools.md) |
| Witness | `witness` | Desktop, Web Studio | Read files, Write files, Local network, Internet access, Run commands, See other apps, Control other apps, Automate Office documents, Automate apps on your Mac | [38](./witness.md) |
| Blender | `blender` | Desktop | Open apps | [29 + 2](./blender.md) |
| GIMP | `gimp` | Desktop | Open apps | [23 + 2](./gimp.md) |
| Inkscape | `inkscape` | Desktop | Open apps | [25 + 2](./inkscape.md) |
| Unreal Engine | `unreal` | Desktop | Open apps | [22 + 2](./unreal-engine.md) |
| DaVinci Resolve | `davinci-resolve` | Desktop | Open apps | [41 + 2](./davinci-resolve.md) |
| Google Drive | `google-drive` | Desktop, Web Studio | Connect an external account | [5](./google-drive.md) |
| Microsoft 365 Files | `microsoft-onedrive` | Desktop, Web Studio | Connect an external account | [8](./microsoft-365-files.md) |
| Microsoft Teams | `microsoft-teams` | Desktop, Web Studio | Connect an external account | [12](./microsoft-teams.md) |
| Programs & Workflows | `workflows` | Desktop, Web Studio | Local network | [8](./programs-and-workflows.md) |
| Swarmix Goose | `goose` | Desktop | Read files, Write files, Run commands, Local network, Internet access | none |
| Knowledge Assistant | `knowledge-assistant` | Desktop, Web Studio | none | none |
| Swarmix Drive | `swarmix-drive` | Desktop, Web Studio | none | none |
| Swarmix Bridge | `bridge` | Your computer, for Web Studio | none | none |

"+ 2": Studio adds two tools for long jobs, `tasks_get` and `tasks_cancel`, to the five design and media app plugins. Each count links to the plugin's tool page.

"Desktop" means the Studio app on Windows, macOS or Linux. A plugin without Web Studio in its list needs the desktop app. See [Work in the browser](../../work/web-studio/work-in-the-browser.md).

## How agents call plugin tools

A plugin's tools reach an agent when the agent's role has the plugin switched on. Each tool has two names, and the tool pages list both:

- **Command.** Studio's agents run a tool as a command: `swarmix-tool <plugin id> <command> --name=value`, for example `swarmix-tool blender blender_render`.
- **MCP name.** Agents outside Studio, such as Claude Code connected through Hive, call the tool as an MCP tool named `mcp__<plugin id>__<MCP name>`, for example `mcp__blender__blender_render`.

Most plugins use the same name for both. Code Intelligence, Terminal & Tasks, Document Tools, Witness and Programs & Workflows use different names, for example `run` and `terminal_run_command`.

To block one tool, type `mcp__<plugin id>__<tool>` under the role's **Denied Tools**, for example `mcp__terminal__run`. Hive matches that name on both ways of calling. When the tool has a different MCP name, add that name too, for example `mcp__terminal__terminal_run_command`. See [Crew templates, agent roles, profiles and traits](../../run/policies/agent-configuration.md).

To let agents only read with a plugin, turn on **Read only** for the plugin in the role's **Plugins** section. The role then denies each tool of the plugin that isn't marked read only. Studio offers **Read only** for plugins that have both kinds of tools.

## What the columns mean

| Column | Meaning |
|---|---|
| **Command** | The name Studio's agents use with `swarmix-tool`. |
| **MCP name** | The name agents outside Studio call, after `mcp__<plugin id>__`. A plugin that uses one name for both has one column, **Command and MCP name**. |
| **Read only** | Yes: **Read only** keeps the tool, because the tool declares that it only reads. No: **Read only** blocks it. **Read only** also keeps `tasks_get` and `tasks_cancel`. |
| **Destructive** | Yes: the tool declares that it can destroy data. Hive asks you before each call, in each permission mode, and **Deny All** refuses it. |
| **Risk** | The risk the tool declares: Low, Medium or High. None: the tool declares no risk, and the approval card says "Risk not declared by the tool". |

See [How Hive checks agent actions](../../work/chats/how-hive-checks-agent-actions.md).

## The tool pages

- [Code Intelligence tools](./code-intelligence.md)
- [Terminal & Tasks tools](./terminal-and-tasks.md)
- [Document Tools plugin tools](./document-tools.md)
- [Witness tools](./witness.md)
- [Blender tools](./blender.md)
- [GIMP tools](./gimp.md)
- [Inkscape tools](./inkscape.md)
- [Unreal Engine tools](./unreal-engine.md)
- [DaVinci Resolve tools](./davinci-resolve.md)
- [Google Drive tools](./google-drive.md)
- [Microsoft 365 Files tools](./microsoft-365-files.md)
- [Microsoft Teams plugin tools](./microsoft-teams.md)
- [Programs & Workflows tools](./programs-and-workflows.md)

Swarmix Goose, Knowledge Assistant, Swarmix Drive and Swarmix Bridge give agents no tools.

## Related

- [Plugins and the Marketplace](../../work/plugins/plugins-and-the-marketplace.md)
- [How agents use Swarmix tools](../mcp-tools/how-agents-use-tools.md)
