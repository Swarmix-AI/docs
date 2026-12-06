# Swarmix Goose

Run an agent on Goose, with a local model through Ollama, LM Studio or llama.cpp, or with a cloud provider of your choice.

Read this page at [docs.swarmix.ai/en/work/plugins/goose](https://docs.swarmix.ai/en/work/plugins/goose).

Swarmix Goose adds Goose, an open-source agent, to Studio as an AI provider. A Goose agent runs on the model you choose: a model on your own computer through Ollama, LM Studio or llama.cpp, or a cloud provider such as Anthropic, OpenAI or Google Gemini.

> [!NOTE]
> **Before you start**
> Install **Swarmix Goose** from the [Marketplace](./plugins-and-the-marketplace.md). It runs in the Studio desktop app. For a local model, install and start Ollama or LM Studio, or download a model file in the plugin's settings.

## Choose your default model

1. Open **Settings** → **Extensions** → **Swarmix Goose**.
2. Under **Default Provider**, choose where the model runs, for example Ollama, LM Studio, Local Inference (llama.cpp), Anthropic or OpenAI.
3. For Ollama or LM Studio, check the address, for example `http://localhost:11434` for Ollama.
4. Search for a model and choose it, for example `qwen3`. For llama.cpp, download a GGUF file.

Without changes, Goose uses Ollama and the `qwen3` model.

For a cloud provider, enter its key on the **Swarmix Goose** card under **Settings** → **AI providers**.

## Run an agent on Goose

1. In the agent's settings, choose **Swarmix Goose** as the AI provider. Studio says that its model and settings are under **Plugins** → **Swarmix Goose**.
2. Open **Plugins** → **Swarmix Goose**.
3. Choose the **Provider** and **Model** for this agent. Leave them empty to use the defaults.
4. Optional: set **Max turns** and the Goose **Extensions** to turn on, for example `developer`.

Goose asks for approval before its actions.

## Max turns

A turn is one request to the model and its reply. Goose stops a session after the set number of turns, 100 by default. Raise it for long tasks, or set it per agent under **Plugins** → **Swarmix Goose**.

## Best practices

- **Check that Ollama or LM Studio runs before you start the chat.** Goose can't reach a local model that isn't running.
- **Pick a model that fits your computer.** A large local model needs memory and a strong graphics card.

## FAQ

**Studio says "Ollama responded" with an error.**

Start Ollama on your computer and check the **Ollama Host** address. Then click **Refresh model list**.

**My organization set Goose's values and I can't change them.**

Your organization can set Goose's provider and model for members. Studio then locks those values.

**Can I use Swarmix Goose in Web Studio?**

Not yet. It runs in the Studio desktop app.

## Related

- [Set up an agent](../agents/set-up-an-agent.md)
- [AI providers](../settings/ai-providers.md)
