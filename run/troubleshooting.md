# Troubleshooting

Find the cause of common problems that members report or admins see, and the page that fixes each one.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/troubleshooting](https://docs.swarmix.ai/en/run/troubleshooting).

Look up what a member reports or what you see, then follow the link for the fix. For problems a member solves alone, see [Help and troubleshooting](../work/help.md) in the Studio guide.

## Policies

| What you see | Likely cause | Fix |
|---|---|---|
| A policy has no effect | Distribution Mode is **Direct**, or Enforcement is **None** | [How policies work](./policies/how-policies-work.md) |
| Agents still call a tool you blocked | Enforcement is **None** or **Audit**. Under Audit, Hive records the call and lets it run | [Tools and external services](./policies/tools-and-services.md) |
| A member can't see a connection | A policy that reaches them sets **Allowed Connections** without it | [Tools and external services](./policies/tools-and-services.md) |
| An AI provider disappeared from a member's list | A policy that reaches them leaves it out | [AI provider and model rules in policies](./ai-providers/provider-rules-in-policies.md) |

## AI providers

| What you see | Likely cause | Fix |
|---|---|---|
| "No AI provider configured" | No default AI provider for your organization, the crew template or the member's policy | [How an agent's AI provider and model are chosen](./ai-providers/how-a-model-is-chosen.md) |
| A member's own key stopped working | Your organization gives a key for that AI provider, and Studio uses yours | [Keys and settings for all members](./ai-providers/keys-for-all-members.md) |
| A member's install of an AI provider fails | The install needs a command the card shows | [Installs and versions](./ai-providers/installs-and-versions.md) |

## Members and sign-in

| What you see | Likely cause | Fix |
|---|---|---|
| An invitation expired | Invitations last 7 days | Click **Resend** in **Pending Invitations**. See [Members](./users/members.md) |
| You can't remove a member | The member is an admin | Make them a member first. See [Members](./users/members.md) |
| A member signed in with single sign-on but didn't join | They used a shared sign-in provider, or their email domain isn't verified for your organization | [Single sign-on](./users/sso.md) |
| A SCIM removal failed | The person is the last admin of the organization or of a project | [SCIM provisioning](./users/scim.md) |
| SCIM didn't link an existing account | Linking needs a verified domain, or an account in your organization only | [SCIM provisioning](./users/scim.md) |
| An import added no one | The file had at least one error | [Import from a file](./users/import.md) |

## Connections, API access and external agents

| What you see | Likely cause | Fix |
|---|---|---|
| "No connector is active for this organization." | No connector add-on is active on the web dashboard's **Add-ons** page | [Connections](./connections.md) |
| A plugin says the provider isn't configured | No registration serves the plugin, or it's off or lacks the plugin's scopes | [API access](./api-access.md) |
| "Gateway inactive" | **Enable External Agents** is off on the web dashboard's Organization page | [External agents and MCP](./external-agents.md) |

## Knowledge and project brain

| What you see | Likely cause | Fix |
|---|---|---|
| "An organization admin must set this up first." | No registration in **API Access** serves the service | [Knowledge management](./knowledge.md) |
| Turning on people who may know fails | Knowledge Intelligence isn't on under **Experiments** | [Knowledge management](./knowledge.md) |
| Members get no chat summaries | The organization switch, a policy or the project's setting turns them off, or the member's assistant has no AI provider | [Project brain](./project-brain.md) |

## Add-ins and Web Studio

| What you see | Likely cause | Fix |
|---|---|---|
| People see **No Hub** next to your organization | Hub isn't on for your organization | [Add-ins and Hub](./add-ins-and-hub.md) |
| People say Office or Teams has no agent | No role has the add-in's switch on, or the agents with that role are in a crew | [Add-ins and Hub](./add-ins-and-hub.md) |
| Web Studio refuses members because of the limit | Swarmix sets how many pods run at once for your organization | [Set up Web Studio](./web-studio-and-pods/set-up-web-studio.md) |

## Installs and updates

| What you see | Likely cause | Fix |
|---|---|---|
| What's New shows no download buttons | Swarmix hasn't published a release for your server yet | [Install Studio on computers](./install/install-on-computers.md) |
| The uninstaller couldn't stop the background service | Hive was still running | Restart Windows, then delete the `.swarmix` folder in the user's folder |
| "Update check failed. Hive may not be connected." | Hive isn't connected | Restart Studio. See [Updates](./install/updates.md) |
| **Update required** at sign-in | The version is older than the minimum Swarmix set | [Updates](./install/updates.md) |

## Contact Swarmix

If a problem stays, open Help & Support in Studio, click **My Tickets**, then **New**, and send a support request. See [Help and troubleshooting](../work/help.md).

## Related

- [How policies work](./policies/how-policies-work.md)
- [Members](./users/members.md)
