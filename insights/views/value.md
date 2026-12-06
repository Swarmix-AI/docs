# Value

See what AI returns to your organization, how widely people adopt it, how mature its use is, and where a cheaper model would do the same work.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/views/value](https://docs.swarmix.ai/en/insights/views/value).

**Value** shows what AI gives back to your organization: work finished, money you could save, risks avoided, and how widely and regularly people use AI. Directors and finance teams use it to judge the return on AI and where to adjust.

> [!NOTE]
> **Before you start**
> You need the organization admin role.

## Read the business impact

**Business impact** sums up the period. Hours and savings are estimates.

- **Tasks completed**: the pieces of work the AI helped finish.
- **Hours saved**: the time these tasks usually take, minus the time people waited to approve the AI's actions.
- **Potential savings**: what cheaper AI models could have saved for the same results.
- **Destructive actions blocked**: dangerous actions, such as deletions, that a policy, a rule or a person stopped before they ran.
- **Credentials masked**: passwords and access keys Data Shield hid before an AI or a tool received them.

## Check adoption

**Adoption** shows how many people and teams work with AI, and how regularly:

- **Seat utilisation**: the share of your people who worked with AI in the period.
- **Weekly sessions per user** and **Regular use**: how often active people work with AI, and the share of days the typical person used it.
- **Sessions using tools**: the share of sessions where the AI read, wrote or ran something, beyond chat.
- **Plugins per person** and **Team adoption**: how many plugins each active person uses, and the share of teams that work with AI.

The people and team figures come from your organization's people list in Swarmix Core. See [People profiles](../../run/users/people-profiles.md).

## Read the AI maturity

**AI maturity** rates five dimensions from 1 to 5 on a radar chart:

- **Adoption**: how many people use AI, and whether they use it for real work rather than only chat.
- **Effectiveness**: how well the work gets done.
- **Autonomy**: how much the AI does safely on its own, while people still read what they approve.
- **Governance**: how much of the work company policies cover, and how rarely the AI runs risky actions without a check.
- **Data hygiene**: how much sensitive data Data Shield hides, and how rarely the AI sends it out.

Hover a dimension for its meaning. A dimension without data, such as Data hygiene when Data Shield found no sensitive data, has no score.

## Find cheaper model options

**Cheaper model options** lists kinds of work where a cheaper AI model finishes the job about as often as today's model. For each, it shows the model used most today, the cheaper model, how its finish rate compares in percentage points, and what switching would have saved in the period.

A kind of work needs at least 30 finished tasks before Swarmix suggests a model for it. To switch, set the default model for the people or agents doing that work in a policy. See [How policies work](../../run/policies/how-policies-work.md).

## Best practices

- Report **Tasks completed** next to the spend in [Effectiveness](./effectiveness.md). The two together show what a finished task costs.
- Raise the lowest maturity dimension first. Its description says what to work on: wider use, smoother work, safer autonomy, policy coverage or data handling.
- Try a cheaper model option with one team before you change it for the whole organization, and compare the finish rate after a few weeks.

## FAQ

**Why does Hours saved show 0?**

Hours saved needs the usual time for each kind of task. In this version, Studio has no screen to set it, so the figure stays at 0.

**Why do the people and team figures show No data yet?**

They need your organization's people list. Add people and their place in the organization chart in Swarmix Core. See [People profiles](../../run/users/people-profiles.md).

**Why is Cheaper model options empty?**

No cheaper model has 30 finished tasks of the same kind yet, or none finishes the work about as often. Choose a longer period.

**Why do I see only my own activity?**

The hosted services for aggregated values haven't reached your organization yet. See [What directors and managers can see](../what-leaders-can-see.md).

## Related

- [Board](./board.md)
- [Effectiveness](./effectiveness.md)
- [How the scores work](../how-scores-work.md)
