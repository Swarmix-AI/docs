# Members

Invite people to your organization, give them projects and roles, remove them, and build groups of people for policies.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/users/members](https://docs.swarmix.ai/en/run/users/members).

As an organization admin, you decide who is in your organization, which projects each person works in, and with which role. You also build groups of people, which policies and other settings use to reach the right members.

> [!NOTE]
> **Before you start**
> You need the organization admin role, and the Studio desktop app or the Swarmix web dashboard. Web Studio shows members view only.

## Open Members

In Studio, open **Settings → Organization → Members**. The list shows each member with their organization role. Click a member to see their projects and project roles.

In the web dashboard, the same list is under **Organization**.

## Invite people

1. In **Members**, click **Invite**.
2. Under **Email addresses**, enter one or more addresses. Press Enter, a comma or a space after each, or paste several.
3. Under **Role**, choose **Member** or **Admin**.
4. Click the send button. It counts the invitations, for example **Send 2 Invitations**.

An invitation gives access to the organization only. After a person accepts, add them to projects.

Each invitation stays valid for 7 days. **Pending Invitations** lists the invitations not accepted yet. Click **Resend** to send one again, at most every 5 minutes, or **Cancel** to withdraw it. A person who already has a Swarmix account signs in to accept.

## Add a member to projects

1. In **Members**, click the member.
2. Click **Add to project**, choose the project and a role: **Viewer**, **Editor** or **Admin**.
3. Click **Add**.

To change a project role, click the role badge next to the project. To take the member off a project, click the remove icon on its row. You can't change a project marked `fixed` here. Project admins also manage their project's members, as described in [Project members and roles](../../work/projects/members.md).

## Change a member's organization role

Click the member's role badge and choose **Member** or **Admin**. You can't change your own role. An organization keeps at least one admin, so the last admin's role stays fixed.

## Remove a member

1. In **Members**, click the remove icon on the member's row.
2. Confirm. The person loses access to the organization's projects.

You can remove members only. To remove an admin, make them a member first. A person can't leave an organization on their own. An admin removes them.

## Let a member read the audit trail

**Audit access** lets a member read the audit log and the agent audit trail of each member, without making them an admin. Admins have it already.

1. In the web dashboard, open **Organization**.
2. In the members table, click **Grant audit access** on the member's row.

The member's row then shows **Audit access**. Click **Revoke audit access** to take it back.

## Group people

Groups choose people for policies, external MCP servers and Web Studio. A rule group follows your [organization chart](./organization-chart.md), and a list group holds people you pick by hand. See [Groups](./groups.md).

## Best practices

- **Invite as Member, then add projects.** Give the Admin role only to the people who run the organization's settings.
- **Give Audit access to compliance staff** instead of the Admin role.

## FAQ

**Why can't I remove a member?**

The member is an admin. Make them a member first, then remove them.

**An invitation has expired. What do I do?**

Click **Resend** in **Pending Invitations**. The person gets a new link, valid for 7 days.

**Why can't I change members in Web Studio?**

Web Studio shows members view only. Use the Studio desktop app or the web dashboard.

**Can an identity provider manage members?**

Yes. With SCIM, your identity provider creates, updates and removes members. See [SCIM provisioning](./scim.md).
