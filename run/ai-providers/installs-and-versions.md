# Installs and versions

See how AI providers get onto members' computers and in Web Studio, and set the version members run.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/ai-providers/installs-and-versions](https://docs.swarmix.ai/en/run/ai-providers/installs-and-versions).

Members install the AI providers they use from Studio. You can set which version they run, for the whole organization or for a group.

> [!NOTE]
> **Before you start**
> You need the organization admin role and the Swarmix Studio desktop app. Versions sit in the **Settings for all members** of each AI provider, in the [AI Provider Catalog](./provider-catalog.md), and in a policy's AI provider settings.

## How AI providers get onto computers

Some AI providers run a program on the computer, such as a command-line tool, and some use a library inside Studio. Members install both from **Settings → AI providers**:

1. The AI provider's card shows **Not installed** or **Update available**.
2. The member clicks **Install** or **Update**.
3. If the install fails, the card shows the command to run in a terminal. After a manual install, the member clicks **Refresh**.

See [AI providers](../../work/settings/ai-providers.md) for what members see.

Each agent runs with its own settings folder for the AI provider, so agents on one computer don't share the provider's local files.

## Set the version members run

1. Open **Settings → AI providers**, click **Admin**, and expand the AI provider.
2. Under **Settings for all members**, find **CLI Version** for a command-line tool, or **SDK Version** for a library.
3. Choose a version, or **Custom...** to type one. **Any (latest)** removes the setting.
4. Choose **Exact** to pin that version, or **Minimum** to allow it and newer ones.
5. Click **Save**.

To set another version for one group, set it in the AI provider's **Settings** in that group's policy. See [AI provider and model rules in policies](./provider-rules-in-policies.md).

Members then see "Set by your organization." next to the version, and can't choose another one.

> [!WARNING]
> Studio doesn't install the version you set by itself yet. A member's **Install** and **Update** install the newest version. The **Auto-update CLI** and **Auto-update SDK** switches don't change anything yet.

## Point to a program in another place

If your company installs an AI provider's program in a folder Studio doesn't search, enter its location in **Binary Path** under **Settings for all members**. Studio then runs the program from there on members' computers.

## In Web Studio

In [Web Studio](../web-studio-and-pods/set-up-web-studio.md), members don't install AI providers. Swarmix provides the AI providers' programs and chooses their versions. The versions you set don't apply there.

## Best practices

- **Leave versions on Any (latest)** unless an AI provider's new release breaks your work. Until Studio installs the version you set, a pinned version only stops members from choosing another one.
- **Tell members before you set a minimum version**, so they update from their AI providers page.
- **Use Binary Path only for company-managed installs.** Studio finds programs in their usual places by itself.

## FAQ

**A member's install fails.**

The card shows the command to run in a terminal. Your IT team can run it, or install the AI provider with your software deployment tool, then the member clicks **Refresh**.

**Can I see which version each member runs?**

Each member sees their installed version on the AI provider's card in **Settings → AI providers**.

## Related

- [AI providers](../../work/settings/ai-providers.md)
- [Keys and settings for all members](./keys-for-all-members.md)
