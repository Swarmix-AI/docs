# Board

Read six headline figures on AI spend, adoption, governance and provider dependence, each with a grade, and the company's AI trend.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/views/board](https://docs.swarmix.ai/en/insights/views/board).

**Board** is the last of the organization views and sums up the ones before it: six headline figures with a grade each, the company's daily AI activity and spend per AI provider. Use it to prepare a board or executive summary.

> [!NOTE]
> **Before you start**
> You need the organization admin role.

## Read the scorecard

Each card shows a score from 0 to 100, a grade and one supporting figure. Grades run from **A** (90 and above) through **B** (75), **C** (60) and **D** (40) to **F**. A and B show in green, C in amber, D and F in red. Higher scores are better on each card.

| Card | What raises the score | Supporting figure |
|---|---|---|
| **Investment efficiency** | A lower cost per exchange with the AI. The score reaches 0 at $0.50 per exchange. | Cost per turn |
| **Utilisation rate** | More of your licensed people working with AI, and more sessions per active person | Active people out of the people list |
| **Governance coverage** | Data Shield masking a larger share of the sensitive data it found. With no findings in the period, the score is 100. | Share masked |
| **Workforce effectiveness** | Less frustration, a more constructive tone, fewer exchanges per session, and the readability grade of the AI's answers | Friction |
| **Concentration risk** | AI spend spread over more providers | HHI and number of providers |
| **Dependency risk** | A smaller share of spend going to your main provider | Main provider and its share |

The HHI under **Concentration risk** is a standard measure of concentration: it runs from near 0 (spend spread over many providers) to 10,000 (one provider). The card's score goes the other way, so a high score means low concentration.

## Follow the company trend

- **Company trend**: sessions, active users and cost per day across the organization.
- **AI provider spend over time**: each provider's spend per day, stacked.

Use them to show the direction of AI use and spend between two board meetings, and to spot a provider whose spend grows faster than the others.

## Best practices

- Pair each card with the view behind it: Utilisation with [Value](./value.md) (Adoption), Governance coverage with [Risk & data](./risk-and-data.md), Investment efficiency with [Effectiveness](./effectiveness.md).
- Present **Concentration risk** and **Dependency risk** together. Both fall when one provider takes most of the spend.
- Choose **3M** or **6M** for a board summary. Short periods move with single busy days.

## FAQ

**Can I rely on Workforce effectiveness?**

It relies on friction, readability and tone, which come from analysing message text on each person's computer. In this version, Hive doesn't run that analysis, so the figure reflects mainly the number of exchanges per session. Use [Effectiveness](./effectiveness.md) to judge how well work gets done.

**Why is Governance coverage 100 when we don't use Data Shield much?**

The card measures the share of findings Data Shield masked. With no findings in the period, it shows 100. Check **Sensitive data exposure** in [Risk & data](./risk-and-data.md).

**Why is Utilisation rate low?**

It compares active people with the people in your organization's people list in Swarmix Core. People who never received Studio count too. See [People profiles](../../run/users/people-profiles.md).

## Related

- [Prepare a board summary](../use-cases/board-summary.md)
- [Value](./value.md)
- [How the scores work](../how-scores-work.md)
