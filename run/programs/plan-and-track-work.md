# Plan and track work

Add activities and milestones to a program, link activities that depend on each other, and follow what is active, blocked and next.

Read this page at [docs.swarmix.ai/en/run/programs/plan-and-track-work](https://docs.swarmix.ai/en/run/programs/plan-and-track-work).

A program's work lives in activities, placed by track and stage. You link activities that depend on each other and set milestones between stages. Swarmix then shows the active, blocked and next activities. It advises and doesn't stop you: you can skip, waive or override with a reason, and the program keeps the reason.

> [!NOTE]
> **Before you start**
> You need the editor or owner role in the program. Viewers can read the program but can't change it. See [Programs](./programs.md).

## Add an activity

1. In the program's grid, click **Add activity** in the cell of the track and stage it belongs to.
2. Search the **Activity Library** and click **Add to Program**, or click **or create from scratch**.
3. For a new activity, enter a **Title** and a **Description**. **Why** and **Who** are optional.
4. Click **Add Activity**.

Click an activity to open it. There you can edit it, add the tools it uses and how often it runs (**One shot**, **Recurring**, **Continuous** or **Triggered**), and add sub-activities.

## Move an activity forward

Open the activity and choose its new status under **Move to**:

| From | To |
|---|---|
| **Pending** | **Active** |
| **Active** | **Done**, **Blocked**, **Skipped**, or back to **Pending** |
| **Blocked** | **Active** or **Skipped** |
| **Done** or **Skipped** | back to **Pending** |

Blocking and skipping each ask for a reason. An activity becomes active only in the program's current stage. A sub-activity changes status only while its parent is active, and a parent moves to **Done** or **Skipped** only after each of its sub-activities reached one of them.

To change many activities quickly, click **Now** at the top of the program. It lists the active, blocked and next activities, with **Mark done**, **Block**, **Unblock** and **Start**.

## Link activities that depend on each other

1. Open the activity and click **Add dependency**.
2. Choose the other activity.
3. Choose the **Type**:
   - **Requires (hard dependency)**: this activity waits for the other to finish.
   - **Informs (soft dependency)**: the other's result helps, and no activity waits.

Dependencies flow forward: the activity you depend on sits in the same stage or an earlier one. The grid draws lines between linked activities. To drop a requirement for a good reason, click **Waive** and enter the reason. If you move an activity to another stage, Swarmix lists the dependencies that would break and removes them when you confirm.

## Set milestones

A milestone is a checkpoint between two stages that each track passes.

1. Click **Add Milestone**.
2. Enter a **Name**, choose its **Position** between two stages and, if you want, a **Target date**.
3. Add **Requirements**: pick activities with **Add from activities**, or add your own, such as "Stakeholder sign-off".
4. Click **Add Milestone**.

Mark each requirement with **Mark met** or **Waive**, then **Mark reached**. To pass a milestone before it's ready, use **Override milestone** and enter the reason. The target date helps you track and report; it doesn't block anything.

## See where the program stands

- **Risk Signals**: click **Show risk overlay** to see which activities put the program at risk.
- **Dependency Graph**: switch from **Swimlane** to see the activities as a graph, filter by track or stage, and show the **Critical Path**.
- **Log**: each change to the program, filtered by program, track, stage, activity, milestone or decision.

## Connect the work to projects and conversations

- **Project**: in an activity, click **Assign** to choose the project where the work happens, or **Create new project...**.
- **Conversations**: in an activity, click **Start conversation** to open an agent conversation about it in the program's hub project, with a goal and instructions. **Link existing** links one that already exists there.
- **Knowledge**: shows the program's knowledge documents. Click **Promote to Org** to share one with the whole organization, or **Demote to Project** to move it to one project.

## FAQ

**I can't set an activity to Active.**

An activity becomes active only in the program's current stage, the first stage with active or unfinished work. Finish or skip the earlier stage's activities first. A sub-activity also needs its parent to be active.

**Swarmix won't link two activities.**

The activity you depend on is in a later stage. Dependencies flow forward: move one of the activities or link them the other way.

**Can I go back to an earlier stage?**

No. Stages only move forward. Add a new activity in the current stage for work you have to repeat.

## Related

- [Programs](./programs.md)
- [Workflow runs](./workflow-runs.md)
