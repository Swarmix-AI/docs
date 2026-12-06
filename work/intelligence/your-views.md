# Read your Intelligence views

Use Overview, Flow analysis, Sessions and Signals to see how much you work with agents, how your sessions flow and where they stall.

Read this page at [docs.swarmix.ai/en/work/intelligence/your-views](https://docs.swarmix.ai/en/work/intelligence/your-views).

Intelligence has four views of your own work. Choose a view at the top of **Intelligence** and a period: **1D**, **15D**, **30D**, **3M** or **6M**. Each card compares the period with the one before it, of the same length.

## Overview: how much you work with agents

**Overview** sums up the period.

- **Sessions**, **Turns** and **Avg duration**: how many pieces of work you did with agents, how many messages you and the agents exchanged, and how long a session lasts on average.
- **Est. cost**: an estimate of what the AI use cost, from the amount of text each model processed and its price.
- **Activity patterns**: a heatmap of when you work, by day of the week and hour.
- **Activity by type**: what happened in your sessions each day, such as chat, tool use, file work and approvals.
- **Models** and **Top tools**: the models you used most and the tools the agents ran most.
- **Data Shield**: how often Data Shield found sensitive data in your work, such as personal details or passwords.
- **Suggested models**: how often Swarmix suggested a different kind of model (see [Suggested model](#suggested-model)).

## Flow analysis: what usually comes next

**Flow analysis** shows how your sessions move from one kind of activity to the next.

- **Activity flow**: bands from each activity to the next, such as from chat to tool use or from tool use to approvals. A wider band means the step happens more often.
- **Common sequences**: the three-step patterns that repeat most often.
- **What comes next**: choose an activity to see how often each other activity follows it.

## Sessions: step through one session

1. Open **Sessions**.
2. Choose a session in the list.
3. Read the **Session timeline**: one row per kind of activity, with each event in time order.
4. Click an event to see its details: date and time, activity type, duration, source, model and tool.

## Signals: how a session developed

**Signals** follows sessions message by message.

- **Signal trajectory**: for one session, the share of the agent's actions that wrote or edited something (**Production**), with bands for the suggested model and a diamond where the suggestion changed.
- **Signal snapshots**: how each session ended. Click a row to open that session.

### Suggested model

Swarmix suggests **Efficient**, a cheaper kind of model, when a session has run five turns without an error and most of the agent's actions write or edit something. It suggests **Capable**, a stronger kind, when your messages show growing frustration. In this version, only Efficient suggestions appear, because the analysis of message text doesn't run.

## Best practices

- Read trends over **30D** or longer. One busy day moves the **1D** and **15D** figures a lot.
- Open your longest sessions in **Sessions** and look at the approvals row. Many approvals for the same tool show where a saved rule could spare you the asking. See [How Hive checks agent actions](../chats/how-hive-checks-agent-actions.md).
- When a session gets an **Efficient** suggestion, try a cheaper model for that kind of task next time. Check **Est. cost** over the following weeks.

## FAQ

**Why do Avg friction, Readability and Tone show 0 or no data?**

These figures come from analysing the text of your messages on your computer. In this version, Hive doesn't run that analysis, so they stay empty or show 0.

**Why is a session missing from the list?**

The list shows sessions that started in the chosen period. Choose a longer period. Sessions run while the capture level was **Off** aren't recorded.

**Can my organization hide these views?**

A policy can switch Intelligence off, and Studio then shows "Intelligence is switched off by your organization.", or hide it from the side menu. Either way the four views of your own work go with it. A policy can't switch off these four views one by one.

## Related

- [How Intelligence works](./how-intelligence-works.md)
- [Choose what Intelligence records](./capture-levels.md)
- [How Hive checks agent actions](../chats/how-hive-checks-agent-actions.md)
