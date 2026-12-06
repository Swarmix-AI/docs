# How Intelligence works

See how you work with AI agents, from the sessions Hive records on your computer, and what your organization's leaders see.

Read this page at [docs.swarmix.ai/en/work/intelligence/how-intelligence-works](https://docs.swarmix.ai/en/work/intelligence/how-intelligence-works).

Intelligence shows you how you work with AI agents: how many sessions you run, which models and tools the agents use, where work stalls and what Data Shield caught. Your organization's leaders use the same data, summed up, to see how the organization uses AI.

## Open Intelligence

1. In the side menu, click **Intelligence**.
2. Choose a view at the top: **Overview**, **Flow analysis**, **Sessions** or **Signals**.
3. Choose a period: **1D**, **15D**, **30D**, **3M** or **6M**.

What each view shows: [Read your Intelligence views](./your-views.md).

## What Intelligence records

Hive, the Swarmix service on your computer, records your work with agents as it happens:

- **Sessions**: when each one started and ended, how many messages you and the agent exchanged, the models used and their estimated cost.
- **Tool calls**: which tools the agents ran, their risk, whether you, a rule or nobody approved them, and how long the approval took.
- **Data Shield**: how often it found sensitive data and of which kind. Intelligence keeps the counts, not the values.
- **Outcomes**: whether each session reached its goal, stopped part way, was abandoned or crashed.

How much Hive records depends on the capture level you choose. At **Behavioral**, the default, Hive also keeps some text from your sessions, masked by Data Shield. See [Choose what Intelligence records](./capture-levels.md).

## Where your data is kept

```mermaid
flowchart LR
subgraph pc["Your computer or your Web Studio pod"]
  st["Studio"] --> hv["Hive"]
  hv --> db["Intelligence data"]
  db --> vw["Your views"]
end
hv -- "your choices only" --> core["Swarmix Core"]
db -. "aggregated values<br/>(being added)" .-> hs["Swarmix hosted services"]
hs -.-> ld["Organization views<br/>for leaders"]
```

*Where Intelligence data lives today, and the aggregated values Swarmix is adding.*

- **On your computer.** Hive keeps the Intelligence data in its data folder. In Web Studio, it sits on your pod's disk and moves with your pod.
- **Only you read it.** Your views show your own sessions in the organization you're signed in to.
- **Swarmix Core keeps your choices**, such as your capture level for each organization, so they follow you to your other devices. It doesn't receive your Intelligence data.

Swarmix is adding hosted services that record aggregated values, so directors and managers can see figures for teams, offices and the whole organization. Until they reach your organization, the organization views show the figures of the person who opens them. See [What directors and managers can see](../../insights/what-leaders-can-see.md).

## Intelligence and the chat's risk

The risk pill in a chat's header comes from Intelligence: Hive scores the chat from the tool calls it records. With the capture level at **Off**, the pill has no score. The risk line on each approval card doesn't depend on Intelligence. See [How Hive checks agent actions](../chats/how-hive-checks-agent-actions.md).

## FAQ

**Why are my views empty?**

Intelligence records your sessions with agents while the capture level isn't **Off**. Check **Settings → Intelligence → Capture Level**. If Settings shows "No response — Hive may not be connected.", restart Studio.

**Can my manager see my sessions?**

The organization views show figures summed up by team, office or organization. Your sessions, their timelines and their text stay in your own views.

**Is Intelligence the same as telemetry?**

No. Telemetry tells Swarmix how Studio runs, such as the time it takes to start a session. Intelligence is about how you work with agents. See [What the computer sends out](../../security/what-the-computer-sends.md).

**Why don't I see Intelligence in the side menu?**

Your organization can hide Intelligence with a policy. Ask your organization admin.

## Related

- [Choose what Intelligence records](./capture-levels.md)
- [Read your Intelligence views](./your-views.md)
- [What directors and managers can see](../../insights/what-leaders-can-see.md)
