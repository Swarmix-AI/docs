# Connections

Connect your organization to GitHub, Jira, Linear or ClickUp once, so project admins can sync their projects' tasks with your issue tracker.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/connections](https://docs.swarmix.ai/en/run/connections).

A connection links your organization to an issue tracker: GitHub, Jira, Linear or ClickUp. You add the account's credentials once. Project admins then connect their projects to it and choose which way tasks sync.

> [!NOTE]
> **Before you start**
> You need the organization admin role, the Swarmix Studio desktop app, and access to the web dashboard. Connectors need the Team plan or a higher one. Have a token or API key from the tracker ready.

```mermaid
flowchart LR
a["Web dashboard: activate the connector"] --> c["Studio: add the connection with the account's key"]
c --> p1["Project A: its repository or space"]
c --> p2["Project B: its repository or space"]
```

*You activate the connector and add the connection. Each project admin connects a project to it.*

## Activate a connector

1. In the web dashboard, open **Add-ons**.
2. Find the connector for your tracker, such as **Jira**, and click **Install**.
3. Click **Activate**.

If your plan doesn't include the connector, the page says which plan it needs.

## Add a connection

1. In Studio, open **Settings → Organization → Connections**.
2. Click **Add Connection**.
3. Choose the **Provider** and enter a **Connection Name**, such as "Jira Production".
4. Fill the fields under **Connection**. Each field says where to find the value in the tracker.
5. Fill **Defaults for projects** if most projects share a value. A project admin can change it for their project.
6. Click **Create & Test**.

Studio creates the connection and tests it with the tracker. If a required field is empty, the form lists it under "Still needed".

You can also add, test and delete connections in the web dashboard: open **Plugin Settings**, then the tracker's **Connections**.

## What each tracker asks for

| Tracker | Under Connection | Under Defaults for projects |
|---|---|---|
| GitHub | **Access Token** | **Repository Owner**, **Repository Name**, **Status Labels** |
| Jira | **Base URL**, **Email**, **API Token**, **Ticket types**, **Sub-task type** | **Space key** |
| Linear | **API Key** | **Team ID** |
| ClickUp | **API Key** | **List ID** |

Swarmix creates the webhook secret for each project itself, so you don't enter one.

## Connect a project

A project admin opens the project's integrations, picks your connection and chooses the direction: both ways, Swarmix to the tracker, or the tracker to Swarmix. See [Connect an issue tracker](../work/projects/project-admin.md).

## Test, change or delete a connection

- **Test** checks the connection with the tracker again and shows the error if it fails.
- **Edit** opens the form. Saved secrets show "Saved. Type a new value to replace it." Leave the field empty to keep the secret.
- **Delete** removes the connection. Project integrations that use it stop working.

In a browser tab, the section is view only.

## Best practices

- **Use a service account's token**, not a person's. The connection keeps working when that person leaves.
- **Give the token the least access the sync needs** in the tracker.
- **Name connections after the tracker and the site**, such as "GitHub Acme", so project admins pick the right one.

## FAQ

**Studio says "No connector is active for this organization."**

No connector is active yet. Activate one on the web dashboard's **Add-ons** page, then reload the section.

**A connection shows a blocked badge.**

A policy that reaches you limits the connections you can use. You can't test, open or delete a blocked connection. Check the **Connectors** category in your policies. See [Tools and external services](./policies/tools-and-services.md).

**How do I rotate the token?**

Create a new token in the tracker, click **Edit**, paste it into the token field and click **Update**. Then click **Test**.

## Related

- [Project admin](../work/projects/project-admin.md)
- [Tools and external services](./policies/tools-and-services.md)
