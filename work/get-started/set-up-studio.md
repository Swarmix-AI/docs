# Set up Studio

Go through the setup wizard the first time you open Studio, and find each choice again in Settings.

Read this page at [docs.swarmix.ai/en/work/get-started/set-up-studio](https://docs.swarmix.ai/en/work/get-started/set-up-studio).

The first time you open your workspace, Studio shows a setup wizard. It prepares what you need before your first chat with an agent: an AI provider, the assistant, your projects folder, your role, appearance, data protection and plugins. Studio leaves out each step you already did, for example in a browser Studio, and each step your organization decided for you.

### Choose how your agents run

Under **Runtime**, choose one or both:

- **Local CLI**: AI providers that run as programs on your computer, such as Claude Code or Codex. Install them and sign in to your plan from the wizard.
- **Bring your own API key**: AI providers you reach with an API key, without installing anything.

Set up more than one AI provider if you can. Agents on different models can each do the work they do best. See [AI providers](../settings/ai-providers.md).

### Check the assistant

The assistant helps you start tasks in a project. The **Assistant** step appears only when the assistant cannot answer yet. Choose an AI provider you set up in the Runtime step, and a model. See [Assistant](../settings/assistant.md).

### Choose your projects folder

Swarmix keeps each project's files on your computer, in a folder per project. Keep the suggested folder, or click **Change** to choose another. See [Projects folder](../settings/projects-folder.md).

### Tell Studio your role

Under **About you**, choose **Your role**. The New workstream dialog lists the presets for your role first, and the Plugins step suggests plugins for it. Swarmix can add a few questions to this step.

### Make it yours

Choose a theme, a chat style, the key that sends a message, how you move around Studio, and one or several screens. Changes apply at once. See [Appearance](../settings/appearance.md).

### Protect sensitive data

Keep **Data Shield** on: it masks sensitive information before a message reaches an AI provider. Optionally, download the AI-powered detection model, about 300 MB, which also catches names and free-form personal data. See [Data Shield](../settings/data-shield.md).

### Choose your Intelligence level

Intelligence builds a profile of how you work with AI, on your device. Choose a capture level: **Off**, **Structural**, **Behavioral** or **Composition**. Decide whether to share anonymised counts and timings with Swarmix.

### Set your transcript password

This **Security** step appears only when your organization uses [Transcript Sync](../settings/transcript-sync.md). Enter an encryption password twice and click **Enable encryption**, or click **Skip — I'll set this up later in Settings**. Your other devices unlock by themselves once you sign in there. Keep the password in a safe place: there is no password reset.

### Add plugins

Studio suggests plugins for your role, all selected. Clear the ones you don't want. When you click **Continue**, Studio installs the selected plugins.

### Get started

The last step lists where to go next: your AI providers, the assistant, your first project and **Start a task**. Click **Get started**.

Where your organization sets a value, the wizard shows it read-only. Where your organization recommends one, the wizard marks it.

To leave the wizard early, click **Skip for now**. Studio jumps to the last step. The wizard runs once per account: every choice in it is also in **Settings**.

## Best practices

- **Set up at least one AI provider before you leave the wizard.** Your agents and the assistant need one.
- **Keep Data Shield on.** You can fine-tune its categories later.
- **Choose your role.** Presets and plugin suggestions follow it.

## FAQ

**Can I run the wizard again?**

No. Every choice it offers is in **Settings**: AI providers, Assistant, Projects folder, Profile & security for your role, Appearance, Data Shield, Intelligence, Transcript Sync and the Marketplace for plugins.

**Why did the wizard skip a step?**

You already made that choice, for example in another Studio, or your organization decided it. In a cloud Studio, the projects folder step does not appear.

**A setting is greyed out in the wizard.**

Your organization enforces that value. Ask an organization admin.
