# Set up an agent

Give an agent an AI provider and a working folder on your computer, and see which settings your project admin decides.

Read this page at [docs.swarmix.ai/en/work/agents/set-up-an-agent](https://docs.swarmix.ai/en/work/agents/set-up-an-agent).

A project admin adds an agent to the project with its role. Before you chat with it, the agent needs a few things on your computer: an AI provider you can use, and a working folder. This page shows where to set them, and which settings your project admin decides for everyone.

## Set up the AI provider

The AI provider runs the agent, for example Claude, Codex or OpenAI. Studio needs the AI provider installed and signed in on your computer.

1. Open **Settings → AI providers**.
2. Find the AI provider. Install it if Studio offers **Install**.
3. Sign in with your plan, for example a Claude or ChatGPT subscription, or add an API key.

Your organization can give the key or the sign-in for everyone. The AI provider then says "Using your organization's key" or "Signed in by your organization". You set nothing for that AI provider.

## Open an agent's settings

1. Click **Agents** in the side menu.
2. On the agent, click **Configure agent**.

The settings have three sections:

- **Configuration**: the AI provider, model and working folder for this agent on this computer.
- **Profile**: the agent's role.
- **Plugins**: the plugin settings for this agent.

Start a task offers the same set-up: a row under **Ready to work here** opens only the missing steps. See [Start a task](../projects/start-a-task.md).

## Choose the AI provider and model

Under **AI provider & model**, choose the AI provider and the model. **On This Device** marks your own choice. **Admin default** shows what the project admin chose for members who have not picked their own.

Your project admin can lock these values for everyone. The settings then show **Set by Your Admin**, read-only. Your organization's policy can also set the AI provider and model: the settings say "Your organization sets the AI provider and model."

Your AI provider and model follow you to your other computers.

## Choose the working folder

The working folder is where the agent reads and writes files.

1. Under **Working Directory**, open the folder picker.
2. Choose a folder on your computer, or a folder from a connected drive plugin, for example OneDrive.

Leave it empty to let the agent work in the project's own folder, which Hive syncs. The working folder stays on this computer. Your organization's policy can set it for you: the settings then say "Your organization sets the working folder."

## Choose the agent's accounts

Some agents use plugins that reach a service as you, for example Microsoft Teams. Under **Accounts**, choose the account each plugin uses. Studio keeps this choice on your computer.

## For project admins: set values for everyone

Project admins see **For Every Member** on a solo agent. The AI provider, model and permission mode set there apply to each member who has not picked their own. With **Block changes by members** on, everyone uses them, and members see the values as **Set by Your Admin**.

To add or delete agents, use [Project admin](../projects/project-admin.md).

## Best practices

- **Leave the folder empty for shared work.** The project's own folder syncs through Hive.
- **Lock the AI provider and model when the results must match.** With **Block changes by members**, each member's agent runs on the same model.

## FAQ

**Why can't I change the AI provider, model or folder?**

The agent runs in one of your chats. Studio says "Agent is spawned. Its AI provider, model and working folder can't be changed until you close your active sessions for this agent." Close the chat, then change the settings. Only a project admin changes a value marked **Set by Your Admin**.

**The agent says Key required.**

The AI provider needs your sign-in or an API key. To add either, open **Settings → AI providers**.

**The agent says AI provider not installed.**

The AI provider's program is not on this computer. Install it in **Settings → AI providers**.

**Where do I set up a crew?**

A crew has its own settings for its folder and, where the crew template allows, its AI provider and model. See [Crews](./crews.md).
