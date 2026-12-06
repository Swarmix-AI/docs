# Transcript Sync

Encrypt your agent chat transcripts and keep them in your organization's encrypted storage, where your organization can inspect them after an incident.

Read this page at [docs.swarmix.ai/en/work/settings/transcript-sync](https://docs.swarmix.ai/en/work/settings/transcript-sync).

**Transcript Sync** keeps the transcripts of your agent chats in Swarmix's storage, encrypted on your computer before upload. Your organization holds an escrow key. With it, your organization's admins can open a transcript after a serious incident, such as a data leak, when your industry requires an inspection. Swarmix records each such access, and you get a notification.

Transcript Sync is separate from the way your chats reach your other devices: that sync seals them with your own key. See [Account and your key](./account.md#rotate-your-key-after-a-lost-device).

Your organization decides whether Transcript Sync is on. Without your organization's escrow key, the section says "Escrow services not configured".

## Set up Transcript Sync

Studio shows a banner, "Transcript sync available", when your organization uses Transcript Sync and you have not set it up.

1. Click **Set up** on the banner, or click **Settings**, then **Transcript Sync**.
2. Click **Set up encryption**.
3. Enter an encryption password twice, at least 8 characters, and click **Enable encryption**.

The section then says **Encryption active**. Studio syncs your transcripts when it starts, every 30 minutes and when you close a chat. To sync at once, click **Sync now**.

Your other devices unlock Transcript Sync by themselves after you sign in: the key travels with your account, sealed with [your key](./account.md#rotate-your-key-after-a-lost-device). Studio asks for the encryption password only on a device where that key can't be opened.

## Unlock Transcript Sync on a device

When this device can't open the key your account carries, it shows "Transcript sync locked".

1. Click **Unlock** on the banner, or open **Settings → Transcript Sync**.
2. Enter your encryption password and click **Unlock**.

## Change your encryption password

1. In **Transcript Sync**, click **Change encryption password**.
2. Enter your current password, then the new one twice.
3. Click **Change password**.

The new password replaces the old one for your account. Your other devices keep syncing, because they unlock with the key your account carries, not with the password. Your existing transcripts stay as they are.

## If you lost your password

Your organization keeps an escrow copy of the key. Ask your organization's admins to help you recover your transcripts through escrow.

If this device can't open the key and your admins can't help, you can start again with a new key: click **Forgot password? Reset encryption key**, then enter a new password and click **Reset encryption key**.

> [!WARNING]
> A reset discards your old key. Transcripts encrypted with it become permanently unrecoverable.

## When your organization opens a transcript

An organization admin can open one of your transcripts through escrow, and must give a reason. Swarmix records who opened which transcript, when and why. You get a notification: "An admin accessed your transcript … via escrow", with the reason.

Your uploaded transcripts stay with your organization when you leave it, when an admin removes you, and when you delete your account. Your organization may need them for an inspection years later.

## FAQ

**The section says Escrow services not configured.**

Your organization has not set up its escrow key, so Transcript Sync is not available. Ask an organization admin.

**I don't see the banner or any sync.**

Your organization turned Transcript Sync off, or has no escrow key. The sync of your chats between your devices works separately.
