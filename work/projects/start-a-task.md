# Start a task

Describe the work you need, and Studio's assistant picks the project's agent or crew and prepares its instructions.

Read this page at [docs.swarmix.ai/en/work/projects/start-a-task](https://docs.swarmix.ai/en/work/projects/start-a-task).

**Start a task** starts work from a description instead of from an agent. You describe the task. Studio's assistant picks the agent or crew in the project that fits the task and writes its instructions. You review the instructions and start the agent.

> [!NOTE]
> **Before you start**
> Only project admins and editors start tasks. The assistant needs an AI provider and model in **Settings → Assistant**, and the AI provider's key or sign-in in **Settings → AI providers**. If something is missing, Start a task shows where to set it.

## Start a task

1. Open the project. **Start a task** sits under the cards on the project overview.
2. In **Describe the task**, enter the work you need, for example "Create a presentation for the Q3 review". Send the message.
3. Answer the assistant's questions. Click one of the offered answers, or enter your own answer.
4. Read the proposal: the agent or crew the assistant picked, with its reason. Click **Accept**, or click **Something else** for another proposal.
5. If Studio asks for set-up, complete the steps and click **Save and continue**. See [Set up on this computer](#set-up-on-this-computer).
6. Read the instructions for the agent or crew. Click **Start**, or click **Change something** to edit the instructions.

Studio opens a new chat with the agent or crew and sends the instructions as the first message. Studio also saves the task as a choice for later use. See [Choices and team ideas](./choices-and-team-ideas.md).

Without a clear task, click **I'm not sure, suggest** for a suggestion from the assistant. **Start over** clears the questions and answers. Switching organization, signing out and quitting Studio also clear them.

## Set up on this computer

An agent or crew can need a few settings on each computer. After **Accept**, the **Set up for this task** dialog asks only for the missing settings:

- an AI provider and model for the agent;
- a working folder, on this computer or in a drive;
- a sign-in to a service that the agent's plugins use.

Your choice of AI provider and model carries over to your other computers. The working folder applies only to this computer.

For set-up ahead of a task, click **Ready to work here** above the task box. The button shows while something is missing for you in this project. Click **Set up** next to each item. Project admins find this list on the **Agents** tab of [Project admin](./project-admin.md).

## Start an agent or crew directly

**Or start with**, under the task box, starts an agent or crew without the assistant. The list shows the project's agents and the crews that your organization's policy allows you. Click an agent or crew to start its chat. A warning dot marks an agent or crew with missing set-up. Click it to open its set-up.

In Project view, **My recent chats** lists your earlier chats in the project. In Chat view, the left pane lists your chats.

## Best practices

- **Describe the result you need.** "A ten-slide deck for the Q3 review, based on the roadmap document" gives the assistant more detail than "Q3 deck".
- **Keep the project's purpose current.** The assistant reads the purpose to pick an agent and to spot tasks for another project. A project admin edits the purpose on the project overview.
- **Reuse tasks that work.** Star a choice you start often, and share the choice with your team.

## FAQ

**Why can't I start a task in this project?**

Viewers read a project but cannot start tasks or agents. Ask a project admin for the editor role. See [Project members and roles](./members.md).

**The assistant says the task does not belong in this project.**

The assistant compares your task with the project's purpose and agents. Start the task in a better-suited project, or ask a project admin about the project's scope.

**Studio says the agent already has its chat open.**

The agent or crew has an open chat already. Finish or close that chat, then click **Start** a second time.

**Is my task sent to the AI provider as I wrote it?**

No. Hive's Data Shield masks sensitive data in your messages before they reach the AI provider. The assistant's answers reach you unmasked, and the agent receives unmasked instructions.

**My message was not sent.**

Your organization limits chat use, and each message to the assistant counts toward the limits. At a limit, Studio shows "Not sent." with the reason.
