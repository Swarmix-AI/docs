# Who can open these views

See who can open the organization views of Intelligence, and how a policy switches off or hides each view.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/access](https://docs.swarmix.ai/en/insights/access).

The six organization views of Intelligence (Teams, Offices, Effectiveness, Risk & data, Value and Board) are for organization admins. Members see only the four views of their own work. A policy can take views away from admins; it can't give them to members.

## Who sees which views

| Views | Org member | Org admin |
|---|---|---|
| Overview, Flow analysis, Sessions, Signals (their own work) | Yes | Yes |
| Teams, Offices, Effectiveness, Risk & data, Value, Board | No | Yes, unless a policy hides the view |

A director or manager who needs the organization views needs the organization admin role. That role also lets them change members, policies and AI providers. See [Roles and permissions](../overview/roles-and-permissions.md).

## Switch off or hide a view with a policy

A policy can hide a view, which removes it from the menu, or switch it off, which keeps it in the menu without its data. Hive refuses the data behind a view that is off.

**In the Swarmix web dashboard:**

1. Open **Policies** and the policy you want to change.
2. Under **Intelligence in Studio**, choose **Off** or **Hidden** for **Intelligence** (the whole panel, personal views included) or for one view: **Teams**, **Offices**, **Board**, **Effectiveness**, **Risk** or **Value**. **Session metrics** covers the risk pill at the top of chats.
3. Publish the policy. See [How policies work](../run/policies/how-policies-work.md).

**In Studio** (**Settings → Organization → Policies**), open **General → Feature Gates** and turn off **Visible** for **Show Intelligence**, an **Intelligence —** view, or **Intelligence — Chat session metrics**. Studio's editor can hide views; to switch one off, use the web dashboard.

When several policies reach a person, the most restrictive choice wins. When Intelligence is off for a person, Studio shows "Intelligence is switched off by your organization." in place of the views.

## Best practices

- Target a policy at the admins who don't need a view, such as hiding **Risk & data** from admins outside security, rather than changing it for the whole organization.
- Keep **Intelligence — Chat session metrics** shown for members who run agents that write files or use the network. The risk pill tells them when a chat turns risky.

## FAQ

**Can I give a manager the organization views without the admin role?**

Not in this version. The organization views follow the organization admin role.

**Does hiding Intelligence stop Hive from recording?**

No. The policy decides what Studio shows. What Hive records depends on each person's capture level. See [Choose what Intelligence records](../work/intelligence/capture-levels.md).

**Why does an admin still see a view I switched off?**

Another policy may reach them with a different choice, or the policy hasn't reached their computer yet. Check **Who this reaches** on the policy.

## Related

- [What directors and managers can see](./what-leaders-can-see.md)
- [How policies work](../run/policies/how-policies-work.md)
- [Roles and permissions](../overview/roles-and-permissions.md)
