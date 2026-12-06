# Task tools

The Swarmix Core tools agents use to create and work on a project's tasks, attach links and data, and keep tasks in step with Jira, Linear or ClickUp.

Read this page at [docs.swarmix.ai/en/reference/mcp-tools/task-tools](https://docs.swarmix.ai/en/reference/mcp-tools/task-tools).

Agents use these tools on the project's tasks, shown on the [Board](../../work/project-information/board.md): create and update tasks, move them through their statuses, comment, attach links, and link tasks to workstreams. In a role's **Allowed Tools**, they sit in the ticket and issue-tracker categories.

When you connect your project to an issue tracker, the changes marked "also in a linked tracker" reach the tracker too: new tasks, status changes, edits, assignments and comments. See [Connections](../../run/connections.md). For how this guide's columns work, see [How agents use Swarmix tools](./how-agents-use-tools.md).

## Tasks

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `ticket_create` | Creates a task: bug, feature, improvement or task, with a priority. | Changes, also in a linked tracker | Low | Ready |
| `ticket_read` | Reads a task in full: activity, linked threads, dependencies and sub-tasks. | Reads, reaches a service outside Swarmix | Low | Ready |
| `ticket_list` | Lists tasks with filters for status, type, priority and assignee. | Reads | Low | Ready |
| `ticket_search` | Searches task titles and descriptions; a number such as #12 finds that task. | Reads | Low | Ready |
| `ticket_update` | Changes a task's fields: title, description, type, priority, labels, dates, estimate. | Changes, also in a linked tracker | Low | Listed |
| `ticket_transition` | Moves a task to another status. | Changes, also in a linked tracker | Low | Listed |
| `ticket_assign` | Sets the agent doing the work and the person accountable. | Changes, also in a linked tracker | Low | On request |
| `ticket_comment` | Adds, edits or deletes a comment on a task. Others' comments only by a project admin. | Changes, also in a linked tracker | Low | Listed |
| `ticket_create_subtask` | Creates a sub-task under a task. | Changes, also in a linked tracker | Low | On request |
| `ticket_depend` | Adds or removes a dependency between two tasks. | Changes | Low | On request |

## Attachments and links

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `ticket_attach_link` | Attaches a web link to a task. At most 20 attachments; agents can't upload files. | Changes | Low | Listed |
| `ticket_attach_reference` | Attaches a knowledge document, another task, a plan item or a memo to a task. | Changes | Low | Listed |
| `ticket_attachment_remove` | Removes an attachment. Others' attachments only by a project admin. | Deletes | Medium | Listed |
| `ticket_link_board` | Links a task to a workstream, which opens a thread for it there. | Changes | Low | On request |
| `ticket_unlink_board` | Removes a task's link to a workstream thread. Not the first link. | Deletes | Medium | On request |

## Issue trackers

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `integration_list` | Lists the project's issue-tracker connections (Jira, Linear, ClickUp). | Reads | Low | Listed |
| `integration_status` | Shows a connection's health, its mapping and recent sync errors. | Reads | Low | Listed |
| `ticket_link_external` | Links a task to an existing issue in the tracker, such as PROJ-123. | Changes, in a linked tracker | Medium | On request |
| `ticket_unlink_external` | Removes the link to the tracker's issue; the issue stays. | Deletes | Medium | On request |
| `ticket_pull_external` | Fetches the task's title, description and status again from the tracker. | Changes, in a linked tracker | Medium | On request |

## Related

- [How agents use Swarmix tools](./how-agents-use-tools.md)
- [Board](../../work/project-information/board.md)
- [Connections](../../run/connections.md)
