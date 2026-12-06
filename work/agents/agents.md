# Agents

Find a project's solo agents and crews in the Agents menu, see whether each is ready, and start a chat.

Read this page at [docs.swarmix.ai/en/work/agents/agents](https://docs.swarmix.ai/en/work/agents/agents).

An **agent** is an AI assistant that works in a project, such as Claude Code, Codex or Goose. Each agent has a role, an AI provider and model, and a working folder. A project has two kinds:

- **Solo agents**: "One agent you chat with directly."
- **Crews**: "Several agents with a lead, run as one session." See [Crews](./crews.md).

Project admins add agents and crews in [Project admin](../projects/project-admin.md). Each member then sets up what is personal to their computer. See [Set up an agent](./set-up-an-agent.md).

## Open the Agents menu

Click **Agents** in the side menu. The menu has two tabs:

- **Project**: the project's **Crews** and **Solo Agents**.
- **External**: outside tools, such as Claude Code or Codex CLI, connected to the project through the Swarmix gateway.

## See whether an agent is ready

Each solo agent shows a badge:

| Badge | Meaning |
|---|---|
| Ready | The agent is ready for a chat. |
| Active | The agent runs in one of your chats. |
| In use | Your chat with the agent is open, and the agent allows one chat at a time. |
| AI provider not set | The agent has no AI provider yet. |
| AI provider not installed | The AI provider is not installed on this computer. |
| Key required | The AI provider needs your sign-in or API key. |
| Model not offered | The AI provider does not offer the agent's model. |
| Revoked | The agent has no access any more. |

For the badges that need set-up, click **Configure agent** on the agent. See [Set up an agent](./set-up-an-agent.md).

A crew shows how many of its agents are ready, for example "3/4 ready". **Check crew** opens what is missing.

"Also running" names colleagues who run the same agent in their own chats.

## Start a chat

- On a solo agent, click **New Chat**, or drag the agent into the workspace. See [Chat with an agent](../chats/chat-with-an-agent.md).
- On a crew, click **Crew session**, or drag the crew into the workspace. See [Crews](./crews.md).

You can also start from the task: describe it in [Start a task](../projects/start-a-task.md), and the assistant picks the agent or crew.

## Open an agent's past chats

Click the history button on the agent. It shows the number of past sessions. Choose a chat to resume it.

## FAQ

**Why is the Agents menu empty?**

The project has no agents or crews yet. A project admin adds them in Project admin.

**Why can't I start a chat?**

Viewers can read agent chats but cannot start them. An agent with a set-up badge, such as "Key required", needs its set-up before a chat.

**Why can't I add an agent?**

Only project admins add agents and crews to a project.
