# Roles and permissions

Learn the organization roles, the project roles and audit access, and what each one lets a person do in Swarmix.

Read this page at [docs.swarmix.ai/en/overview/roles-and-permissions](https://docs.swarmix.ai/en/overview/roles-and-permissions).

Each person in Swarmix has a role in each organization they belong to, and a role in each project they work in. Pages in these docs show who can do a task with a line under the title, such as "Who can do this: **Org admin**".

## Organization roles

- **Org admin** runs the organization's settings: members, policies, the organization's AI providers, connections, sharing, branding, company plugins, Web Studio and API access.
- **Org member** uses Studio with their own settings, and works in the projects they belong to.
- **Audit access** lets a member read the audit log and the agent audit trail of each member, without the admin role. Organization admins grant it in the web dashboard. Admins have it already.

An organization keeps at least one admin. A person in several organizations has a role in each.

## Project roles

- **Project admin** manages the project: its members, agents, crews and settings.
- **Project editor** works in the project: starts tasks, chats with agents, creates workstreams and edits knowledge.
- **Project viewer** reads the project.

Inside a project, only the project role counts. An organization admin who isn't a member of a project has no rights in it. See [Project members and roles](../work/projects/members.md).

## What each role can do

| Task | **Org admin** | **Org member** | **Audit access** |
|---|---|---|---|
| Manage members and invitations | yes | no | no |
| Write policies | yes | no | no |
| Read the audit trail of each member | yes | no | yes |
| Create crew templates, agent roles, profiles and traits | yes | when a policy allows | no |

| Task | **Project admin** | **Project editor** | **Project viewer** |
|---|---|---|---|
| Manage the project's members and settings | yes | no | no |
| Add agents and crews | yes | no | no |
| Start tasks, chat with agents, edit knowledge | yes | yes | no |
| Read the overview, workstreams and agent chats | yes | yes | yes |

## Marks in Studio's settings

Studio's **Settings** marks sections by who controls them:

- **Admin**: only organization admins see the section.
- **Managed**: members see a reduced, read-only version, and only organization admins change it.
- **Personal**: the data and settings are yours alone, and your organization can't see them.

A setting that your organization's policy locks shows "Managed by your organization", and you can't change it. See [How policies work](../run/policies/how-policies-work.md).

## Where to change roles

- Organization roles and audit access: [Members](../run/users/members.md). Your identity provider can add and remove members through [SCIM provisioning](../run/users/scim.md).
- Project roles: the project's members, in [Project members and roles](../work/projects/members.md), or an organization admin in [Members](../run/users/members.md).
