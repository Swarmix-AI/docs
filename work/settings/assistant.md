# Assistant

Choose the AI provider and model of Studio's assistant, and the plugins the Home assistant can look things up with.

Read this page at [docs.swarmix.ai/en/work/settings/assistant](https://docs.swarmix.ai/en/work/settings/assistant).

Studio's **assistant** helps you start tasks, find your way in Studio and draft workflows. It works whenever it has an AI provider and a model you can use. In **Assistant**, you choose them, unless your organization does.

To ask the assistant, click **Ask the assistant** on the **AI Assistant** card on Home. It can explain any page in Studio and fill in forms for you. You check and confirm each change.

To open its settings, click **Settings**, then **Assistant**.

## Choose the assistant's AI provider and model

The section first says where the assistant's choice comes from:

- "Your organization sets the assistant: …": your organization chose it, and you cannot change it.
- "The assistant uses your organization's choice: …": your organization suggests it, and you can pick your own.
- "The assistant uses your choice.": you picked it.

To pick your own:

1. Under **AI provider**, choose the AI provider.
2. Under **Model**, choose the model.
3. Click **Save assistant settings**.

To go back to your organization's suggestion, click **Use the company choice**.

The assistant needs your sign-in or an API key for its AI provider. If one is missing, the section says so. Add it in [AI providers](./ai-providers.md).

## Let the Home assistant look things up

In Chat view, the Home assistant can also look things up outside your projects, for example on the web, with the tools of some plugins. These tools only read.

Under **Home assistant: looking things up**, switch on each plugin you want, and click **Save assistant settings**. Each plugin is off until you switch it on, and your organization's policy still decides: a plugin it blocks shows "Blocked by your organization". A change applies to your next Home conversation.

## FAQ

**Why can't I change the assistant's AI provider?**

Your organization sets the assistant. The section says "Your organization sets the assistant".

**The section says no installed plugin can look things up.**

None of your installed plugins has tools that look things up outside your projects.
