# Your files and settings

See which of your settings, keys, files and chats reach Web Studio, what your pod's own disk keeps, and what happens when you lose access.

**Limited availability.** Swarmix turns this on for each organization.

Read this page at [docs.swarmix.ai/en/work/web-studio/your-files-and-settings](https://docs.swarmix.ai/en/work/web-studio/your-files-and-settings).

Web Studio is one more of your devices. Your settings, keys and project work reach it the way they reach a second computer. Your pod also has its own disk, which keeps your work between sessions.

## What follows you

| What | Where Swarmix keeps it | In Web Studio |
|---|---|---|
| Your settings: appearance, plugin settings, Data Shield and Intelligence choices for each organization | Swarmix Core, with your account | The same as on your computers |
| Your AI provider keys and plugin secrets | Swarmix Core, encrypted with your key | The same keys, without typing them again |
| Your project files (artifacts) and project chats | Synced storage, encrypted | Synced both ways |
| Your chats with the Home assistant, outside projects | The device where you had them | Not synced |

Swarmix Core stores your AI provider keys and plugin secrets sealed with your key. Swarmix Core keeps your keys wrapped by Google Cloud KMS and releases them only to your signed-in devices; each release is logged. See [Account and your key](../settings/account.md).

You can start a project chat in Web Studio and continue it on your laptop, or the other way round.

## Your pod's disk

Your pod has its own disk, created the first time you open Web Studio. The disk keeps your agents' sessions, your working copies of project files and Studio's caches between sessions. Stopping Web Studio keeps the disk.

After you use Web Studio, Swarmix takes a snapshot of the disk, at most once a day, and keeps each snapshot for 7 days.

## When you lose access to an organization

You lose access when you leave the organization, when the organization turns Web Studio off, or when a policy or group change removes you. Your Web Studio then:

1. ends that organization's agents;
2. sends that organization's audit records to Swarmix Core;
3. deletes that organization's local data from your pod: its working folder, sync state, policy and add-in connections.

Your own settings stay. Your synced files and chats stay in synced storage. When you leave your last organization, Swarmix deletes your pod's disk and its snapshots.

## Remove your Web Studio

1. Open **Settings → Your devices**.
2. On the **Cloud Studio** row, click **Remove**.

Swarmix stops and signs out your Web Studio. See [Your devices](../settings/your-devices.md).

## FAQ

**I added an API key on my laptop. Does Web Studio use it?**

Yes. Your keys sync to each of your signed-in devices, Web Studio included.

**Why don't I see my Home assistant chats in Web Studio?**

Chats outside projects stay on the device where they took place. Chats in a project sync to your other devices.

**Can my organization admin read my keys?**

No. Your keys and secrets are sealed with your key. Swarmix Core keeps your keys wrapped by Google Cloud KMS and releases them only to your signed-in devices; each release is logged. Organizations don't read the release log.

**Do I lose my work when Web Studio stops?**

No. Stopping ends running agents and keeps your disk, files and chats. Open Web Studio to continue.
