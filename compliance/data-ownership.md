# Data ownership when a contract ends

Find out what happens to a person's and your organization's data when someone leaves, deletes their account, or your organization is deleted.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/compliance/data-ownership](https://docs.swarmix.ai/en/compliance/data-ownership).

Work done in your organization belongs to your organization. This page explains what stays and what goes when a person leaves, when a person deletes their account, and when your organization is deleted, and which exports you can take first.

## When a person leaves

When an org admin removes a member, or SCIM removes them:

- their shared work stays in the organization: projects, tasks, plans, knowledge and posts;
- their synced transcripts stay with the organization;
- the audit trail of their agent sessions stays until your retention period ends.

The person loses access to the organization. See [Members](../run/users/members.md).

## When a person deletes their account

Swarmix deletes the person's own data: their name and email, sign-in methods, devices, memberships, synced files, keys and preferences. Organizations that continue keep the person's shared work, shown as "Deleted User", their synced transcripts and the audit records. An organization where the person is the only member goes with the account. See [Account and your key](../work/settings/account.md).

## When your organization is deleted

An org admin deletes the organization when nobody else is in it. See [Your organization](../run/organization.md). When the organization is deleted, Swarmix:

- ends the subscription and the plugin billing;
- revokes SCIM tokens and agent tokens, cancels open invitations and turns off webhooks;
- deletes the files stored for the organization and their keys;
- deletes the organization's synced transcripts;
- stops the organization's Web Studio pods;
- marks the organization's other data as deleted: members, projects, agents, workstreams, tasks, knowledge, plans, policies and settings.

Nobody can open the marked data, and Swarmix doesn't restore it. The marked data stays in Swarmix Core's database. The agent audit trail stays until your retention period ends, then Swarmix Core deletes it.

> [!WARNING]
> **Export first**
> Take the exports you need before you delete the organization. After deletion, nobody in your organization can open its data.

## Exports you can take

| Export | Who | What it holds |
|---|---|---|
| **Export CSV** or **Export JSON** in **Agent Audit** | Org admins and members with **Audit access** | The agent audit trail, up to 10,000 events per export. See [Audit trail](./audit-trail.md) |
| **Export Your Data** in Studio | Each person, for their own account | Their profile, memberships, devices, their work in each organization, their own entries in the audit log, and their chats from Hive. See [Account and your key](../work/settings/account.md) |

Studio and the web dashboard have no export of a whole organization's projects, knowledge, tasks or settings.

To keep a complete audit record, export Agent Audit in parts: filter by date so each export stays under 10,000 events.

## How long records stay

| Record | How long |
|---|---|
| Agent audit trail | Your organization's period: 90 to 3,650 days. See [Risk & Audit](./risk-and-audit.md) |
| Synced transcripts | The period Swarmix sets for your organization; deleted with the organization |
| Accounts left without an organization | When Swarmix sets a period, deleted after it, with an email warning at least 7 days before |
| Chats on a person's computer | Until the person deletes them |

The full list of records: [What Swarmix records](./what-swarmix-records.md).

## FAQ

**Do a leaver's transcripts go with them?**

No. Synced transcripts stay with the organization when a person leaves or deletes their account. They go only when the organization is deleted.

**Can Swarmix restore a deleted organization?**

No.

**Does Export Your Data include the agent audit trail?**

No. The audit trail is kept in a separate store for your organization. Org admins and Audit access holders export it from **Agent Audit**.

**Can a member delete their audit records?**

No. The audit trail is append-only. Swarmix Core deletes events only at the end of the retention period.

## Related

- [What Swarmix records](./what-swarmix-records.md)
- [Your organization](../run/organization.md)
- [Account and your key](../work/settings/account.md)
