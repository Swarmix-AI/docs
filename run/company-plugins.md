# Company plugins

Publish your organization's own Studio plugins so only your members can install them, and manage their releases.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/company-plugins](https://docs.swarmix.ai/en/run/company-plugins).

A company plugin is a Studio plugin that your organization builds and publishes for itself. Only your members see it and can install it. You publish each version as a release, and you can withdraw a version later.

> [!NOTE]
> **Before you start**
> You need the organization admin role, the Swarmix Studio desktop app, and the plugin's release folder from the developer who built it.

## Create the plugin

1. Open **Settings → Organization → Company plugins**.
2. Under **New plugin**, enter a name and, if you want, a description.
3. Click **Create**.

The heading shows how many plugins your organization has, such as "New plugin (3 of 20)".

## Publish a release

1. Click **Releases** on the plugin.
2. Under **New release**, enter the version, such as "1.0.0", and click **Create draft**.
3. On the draft, click **Upload release folder…** and choose the plugin's release folder.
4. If the plugin downloads a file at install, such as a model, click **Add download file…**. Enter an id and the place it goes, such as `${MODELS_DIR}/my-plugin/model.onnx`.
5. If the plugin runs a program of its own, click **Add native program…**. Choose the platform and enter the program's path inside the file, such as `bin/my-tool`.
6. Click **Publish** and confirm.

After you publish, members of your organization can install the release, and its files can no longer change. To fix something, publish a new version.

## What members get

Members find published company plugins where they install other plugins in Studio. Your organization's files sit in Swarmix Core's private storage, and only your members can download them.

In [Web Studio](./web-studio-and-pods/set-up-web-studio.md), each member's cloud Studio picks up a new release the next time it starts.

A policy can name company plugins like other plugins, for example to block one for a group. See [Tools and external services](./policies/tools-and-services.md).

## Withdraw or delete

- **Withdraw** stops members from installing that version. Copies already installed keep working until they update.
- **Delete** removes the plugin and its draft releases. Withdraw each published release first.

Swarmix Core records each of these actions in your organization's audit trail.

## What a company plugin can hold

A company plugin runs in Studio on members' computers and in Web Studio. It can't add parts to Swarmix Core or hosted services. Your organization can have up to 20 company plugins.

## Best practices

- **Raise the version with each release.** A published release can't change.
- **Publish a new version before you withdraw the old one**, so members keep a version to install.
- **Keep the release folder from each published version** with your source, so you can rebuild it.

## FAQ

**How do we build the release folder?**

The developer builds it from the plugin's source. Swarmix hasn't published a guide to the folder's contents yet.

**Can another organization install our plugin?**

No. Only members of your organization see and install it.

**I can't delete a plugin.**

You published one of its releases. Withdraw each published release, then delete the plugin.

## Related

- [Tools and external services](./policies/tools-and-services.md)
- [Set up Web Studio](./web-studio-and-pods/set-up-web-studio.md)
