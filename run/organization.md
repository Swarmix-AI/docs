# Your organization

Keep departments apart in separate organizations, rename your organization, and delete it when you no longer need it.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/organization](https://docs.swarmix.ai/en/run/organization).

Your organization holds your members, projects, agents, policies and settings. This page covers keeping departments apart, renaming the organization, and deleting it.

## Keep departments apart

A person can belong to several organizations and switch between them in Studio. Each organization has its own members, projects, knowledge, policies and plan, and members of one organization don't see another organization's work.

If a department must keep its work apart, for example legal and research, ask Swarmix to create a second organization on your Swarmix server. People who work in both are members of both, with a role in each. See [Roles and permissions](../overview/roles-and-permissions.md).

Within one organization, use groups and policies to give departments different rules. See [Groups](./users/groups.md).

## Rename the organization

Swarmix renames organizations. Contact Swarmix with the new name.

## Delete the organization

You can delete an organization when you're its last person. People can't leave an organization on their own, so this is how the organization ends.

> [!WARNING]
> **Deleting can't be undone**
> The organization goes with its projects, agents, workstreams and files, and its subscription ends.

1. Remove the other people in **Settings → Members**. To remove an admin, make them a member first. See [Members](./users/members.md).
2. Open **Settings**, then **Danger Zone** under **System**.
3. Click **Delete organization**.
4. Type the organization's name exactly.
5. Click **Delete organization**.

If other people are still in the organization, the dialog says how many and asks you to remove them first.

When you delete the organization, Swarmix also:

- ends the subscription and the plugin billing with the billing provider;
- deletes the files stored for the organization, and their keys;
- cancels open invitations, revokes SCIM tokens and agent tokens, and turns off webhooks;
- stops the organization's Web Studio pods.

Studio then closes Settings and leaves the organization. If you belong to no other organization, Studio shows **Your account has no organization**, where you can create one or accept an invitation.

### Your personal organization

An account created through sign-up comes with a personal organization. You can't delete it from the **Danger Zone**: it goes when you delete your account. See [Account and your key](../work/settings/account.md).

## Best practices

- **Hand over work before you remove people.** Removed members lose access to the organization's projects.
- **Use groups and policies before a second organization.** A second organization means separate members, projects and plans.

## FAQ

**Can a member leave our organization?**

No. An organization admin removes them in **Members**.

**Can Swarmix restore a deleted organization?**

No.

## Related

- [Members](./users/members.md)
- [Usage and costs](./usage-and-costs.md)
