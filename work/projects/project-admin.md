# Project admin

Set up a project's agents, connect the project to an issue tracker or outside tools, and change its settings.

Read this page at [docs.swarmix.ai/en/work/projects/project-admin](https://docs.swarmix.ai/en/work/projects/project-admin).

Project admins set up a project in the **Project admin** pane. The pane has three tabs: **Agents**, **Connections** and **Settings**.

To open the pane, click **Admin** on the Info card of the [project overview](./project-overview.md). Only project admins see the **Admin** button.

In a completed or archived project, you cannot add agents or change the agent notifications, the timeline settings, the API key or the visibility. To change them, first set the project back to active or paused.

## Add agents to the project

1. In the Project admin pane, open the **Agents** tab.
2. Click **Add crew** for a crew from one of the organization's crew templates, or **Add solo agent** for a single agent.
3. Complete the dialog.

The tab lists the project's crews and solo agents, each with a settings button and a delete button.

> [!WARNING]
> Deleting an agent ends the agent's active sessions. Studio refuses to delete an agent or crew that leads an open workstream. Give the workstream another lead first; see [Workstreams](./workstreams.md).

## Settle what members still need

An amber mark on the **Admin** button means members still have set-up work before they can use the agents. The Agents tab then starts with **What members will still need**, one row per item.

- For a solo agent without an AI provider, click **Set its AI provider** and choose an AI provider for the whole project.
- A company assistant and AI provider keys belong to the organization's settings. Organization admins see a button for each item. Other project admins see a note that an organization admin handles the item.

## Connect an issue tracker

An integration syncs the project's task board with an issue tracker, such as Jira, Linear or GitHub.

> [!NOTE]
> **Before you start**
> An organization admin adds a connection to the tracker first, in **Settings → Connections**.

1. In the Project admin pane, open the **Connections** tab.
2. Under **Integrations**, click **Add integration**.
3. Choose the tracker, the connection and the sync direction.
4. Click **Add integration**.

Members see the project's integrations on the Info card of the overview.

## Manage external links

An external link lets an outside tool, such as Claude Code or Codex CLI, act as one of the project's agents. The **External links** list on the **Connections** tab shows each link with its tool and its agent.

- **Regenerate** issues a new token and copies it to your clipboard. The tool needs the new token for its next connection.
- **Revoke** withdraws the link's access.

## Change the project's settings

The **Settings** tab holds:

- **Agent notifications**: the project events that agents receive during their work.
- **Visibility**: private or public. See [Project status and My Workspace](./status-and-my-workspace.md).
- **Timeline and summaries**: the project's timeline and chat summaries, on or off. Chat summaries need the timeline. An organization admin's switch for the whole organization takes precedence over the project's setting. See [Project brain](./project-brain.md).
- Sections that plugins add. With the Knowledge Assistant, **People who may know** turns **Suggest this project's people** on or off. See [People who may know](../knowledge/people-who-may-know.md).
- **API key**: the key for agents outside Studio. **Rotate** replaces the key and shows the new key once. Copy the new key from that screen.
- **Delete project**: see the next section.

## Delete a project

1. On the **Settings** tab, click **Delete project…**.
2. Enter the project's name to confirm.
3. Click **Delete project**.

> [!WARNING]
> The project disappears for all its members. You cannot undo the deletion. My Workspace has no delete option.

## FAQ

**Why can't I delete an agent?**

The agent leads an open workstream. Give the workstream another lead with **Change lead** in the Workstreams list, then delete the agent.

**Why can't I add a crew?**

Your organization has no crew templates, and Studio shows "No crew templates available for this organization." Ask an organization admin, or add a single agent with **Add solo agent**. Studio hides **Add crew** in a completed or archived project.

**Why can't I choose a connection for the tracker?**

Your organization has no connection to that tracker. Ask an organization admin to add a connection in **Settings → Connections**.

**An agent outside Studio stopped connecting after a key rotation.**

**Rotate** replaced the old API key. Give the agent the new key.
