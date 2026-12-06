# What Swarmix is

A workspace where colleagues work on shared projects, each with their own AI agents.

Read this page at [docs.swarmix.ai/en/overview/what-is-swarmix](https://docs.swarmix.ai/en/overview/what-is-swarmix).

Swarmix is a workspace for shared projects. It is the AI adoption solution for Enterprise. Colleagues work together in a project, and each person works with their own AI agents. You can hand a piece of work to an agent or to a crew of agents.

Each agent runs on its own model. IT approves a list of models, and each agent uses a model from that list. A crew can therefore include a security reviewer, a compliance expert and a contract analyst, each with its own AI provider, model and instructions.

## The parts of Swarmix

**Swarmix Studio**

The desktop application for projects, agent chats and reviews of agent work.

**Web Studio**

Swarmix Studio in a browser, available to selected users.

**Hive**

A service next to Studio on each computer. Hive holds the sign-in, checks agent tool calls against the company's policy and masks sensitive data in requests to AI providers.

**Swarmix Core**

The server. Core holds the organization, its members, projects, policies and knowledge, and keeps the audit records.

**Hub**

A relay that connects the add-ins to a person's Hive.

**Add-ins**

Swarmix inside Office, Microsoft Teams, a web browser and VS Code.

**Plugins**

Extensions for Studio and for Core, for example connectors to GitHub, Jira, Linear and ClickUp.

**Pods**

The cloud machines that run Web Studio, one pod for each person.

[How the parts connect](./how-the-parts-connect.md) shows them in one diagram.

## For medium and large enterprises

In a larger company, internal teams build tools for their colleagues: plugins, and MCP servers that open the company's services and APIs to agents. Each new tool also needs a user interface, a way onto each computer, sign-in, access rules and records of its use. Swarmix provides those parts, so your teams can spend their time on what the tool does for the company.

Your teams deliver a tool in one of two ways:

- **A Studio plugin.** Publish it as a company plugin. Only your members see it and can install it, and you publish each version as a release. See [Company plugins](../run/company-plugins.md).
- **An MCP server.** Register it in Swarmix, and your members' agents can call its tools. You can limit the server to groups of people. See [External agents and MCP](../run/external-agents.md).

Your people then use the tool in Swarmix Studio, next to their projects and agents.

Swarmix gives IT and security teams these controls over each tool:

- **Identity.** People sign in through your identity provider, and SCIM creates and removes their accounts. See [Single sign-on](../run/users/sso.md) and [SCIM provisioning](../run/users/scim.md).
- **Policies.** A policy decides which AI providers, models, tools and plugins each group of people can use. You can roll a policy out with Enforcement set to **Audit**, which records what it would block, and switch to **Enforced** later. See [How policies work](../run/policies/how-policies-work.md).
- **Checks on each computer.** Hive checks each agent tool call against your policies, and Data Shield masks sensitive data before a request reaches an AI provider. See [Hive on each computer](../security/hive.md) and [Data Shield](../security/data-shield.md).
- **Deployment.** IT installs Swarmix Studio silently with its device management tool, such as Microsoft Intune, and controls updates with a policy. See [Managed installs](../run/install/managed-installs.md).
- **Records.** Swarmix Core records each agent session, with each tool call and who decided it. See [Audit trail](../compliance/audit-trail.md).
- **Cost.** Leaders compare AI spend across departments and AI providers. See [Report AI spend by department](../insights/use-cases/ai-spend-by-department.md).

Your organization can also add an AI provider of its own, such as a model your company hosts. See [Your own AI providers and models](../run/ai-providers/own-providers-and-models.md).

## Pages for each reader

**[Work together](../work/get-started/install-studio.md)**

For people who work in projects with colleagues and agents.

**[Insights for leaders](../insights/what-leaders-can-see.md)**

For directors and managers who compare how teams use AI, what it costs and what it delivers.

**[Run Swarmix](../run/rollout/how-a-rollout-works.md)**

For IT managers who roll out Swarmix and set its policies.

**[Compliance](../compliance/what-swarmix-records.md)**

For compliance officers who check what Swarmix records and who decided what.

**[Security & data](../security/what-each-part-sends-and-stores.md)**

For data and security teams who review what each part sends and stores.
