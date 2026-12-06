# AI providers

Install the AI providers your agents run on, sign in with your plan or add an API key, and see what your organization provides.

Read this page at [docs.swarmix.ai/en/work/settings/ai-providers](https://docs.swarmix.ai/en/work/settings/ai-providers).

An **AI provider** runs your agents, for example Claude Code, Claude API or OpenAI Codex. Some providers run as a program on your computer, others through their API. **AI providers** lists the ones your organization allows, with their state on this computer.

To open it, click **Settings**, then **AI providers** in the **AI** group.

## Install an AI provider

1. Find the AI provider. Its card shows **Not installed** or **Update available** when it needs you.
2. Click **Install**, or **Update** when the card says **Update available**.

If an install fails, the card shows the command to run in a terminal instead.

If your organization sets the version, the version list under **Advanced** says "Set by your organization." and you can't choose another one.

## Sign in or add an API key

Each AI provider needs one of these:

- **Sign in with plan**: Studio opens the provider's page in your browser, and you sign in with your subscription, for example Claude or ChatGPT. Studio says "Signed in. Agents pick up the credentials automatically."
- **API key**: paste a key from the provider and click **Save key**. For a provider that also offers a plan sign-in, first click **Or use an API key instead**. The provider bills your API account for the key, separately from any plan. Hive keeps the key encrypted.
- **No sign-in needed**: nothing to do.

Click **Test** to check the connection. To remove your sign-in or key, click **Sign out** or **Clear key** on the card.

## What your organization provides

Your organization can give a key or a sign-in for everyone. The card then says "Using your organization's key" or "Signed in by your organization", and you set nothing for that AI provider. Your own key is not used while your organization provides one.

AI providers your organization does not allow do not show.

## Advanced settings

**Advanced** holds the versions installed, the API address, the program's path and extra environment variables. Change them only when your IT team asks you to. A card marked "Advanced settings differ from the defaults" has changes there.

## In Web Studio

In Web Studio, Studio doesn't install AI providers itself, and agents use API keys: yours or your organization's. Your organization's subscription works where Swarmix and your organization allow it. Signing in with your own subscription works only in the desktop app. See [Work in the browser](../web-studio/work-in-the-browser.md).

## FAQ

**An agent says Key required.**

Its AI provider needs your sign-in or an API key. Open its card here and sign in or add a key.

**Why can't I change the key?**

Your organization provides it. The card says "Using your organization's key".

**An AI provider I need is missing.**

Your organization does not allow it. Ask an organization admin.
