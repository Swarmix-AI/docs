# What directors and managers can see

Find out what the six organization views of Intelligence show about AI use, spend, risk and value, and where their figures come from.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/what-leaders-can-see](https://docs.swarmix.ai/en/insights/what-leaders-can-see).

Intelligence gives organization admins six views of how the organization uses AI: who uses it and where, what it costs, how well the work gets done, what risks the agents take, and what the organization gets back. They help directors, managers, finance and security teams decide where to invest, what to change in policies and which teams need support.

> [!NOTE]
> **Before you start**
> You need the organization admin role. Open **Intelligence** in Studio's side menu: the organization views appear after the four personal views. See [Who can open these views](./access.md).

## The six views

| View | Answers | For |
|---|---|---|
| [Teams](./views/teams.md) | Which teams use AI most, at what cost, with which tools | Managers, finance |
| [Offices](./views/offices.md) | How each office uses AI, which models and providers it pays for, and how much text it sends to each provider | Directors, finance, data protection |
| [Effectiveness](./views/effectiveness.md) | How much AI work reaches its goal, at what cost, and what gets in the way | Managers, operations |
| [Risk & data](./views/risk-and-data.md) | What the agents did that carried risk, who approved it, and where sensitive data went | Security, compliance |
| [Value](./views/value.md) | Tasks completed, risks avoided, adoption and cheaper model options | Directors, finance |
| [Board](./views/board.md) | Six headline figures with grades, and the company trend | Board, executives |

Each view has the same period buttons as the personal views: **1D**, **15D**, **30D**, **3M** and **6M**.

## Where the figures come from

Hive records each person's work with agents on their own computer: sessions, tool calls, approvals, Data Shield findings and outcomes. The organization views add these figures up.

- **Grouped by your organization's structure.** Teams, departments and offices come from the organization chart, groups, tags and divisions you keep in Swarmix Core. See [Organization chart](../run/users/organization-chart.md) and [People profiles](../run/users/people-profiles.md).
- **Summed up, not session by session.** The views show totals, rates and trends. A person's sessions, their timelines and the text Hive kept stay in that person's own views.
- **Within each person's choice.** Hive records no new data for a person whose capture level is **Off**. See [Choose what Intelligence records](../work/intelligence/capture-levels.md).

> [!NOTE]
> **Being rolled out**
> Swarmix is adding hosted services that record the aggregated values from each person's Hive. Until they reach your organization, the organization views show the figures of the admin who opens them.

## How to use the views

- **Start with Board** for the headline figures, then open the view behind a figure that moved.
- **Use Effectiveness and Value together**: Effectiveness shows where work fails or costs too much, Value shows what the organization gets back.
- **Review Risk & data before you change a policy**: its policy simulation shows what a draft policy would have blocked.

How each score is computed: [How the scores work](./how-scores-work.md).

## FAQ

**Can I see what a person wrote to an agent?**

No. The organization views show figures summed up by team, office or organization. The text Hive keeps stays in each person's own views on their computer.

**Why do the views show only my own activity?**

The hosted services for aggregated values haven't reached your organization yet. Until then, each view reads the figures recorded on your own computer.

**Why don't I see Teams or Board?**

A policy can hide each organization view from admins. Check the policies that reach you, or ask another organization admin. See [Who can open these views](./access.md).

## Related

- [Who can open these views](./access.md)
- [How the scores work](./how-scores-work.md)
- [How Intelligence works](../work/intelligence/how-intelligence-works.md)
