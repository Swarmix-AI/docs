# Choose what Intelligence records

Choose how much Hive records about your work with agents, for each organization, and whether aggregated data may leave your device.

Read this page at [docs.swarmix.ai/en/work/intelligence/capture-levels](https://docs.swarmix.ai/en/work/intelligence/capture-levels).

You choose how much Hive records about your work with agents. The choice applies to the organization you're signed in to, and Swarmix Core keeps it so it follows you to your other devices and to Web Studio.

## The capture levels

| Level | What Hive records |
|---|---|
| **Off** | No new data. The chat's risk pill has no score. |
| **Structural** | Session timing, the number of messages, the models and tools used, the tools' risk and your approval decisions. Hive also reads the first message of each session to rate how complex the task is, and keeps only the rating. |
| **Behavioral** (the default) | What Structural records, plus some text from your sessions, masked by Data Shield: what the agents asked tools to do, the questions agents asked you and your answers, and error messages. |
| **Behavioral + Composition** | The same as Behavioral in this version. It is set aside for measures of how you write a message, such as the time to send it. |

Hive takes this text from the audit trail after Data Shield masked it, so it holds placeholders instead of sensitive values.

## Change your capture level

1. Open **Settings → Intelligence**.
2. Under **Capture Level**, choose a level.

Hive applies the new level to what it records next. Data it recorded before stays. To check what Hive holds, look at **Data Inventory** on the same page: it lists each kind of data and its number of rows.

If you belong to several organizations, switch organization and repeat the steps there. Each organization keeps its own level.

## Aggregate Contribution

**Aggregate Contribution** says whether anonymised structural data may leave your device for your organization's aggregated figures. Swarmix is building the hosted services that will receive it.

To change it, open **Settings → Intelligence** and turn **Aggregate Contribution** on or off. If the switch shows "Set by your organization.", a policy has locked it and only an organization admin can change it.

## Show or hide the chat's risk pill

**Chat Risk** decides whether the risk pill appears in the header of your solo and crew chats. In **Settings → Intelligence**, turn **Chat Risk** on or off; the label shows **Shown in chats** or **Hidden**. Hiding it changes only what you see: Hive goes on scoring the chat. Your organization can lock this choice or remove it with a policy.

## Choose a level during setup

The setup wizard asks for a capture level once, in its **Intelligence** step ("Understand how you work"). You can change the choice later in Settings. See [Set up Studio](../get-started/set-up-studio.md).

## Best practices

- Keep **Behavioral** if you want the most from your views. The masked text helps you recognise a session when you step through its timeline.
- Choose **Structural** if you prefer that Hive keeps no text from your sessions. Your figures on sessions, tools, risk and outcomes stay complete.
- Keep the chat's risk pill shown while you work with agents that write files or use the network. It turns High as soon as a high-risk call runs without your review.

## FAQ

**Why do Friction, Readability and Tone show 0 or no data?**

These figures come from analysing the text of your messages on your computer. In this version, Hive doesn't run that analysis, so the figures stay empty at each level.

**Does Off delete what Hive already recorded?**

No. Off stops new recording. The data recorded before stays on your computer.

**Why can't I change Aggregate Contribution?**

Your organization locked it with a policy. The switch shows "Set by your organization." Ask your organization admin.

**Does my level change what my organization sees?**

The organization views add up figures from sessions, tool calls and outcomes, which Hive records from **Structural** up. At **Off**, your work isn't in them.

## Related

- [How Intelligence works](./how-intelligence-works.md)
- [Read your Intelligence views](./your-views.md)
- [Data Shield](../settings/data-shield.md)
