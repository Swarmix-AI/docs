# Updates

Learn how new versions of Swarmix Studio reach your members' computers, and decide with a policy whether they download by themselves.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/install/updates](https://docs.swarmix.ai/en/run/install/updates).

Swarmix publishes new versions of Swarmix Studio. Each computer finds them by itself, and each person installs them. You decide with a policy whether Studio downloads updates by itself.

```mermaid
flowchart LR
r["Swarmix publishes a version"] --> h["Hive on the computer checks"]
p["Your policy: Updates"] --> h
h --> d["Studio downloads it"]
d --> i["The person clicks Install Now"]
```

*How a new version reaches a computer.*

## How a new version reaches a computer

1. Hive, the service that runs with Studio, asks your Swarmix server for the current version when Studio starts, then every four hours.
2. When a newer version exists, Studio downloads it, if your policy allows automatic downloads.
3. Studio shows a banner, and the person installs the update from **Settings → Updates**. Studio asks before it installs.

On Windows, installing needs administrator rights. If the person refuses the administrator prompt, the update doesn't install. Where people don't have these rights, IT deploys each version. See [Managed installs](./managed-installs.md).

Web Studio has no update to install: Swarmix updates it on the server.

For what members see, see [Updates](../../work/settings/updates.md) in the Studio guide.

## Set how updates download

1. In a policy, open **General › Updates**.
2. Set the fields below, and lock the ones members can't change.
3. Publish the policy.

| Field | What it does | Default |
|---|---|---|
| **Auto-Update App** | Downloads app updates by itself. Members still choose when to install. | On |
| **Auto-Download Plugins** | Downloads plugin updates in the background. They install at the next restart. | On |
| **Download Policy** | **Always** downloads on any connection. **Unmetered only** skips metered connections. | Always |

When you turn **Auto-Update App** off, members see "Auto-update is disabled by your organization." in **Settings → Updates**.

A policy reaches members when Distribution Mode is **Managed**. See [How policies work](../policies/how-policies-work.md).

## When a version is too old

Swarmix can set a minimum version. When a member signs in with an older Studio, the **Update required** window opens:

> This version of Swarmix Studio is no longer supported by the server. You must update before continuing.

The window shows the current, minimum and latest versions, and Studio quits after 60 seconds. The person can click **Update now**, **Open download page**, **Open installer** or **Quit**.

If the installer doesn't start, the window says "The update could not start automatically." The person clicks **Open installer**, runs the file and accepts the administrator prompt.

On computers where IT deploys each version, deploy new versions before Swarmix raises the minimum, so people aren't stopped.

## When an update causes crashes

If Studio crashes three times in a row after an update, it shows "Stability issue detected" and offers the previous version. **Download Previous** tells the person to download that version from the releases page.

If a plugin crashes three times, Studio turns it off and lists it. The person clicks **Roll Back** to return to the plugin's previous version, or **Keep Disabled**.

## Try new versions early

Swarmix can give early versions to named people, for example your pilot group, through release rings. Contact Swarmix to add people to a ring.

## Best practices

- **Keep Auto-Update App on** where people have administrator rights, so fixes reach them soon after release.
- **Choose Unmetered only** for people who often work on mobile connections.
- **Keep the installers of the previous version**, so you can reinstall it if a new version causes problems.

## FAQ

**Can we hold our members on one version?**

Not with a setting. Turn **Auto-Update App** off and lock it, then deploy only the version you choose. A version below Swarmix's minimum stops at sign-in.

**A member says the update check failed.**

**Settings → Updates** shows "Update check failed. Hive may not be connected." Ask the person to restart Studio. If it repeats, check the [network requirements](../../security/network-requirements.md).

## Related

- [Managed installs](./managed-installs.md)
- [Install Studio on computers](./install-on-computers.md)
