# Programs

Plan work that spans teams and phases as a program, give people access to it, and move it from draft to completed.

Read this page at [docs.swarmix.ai/en/run/programs/programs](https://docs.swarmix.ai/en/run/programs/programs).

A program plans work that spans several teams and phases, such as a product launch or a migration. Its page is a grid: tracks for the domains of work run down the side, stages for the phases run across the top, and the work items sit in the cells. Swarmix computes the program's progress and risks from the status of that work.

> [!NOTE]
> **Before you start**
> Your organization admin turns on programs first. See [Set up programs and workflows](./set-up-programs-and-workflows.md). You work on programs in the Swarmix web dashboard, under **Programs**.

## Create a program

1. In the web dashboard, open **Programs**.
2. Click **New Program**.
3. Enter a **Title** and a **Description**, then click **Create**.

You become the program's owner. Swarmix also creates a project with the program's name, the hub project, where the program's conversations take place.

To start from a ready structure, click **From Template** instead. Choose a template, then untick the tracks and stages you don't need, enter the title and click **Create Program**. Swarmix provides four templates: **POC / Prototype**, **Product-Market Fit**, **Production / General Availability** and **University Research (IT/SE)**.

## Add tracks and stages

- **Tracks** are the domains of work, such as Engineering, Design or Legal. Click **Add Track** and give it a name, a colour and, if you want, an owner.
- **Stages** are the phases each track goes through, such as Discovery, Build and Launch. Click **Add Stage**. Stages apply to each track.

Stages only move forward. If something fails, you add a new activity in the current stage instead of going back. To remove a track or a stage, archive it: the swimlane hides it and the program keeps it for its history.

Then add activities and milestones. See [Plan and track work](./plan-and-track-work.md).

## Give people access

A program has its own members, each with a role. Organization admins have no rights in a program they aren't a member of.

| Role | What they can do |
|---|---|
| Owner | What editors do, plus adding and removing members and deleting the program |
| Editor | Change tracks, stages, activities, dependencies and milestones, and change the program's status |
| Viewer | Open the program and read it |

To add someone, click **Add member** in the **Members** strip, choose the person and the role. To remove someone, click their name. Editors and owners also join the hub project.

A program keeps at least one owner. To remove the last owner, make someone else owner first. If the last owner leaves your organization, an organization admin can take the program over.

## Move the program through its status

A new program is a **Draft**. Change its status from the menu next to the title:

1. **Active**: the program starts, and the ready activities of the first stage become active.
2. **Paused**: the program waits. Set it to **Active** again to resume.
3. **Completed**: the program becomes read-only. History, decisions and reports stay.
4. **Archived**: the program stays, read-only.

## Delete or archive a program

Only an owner can delete a program. Click **Delete**.

- **Delete** archives a program that has started. Its history, its hub project and its data stay.
- **Delete** removes a program still in **Draft**, for good. The window asks what happens to the projects assigned to its activities and the hub project (keep them as regular projects, or delete them), to linked conversations (keep them, or remove the links) and to the hub project's Knowledge Center documents (move them to the organization, or delete them).

## FAQ

**I can't find a program a colleague created.**

The list shows the programs you're a member of. Ask an owner of the program to add you.

**I can't change anything in a program.**

You're a viewer, or the program's status is **Completed** or **Archived**. Completed and archived programs are read-only.

**Can we save our own program as a template?**

Not on screen. The templates come from Swarmix.

## Related

- [Plan and track work](./plan-and-track-work.md)
- [Set up programs and workflows](./set-up-programs-and-workflows.md)
