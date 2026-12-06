# Project brain

Turn on the project timeline and chat summaries for your organization, set the daily limit, decide with policies who gets summaries, and choose whether members can share files in project chats.

Read this page at [docs.swarmix.ai/en/run/project-brain](https://docs.swarmix.ai/en/run/project-brain).

The project brain is each project's shared record: its timeline, and the summaries of members' chats that they approve into it. Organization admins turn it on, set how many summaries each member gets a day, and can decide with policies who gets summaries. For what members see, see [Project brain](../work/projects/project-brain.md).

> [!NOTE]
> **Before you start**
> You need the organization admin role. The timeline and summary settings are in the Swarmix web dashboard. The project timeline and chat summaries both start off.

## Turn on the project timeline and chat summaries

1. In the Swarmix web dashboard, open **Organization**.
2. Under **Project Timeline**, turn on **Project timeline**.
3. Turn on **Chat summaries**.

Each project now keeps a timeline of its events: tasks, decisions, handoffs, files, plans and knowledge work. Members' finished chats get summaries, which each member reviews before anything joins the timeline. Chat summaries need the project timeline: with the timeline off, the switch says "Turn on the project timeline to use chat summaries."

Turning the timeline off stops new events. What was already recorded stays readable.

## Set the daily limit

1. Under **Project Timeline**, enter a number in **Daily summary limit per member**, from 1 to 500.
2. Click **Save**.

The limit is how many chats one member can have summarized per day, across their devices. It starts at 20. Chats over the limit wait for the next day.

## How the settings combine

Three places set whether a member's chats in a project are summarized:

- **The organization**, on the Organization page. Off wins over the rest.
- **A policy** for the member, in **Policies**. A locked policy value wins over the project.
- **The project**, set by a project admin in Studio's Project admin pane under **Settings → Timeline and summaries**: **Organization default**, **On** or **Off**. It wins over an unlocked policy value.

Members can't turn summaries off for themselves. The project timeline follows the organization and the project only.

## Set chat summaries in a policy

1. In the Swarmix web dashboard, open **Policies** and the **Policies** tab.
2. Open the policy for the members you want, or click **New Policy**.
3. Under **Assistant and chat summaries**, set **Chat summaries** to **On** or **Off**.
4. To stop projects from changing it, turn on **Locked: members cannot change it in Studio**.
5. Save the policy.

For example, lock **Chat summaries** off in a policy for contractors, or lock it on for a team whose projects must keep a record.

## Choose the assistant for summaries

A summary runs on each member's assistant, the same one as for Start a task and the Home assistant. The company default and a policy's **Assistant and chat summaries** section can set its AI provider and model.

A summary sends a masked digest of the chat to that AI provider, which may differ from the agents' provider. To keep chat content with one provider, set the assistant in a policy and lock it.

## What reaches Swarmix

- The transcript stays on the member's computer. Studio builds a digest of the chat there and masks it with Data Shield before the assistant reads it.
- The Swarmix server keeps the draft summary with masked values. Only the items a member approves are stored with their real values.
- Before approval, other members see only that a summary waits, with its count and kinds of items.
- A summary a member keeps off the timeline, and an item they hide, stay visible to that member only.
- Organization admins see a project's brain only as members of that project.

## Sharing in project chats

Members can share one of their agent chats or a markdown file in a project chat post. Only the sender and the people they tag can open it. Swarmix Core stores a shared file as it is, without encryption.

To turn sharing off:

1. In the Swarmix Studio desktop app, open **Settings → Organization → Sharing**.
2. Turn off **Members can share chats and files in project chats**.

Sharing starts on. Turning it off stops new shares. Files already shared stay available until someone deletes their posts. See [Chat & handoffs](../work/chats/chat-and-handoffs.md) for what members see.

## FAQ

**Why don't members get chat summaries?**

Check the organization's **Chat summaries** switch, then the member's policy, then the project's setting. Each member also needs an assistant with an AI provider they can use.

**Our policy turns summaries off, but a project has them. Why?**

The policy value is unlocked, so the project's setting wins. Lock the value in the policy to stop projects from changing it.

**Can I read members' summaries before they approve them?**

No. A draft is visible to its member only. Other people, organization admins included, see that it waits and how many items it holds.

**What happens to a summary when I turn summaries off?**

Chats that end afterwards get no summary, and a chat waiting for its summary is skipped. Items already on the timeline stay.

## Related

- [Project brain](../work/projects/project-brain.md)
- [Chat summaries](../work/project-information/chat-summaries.md)
- [Knowledge management](./knowledge.md)
- [Project brain and chat summaries](../security/project-brain.md) in Security & data
