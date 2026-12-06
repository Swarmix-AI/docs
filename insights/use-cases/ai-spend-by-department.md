# Report AI spend by department

Put together a report of AI spend per department and team, with where money goes to waste and which AI providers receive it.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/use-cases/ai-spend-by-department](https://docs.swarmix.ai/en/insights/use-cases/ai-spend-by-department).

Finance and department heads often ask what AI costs each department and whether the money is well spent. Three organization views answer it: **Teams** for cost per team, **Effectiveness** for what a finished result costs and what goes to waste, and **Offices** for the split by AI provider.

> [!NOTE]
> **Before you start**
> You need the organization admin role. Departments and teams come from your organization chart in Swarmix Core. See [Organization chart](../../run/users/organization-chart.md).

## Get the cost per team

1. Open **Intelligence → Teams**.
2. At the top, choose the period of your report, such as **3M**.
3. In the filter that shows **All departments**, choose a department. **Team comparison (by cost)** ranks the department's teams by AI cost.
4. Click a team to see its sessions, active people and daily cost trend.

Repeat for each department.

## Add what the spend achieved

1. Open **Intelligence → Effectiveness**.
2. Choose **Group by → Department**.
3. In the table, read **Cost / outcome** (what one finished result costs) and **Waste** (money spent on abandoned or failed work and on repeated attempts) for each department.
4. Read **Spend breakdown** for the whole organization: money on completed work, wasted spend, repeated attempts and cache savings.
5. Click a department on the chart to focus **How finished sessions ended** and the trend on it.

## Show which providers receive the money

1. Open **Intelligence → Offices**.
2. Click an office. **Spend by AI provider** splits its spend by provider.

## What to put in the report

- Cost per department and per team for the period, with the daily trend of the largest ones.
- Cost per finished result and waste per department, from Effectiveness.
- The split by AI provider, from Offices.
- One action per department where waste is high, such as reviewing the setup of the agents behind most abandoned sessions.

## Related

- [Teams](../views/teams.md)
- [Effectiveness](../views/effectiveness.md)
- [Offices](../views/offices.md)
