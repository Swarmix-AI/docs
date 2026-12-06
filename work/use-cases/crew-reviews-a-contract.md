# A crew reviews a contract

Give a supplier contract to a crew of agents, answer their questions, and share the review with your project and a colleague.

Read this page at [docs.swarmix.ai/en/work/use-cases/crew-reviews-a-contract](https://docs.swarmix.ai/en/work/use-cases/crew-reviews-a-contract).

Lea works in the legal team and needs to know where a supplier's new agreement departs from the company's standard terms. In the project "Supplier contracts", a crew of three agents does the review: a contract analyst, a compliance checker and a lead that coordinates them.

```mermaid
flowchart LR
lea["Lea"] -->|"contract + standard terms"| lead["Lead"]
lead --> a["Contract analyst"]
lead --> c["Compliance checker"]
a --> lead
c --> lead
lead -->|"findings, decisions needed"| lea
lea -->|"review file"| kc["Knowledge Center"]
lea -->|"handoff"| ben["Ben, procurement"]
```

*Lea writes to the crew. The lead shares out the work and reports back.*

> [!NOTE]
> **Before you start**
> You need the project admin or editor role and the crew in the project. If the crew exists, start at [Set up the crew on your computer](#set-up-the-crew-on-your-computer).

## Prepare the crew (admins, once)

1. An organization admin creates agent roles for a contract analyst and a compliance checker, each with instructions such as "Compare each clause with the standard terms and list the differences". See [Crew templates, agent roles, profiles and traits](../../run/policies/agent-configuration.md).
2. The organization admin builds an active crew template "Contract review" with the two agents and a **Lead**.
3. A project admin adds the crew in [Project admin](../projects/project-admin.md): **Agents** tab, **Add crew**.
4. A project admin imports the standard terms into the [Knowledge Center](../knowledge/knowledge-center.md), so each agent and member can read them.

## Set up the crew on your computer

1. Click **Agents** in the side menu.
2. On the crew, click **Crew settings**.
3. Under **Working Directory**, choose the folder where the agents read and write files.
4. If the crew template lets you choose, pick the AI provider and model under **AI provider & model**.

The crew card shows how many agents are ready. If it says **Check crew**, click it to see what is missing. See [Crews](../agents/crews.md).

## Give the contract to the crew

1. On the crew, click **Crew session**. The chat opens and shows the lead and each agent starting.
2. Click **Add file** and choose the contract.
3. In **Message the group…**, describe what you need. Type **@** and choose the standard terms document, for example: "Review this agreement against @Standard supplier terms. List each clause that differs, the risk, and what to ask the supplier."
4. Leave **Send to** on **Auto-route**, and send.

The lead sends tasks to the agents whose role fits: the analyst compares the clauses, and the compliance checker checks them against the standard terms. Each agent's full answer shows in the chat. The lead then reports what came back, what needs your decision and what happens next.

Before your message and the contract reach an AI provider, Data Shield on your computer replaces names, IBANs and other sensitive data with tokens. See [Data Shield](../settings/data-shield.md).

## Answer the crew's requests

The agents ask before some steps, for example before they write a file. Their requests wait in one panel above the message box.

1. Read each request, then click **Allow** or **Deny**. See [Approving agent actions](../chats/approvals.md).
2. If the lead shows **Lead requesting more work**, click **Continue** to let it send more tasks, or **Stop here** to get its summary so far.

## Ask one agent a follow-up

To question one finding, write to that agent only:

1. Under **Send to**, choose the contract analyst.
2. Ask your question, for example "Why is the liability cap in clause 9 a high risk?"

The analyst answers in the same chat. Switch back to **Auto-route** for work that needs the whole crew.

## Keep the review and hand it over

1. Ask the crew to save the final review in your artifacts, for example "Save the review as a Word file in my artifacts." The file appears in your [Artifacts](../project-information/artifacts.md), marked "Created by an agent". Only you see it.
2. To share it with the project, click **Add to the project's Knowledge Center** on the file. The project gets a copy.
3. In the crew chat, open the **+** menu and click **Write a handoff**. Choose Ben under **For** and click **Ask for the handoff**.
4. Check the handoff form the crew replies with, then click **Publish**.

Ben sees the handoff in [Chat & handoffs](../chats/chat-and-handoffs.md) and can pick it up with an agent. See [Hand work to an agent](./hand-work-to-an-agent.md).

If your organization turned on chat summaries, your assistant drafts a summary of the chat after it ends. Approve the decisions and open questions you want in the project's record. See [Chat summaries](../project-information/chat-summaries.md).

## What you have at the end

- the lead's report and each agent's answer in the crew chat;
- the review in your artifacts, and a copy in the Knowledge Center;
- a handoff for Ben;
- with summaries on, the decisions in the [project brain](../projects/project-brain.md).

## Best practices

- **Write to the crew, not to each agent.** The lead knows each agent's role and sends the work to the right one.
- **Reference documents with @ instead of pasting them.** The agents read the current version from the Knowledge Center.
- **Let the agents draft the handoff.** You edit the text before anyone sees it.

## FAQ

**The crew card says Check crew.**

One or more agents miss an AI provider or a set-up step on your computer. Click **Check crew** to open what is missing.

**Can each agent run on a different model?**

Yes. The crew template can give each agent its own AI provider and model. See [Each agent on its own model](./each-agent-on-its-own-model.md).

## Related

- [Crews](../agents/crews.md)
- [Chat & handoffs](../chats/chat-and-handoffs.md)
