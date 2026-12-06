# Set up programs and workflows

Turn on programs and workflows for your organization, get the Studio plugin to your members, and take over a program whose owners left.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/programs/set-up-programs-and-workflows](https://docs.swarmix.ai/en/run/programs/set-up-programs-and-workflows).

Programs and workflows come in two parts. **Workflows** are sequences of steps that members build and save in Studio and run in their chats. **Programs** are plans that span teams and phases, kept in the web dashboard. You turn both on for your organization, and each member installs the Studio plugin.

> [!NOTE]
> **Before you start**
> You need the organization admin role and access to the Swarmix web dashboard. Programs and workflows need the Team plan or a higher one. The web dashboard marks the feature **Beta**.

## Turn on programs and workflows

1. In the Swarmix web dashboard, open **Experiments**.
2. Find **Program Plans** and click **Enable**.
3. Find **Workflow Engine** and click **Enable**.

Turning on **Program Plans** also activates the **Program Plans** add-on on the **Add-ons** page. If either feature shows under "Not available for your plan", contact Swarmix.

| Turned on | What members get |
|---|---|
| **Program Plans** | Programs in the web dashboard, the **Workflows** tab in Studio, and running workflows in chats |
| **Workflow Engine** | **Workflow Runs** in the web dashboard, the list of the organization's runs |

## Get the plugin to your members

Members install **Programs & Workflows** from Studio's **Marketplace**. It works for the whole app and each chat, so nobody has to switch it on for an agent role. It needs Hive running on the computer, and it works in Web Studio too.

If your organization's **Plugin Policy** in the web dashboard is **Allowlist Only**, approve the plugin there first. See [Plugins and the Marketplace](../../work/plugins/plugins-and-the-marketplace.md).

## Plugin settings

Each person finds the plugin's settings in Studio under **Settings → Extensions → Programs & Workflows**:

- **Enable Agent Tools** gives agents the tools to find, start and follow workflows. Turn it off to keep agents from starting workflows on their own.
- **Auto-Recover on Restart** resumes running workflows after Hive restarts.

## Take over a program whose owners left

When a member leaves your organization, Swarmix removes them from its programs. A program whose last owner left has nobody who can change it or add members.

1. In Studio, open **Settings → Extensions → Programs & Workflows**.
2. Under **Programs without an owner**, find the program.
3. Click **Become owner**.

You become the program's owner and can add members again. As an organization admin, you have no rights in other programs unless their owners add you.

## FAQ

**Members see "Workflows are turned off for your organization."**

**Program Plans** is off under **Experiments**. Enable it.

**Members see "Your organization does not have the workflows server plugin."**

The **Program Plans** add-on isn't active. Disable and enable **Program Plans** under **Experiments**, or activate the add-on on the **Add-ons** page.

**The Workflows button doesn't show in Studio.**

Studio shows it after you install the plugin, while Hive runs on the computer.

## Related

- [Programs](./programs.md)
- [Workflows](../../work/workflows/workflows.md)
