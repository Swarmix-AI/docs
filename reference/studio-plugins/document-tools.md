# Document Tools plugin tools

The tools the Document Tools plugin gives agents: the command and MCP name of each, what it does, whether it only reads, and the risk it declares.

Read this page at [docs.swarmix.ai/en/reference/studio-plugins/document-tools](https://docs.swarmix.ai/en/reference/studio-plugins/document-tools).

The Document Tools plugin gives agents 17 tools. A tool reaches an agent when the agent's role has the plugin switched on. To learn the plugin, see [Document Tools](../../work/plugins/document-tools.md).

## How agents call these tools

- Studio's agents run a tool as a command: `swarmix-tool documents <command> --name=value`, for example `swarmix-tool documents pdf-write`.
- Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool: `mcp__documents__<MCP name>`, for example `mcp__documents__pdf:write`.

To block a tool for a role, add both of its names under the role's **Denied Tools**: `mcp__documents__<command>` and `mcp__documents__<MCP name>`, for example `mcp__documents__pdf-write` and `mcp__documents__pdf:write`.

To let agents only read with Document Tools, turn on **Read only** for the plugin in the role's **Plugins** section. The role then blocks each tool marked "No" under **Read only**.

For the columns and how roles limit tools, see [Plugin permissions and tools](./plugin-permissions-and-tools.md).

## Tools

| Command | MCP name | What it does | Read only | Destructive | Risk |
|---|---|---|---|---|---|
| `analyze` | `file:analyze` | Check a file. | Yes |  | None |
| `pdf-read` | `pdf:read` | Read a PDF. | Yes |  | None |
| `pdf-write` | `pdf:write` | Create a PDF. | No |  | None |
| `pdf-fill-form` | `pdf:fill-form` | Fill in a PDF form. | No |  | None |
| `docx-read` | `docx:read` | Read a Word document. | Yes |  | None |
| `docx-write` | `docx:write` | Create a Word document. | No |  | None |
| `xlsx-read` | `xlsx:read` | Read a spreadsheet. | Yes |  | None |
| `xlsx-write` | `xlsx:write` | Create a spreadsheet. | No |  | None |
| `pptx-read` | `pptx:read` | Read a presentation. | Yes |  | None |
| `pptx-write` | `pptx:write` | Create a presentation. | No |  | None |
| `convert` | `document:convert` | Convert a document. | No |  | None |
| `artifacts-list` | `artifacts:list` | List the chat’s files. | Yes |  | None |
| `artifacts-get` | `artifacts:get_content` | Read a chat file’s text. | Yes |  | None |
| `artifacts-images` | `artifacts:get_images` | List a document’s images. | Yes |  | None |
| `artifacts-search` | `artifacts:search` | Search the chat’s files. | Yes |  | None |
| `artifacts-meta` | `artifacts:get_metadata` | Read a chat file’s details. | Yes |  | None |
| `image-read` | `image:read` | Read text in an image. | Yes |  | None |

## Related

- [Document Tools](../../work/plugins/document-tools.md)
- [Plugin permissions and tools](./plugin-permissions-and-tools.md)
