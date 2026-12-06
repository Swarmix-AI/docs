# Risk & Audit

See how your organization records your agents' work and which tool calls it asks you about or flags.

Read this page at [docs.swarmix.ai/en/work/settings/risk-and-audit](https://docs.swarmix.ai/en/work/settings/risk-and-audit).

**Risk & Audit** shows how your organization records your agents' work, and which tool calls it asks you about or flags. The section shows these settings read-only. Organization admins change them in the organization's policies.

To open it, click **Settings**, then **Risk & Audit**.

Swarmix always records your agent sessions for auditing. You cannot turn that off. The settings in this section add to the recording. The notice about the recording carries the label **From your organization** or **Studio default**. When no policy of your organization sets these settings, the section says that Studio's defaults apply.

## Recorded answers

**Record answers** says what Swarmix keeps when you answer an agent's question or type into its text input:

- **On**: Swarmix records your free-text answers, masked.
- **Off**: Swarmix records only that you answered, not the answer.

## Fail closed

With **Fail closed** on, in a chat of your organization, a tool call that Swarmix cannot record in the audit trail does not run. The chat says: "This call was refused because it cannot be recorded in the audit trail, and your organization requires every call to be recorded."

With it off, the call runs even when Swarmix cannot record it.

## Always ask at risk

With a level set, for example **High and higher**, every tool call at that risk asks you, each time, in every permission mode. The card says "Your organization asks you about every call at this risk level, each time." and offers only **Allow once** and **Deny**. A Codex agent's request for network or write access asks the same way when its risk reaches the level. Your saved rules and your allows for the chat do not cover these calls. **Deny All** refuses them.

See [Approving agent actions](../chats/approvals.md).

## Highlight at risk

With a level set, Studio flags each tool call at that risk:

- on the approval card, for example "High risk · highlighted by your organization";
- on the call's risk mark in the chat;
- in the chat's list of recent high-risk calls, marked **Highlighted**.

## FAQ

**Why can't I change these settings?**

Your organization sets them in its policies. Organization admins see **Edit in Policies**.

**A call I always allow asks me again.**

Its risk reaches your organization's **Always ask at risk** level. These calls ask you each time.
