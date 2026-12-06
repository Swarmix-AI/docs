# How the scores work

Understand how Hive turns tool calls and outcomes into the risk, friction, autonomy and effectiveness scores the Intelligence views show.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/insights/how-scores-work](https://docs.swarmix.ai/en/insights/how-scores-work).

Hive scores your organization's AI work from what it records: each tool call, who approved it, and how each session ended. This page explains what raises or lowers each score, so you can read the views and decide what to change.

```mermaid
flowchart LR
c["Each tool call<br/>risk, reach, who approved"] --> s["Each session<br/>outcome, friction, autonomy,<br/>effectiveness, risk"]
s --> v["Organization views<br/>totals, rates, trends"]
```

*How scores build up, from each tool call to the organization views.*

Hive recomputes the scores of changed sessions each minute, and of the other sessions once a day.

## Each tool call

For each tool call that ran, Hive works out its **exposure**: how much harm the call could do.

- **What the tool can do.** A tool's risk runs from low to critical. It comes from what the tool declares, or from a default for its kind of tool.
- **How far it reaches.** Reading counts least; writing on the computer, running a program, then using the network, writing remotely or deleting count more. Touching personal data or credentials, or reaching any outside service (an open-world tool), raises it further.
- **Who decided.** A person's decision counts least; a policy or a saved rule a little more; no decision (the permission mode let it through) counts most.

Hive also flags calls that need attention:

- **Approved without reading**: a person allowed a high-risk call, or a command that deletes, changes the system or uses the network, in under 1.5 seconds or in bulk.
- **Unapproved high-risk**: a high or critical call ran and no person decided it. A person's **Allow for this chat** counts as their decision.
- **Sent out after detection**: Data Shield found sensitive data in the session, and a later call used the network or an outside service.
- **Repeated attempt**: the same tool with the same input among the session's previous five calls.

## Each session

**Outcome.** A session with fewer than two exchanges isn't scored. Otherwise it is **Completed** when it ended as completed, **Crashed** when the agent failed, and **Partial** or **Abandoned** when it stopped: Partial if at least one write succeeded, Abandoned if none did. A session with no end, idle for a day, counts as stopped.

**Friction**, from 0 to 1, adds three parts:

- **Agent**: tool errors, repeated attempts and the person's refusals.
- **Governance**: actions a policy or rule denied, and time spent waiting for a person's approval.
- **Task**: more exchanges than the same kind of task usually takes, and empty replies.

**Autonomy** is the share of decided actions that a policy or saved rule decided without asking a person.

**Effectiveness**, from 0 to 1, is 0 for an abandoned or crashed session and counts half for a partial one. Within that, it rises when the session costs no more than the same kind of task usually costs, and when friction is low.

**Kind of task.** Hive rates how complex the first request of a session is (capable, balanced or efficient) and combines it with the agent profile. The usual turns and cost for each kind of task come from your organization's completed sessions, so they settle as more work is done.

## The chat's risk

Each chat gets a risk score from 0 to 100, shown in the chat's risk pill and in the views.

- **It adds up exposure.** Each call adds its exposure, doubled when a person approved it without reading and doubled again when it sent data out after a detection. The score rises fast with the first risky calls and stays below 100.
- **Bands**: below 25 **Low**, below 50 **Medium**, below 75 **High**, from 75 **Critical**.
- **Floors**: one unapproved high-risk call, or data sent out after a detection, makes the chat at least **High**. One unapproved critical call makes it **Critical**.
- **Ceilings**: a chat with only low-risk calls stays **Low**, however many it makes. With no call above medium, it stays at most **Medium**. With high-risk calls that a person reviewed, it stays at most **High**.

The pill's details list what raised the score, such as high-risk calls, missing approvals, open-world tools or sensitive data. See [How Hive checks agent actions](../work/chats/how-hive-checks-agent-actions.md).

## Organization figures

- **Risk score** in [Risk & data](./views/risk-and-data.md): the total exposure per 100 calls that ran. It moves with how risky the average action is, not with how many actions ran.
- **AI maturity** in [Value](./views/value.md): five dimensions from 1 to 5, built from the scores above. Autonomy counts less when people approve without reading; governance counts less when high-risk calls run without review.
- **Board** cards: see [Board](./views/board.md).

## FAQ

**Can we change the weights or thresholds?**

No. The weights and thresholds are part of Hive, the same in each organization.

**Why did a chat jump to High after one action?**

A high-risk action ran without a person's decision, or a tool sent data out after Data Shield found sensitive data. Either sets the chat to at least High.

**Why is Effectiveness empty for a running session?**

Effectiveness needs the outcome. Hive scores it when the session ends, or after a day without activity.

## Related

- [Effectiveness](./views/effectiveness.md)
- [Risk & data](./views/risk-and-data.md)
- [What directors and managers can see](./what-leaders-can-see.md)
