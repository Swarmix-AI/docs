# Program tools

The Swarmix Core tools agents use to read and shape programs: tracks, stages, activities, dependencies, milestones, decisions and members.

Read this page at [docs.swarmix.ai/en/reference/mcp-tools/program-tools](https://docs.swarmix.ai/en/reference/mcp-tools/program-tools).

Agents use these tools on your organization's [programs](../../run/programs/programs.md): read where a program stands, add tracks, stages and activities, wire dependencies, reach milestones and record decisions. In a role's **Allowed Tools**, they sit in the program and activity categories. They work when your organization has the Programs & Workflows add-on; see [Set up programs and workflows](../../run/programs/set-up-programs-and-workflows.md).

Agents can't start, pause, complete or archive a program: people do that on screen. For how this guide's columns work, see [How agents use Swarmix tools](./how-agents-use-tools.md).

## Read a program

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `program_list` | Lists the organization's programs. | Reads | Low | Listed |
| `program_read` | Reads a program: tracks, stages, health and milestones. | Reads | Low | Listed |
| `program_progress` | Gives a full snapshot of a program with each track, stage and activity. | Reads | Low | Listed |
| `program_health` | Gives the health of a track, a stage, one cell or the whole program. | Reads | Low | Listed |
| `program_now` | Shows what happens now: the active stage, activities in progress, blocked ones and the next ones. | Reads | Low | Listed |
| `program_timeline` | Orders the activities by their dependencies and shows the critical path. | Reads | Low | Listed |
| `program_impact` | Shows what a blocked, skipped or late activity would affect downstream. | Reads | Low | On request |
| `activity_read` | Reads one activity with its context, dependencies, outputs and links. | Reads | Low | On request |

## Shape a program

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `program_create` | Creates a program, in draft. | Changes | Low | On request |
| `program_update` | Changes a program's title or description. Start, pause, resume, complete and archive only on screen. | Changes | Low | On request |
| `program_add_track` | Adds a track: a parallel area of work such as Engineering or Legal. | Changes | Low | On request |
| `program_update_track` | Changes a track's name, description, colour, owner or order. | Changes | Low | On request |
| `program_add_stage` | Adds a stage: a period such as Discovery, Build or Launch. | Changes | Low | On request |
| `program_update_stage` | Changes a stage's name, description, dates or order. Stages move forward only. | Changes | Low | On request |

## Activities and milestones

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `program_add_activity` | Adds an activity at a track and a stage. | Changes | Low | On request |
| `program_update_activity` | Changes an activity or its status. Blocked and skipped need a reason. | Changes | Low | On request |
| `program_add_dependency` | Adds a dependency between two activities: one that blocks, or one that only informs. | Changes | Low | On request |
| `program_waive_dependency` | Lifts a dependency, with the reason. | Controls | Medium | On request |
| `program_add_milestone` | Adds a milestone between stages, with its requirements. | Changes | Low | On request |
| `program_update_milestone` | Changes a milestone or marks it reached, missed or overridden. Overridden needs a reason. | Controls | Medium | On request |

## Decisions and members

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `program_record_decision` | Records a decision in the program as a permanent record that no tool changes or deletes. | Changes | Low | On request |
| `program_link_conversation` | Links a workstream to an activity. | Changes | Low | On request |
| `program_access_list` | Lists the program's members and their roles. | Reads | Low | On request |
| `program_access_grant` | Gives a person a role in the program: owner, editor or viewer. Program owners and org admins. | Controls | Medium | On request |
| `program_access_revoke` | Removes a person from the program. Program owners and org admins; not the last owner. | Deletes | Medium | On request |

## Related

- [How agents use Swarmix tools](./how-agents-use-tools.md)
- [Programs](../../run/programs/programs.md)
- [Set up programs and workflows](../../run/programs/set-up-programs-and-workflows.md)
