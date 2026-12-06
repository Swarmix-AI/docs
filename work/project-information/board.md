# Board

Track a project's tasks on a board, create and move tasks, and hand them to agents.

Read this page at [docs.swarmix.ai/en/work/project-information/board](https://docs.swarmix.ai/en/work/project-information/board).

The **board** holds a project's tasks. Each task has an owner, the person accountable for the outcome, and can name an agent that works on it. People and agents create and update tasks on the same board.

## Open the board

1. On the [project overview](../projects/project-overview.md), click the **Tasks** card. You can also click **Board** in the side menu.
2. The Board bubble lists the project's tasks. Use its tabs **All**, **In progress**, **To do**, **Refine** and **Done** to narrow the list, and click a task to read its details.
3. Click **View all tasks** for the full board in a tab.

The **Tasks** card also shows how many tasks wait for you as their owner.

## The columns

The board has five columns. A task moves only between the columns in this table:

| Column | A task can move to |
|---|---|
| Refine | To do, Closed |
| To do | In progress, Refine, Closed |
| In progress | To do, Done, Closed |
| Done | Closed, In progress |
| Closed | Refine |

## Create a task

1. On the full board, click **New task**.
2. Enter a **Title**, for example "Prepare the Q4 supplier review". The title is the only required field.
3. Optionally, add a **Description**: the context, the expected outcome and the acceptance criteria.
4. Choose the **Type** and **Priority**.
5. Under **People**, choose the **Owner** and, if an agent works on the task, the **Agent**.
6. Under **Planning**, choose the column, the start and due dates and an estimate in points.
7. Click **Create task**.

The task's type is one of Issue, Request, Improvement, Task or Story.

## Move a task

On the board, drag the task's card to another column. In a task's details, click a column under **Status**. Studio disables the columns a task cannot move to directly. For example, a task in Refine goes to To do before it can go to In progress.

## Work on a task

In a task's details you can:

- write a comment in **Write a comment…**, and edit or delete your comments;
- attach files, up to 20 per task and 50 MB per file, or attach a link with **Attach a link**;
- see the tasks that block it;
- change the owner, the agent, the dates and the estimate.

While a task is open, Studio shows new comments from colleagues and from a linked tracker.

## Give a task to an agent

Click **Share with agent** on the task and choose an agent's chat. The agent receives the task as a reference in its chat.

## Find tasks

On the full board:

- Enter words in **Search tasks…**.
- Filter by column, priority and type.
- Click **Only tasks I own** to see the tasks you are accountable for.
- Switch between **Board** and **List**.

## Sync with an issue tracker

A project can sync its board with an issue tracker, such as Jira, Linear or GitHub, in both directions. A project admin sets up the link in [Project admin](../projects/project-admin.md) under **Connections**. The board then syncs every hour. Click the refresh button on the full board to sync at once.

## Who can do what

| Action | Project admin | Project editor | Project viewer |
|---|---|---|---|
| Read tasks, comments and attachments | yes | yes | yes |
| Create, change and move tasks, comment, attach | yes | yes | no |
| Delete any task, **Clear all tasks** | yes | no | no |

## FAQ

**Why can't I move a task to a column?**

The board allows only some moves. The table under "The columns" lists them. Move the task through the columns in between.

**Why can't I create or change tasks?**

Viewers read the board but cannot change it. Ask a project admin to make you an editor.

**The board says Sync failed.**

Studio could not sync with the issue tracker. Ask a project admin to check the integration in Project admin under **Connections**.

**What is the difference between the owner and the agent?**

The owner is the person accountable for the outcome. The agent is the AI agent that works on the task.
