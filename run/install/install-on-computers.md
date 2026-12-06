# Install Studio on computers

Choose who installs Swarmix Studio, get the installers, and remove Studio from a computer with or without its data.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/install/install-on-computers](https://docs.swarmix.ai/en/run/install/install-on-computers).

People can install Swarmix Studio themselves, or your IT team installs it for them. Both use the same installers from your Swarmix server.

> [!NOTE]
> **Before you start**
> Check the [Requirements](../rollout/requirements.md). You need the web address of your Swarmix server's web dashboard: it's in the invitation emails.

## Choose who installs Studio

| Who installs | When it fits |
|---|---|
| Each person, from What's New | People have administrator rights on their computers, or use macOS or Linux |
| IT, with your device management tool | IT manages the computers, or you want each computer on the same version. See [Managed installs](./managed-installs.md) |

You can mix both: IT installs on managed laptops, and contractors install on their own computers.

## Get the installers

1. Open your Swarmix server's web dashboard and sign in. It opens on **What's New**.
2. Under **Get the Desktop App**, download the file for each system you support.

| System | File |
|---|---|
| Windows | `swarmix-client-<version>-win-x64-setup.exe` |
| macOS | a disk image (`.dmg`) or an installer package (`.pkg`) |
| Linux | an AppImage, a `.deb` or a `.rpm` package |

Each Studio build connects to one Swarmix server, the one whose What's New offers it. Take the installers from your own server's What's New, not from another organization's.

## What the installer does

- **Windows:** installs Studio for each user of the computer, adds **Swarmix Studio** to the desktop and the Start menu, and shows the license agreement.
- **macOS:** the disk image lets the person drag **Swarmix Studio** to **Applications**; the installer package puts it there.
- **Linux:** the package installs the `swarmix-studio` program; the AppImage runs without installing.

Each installer puts Studio and Hive on the computer. Studio starts Hive when it opens.

If a computer still has a copy of Studio from before version 0.9, which installed for one user only, the new Studio removes that copy the first time the user opens it. The user's data stays.

For what people see when they install, see [Install Swarmix Studio](../../work/get-started/install-studio.md).

## Remove Studio from a computer

On Windows, uninstall **Swarmix Studio** from **Settings → Apps**. The uninstaller asks two questions:

1. "Also delete your local data (chats, knowledge, settings)?" Swarmix's server keeps what Studio synced.
2. "Also delete your projects folder?" Changes not yet synced are lost.

Both answers default to **No**. The uninstaller also stops Hive, puts back the environment variables that external agent routing changed, removes the Office add-in registrations and Hive's keychain entries. Swarmix Bridge stays: remove it on its own.

If the uninstaller can't remove something, it says so and writes the list to `swarmix-uninstall.log` in the temp folder.

On macOS, click the Swarmix icon in the menu bar and choose **Remove Swarmix from this Mac…**. It asks the same two questions.

## Best practices

- **Keep the installers of the version you deploy**, so you can reinstall the same version on a replaced computer.
- **Keep local data when you reinstall.** Answer **No** to both questions, and the person finds their chats and settings again.
- **Ask people to let unsynced changes sync** before you remove Studio and delete the projects folder.

## FAQ

**What's New shows no download buttons.**

Swarmix hasn't published a release for your server yet. Contact Swarmix.

**The uninstaller says the background service couldn't be stopped.**

Restart Windows, then delete the `.swarmix` folder in the user's folder.

## Related

- [Managed installs](./managed-installs.md)
- [Updates](./updates.md)
