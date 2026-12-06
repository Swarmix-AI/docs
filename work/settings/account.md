# Account and your key

Change your profile and password, use two-step sign-in with recovery codes, protect your account after a lost device, and export or delete your data.

Read this page at [docs.swarmix.ai/en/work/settings/account](https://docs.swarmix.ai/en/work/settings/account).

The **Account** group in Settings holds your account:

- **Profile & security**: your profile, password, two-step sign-in, a copy of your data, and signing out.
- **Your details**: how your organization describes you.
- **Your key**: the key that protects your data on all your devices.
- **Delete account**.

**Email preferences** and **Sign-in accounts** are in the same group. See [Email and notifications](./email-and-notifications.md) and [Sign-in accounts](./sign-in-accounts.md).

To open it, click **Settings**, then **Profile & security** under **Account**.

## Change your profile

1. Click into **Name**, type your name and click **Save changes**.
2. Under **Timezone**, choose your time zone. Scheduled emails, such as the weekly summary, then arrive at your local time.

You cannot change your email address. **Email status** shows whether you verified it.

Under **Your Role**, choose your **Company role**. The New workstream dialog then lists the [presets](../projects/workstream-presets.md) for your role first.

## Change your password

1. Under **Change Password**, enter your current password.
2. Enter the new password twice, at least 8 characters.
3. Click **Change Password**.

Swarmix then signs your account out of every other device and session. This computer stays signed in.

An account that signs in only through a company or another provider, such as Microsoft or Google, has no password, and the section does not show.

## Turn on two-step sign-in

With two-step sign-in, each sign-in also asks for a 6-digit code from an authenticator app on your phone, such as Google Authenticator, Microsoft Authenticator or 1Password.

1. Under **Two-step sign-in**, click **Set up 2FA**.
2. In your authenticator app, add an account and scan the QR code. If you cannot scan it, type the **Secret key** into the app.
3. Enter the code the app shows under **Verification code**, and click **Verify and enable**.
4. Studio shows 10 recovery codes once. Click **Copy all**, save them in a safe place such as a password manager, then click **I saved them**.

Swarmix then signs your account out of your other devices and sessions. This computer stays signed in.

## Use your recovery codes

If you lose your authenticator app, sign in with a recovery code: at the code step, click **Use a recovery code** and enter one of your saved codes. Each code works once. Studio then tells you how many codes are left. With two or fewer, click **Open settings** to make new ones.

The section shows how many codes you have left, for example **Recovery codes: 8 left**. To get a new set:

1. Click **New recovery codes**.
2. Enter the code your authenticator app shows now, and click **Make new codes**.
3. Save the 10 new codes. Your old codes stop working.

## Turn off two-step sign-in

1. Click **Disable 2FA**.
2. Enter your password. An account without a password enters the code from the authenticator app instead, or turns on **Use a recovery code instead** and enters a recovery code.
3. Click **Confirm disable**.

Your other sessions end again, and Swarmix deletes your recovery codes.

## Sign out everywhere

If you lost a device or think someone else is signed in to your account:

1. Under **Sign out everywhere**, click **Sign out everywhere**.
2. Confirm.

Every session of your account ends: this computer, your other devices, your cloud Studio and your add-ins. Running agents stop. You sign in again on each device.

## Rotate your key after a lost device

One key seals your settings, keys and chats on every device you use. After a device was lost or someone else may have used it:

1. Remove the device in [Your devices](./your-devices.md).
2. Open **Your key** and click **Rotate my key**, then **Rotate**. A new key seals your data from now on. This computer switches at once, your other devices when they next connect.
3. After your other devices have connected, click **Retire the old key**.

> [!WARNING]
> A device that has not connected since the rotation loses what it keeps sealed with the old key when you retire it.

## Check your details

**Your details** shows your units, your location and your tags in the organization. They decide which groups you are in, and so which of your organization's policies apply to you. Only your organization's admins change them.

If something is wrong:

1. Click **Something wrong?** next to the part.
2. Write what is wrong and what it should say.
3. Click **Send to admins**.

Your admins change a part marked "Comes from your company's sign-in system" in that system. They receive your report either way.

## Export your data

1. Under **Export Your Data**, click **Export my data**.
2. Choose where to save the zip file.

Studio shows its progress while it collects your data. The zip holds:

- **account.json**: your profile, sign-in methods, preferences, memberships and devices, your work in each organization, and your own entries in the audit log.
- **chats**: your chats and comments, one file per chat. The export marks the chats others shared with you.
- **files**: your files, such as task attachments and knowledge files.
- **README.txt**: what each part holds, what the export leaves out and why, and anything Studio could not include.

The export leaves out the audit trail of your agents' tool calls, posts and changes made by agents, and secrets such as passwords and keys. In a browser Studio, your browser downloads the zip.

## Log out

Click **Log out** at the bottom of **Profile & security**.

In a browser Studio, you choose between **Log out of this browser**, which keeps your cloud Studio and its agents running, and **Log out of Studio**, which ends every browser session. When you log out, you can also stop your cloud Studio.

## Delete your account

1. Click **Settings**, then **Delete account** under **Account**.
2. Click **Delete account**.
3. Review what happens to each of your organizations, and choose a new admin where Studio asks you to. Studio lists what goes and what stays.
4. Confirm: enter your password if your account has one, and type **DELETE** when Studio asks for it. Studio asks when an organization goes with your account or your account has no password.
5. Click **Delete my account**.

| Removed | Kept |
|---|---|
| Your name and email: you are shown as "Deleted User" | Your shared work in organizations that continue |
| Your password, two-step sign-in and sign-in accounts | What you set up for an organization |
| Your devices, sessions and cloud Studios | Chat transcripts kept by [Transcript Sync](./transcript-sync.md): they stay with the organization |
| Your memberships and company profile | Audit records |
| Your synced files, keys and authorizations | |
| Your preferences and notifications | |
| Organizations where you are the only member, with everything in them | |

Swarmix cancels the paid subscription of each organization that goes. An organization with other people stays: if you are its last admin, you choose a new admin first. After the deletion, you can sign up again with the same Microsoft, Google or GitHub account.

> [!WARNING]
> Deleting your account cannot be undone.

## Best practices

- **Turn on two-step sign-in and save your recovery codes.** Each sign-in then also needs your phone, and the codes get you in without it.
- **After a lost device, act in this order:** remove the device, then rotate your key.
- **Set your time zone.** The weekly summary and other scheduled emails follow it.

## FAQ

**I lost my phone with the authenticator app.**

Sign in with one of your recovery codes: click **Use a recovery code** at the code step. Then make new recovery codes, or turn two-step sign-in off and set it up again with your new phone.

**My organization blocks data export. Can I still export my data?**

Yes. **Export Your Data** exports your own data, and your organization's export block does not apply to it.

**Why don't I see Change Password?**

Your account signs in through your company or another provider and has no password in Swarmix.

**Why can't I delete my account?**

You are the last admin of an organization that has other people in it. Choose a new admin for it in the deletion steps, then continue.

**Can I change my email address?**

No. You cannot change your email address in Settings.
