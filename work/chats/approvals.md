# Approving agent actions

Answer an agent's requests, allow or deny its tool calls, and manage the rules Studio remembers.

Read this page at [docs.swarmix.ai/en/work/chats/approvals](https://docs.swarmix.ai/en/work/chats/approvals).

Agents ask you before some steps: running a command, changing a file, reading a document in a certain way, signing in again. Swarmix Hive decides which tool calls need your answer. See [How Hive checks agent actions](./how-hive-checks-agent-actions.md).

## Where requests appear

An agent's requests wait in **Needs your input** above the message box, one at a time, with the number still waiting. In the chat, a **Waiting for you** row marks each request. While Studio is in the background, a desktop notification tells you that a request waits, and the taskbar shows a badge. You can turn these notifications off or pause them: see [Email and notifications](../settings/email-and-notifications.md#agent-requests).

In a crew chat, the panel holds the requests of all the crew's agents: the crew's own requests first, then each agent's by age.

## Approve a tool call

The card shows:

- what the agent wants to do: the tool's name, such as "wants to use Bash", or a plugin's action, such as "wants to change an Office document";
- the agent's **Description** and **Reason**, when it gave them. A command without either shows "No reason given";
- the risk line: what the tool's maker declared, such as "High risk · deletes", or "Risk not declared by the tool";
- **Show command details**: the exact command or input.

Choose an answer:

| Button | What it does |
|---|---|
| **Allow** | Runs this call. |
| **Always allow** with a pattern, such as `npm *` | Runs this call and later calls that match the pattern. |
| **Always Allow** | Runs this tool without asking again, for this agent. |
| **Deny** | Refuses this call. |
| **Always Deny** | Refuses this tool from now on, for this agent. |

To refuse and tell the agent what to do instead, type your instructions in the message box and send them. Studio denies the call and passes your text to the agent.

When several agents wait with similar requests, **Deny all** refuses them in one click.

## Calls that delete or overwrite data

For a call that can delete or overwrite data, the card says "This can delete or overwrite data, so it always asks you." It offers:

- **Allow**: runs this call.
- **Allow for this chat**, when Hive offers it: the same command pattern, or the same type of action, runs without asking until the chat ends. The button names what it allows, for example "Allow for this chat: rm *" or "Allow this type for this chat". For a call in an app, a second button can allow everything in that app for this chat. Studio does not save these answers for the agent.
- **Deny**.

These cards have no **Always** buttons.

## Calls your organization asks about

Your organization can ask you about every tool call from a certain risk level, for example **High and higher**. The card then says "Your organization asks you about every call at this risk level, each time." It offers only **Allow once** and **Deny**, whatever the permission mode. Your saved rules and your allows for the chat do not cover these calls. See [Risk & Audit](../settings/risk-and-audit.md).

Your organization can also flag calls from a risk level. The card's risk line then says, for example, "High risk · highlighted by your organization".

## Tools from external MCP servers

Your organization admins set the risk of each tool on an external MCP server. The card's risk line then says, for example, "High risk, set by your organization".

When the server changes a tool after the admins rated it, the card says "This tool changed since your organization reviewed it." and offers only **Allow once** and **Deny**, whatever the permission mode. The tool counts as critical until then, and the risk line names both risks, for example "Critical risk, changed since your organization rated it medium risk". Each call asks you until an admin reviews the tool again. See [External agents and MCP](../../run/external-agents.md).

## Manage the rules Studio remembers

Your **Always Allow** and **Always Deny** answers apply to the agent's later chats. In a crew chat, they apply to each agent of that crew. A deny wins over an allow of the same tool.

To see or remove your rules, open the **+** menu in the chat and click **Allowed Tools**. The panel lists:

- **Allowed by You** and **Denied by You**: your rules. Click the remove button to drop one.
- **Denied by Role Policy**: tools the agent's role forbids. You cannot change these.

## The permission mode

The chat's permission mode decides when a card reaches you:

- **Ask Everything**: you approve each tool call that Hive leaves to ask.
- **Accept Edits**: Studio approves file edits and asks you for commands.

A project admin can lock a mode for an agent, such as **Deny All**, which refuses each call that needs approval. Your organization can rule out modes that approve more than it allows. The panel then says "Allow all is off for tool approvals: answer each one, or deny them all."

## Other requests

| Request | What you do |
|---|---|
| A question from the agent | Choose an answer, or type your own under **Other**. A question can have several parts ("Question 1 of 3"). |
| A text the agent needs | Type your response and send it. |
| A file to read | Choose how the agent reads it: **Read as Markdown**, **Plain Text** or **Deep Parse (OCR)**, or **Let the agent decide**. You can apply the choice to all files of that type in this chat. With Data Shield on, the card can ask whether to send the file unmasked. |
| A plan from Plan first | Click **Approve plan**, or write what should change and click **Keep planning**. |
| Sign in to the AI provider | Sign in in your browser, or use an API key instead. **Skip for now** leaves it. |
| A drive folder that needs you | Connect the drive's account so the agent can use the folder. |
| A form from an MCP server | Fill it in and click **Submit**, or **Cancel**. A confirmation offers **Accept** or **Decline**. Some servers ask you to continue in the browser, often to sign in. |
| An agent stopped at the safety limit | The agent kept repeating a refused call, so Studio stopped its turn. **Continue** sends the agent the message "continue". |
| A workflow step | Pick a branch, fill in a value, pick a file or an item, confirm, or click **Done** after work you do by hand. Hive checks the value; a refused value shows on the card and the step stays open. See [Chat with an agent](./chat-with-an-agent.md#run-a-workflow-in-the-chat). |

In a crew chat, two more requests appear:

| Request | What you do |
|---|---|
| **Agents still working** | Studio lists the agents that still work and for how long. **Stop all** stops them; **Cancel** keeps them working. |
| **Lead requesting more work** | The crew's lead has sent many tasks since your last message and wants to send another. **Continue** sends it; **Stop here** has the lead summarise what it has. See [Crews](../agents/crews.md). |

## Best practices

- **Read the reason and the command before you allow.** **Show command details** shows the exact input.
- **Prefer a pattern to a whole tool.** **Always allow** `npm *` keeps other commands under your review.
- **Deny with instructions.** A typed message tells the agent what to do instead.
- **Check your saved rules.** **Allowed Tools** lists what runs without asking.

## FAQ

**Why does Studio keep asking about the same call?**

The call can delete or overwrite data, and these calls ask each time. Use **Allow for this chat** when the card offers it.

**Why was a tool call denied without asking me?**

A rule refused it, or Hive refused a call that kept failing. See [How Hive checks agent actions](./how-hive-checks-agent-actions.md).

**Why can't I answer a request?**

Viewers see requests but cannot answer them. The panel says "View only".

**How do I undo an Always Allow?**

Open the **+** menu, click **Allowed Tools** and remove the rule under **Allowed by You**.
