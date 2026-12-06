# Teams

Rank your teams by AI cost and open one team to see its activity, daily trend and the tools its agents use most.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/views/teams](https://docs.swarmix.ai/en/insights/views/teams).

**Teams** compares your teams' use of AI: how much each one spends, how active it is, and which tools its agents rely on. Use it to see where AI spend goes and which teams may need help or a different setup.

> [!NOTE]
> **Before you start**
> You need the organization admin role. Teams and departments come from your organization's structure in Swarmix Core. See [Organization chart](../../run/users/organization-chart.md).

## Compare teams by cost

1. Open **Intelligence → Teams**.
2. Choose a period at the top.
3. Read **Team comparison (by cost)**: the teams ranked by their AI cost in the period.
4. To compare teams within one department, choose it in the filter that shows **All departments**.

## Look at one team

Click a team in the comparison. The view fills in for that team:

- **Team detail**: active people, sessions, turns (messages exchanged with agents), cost, tool calls and Data Shield findings.
- **Team daily trend**: sessions and cost per day.
- **Top tools**: the tools the team's agents used most.

To see the risks behind a team's tool calls and Data Shield findings, open [Risk & data](./risk-and-data.md).

## Best practices

- Compare cost with sessions, not on its own. High spend with many active people points to wide use; high spend with few people points to heavy use by a few.
- Look at **Top tools** before you change a team's policy. It shows which tools a block would affect.
- Follow a team's daily trend after a rollout or a training session to see whether use picks up.

## FAQ

**Why is a team missing?**

A team appears when its people worked with agents in the period. A person needs a place in your organization chart to count for a team. See [People profiles](../../run/users/people-profiles.md).

**Why do Friction, Readability and Tone show 0 or no data?**

These figures come from analysing message text on each person's computer. In this version, Hive doesn't run that analysis.

**Why do I see only my own activity?**

The hosted services for aggregated values haven't reached your organization yet. See [What directors and managers can see](../what-leaders-can-see.md).

## Related

- [Compare how teams use AI](../use-cases/compare-teams.md)
- [Effectiveness](./effectiveness.md)
- [Offices](./offices.md)
