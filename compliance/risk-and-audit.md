# Risk & Audit

Set which agent actions need a person's decision, what the audit trail records, the notice members read, and how long Swarmix keeps the audit trail.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/compliance/risk-and-audit](https://docs.swarmix.ai/en/compliance/risk-and-audit).

Your organization's policies decide how Swarmix handles risky agent actions and what the audit trail adds to each session. Swarmix records agent sessions whatever these settings say. The settings add decisions, flags and recorded answers on top.

> [!NOTE]
> **Before you start**
> You need the organization admin role. The settings reach members through policies, so policies have to be turned on for your organization. See [How policies work](../run/policies/how-policies-work.md).

## The settings

The web dashboard and Studio's policy editor name the settings differently.

| Web dashboard | Studio's policy editor | What it does |
|---|---|---|
| **Approval required at** | **Always ask at risk** | Tool calls at this risk or higher ask the person each time, in each permission mode. Saved rules and allows for the chat don't cover them. |
| **Highlight at** | **Highlight at risk** | Studio flags calls at this risk or higher on the approval card, on the call in the chat and in the list of recent high-risk calls. |
| **"Allow all" up to** | (web dashboard only) | The highest risk for which Studio's approval card offers **Allow all**. Without a value, Studio offers it up to low risk. |
| **Record free-text answers** | **Record answers** | The audit trail keeps what members type in answers to agents' questions, masked. Off: it records only that a question was answered. |
| **Deny calls that cannot be recorded** | **Fail closed** | Swarmix refuses a tool call when it can't record the call in the audit trail. |
| **Recording notice** | **Disclosure text** | The notice members read about the recording, up to 4,000 characters. Empty: Studio's own text. |

Members see the settings that apply to them, read-only, in **Settings → Risk & Audit**. See [Risk & Audit in Settings](../work/settings/risk-and-audit.md).

## Set the audit settings

In the web dashboard:

1. Open **Policies** and open the policy that reaches the members, or create one.
2. In **Agent audit and risk**, choose the levels and switches you need.
3. Enter a **Recording notice** if you want your own text.
4. Save the policy, then publish it. See [How policies work](../run/policies/how-policies-work.md).

In Studio, open **Settings → Organization → Policies**, open the policy, then **Security → Risk & Audit**. Studio's editor doesn't have **"Allow all" up to**; set it in the web dashboard.

## When several policies reach a member

For these settings, the stricter value wins, whatever the priority:

- **Record free-text answers** and **Deny calls that cannot be recorded**: on wins.
- **Approval required at**, **Highlight at** and **"Allow all" up to**: the lowest risk level wins.
- **Recording notice**: the text of the highest-priority policy that sets one.

## The recording notice

Studio shows the notice at the top of the chat panel, followed by "Details in Settings → Risk & Audit." and a **Got it** button. After **Got it**, Studio hides it for that organization until the text changes.

Without a notice in any policy, Studio shows its own text: "Your organization records the tool calls in your agent sessions, the decisions made on them and the configuration that applied, for auditing. Tool input is masked before it leaves this device; tool results are not recorded."

## Keep the audit trail longer

Swarmix Core keeps the audit trail for 90 days, then deletes it. To keep it longer:

1. In the web dashboard, open **Policies**, then the **Settings** tab.
2. Under **Agent audit data**, enter the number of days in **Keep for (days)**, from 90 to 3,650.
3. Click **Save Changes**.

The period applies to the whole organization. Swarmix Core checks each hour and deletes the events older than the period. It writes each deletion to the organization's audit log. Studio's policy editor doesn't have this setting.

## Best practices

- **Agree the notice with your works council.** Members read it in each chat panel until they click **Got it**, and again when it changes.
- **Set Approval required at to High.** Each high or critical call then needs a person's decision, and the audit trail shows who made it.
- **Turn on Deny calls that cannot be recorded when you need a complete record.** A call then runs only when Swarmix can record it.
- **Set retention to your legal requirement before the first audit.** Events older than the period are gone.

## FAQ

**Can we turn off the recording?**

No. Swarmix records agent sessions for auditing in each organization. These settings add to the recording.

**A member says a call they always allow keeps asking.**

Its risk reaches **Approval required at**. Those calls ask each time, and saved rules don't cover them.

**Why doesn't Studio show "Allow all" up to or the retention setting?**

Studio's policy editor doesn't have them. Set both in the web dashboard.

## Related

- [Audit trail](./audit-trail.md)
- [Approvals and decisions](./approvals-and-decisions.md)
- [How policies work](../run/policies/how-policies-work.md)
