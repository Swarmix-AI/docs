# Managed installs

Deploy Swarmix Studio silently with your device management tool, control updates with a policy, and remove Studio silently.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/install/managed-installs](https://docs.swarmix.ai/en/run/install/managed-installs).

If your company manages its computers, your IT team can install Swarmix Studio with its device management tool, such as Microsoft Intune or Configuration Manager. You then decide with a policy whether Studio downloads updates by itself, or IT deploys each version.

> [!NOTE]
> **Before you start**
> You need the installers from **What's New** on your Swarmix server. See [Install Studio on computers](./install-on-computers.md). To control updates with a policy, you need the organization admin role and policies turned on. See [How policies work](../policies/how-policies-work.md).

```mermaid
flowchart LR
w["What's New: installers"] --> it["Your device management tool"]
it --> c["Computers: Studio and Hive"]
p["Policy: Updates"] --> c
r["Swarmix: new release"] --> c
```

*IT deploys Studio. A policy decides whether Studio downloads updates by itself.*

## Deploy on Windows

The Windows setup installs Studio for each user of the computer. Your device management tool can run it as SYSTEM.

1. Add `swarmix-client-<version>-win-x64-setup.exe` to your device management tool as an application.
2. Set the install command to the file name followed by `/S`, for a silent install.
3. Assign it to the computers or users who get Studio.

The setup puts Studio and Hive in the program folder and adds the shortcuts. Studio's own updater runs the same setup with `/S`.

Each Studio build connects to one Swarmix server. No install option changes the server, the organization or the account: people sign in when they first open Studio.

## Deploy on macOS

Deploy the installer package (`.pkg`) with your device management tool. It installs **Swarmix Studio** in **Applications** and replaces an older copy.

## Deploy on Linux

Deploy the `.deb` or `.rpm` package with your distribution's package tools.

## Control updates

Studio checks for a new version when it starts and every four hours. By default it downloads the update and asks the person to install it. On Windows, installing needs administrator rights.

Where people don't have administrator rights, IT deploys each version:

1. In a policy for those computers' users, open **General › Updates**.
2. Turn off **Auto-Update App** and lock it.
3. Publish the policy.
4. When Swarmix publishes a release, download the new installers from What's New and deploy them as above.

**Auto-Download Plugins** and **Download Policy** sit in the same category. **Download Policy** set to **Unmetered only** skips automatic downloads on metered connections. See [Updates](./updates.md).

## Remove Studio silently

On Windows, the setup registers an uninstall command with the computer. Run the uninstaller with `/allusers /S`. A silent uninstall keeps the person's local data and projects folder.

To remove local data too, remove Studio from **Settings → Apps** on the computer and answer **Yes** to the first question. See [Install Studio on computers](./install-on-computers.md).

## Best practices

- **Pilot the package on a few computers** before you assign it widely.
- **Turn off Auto-Update App only where people lack administrator rights.** Elsewhere, people get fixes as soon as Swarmix publishes them.
- **Deploy new versions promptly.** Swarmix can set a minimum version, and an older Studio then stops until it updates. See [Updates](./updates.md).

## FAQ

**Can we preconfigure the server or sign people in?**

No. The server is part of the build from your What's New, and each person signs in when they first open Studio. With single sign-on, they sign in with their company account. See [Single sign-on](../users/sso.md).

**Can I see which version each computer runs?**

No. Each person sees their version under **Settings → Updates** in Studio.

## Related

- [Install Studio on computers](./install-on-computers.md)
- [Updates](./updates.md)
