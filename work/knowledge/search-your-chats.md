# Search your own chats

Let the Knowledge Assistant search your past chats with agents, indexed where your chats are kept and shown only to you.

Read this page at [docs.swarmix.ai/en/work/knowledge/search-your-chats](https://docs.swarmix.ai/en/work/knowledge/search-your-chats).

The Knowledge Assistant can search your own past chats with agents. The search runs where your chats are kept, the results are for you alone, and your chats don't go to the Swarmix server.

> [!NOTE]
> **Before you start**
> Your organization allows this unless an organization admin turned it off. Then **Your chats** shows "Your organization has turned this off."

## Turn it on

1. In the [Knowledge Assistant](./knowledge-assistant.md), under **Search in**, click **Your chats**.
2. Read the note and click **Turn on**.

You can also turn on **Search my own chats** in **Settings → Extensions → Knowledge Assistant**, under **Services you can search**.

Studio reads your existing chats once, in the background. While it reads, the results say "Still reading your chats", with how far it has got, and the results grow as it goes. New messages join the search when they are saved.

## Search your chats

With **Company knowledge** and **Your chats** both chosen, a question searches both. Your chats appear in their own group, **Your chats**, marked "Only you see these". Each card shows the chat's title, who wrote the passage ("You" or the agent) and when. Click a title to open the chat at that passage.

To search your chats alone:

1. Under **Search in**, choose **Your chats** if it isn't chosen.
2. Click **Company knowledge** to clear it.

The question box then asks "What did you discuss with your agents?". A question asked this way stays off the Swarmix server. It searches no other service, names no people and stays out of your recent questions.

The search matches words, not meaning. Use the words the chat would contain, and try other words when little comes back. The assistant does the same when it writes the answer.

## What it searches

- Your chats with an agent: your messages and the agent's replies.
- Your crew chats: your messages and the crew members' replies, marked **Team chat**.
- The chats of the organization you work in now, on this computer. A chat from another of your devices counts once it has reached this computer.

Tool calls, their results and the agents' thinking are left out.

## What stays where

- Hive keeps the search index next to your chats, sealed with your key.
- The assistant reads only the passages a search finds, masked by Data Shield. If the assistant's AI provider is reached through the Swarmix server, your chats don't go to it.
- The audit trail records that the search ran, without the question or what it found.
- Nobody else sees the results: not your colleagues, and not your organization's admins.

> [!NOTE]
> **In Web Studio**
> Your Web Studio searches your chats in the same way. Your chats and their index stay on your Web Studio's own disk, sealed with your key.

## Turn it off

Turn off **Search my own chats** in **Settings → Extensions → Knowledge Assistant**. Studio deletes what it read for the search.

When an organization admin turns the feature off for the organization, each computer deletes its index. If the admin turns it on again, Studio reads your chats again at your next search.

## FAQ

**Can my admin or my colleagues read my chats through this?**

No. The search runs where your chats are kept, and only you see its results. An organization admin can only allow or forbid the feature.

**Why doesn't it find a chat I remember?**

The search matches words, so try the words the chat used. It searches the chats of your current organization on this computer, and Studio may still be reading your chats the first time.

**Why can't I choose Your chats?**

Your organization turned the feature off, or this version of Studio can't search chats. The reason shows next to **Your chats**.

## Related

- [Knowledge Assistant](./knowledge-assistant.md)
- [Data Shield](../settings/data-shield.md)
