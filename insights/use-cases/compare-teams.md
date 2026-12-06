# Compare how teams use AI

Compare teams on how much they use AI, how well their AI work goes, and how safely their agents act, to decide where to help.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/use-cases/compare-teams](https://docs.swarmix.ai/en/insights/use-cases/compare-teams).

Teams adopt AI at different speeds and in different ways. Comparing them shows which teams get good results you can share, and which need training, a different agent setup or other policies.

> [!NOTE]
> **Before you start**
> You need the organization admin role. Teams come from your organization chart in Swarmix Core.

## Compare use

1. Open **Intelligence → Teams** and choose a period, such as **30D**.
2. Read **Team comparison (by cost)** for the teams that use AI most.
3. Click a team. Compare its active people, sessions and tool calls with another team's.
4. Check **Top tools** for each team to see what their agents do.

## Compare results

1. Open **Intelligence → Effectiveness**.
2. Choose **Group by → Team**.
3. On **Work effectiveness**, find the teams in the top left (more work finished at a reasonable cost, few obstacles) and those in the lower right.
4. For a team in the lower right, click its dot and read **Friction by source**: agent, governance or task.

## Compare safety

1. Open **Intelligence → Risk & data**.
2. In **Approvals**, choose **Group by → Team**, then switch between **Approval rate**, **Decided by rule** and **Approved without reading** to compare how each team answers its agents.
3. Check **Alerts** for teams whose last week broke from their usual pattern, such as fewer finished tasks or longer waits.

## Decide what to do

| What you see | What to try |
|---|---|
| High governance friction and long **Approval wait** | Check **Suggested permission changes** in Risk & data and turn frequent safe approvals into rules |
| High agent friction (errors, repeated attempts) | Review the team's agent profiles and tools |
| Unapproved high-risk actions | Require a person's decision from a lower risk level in the team's policy |

## Related

- [Teams](../views/teams.md)
- [Effectiveness](../views/effectiveness.md)
- [Risk & data](../views/risk-and-data.md)
