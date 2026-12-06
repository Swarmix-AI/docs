# Effectiveness

See how much of your organization's AI work reaches its goal, at what cost, and what gets in the way, by team, project or kind of task.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/views/effectiveness](https://docs.swarmix.ai/en/insights/views/effectiveness).

**Effectiveness** shows how well AI work gets done: how often it reaches its goal, what a finished result costs, how much money goes to work that fails, and what slows people and agents down. Use it to find the teams, projects or kinds of task where AI work struggles.

> [!NOTE]
> **Before you start**
> You need the organization admin role.

## Choose how to group the work

At the top of the view, choose **Group by**: **Team**, **Department**, **Office**, **Project**, **Agent profile** or **Task class**. Task class is the kind of task: the agent profile plus how complex the first request of the session was.

## Find the groups that struggle

**Work effectiveness** places each group on a chart:

- **Higher up**: the group finishes more of its AI work at a reasonable cost.
- **Further right**: the group runs into more obstacles, such as errors, repeated attempts, blocked actions and waits for approval.
- **Bigger dot**: more sessions.

Aim for the top left. The dashed lines mark the middle of your organization. Click a dot to focus the view on that group; click **Show all** to return.

## Read the figures

The table below the chart lists each group's figures side by side:

- **Completion**: how often the work reached its goal.
- **Effectiveness**: a score from 0 to 1 for whether the work reached its goal, at what cost and how smoothly.
- **Friction**: a score from 0 to 1 for how much got in the way. **Friction by source** splits it into the agent (errors, repeated attempts, refusals), governance (blocked actions, approval waits) and the task (more exchanges than usual, stalls).
- **Autonomy**: how often your rules cleared the agents' actions without asking a person.
- **Cost / outcome** and **Waste**: what one finished result costs, and the money spent on abandoned or failed work and on repeated attempts.
- **Turns**: the typical number of exchanges compared with what the same kind of task usually takes.
- **Approval wait**: the share of work time the agents spent waiting for a person.

How each score is computed: [How the scores work](../how-scores-work.md).

## See how sessions ended and where money went

**How finished sessions ended** counts sessions from started to productive to their end:

- **Completed**: the work reached its goal.
- **Partial**: the work stopped after some useful change.
- **Abandoned**: the work stopped without a useful change, or sat idle for a day.
- **Crashed**: the agent failed.

**Spend breakdown** splits the period's spend into money on completed work, wasted spend, repeated attempts and cache savings.

## Best practices

- When the completed share falls, look into it first: open the groups lowest on the chart.
- Check **Friction by source** before you act. Governance friction points to policies and approval steps; agent friction points to the agent's setup or tools; task friction points to work that takes longer than usual.
- Use **Approval wait** with [Risk & data](./risk-and-data.md): its suggested permission changes show which approvals people grant almost each time.

## FAQ

**Why does a group show a dash?**

A dash means there is no data yet for that figure, for example Autonomy when no action needed a decision, or Effectiveness while sessions are still running.

**Why do one-message sessions not count?**

Sessions with fewer than two messages are left out of the outcome and effectiveness figures.

**Why do I see only my own activity?**

The hosted services for aggregated values haven't reached your organization yet. See [What directors and managers can see](../what-leaders-can-see.md).

## Related

- [How the scores work](../how-scores-work.md)
- [Value](./value.md)
- [Compare how teams use AI](../use-cases/compare-teams.md)
