# Projects folder

See where Swarmix keeps your projects on this computer, move them to another folder, check that your artifacts sync, and resolve files changed on two devices.

Read this page at [docs.swarmix.ai/en/work/settings/projects-folder](https://docs.swarmix.ai/en/work/settings/projects-folder).

Swarmix keeps each project's artifacts and files on your computer, in one folder per project inside your **projects folder**. Swarmix's background service, Hive, syncs them according to your organization's storage.

To see the folder, click **Settings**, then **Projects folder** under **This computer**. The section shows the folder, where the choice comes from (your choice, your organization, or Swarmix's default), and where your artifacts sync.

## Move your projects to another folder

1. Stop your running agents.
2. Click **Move to another folder…** and choose an empty folder.

Swarmix copies your projects, checks the copy, switches to the new folder and removes the old one. The section shows each step. If the move stops, the old folder stays complete and in use.

Choose a folder outside cloud-synced folders such as OneDrive or Dropbox. Swarmix already syncs your projects itself, and a second sync doubles the traffic and can cause conflicts. Studio warns you when the folder sits inside one.

## Use a folder you moved yourself

If you moved the projects folder yourself, for example to a new disk:

1. Click **I moved it myself…**.
2. Choose the folder you moved.

Swarmix checks that it is a Swarmix projects folder and uses it.

## Check the sync

The **Sync** line says where your artifacts go: Swarmix's encrypted storage, your organization's own encrypted storage, or nowhere, when they stay on this device. Below it, Studio shows the state, such as "Syncing 3 up", "Sync offline" or "Sync error", and when your artifacts last synced. See [Artifacts](../project-information/artifacts.md).

## Resolve a file changed on two devices

When the same file changed on two of your devices at the same time, Swarmix keeps both versions: the current version and a copy from the other device. Studio tells you when you open the project, and the **Artifacts** pane marks the file **Conflict · Review**.

1. In the dialog, click **Review**. Studio opens the current version and the copy side by side in a tab.
2. Choose how to end the conflict:
   - **Keep current version** deletes the copy.
   - **Keep copy from** the other device puts the copy's content in the current version and deletes the copy.
   - **Keep both** keeps the two files.
   - For a text file, choose **Use left**, **Use right** or **Use both** for each part that differs, check the result with **Preview combined**, then click **Save combined**.

When you keep one version or save a combined one, Swarmix deletes the copy on all your devices. You can't undo this. Click **Later** to decide the next time you open the project. Files that aren't text, such as images, open in their own app, and you keep one or both.

## Best practices

- **Keep the projects folder on a local disk with space.** A move copies everything first.
- **Stop your agents before you change the folder.** Studio refuses the change while agents run.

## FAQ

**Why can't I change the folder?**

Your organization sets it ("Set by your organization."), or you use Studio in a browser, where projects stay in the workspace of that Studio.

**Studio says the folder already holds other files.**

A move needs an empty folder. Choose an empty folder, or use **I moved it myself…** for a projects folder you moved.

**Studio says the background service isn't running.**

Hive, Swarmix's background service, is not running, so the folder cannot change now. Try again once Hive runs.
