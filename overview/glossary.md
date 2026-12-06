# Glossary

Look up the terms Swarmix Studio and these docs use, with a short definition and a link to the page that explains each one.

Read this page at [docs.swarmix.ai/en/overview/glossary](https://docs.swarmix.ai/en/overview/glossary).

The terms Swarmix Studio and these docs use, in alphabetical order. Each entry links to the page that explains it.

## A

**Add-ins**: Swarmix inside Word, Excel, PowerPoint, Microsoft Teams, a web browser and VS Code. An add-in has no agent of its own: it connects to your Studio and its agents. See [How the add-ins work](../work/add-ins/how-add-ins-work.md).

**Agent**: an AI assistant that works in a project, such as Claude Code, Codex or Goose. Each agent has a role, an AI provider and model, and a working folder. A **solo agent** is one you chat with directly. See [Agents](../work/agents/agents.md).

**Agent Audit**: the page of the Swarmix web dashboard where org admins and members with Audit access read the agent audit trail. See [Audit trail](../compliance/audit-trail.md).

**Agent audit trail**: the record of each agent session in your organization: the configuration it started with, each tool call, the decision on it and what came of it. See [Audit trail](../compliance/audit-trail.md).

**Agent role**: what an agent may do: its profile, tools, folders and plugins. See [Crew templates, agent roles, profiles and traits](../run/policies/agent-configuration.md).

**AI provider**: the service or program that runs your agents' models, for example Claude Code, Claude API or OpenAI Codex. See [AI providers](../work/settings/ai-providers.md).

**Approval card**: the request Studio shows when an agent's tool call needs your decision. See [Approving agent actions](../work/chats/approvals.md).

**Artifacts**: your files in a project: the files you give agents and the files agents and plugins make for you. Only you see your artifacts. See [Artifacts](../work/project-information/artifacts.md).

**Assistant**: Studio's own helper. It starts tasks, helps you find your way in Studio and drafts workflows. See [Assistant](../work/settings/assistant.md).

**Audit access**: a grant that lets a member read the audit log and the agent audit trail without the admin role. See [Roles and permissions](./roles-and-permissions.md).

**Audit log**: Swarmix Core's record of admin and account actions in your organization, such as members invited, policy changes and sign-ins. See [What Swarmix records](../compliance/what-swarmix-records.md).

**Authorization**: access you give a plugin to one of your own accounts, for example your Microsoft account for the Microsoft Teams plugin. See [Authorizations](../work/settings/authorizations.md).

## B

**Board**: the project's tasks. Each task has an owner, the person accountable for the outcome, and can name an agent that works on it. See [Board](../work/project-information/board.md).

## C

**Capture level**: how much Hive records about your work with agents for Intelligence. You choose it for each organization. See [Choose what Intelligence records](../work/intelligence/capture-levels.md).

**Chat**: Swarmix uses the word in several places:
- a **chat** is where you work with a solo agent or a crew. See [Chat with an agent](../work/chats/chat-with-an-agent.md);
- **Chat & handoffs** is the channel of a project's people. Agents don't read it. See [Chat & handoffs](../work/chats/chat-and-handoffs.md);
- **Chat view** is one of Studio's two layouts. See [Project view and Chat view](../work/get-started/project-view-and-chat-view.md);
- a **workstream** is where a project's agents work on one line of work. See [Workstreams](../work/projects/workstreams.md).

**Chat summary**: a draft your assistant writes when you finish a project chat: its decisions, deliverables, tasks and open questions. Only what you approve joins the project brain. See [Chat summaries](../work/project-information/chat-summaries.md).

**Choice**: a task you started from Start a task, saved with its agent or crew and instructions so you can repeat it. Shared with colleagues, a choice becomes an **idea**. See [Choices and team ideas](../work/projects/choices-and-team-ideas.md).

**Cloud Studio**: the name some screens use for Web Studio.

**Company plugin**: a Studio plugin your organization builds and publishes for its own members. See [Company plugins](../run/company-plugins.md).

**Connection**: a link from your organization to an issue tracker: GitHub, Jira, Linear or ClickUp. See [Connections](../run/connections.md).

**Crew**: a group of a project's agents that work together in one chat, with a lead. See [Crews](../work/agents/crews.md).

**Crew template**: the organization's definition a crew is made from: a set of agents, each with a role, and one of them the lead. See [Crew templates, agent roles, profiles and traits](../run/policies/agent-configuration.md).

## D

**Data Shield**: replaces sensitive values, such as email addresses, phone numbers or API keys, with tokens on the computer before a request reaches an AI provider. See [Data Shield](../security/data-shield.md).

**Declared risk**: the risk level a tool declares for itself: low, medium, high or critical. The audit trail marks a risk declared by the tool's own server as unverified. See [Audit trail](../compliance/audit-trail.md).

## E

**Escrow key**: your organization's copy of the key for synced transcripts. With it, org admins can open a member's transcript with a stated reason. See [Transcript Sync](../work/settings/transcript-sync.md).

**External agent**: an AI tool that runs outside Studio, such as Claude Code, Codex CLI or Cursor, connected through Swarmix to work as one of a project's agents. See [External agents and MCP](../run/external-agents.md).

**External MCP server**: an outside server, such as a vendor's service or your own, whose tools your organization registers for its agents. See [External agents and MCP](../run/external-agents.md).

## G

**Group**: a set of members of your organization. Policies, external MCP servers and Web Studio use groups to reach the right people. See [Groups](../run/users/groups.md).

## H

**Handoff**: work one person hands to a colleague in Chat & handoffs: what is done, what changed and what is left. The colleague can pass it on to an agent. See [Chat & handoffs](../work/chats/chat-and-handoffs.md).

**Hive**: the Swarmix service beside Studio on each computer and in each Web Studio pod. Hive holds the sign-in, checks agents' tool calls against the policy, masks data with Data Shield and records the audit trail. See [Hive](../security/hive.md).

**Hub**: Swarmix's cloud relay between the add-ins and each person's Hive. See [Add-ins and the Hub](../run/add-ins-and-hub.md).

## I

**Intelligence**: Studio's views of how people work with AI agents: sessions, models, tools, costs and risks. Each person sees their own work; org admins see figures summed up for the organization. See [How Intelligence works](../work/intelligence/how-intelligence-works.md).

## K

**Knowledge Assistant**: answers a question from what you can read in your organization, and cites its sources. See [Knowledge Assistant](../work/knowledge/knowledge-assistant.md).

**Knowledge Center**: the documents a project shares, read by its members and its agents. See [Knowledge Center](../work/knowledge/knowledge-center.md).

## L

**Lead**: the agent of a crew that reads your messages, gives each piece of work to the right agent and reports back to you. See [Crews](../work/agents/crews.md).

## M

**MCP**: the Model Context Protocol, the way agents call tools on servers. See [External agents and MCP](../run/external-agents.md).

**Memo**: a short note on a project plan, such as a gap the agents found. See [Project plan](../work/project-information/plan.md).

**My Workspace**: your own project in each organization. See [Status and My Workspace](../work/projects/status-and-my-workspace.md).

## O

**Organization**: your company in Swarmix: its members, projects, agents, policies and settings. See [Your organization](../run/organization.md).

**Organization chart**: the units people belong to, where they work and labels of your own. Groups use it to choose people. See [Organization chart](../run/users/organization-chart.md).

## P

**Permission mode**: the chat setting that decides when an approval card reaches you, such as **Ask Everything**, **Accept Edits** or **Plan first**. See [How Hive checks agent actions](../work/chats/how-hive-checks-agent-actions.md).

**Placement**: where your organization's pods run, such as Swarmix's shared pods or a region. See [Placement and regions](../run/web-studio-and-pods/placement-and-regions.md).

**Plan first**: a mode in which an agent plans before it acts and waits for your approval of the plan. See [Approving agent actions](../work/chats/approvals.md).

**Plugin**: an extension for Studio or for Swarmix Core, for example a connector to GitHub or Jira. See [What Swarmix is](./what-is-swarmix.md).

**Pod**: your own workspace on Swarmix's servers, where Studio, Hive and your agents run for Web Studio. See [How Web Studio works](../work/web-studio/how-web-studio-works.md).

**Policy**: a set of rules for your organization's members: AI providers and models, tools and plugins, Data Shield and audit settings, and more. See [How policies work](../run/policies/how-policies-work.md).

**Preset**: the kind of work for a workstream, with a description, a priority and rules for the agents. See [Workstream presets](../work/projects/workstream-presets.md).

**Profile**: two meanings. An agent's profile is its instruction set: base instructions plus traits. See [Crew templates, agent roles, profiles and traits](../run/policies/agent-configuration.md). A person's profile says which units they belong to, where they work and their tags. See [People profiles](../run/users/people-profiles.md).

**Project**: the work of a group of colleagues and their agents, with its workstreams, board, plan and knowledge. See [Your first project](../work/get-started/first-project.md).

**Project admin, editor, viewer**: the three project roles. See [Project members and roles](../work/projects/members.md).

**Project brain**: what a project knows about itself: a timeline of what happened, what was decided and what waits on whom. Studio gives agents a short brief of it. See [Project brain](../work/projects/project-brain.md).

**Project plan**: the plan agents write for a workstream: phases, items and gates. You follow it and approve it. See [Project plan](../work/project-information/plan.md).

**Project view**: Studio's layout with one project at a time and up to three screens. See [Project view and Chat view](../work/get-started/project-view-and-chat-view.md).

**Projects folder**: the folder on your computer where Swarmix keeps each project's artifacts and files. See [Projects folder](../work/settings/projects-folder.md).

## R

**Reference**: a pointer to a document, task, file or part of the plan inside a message. Type **@** to add one. See [References](../work/chats/references.md).

## S

**Saved rule**: your **Always Allow** or **Always Deny** answer to an approval card. It applies to the agent's later chats. See [Approving agent actions](../work/chats/approvals.md).

**SCIM**: lets your company's identity provider add and remove your organization's members. See [SCIM](../run/users/scim.md).

**Screen**: in Project view, each open project sits on its own screen, with its own tabs and running agents. See [Screens](../work/projects/screens.md).

**Sign-in account**: an account you sign in to Swarmix with, such as Google, Microsoft or GitHub. See [Sign-in accounts](../work/settings/sign-in-accounts.md).

**Single sign-on (SSO)**: your members sign in to Swarmix with your company's identity provider. See [Single sign-on](../run/users/sso.md).

**Start a task**: starts work from a description. Studio's assistant picks the agent or crew and writes its instructions. See [Start a task](../work/projects/start-a-task.md).

**Swarmix Bridge**: lets the agents in a member's Web Studio work in folders on the member's own computer. See [Members' computers](../run/users/members-computers.md).

**Swarmix Core**: the server. It holds the organization, its members, projects, policies and knowledge, and keeps the audit records. See [How the parts connect](./how-the-parts-connect.md).

**Swarmix Studio**: the desktop application for projects, agent chats and reviews of agent work, on Windows, macOS and Linux. See [Install Swarmix Studio](../work/get-started/install-studio.md).

## T

**Timeline**: the project brain's list of what happened in a project. See [Project brain](../work/projects/project-brain.md).

**Tool call**: an agent's request to use a tool: read or write a file, run a command, search, or call a plugin or server. Hive checks each tool call. See [How Hive checks agent actions](../work/chats/how-hive-checks-agent-actions.md).

**Trait**: one piece of instruction for agents: a persona, a skill, a constraint, a workflow or a hook. See [Crew templates, agent roles, profiles and traits](../run/policies/agent-configuration.md).

**Transcript Sync**: keeps the transcripts of your agent chats in Swarmix's storage, encrypted on your computer before upload. See [Transcript Sync](../work/settings/transcript-sync.md).

## W

**Web dashboard**: your Swarmix server's pages in a browser, where admins set policies and read Agent Audit, and where you download Studio from **What's New**. See [How policies work](../run/policies/how-policies-work.md).

**Web Studio**: Swarmix Studio in a browser, for selected users. Studio, Hive and your agents run in your own pod. Some screens call it "cloud Studio". See [How Web Studio works](../work/web-studio/how-web-studio-works.md).

**Workstream**: a line of work in a project, such as a planning round, a review or a discussion. Each workstream has a goal, instructions for the agents and a lead. See [Workstreams](../work/projects/workstreams.md).
