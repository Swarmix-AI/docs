# Offices

See how each office uses AI, which models and providers it pays for, and how much text it sends to each AI provider.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/views/offices](https://docs.swarmix.ai/en/insights/views/offices).

**Offices** sums up AI use per office: people, sessions, cost and Data Shield findings, the models each office uses and the AI providers its text goes to. Use it to plan budgets by location and to answer data protection questions about where text is sent.

> [!NOTE]
> **Before you start**
> You need the organization admin role. Offices come from the locations in your organization's structure in Swarmix Core. See [Organization chart](../../run/users/organization-chart.md).

## Compare offices

1. Open **Intelligence → Offices**.
2. Choose a period at the top.
3. Read the **Offices** table: for each office, its users, sessions, cost, Data Shield findings and models.

## Look at one office

Click an office in the table. The view fills in for that office:

- **Model breakdown**: the AI models the office used, with their sessions and cost.
- **Spend by AI provider**: the office's AI spend split by provider.

## See where each office's text goes

**Data flow: offices to AI providers** shows how much text each office sent to each AI provider, as bands from offices on the left to providers on the right. A wider band means more text.

Use it to check that offices send text only to the providers your organization approved for them, for example providers that keep data in a given region. To limit which providers a group of people can use, set the allowed AI providers in a policy targeted at them. See [How policies work](../../run/policies/how-policies-work.md).

## Best practices

- Review the data flow before an audit or a data protection review. It shows, per office, which AI providers received text in the period.
- Check the **Shield** column alongside cost. An office with many findings handles sensitive data with AI more often; its Data Shield settings matter most.

## FAQ

**Why is an office missing?**

An office appears when people placed in it worked with agents in the period. Each person needs a location in your organization's structure. See [People profiles](../../run/users/people-profiles.md).

**Does the data flow show what was sent?**

No. It shows amounts of text per office and provider, not the text itself.

**Why do I see only my own activity?**

The hosted services for aggregated values haven't reached your organization yet. See [What directors and managers can see](../what-leaders-can-see.md).

## Related

- [Report AI spend by department](../use-cases/ai-spend-by-department.md)
- [Teams](./teams.md)
- [Risk & data](./risk-and-data.md)
