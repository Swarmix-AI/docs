# The web dashboard

Find your way around the Swarmix web dashboard, where organization admins manage add-ons, storage, experiments and other organization settings.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/web-dashboard](https://docs.swarmix.ai/en/run/web-dashboard).

The web dashboard is the web app of your Swarmix server. Most work happens in Swarmix Studio. Organization admins use the dashboard for settings that Studio doesn't show, such as add-ons, artifact storage and experiments.

> [!NOTE]
> **Before you start**
> You need the organization admin role to see the admin entries of the menu. Members see a shorter menu.

## Open the dashboard

1. Open your Swarmix server's web dashboard in a browser, and sign in with your Swarmix account.
2. The dashboard opens on **What's New**, where you also [download Studio](../work/get-started/install-studio.md).

If you belong to several organizations, choose one in the switcher at the top of the menu. Your email at the bottom of the menu opens **Account Settings**, next to **Sign out**.

## What each entry is for

**People and your organization**

| Entry | Use it to | Guide |
|---|---|---|
| **Organization** | Manage people, the organization chart, groups, usage and the organization's settings | [Members](./users/members.md), [Your organization](./organization.md) |
| **Policies** | Set policies for members' computers | [How policies work](./policies/how-policies-work.md) |
| **Agent Audit** | Read what agents did | [Audit trail](../compliance/audit-trail.md) |

**Agents and AI**

| Entry | Use it to | Guide |
|---|---|---|
| **AI Providers** | Set the AI providers and models members may use | [How an agent's AI provider and model are chosen](./ai-providers/how-a-model-is-chosen.md) |
| **MCP Gateway** | Register external MCP servers | [External agents and MCP](./external-agents.md) |
| **API Access** | Register apps for plugins that sign in to other services | [API access](./api-access.md) |
| **Workstream Setup** | Change workstream presets and message templates | [Workstream setup](./workstream-setup.md) |
| **Notifications** | Set which project events reach agents by default | [Agent notifications](./agent-notifications.md) |

**Features and storage**

| Entry | Use it to | Guide |
|---|---|---|
| **Add-ons**, **Plugin Settings** | Install and set up add-ons, and choose which plugins members may use | [Add-ons](./add-ons.md) |
| **Experiments** | Turn on features Swarmix is still building | [Experiments](./experiments.md) |
| **Artifact Storage** | Choose where members' files sync | [Artifact storage](./artifact-storage.md) |
| **Pods** | Set up Web Studio | [Set up Web Studio](./web-studio-and-pods/set-up-web-studio.md) |
| **Programs**, **Workflows** | Manage programs and the organization's workflows | [Programs](./programs/programs.md) |
| **Knowledge Intelligence** | Keep Knowledge Center documents current, and read what people search | [Knowledge Intelligence](./knowledge-intelligence.md) |

Add-ons add their own entries, such as **Programs**, **Workflows** and **Knowledge Intelligence**, below **Knowledge Center**.

## Projects and knowledge

**Projects** and each project's **Overview**, **Workstreams**, **Tasks** and **Knowledge** show the same projects as Studio. Studio is the main place for project work; see [Find and open a project](../work/projects/find-and-open.md). The dashboard adds a few things:

- **A project's API key**, on the project's **Overview**, for scripts that call Swarmix Core's API. A project admin clicks **Rotate Key** to replace it. The old key stops working at once.
- **Organization Knowledge**, on **Knowledge Center** outside a project: documents shared with each project. Organization admins change them. See [Knowledge Center](../work/knowledge/knowledge-center.md).
- **Manage Labels** on a project's **Tasks**, to add, rename and delete task labels.

## What members see

Members see **What's New**, **Workspace**, **Organization**, **Projects**, **Agents**, **Knowledge Center**, **Workstream Setup**, **Experiments**, **Notifications**, **Help** and **Feedback**. A member with audit access also sees **Agent Audit**. Swarmix Core checks each action again, whatever the menu shows.

**Workspace** shows counts of agents, workstreams and open suggestions, your projects and the active workstreams. Its **Getting Started** list stays at the top until you complete each step.

## FAQ

**Why don't I see Add-ons or Policies?**

These entries are for organization admins. Ask an admin of your organization, or ask for the role.

**Where do I change our plan?**

On **Organization**, in **Usage & Subscription**, click **View plans**. See [Usage and costs](./usage-and-costs.md).

**Is the dashboard the same as Web Studio?**

No. Web Studio runs Studio itself in a browser for selected organizations. The dashboard is the server's own web app for settings and overviews.

## Related

- [Your organization](./organization.md)
- [Add-ons](./add-ons.md)
