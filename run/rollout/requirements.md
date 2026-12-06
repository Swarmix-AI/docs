# Requirements

Check the operating systems, accounts, AI providers and network access that Swarmix Studio needs before you roll it out.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/rollout/requirements](https://docs.swarmix.ai/en/run/rollout/requirements).

Before you roll out Swarmix Studio, check that your computers, accounts and network meet these requirements. People who can't install software can use [Web Studio](../web-studio-and-pods/web-studio-for-your-organization.md) in a browser, where your organization offers it.

## Computers

| System | Supported | Installer |
|---|---|---|
| Windows | Windows 10 or later, 64-bit (x64) | Setup program |
| macOS | macOS 12 Monterey or later | Disk image (DMG) or installer package (PKG) |
| Linux | 64-bit (x64): Ubuntu 18.04, Fedora 32, Debian 10 or newer | AppImage, DEB or RPM |

The macOS and Linux versions are the ones Electron, the framework behind Studio, supports. Other Linux distributions may work.

On Windows, Studio installs for each user of the computer, so installing needs administrator rights. Where people don't have them, IT installs Studio. See [Managed installs](../install/managed-installs.md).

The installer puts Studio and Hive on the computer. Hive keeps chats, settings and keys on the computer and checks what agents do. See [Hive on each computer](../../security/hive.md).

## Accounts

Each person needs a Swarmix account in your organization. They get one in one of these ways:

- an invitation from an organization admin;
- joining by your company's email domain;
- single sign-on through your identity provider;
- provisioning from your identity provider with SCIM.

See [Members](../users/members.md) and [Single sign-on](../users/sso.md).

## AI providers

Agents run on AI providers such as Claude or OpenAI. Each person needs at least one AI provider they can use:

- your organization's key or sign-in for all members, or
- their own sign-in or key.

Give a key for all members if you want agents to work without each person setting one up. See [Keys and settings for all members](../ai-providers/keys-for-all-members.md).

## Network

Computers connect out over HTTPS to Swarmix's servers and to the AI providers your organization uses. Swarmix doesn't need incoming connections to the computers. See [Network requirements](../../security/network-requirements.md) for the addresses, proxies and certificates.

## Best practices

- **Test on each system you support** in a pilot: one Windows, one macOS and one Linux computer if your company uses the three systems.
- **Allow the AI providers' addresses** in your proxy before the pilot, not after the first error.
- **Decide early who installs Studio**: the people themselves, or IT.

## FAQ

**Does Studio run on Windows on ARM or Linux on ARM?**

Swarmix's build settings produce x64 installers for Windows and Linux. Check **Get the Desktop App** on What's New for the files Swarmix publishes for your organization.

**Can people use Swarmix without installing anything?**

Yes, with Web Studio, where your organization offers it to selected users. See [Web Studio for your organization](../web-studio-and-pods/web-studio-for-your-organization.md).

## Related

- [How a rollout works](./how-a-rollout-works.md)
- [Network requirements](../../security/network-requirements.md)
