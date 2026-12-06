# Approvals and decisions

Read who or what decided each agent action, how long a decision held, and which actions ran without a person's review.

Who can do this: **Org admin**, **Audit access**

Read this page at [docs.swarmix.ai/en/compliance/approvals-and-decisions](https://docs.swarmix.ai/en/compliance/approvals-and-decisions).

Each time an agent asks to run a tool, the audit trail records what was decided, who or what decided it, and for how long the decision holds. Use these records to show an auditor who approved a risky action, or to find actions that ran without anyone's review.

You read decisions on a session's **Timeline** in **Agent Audit**. See [Audit trail](./audit-trail.md).

## What a decision record shows

Open a tool call on the timeline to see:

- **The outcome**: what happened to the call.
- **Who decided**: a person, a rule or a setting.
- **The scope**: how long a person's decision holds.
- **Why it was asked**, when your organization requires a person's decision.
- **The rule**, when a saved rule decided, and the reason given, when there is one.

### Outcomes

| Outcome | Meaning |
|---|---|
| **Allowed** | The call was allowed. |
| **Refused** | The person refused the call. |
| **Denied** | A policy, a rule, a timeout or a Hive check refused the call. |
| **Pending** | The call is waiting for a decision, and the session is still running. |
| **No decision recorded** | The session ended before anyone decided the call. |
| **Left to the agent** | Hive read the call in an external agent's reply, no rule covered it, and the agent handled it. |

### Who decided

The record names the person when a person decided. Otherwise it names one of these: org policy, role rule, saved rule, timeout, permission mode, the agent's own check, no check, repeated failures, the person's allow for this chat, or read-only Swarmix tool.

### How long a decision holds

A person's decision applies **once**, **for this session**, **for this pattern**, **for this chat**, or as **always deny**. A destructive call a person allowed shows "Allowed once", "Allowed for this chat" or "Allowed for this session".

### Why the person had to decide

- "Destructive: always asked"
- "At the company's risk level: always asked", from **Approval required at** in your policy
- "Changed since the company reviewed it: always asked"

## Find actions that ran without review

A high or critical call that ran because a rule, the permission mode or a timeout allowed it is marked **Unreviewed**.

1. In the web dashboard, open **Agent Audit**.
2. Turn on **Unreviewed high risk**.
3. Open a session and choose **High and critical** under **Show in timeline**.

To make people decide each high-risk call, set **Approval required at** in a policy. See [Risk & Audit](./risk-and-audit.md).

## Answers to agents' questions

When an agent asks a person a question or shows a form, the trail records that the person answered. It records the typed answer, masked, only when your organization turns on **Record free-text answers**. When nobody answered, the record says why, for example "no answer: the session ended" or "no answer: Studio closed".

## Test a policy before you enforce it

When your organization's enforcement is **Audit**, Hive lets actions run and records what the policy would have refused. The trail shows these as **Would be refused if the policy were enforced**, with the kind (AI provider, model, external MCP server, tool or plugin) and the policy. Sessions with such events show "would deny (audit mode)" in **Attention**.

1. Set enforcement to **Audit**. See [How policies work](../run/policies/how-policies-work.md).
2. After a trial period, open **Agent Audit** and turn on **Needs attention**.
3. Choose **Would deny** under **Show in timeline** to see what the policy would block.

## Other approvals Swarmix records

| Approval | Where it is recorded |
|---|---|
| A plan approved, a proposal accepted or rejected | The project's timeline, as a decision. See [Project brain](../run/project-brain.md) |
| A company plugin approved by an org admin | The organization's audit log |
| A member's grants changed, such as **Audit access** | The organization's audit log |
| An org admin opening a synced transcript through escrow | With the stated reason; the member is told. See [Transcript Sync](../work/settings/transcript-sync.md) |

## FAQ

**What does "the agent's own check" mean?**

The agent's own software decided the call, outside Hive's checks. The trail infers the outcome from whether the tool ran.

**Why was a call denied when nobody decided it?**

Hive denies a call when the session's rules couldn't be checked, when the same call already failed in the turn, or when the call couldn't be recorded and your organization turned on **Deny calls that cannot be recorded**. The record gives the reason.

**Are typed answers recorded?**

Only when a policy turns on **Record free-text answers**. Otherwise the trail records that a question was answered.

## Related

- [Audit trail](./audit-trail.md)
- [Approving agent actions](../work/chats/approvals.md)
- [How Hive checks agent actions](../work/chats/how-hive-checks-agent-actions.md)
