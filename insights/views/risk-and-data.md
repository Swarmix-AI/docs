# Risk & data

See what the AI agents did that carried risk, how people approved it, which permissions to change, and where sensitive data went.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/views/risk-and-data](https://docs.swarmix.ai/en/insights/views/risk-and-data).

**Risk & data** shows what the AI agents did in the period and how much of it carried risk: actions that change or delete things, approvals given without reading, tools with more access than they need, and sensitive data that reached AI providers or outside services. Security and compliance teams use it to decide what to follow up and which policies to tighten.

> [!NOTE]
> **Before you start**
> You need the organization admin role.

## Check the risk overview

The tiles at the top sum up the period:

- **Risk score**: one number for how risky the agents' actions were. It rises when agents take actions that could do real harm and no person approved them. Watch its direction across periods more than its value.
- **Unapproved high-risk actions**: high-risk actions that ran without a person's approval. Aim for zero.
- **Remote changes**, **Deletions** and **Programs run**: actions that changed things outside the computer, deleted something or ran a program.
- **Permission escalations**, **New tool connections** and **Broad permission rules**: changes that give agents more reach.
- **Covered by policy**: the share of sessions with an enforced policy.
- **Blocked (check unavailable)**: actions that didn't run because Hive wasn't available to check them.

**Daily risk trend** shows the risk score and the unapproved high-risk actions per day.

## Follow up alerts

**Alerts** lists what to follow up, most serious first. Some alerts come from one event, such as Data Shield finding a password where it shouldn't be. Others mean a team's last week broke clearly from its usual pattern, such as fewer finished tasks or longer waits.

## Find the riskiest tools

**Tool risk** shows each tool as a dot: further right, the agents used it more; higher up, the tool can do more harm; bigger, more risk in total. Red dots mark tools the agents used for risky actions without a person approving them. Start there.

**Riskiest tools** lists the same tools with where each comes from (built in, a plugin or an outside service), how often it failed and its total risk.

## Check how people approve

**Approvals** shows how people answer the agents' requests:

- **Approval rate**: how often people said yes.
- **Decided by rule**: how often a policy or saved rule decided without asking a person.
- **Approved without reading**: how often people approved risky actions in under 1.5 seconds, or in bulk.

Choose **Group by** to compare these measures across teams, projects or other groups.

A high share approved without reading means people click through requests. Consider requiring a decision at a lower risk level, or turning frequent safe requests into rules.

## Act on suggested permission changes

**Suggested permission changes** lists tools whose permissions no longer match how people use them:

- **Allow automatically**: people approve it at least 98% of the time, so the question only slows them down.
- **Block**: people deny it at least 80% of the time, so the agent should stop asking.
- **Remove access**: agents had access to it in many sessions and haven't used it in the last 30 days.

A tool needs enough use, 20 calls by default, before it gets a suggestion. Make the change in a policy. See [Tools and services](../../run/policies/tools-and-services.md).

## Test a policy before you enforce it

**Policy simulation** replays the agents' real actions against each policy you don't enforce yet, and shows what each would have blocked. Check it before you switch a policy from audit to enforced, to see what would stop working. See [How policies work](../../run/policies/how-policies-work.md).

## Follow sensitive data

- **Sensitive data exposure** shows the sensitive data the agents came across, such as personal details, passwords and account numbers, and how much of it Data Shield hid before the AI or its tools received it. Per AI provider, it shows the text sent, the findings and the sensitive share.
- **Sensitive data flow** follows sensitive data from left to right: its kind, where Data Shield found it, what passed it on (the model or a tool) and where it ended up (an AI provider, an outside service or the computer). Check the flows that end at outside services.

## FAQ

**What counts as a high-risk action?**

The risk a tool declares, or the default for its kind of tool when it declares none: low, medium, high or critical. Actions at high or critical are high-risk. See [How Hive checks agent actions](../../work/chats/how-hive-checks-agent-actions.md).

**Why does an action a rule allowed count as unapproved?**

Only a person's decision counts as approval for a high-risk action. A person's **Allow for this chat** counts as their decision.

**Why do I see only my own activity?**

The hosted services for aggregated values haven't reached your organization yet. See [What directors and managers can see](../what-leaders-can-see.md).

## Related

- [How the scores work](../how-scores-work.md)
- [Data Shield](../../security/data-shield.md)
- [How Hive checks agent actions](../../work/chats/how-hive-checks-agent-actions.md)
