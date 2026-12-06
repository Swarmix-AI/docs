# Open Web Studio

Sign in to Web Studio in your browser, choose an organization, and start, stop or restart your Web Studio.

**Limited availability.** Swarmix turns this on for each organization.

Read this page at [docs.swarmix.ai/en/work/web-studio/open-web-studio](https://docs.swarmix.ai/en/work/web-studio/open-web-studio).

You open Web Studio at its address in your browser and sign in with your Swarmix account. Swarmix then starts your pod and opens Studio in the tab. Some screens call Web Studio your "cloud Studio".

## Open Web Studio

1. In your browser, go to **studio.swarmix.ai**, or to the address your organization gives you.
2. Sign in with your Swarmix account: your company's single sign-on, or your email and password.
3. If **Choose an organization** appears, click the organization. An organization that doesn't allow Web Studio for you is greyed out, with the reason.
4. Wait while the page shows "Preparing and securing your environment…". It lists each step and usually takes about a minute.

Studio opens in the tab. If your pod is already running, Studio opens without the wait.

## Switch organization

Open the organization menu in Studio and choose another organization. Organizations that share your pod switch as in the desktop app. An organization that runs in another place opens in a new tab, with its own pod. An organization that doesn't allow Web Studio is greyed out.

## Stop or restart Web Studio

1. In Studio, open the account menu.
2. Click **Stop cloud Studio** or **Restart cloud Studio**.
3. Confirm.

Stopping ends your agents and keeps your files and chats. To start again, open Web Studio. Restarting also ends your agents, then starts your pod again with the latest version of Studio.

From the desktop app, open **Settings → Your devices → Cloud Studio** and click **Start**, **Restart** or **Stop**. The section shows whether your Web Studio is running.

From an add-in, when your computer is off, click **Start my Studio in the cloud**. The add-in starts your Web Studio and connects to its agents. The first time, the add-in asks you to sign in once through Web Studio in your browser.

> [!WARNING]
> Stopping or restarting ends any agent still working in your Web Studio.

## When Web Studio stops by itself

Your Web Studio stops by itself in these cases:

- **After a time without use.** No agent is running, no project is busy, no browser tab is open, and no activity took place for a number of minutes that Swarmix sets for your organization. **Settings → Your devices → Cloud Studio** shows the number.
- **When an organization admin stops it.** You can start your Web Studio later.
- **When you lose access.** For example, you leave the organization, or an admin turns Web Studio off for you.

A running agent or a busy project keeps your Web Studio running. Your files and chats stay in each case.

## Sign out

Open **Settings → Account → Profile & security** and click **Log out**. In a browser, choose:

- **Log out of this browser**: your Web Studio and its agents keep running.
- **Log out of Studio**: ends each browser session of your account.

To stop your pod too, choose **Also stop my cloud Studio** before you confirm. See [Account](../settings/account.md).

## FAQ

**Web Studio says it can't open right now.**

The page gives the reason: your organization reached its number of Web Studios running at once, the cloud has no room right now, or your organization used this month's hours. Try again later, or use the desktop app. Swarmix keeps your files.

**An organization is greyed out.**

The organization doesn't allow Web Studio for you: it isn't turned on there, you aren't in an allowed group, or a policy turns it off for you. Ask an organization admin of that organization.

**Web Studio didn't start.**

Click **Try again**. Swarmix keeps your files. If it fails again, note the error code on the page and contact your IT team.

**The tab says "Connection to Studio lost, reconnecting…"**

Your browser lost its connection to your pod. The tab reconnects by itself and catches up with your chats. Your agents keep working meanwhile.
