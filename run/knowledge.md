# Knowledge management

Turn on Knowledge Intelligence, people who may know, other services, the assistant's tools and members' own chats for your organization.

Read this page at [docs.swarmix.ai/en/run/knowledge](https://docs.swarmix.ai/en/run/knowledge).

Organization admins set up knowledge management in a few steps. Knowledge Intelligence turns on the full search. The Knowledge Assistant's settings then add people who may know, other services, tools from other services and members' own chats.

> [!NOTE]
> **Before you start**
> You need the organization admin role. Most steps are in Studio's **Settings → Extensions → Knowledge Assistant**, which shows the organization's switches to organization admins. The same switches are also in the Swarmix web dashboard.

## Turn on Knowledge Intelligence

1. In the Swarmix web dashboard, open **Experiments**.
2. Find **Knowledge Intelligence** and click **Enable**.

Knowledge Intelligence indexes your organization's documents, project timelines, project chats, tasks and plan items, and searches them by words and by meaning. People who may know and other services need it too. Without it, the Knowledge Assistant searches the words of documents only.

Indexing a large organization takes a while. The search works meanwhile and finds documents by their words. If **Knowledge Intelligence** shows under "Not available for your plan", contact Swarmix.

In the web dashboard's **Knowledge Intelligence** settings, keep **Use Swarmix Server** under **Embedding Provider**. With **Use your own Ollama**, the Knowledge Assistant finds results by their words only.

## Turn on people who may know

1. Open **Settings → Extensions → Knowledge Assistant**.
2. Under **People who may know**, turn on **Suggest people from other projects**.
3. To keep private projects out, turn off **Include private projects**.

People who may know starts off. **Include private projects** starts on. Each member can ask 30 questions a day that look for people, and project admins can take their own project out. See [People who may know](../work/knowledge/people-who-may-know.md).

## Offer Microsoft 365, Teams and Google Drive

Members can add Microsoft 365 files (OneDrive and SharePoint), Teams messages and Google Drive to their questions, each with their own sign-in. For each service, register an app with the provider and add it in **API Access**, with these permissions as its **Permitted Scopes**:

| Service | Permissions |
|---|---|
| Microsoft 365 files | `Files.Read.All`, `Sites.Read.All`, `openid`, `offline_access`, `email` |
| Teams messages | `Chat.Read`, `ChannelMessage.Read.All` (needs admin consent in Microsoft Entra), `openid`, `offline_access`, `email` |
| Google Drive | `https://www.googleapis.com/auth/drive.readonly`, `openid`, `email` |

- Use one Entra app for files and one for Teams.
- For Google Drive, your organization registers its own Google app. `drive.readonly` is a Google restricted scope: an Internal app in your Google Workspace needs no Google verification, an External app does.
- The redirect URI of each app is `https://<your Swarmix API host>/api/auth/integrations/callback`.
- Members with a Microsoft 365 Copilot licence are searched through Copilot Retrieval, the others through Microsoft Search.

The Swarmix server searches each service live and keeps none of the results. The tokens stay on the server.

## Give the assistant tools from other services

The Knowledge Assistant can use your organization's external MCP servers, such as a company wiki, through an agent role.

1. Open **Settings → Extensions → Knowledge Assistant**.
2. Under **Tools from other services**, choose a role in **Use the services of this role**.

The assistant may then use the external servers and tools that the role allows, with each member's own sign-in. Your organization's risk rules apply: when a call needs approval, the member sees an approval card in the assistant's answer. **None** gives the assistant no tools from other services. Deleting the role removes its tools from the assistant; Studio warns before you delete it.

## Allow or forbid members' own chats

Members can let the Knowledge Assistant search their own chats with agents. Their chats stay where they are kept and don't reach the Swarmix server. The organization holds only the switch.

1. Open **Settings → Extensions → Knowledge Assistant**.
2. Under **Members' own chats**, turn **Members can search their own chats** on or off.

The switch starts on. Turned off, no member can search their chats, and each member's index for your organization is deleted. See [Search your own chats](../work/knowledge/search-your-chats.md).

## Get the Knowledge Assistant to members

Members install **Knowledge Assistant** from Studio's **Marketplace**. If your organization's **Plugin Policy** in the web dashboard is **Allowlist Only**, approve the plugin there first. See [Knowledge Assistant](../work/knowledge/knowledge-assistant.md).

## FAQ

**Why does turning on people who may know fail?**

People who may know needs Knowledge Intelligence. The change fails with "Knowledge intelligence is not active in this organization" until you enable Knowledge Intelligence under **Experiments**.

**Members see "An organization admin must set this up first." What is missing?**

Your organization offers the service, but no app registration in **API Access** serves it yet. Add the registration with the permissions above.

**What does the Swarmix server store about questions?**

No question text and no results. It keeps how many results each source gave and how long it took, today's count of people questions for each member, and the weekly count of suggestions for each project.

## Related

- [Knowledge Assistant](../work/knowledge/knowledge-assistant.md)
- [What the assistant searches](../work/knowledge/what-the-assistant-searches.md)
- [Knowledge Intelligence](./knowledge-intelligence.md): the health report, suggested documents, categories and tags
- [Project brain](./project-brain.md): the project timeline and chat summaries
