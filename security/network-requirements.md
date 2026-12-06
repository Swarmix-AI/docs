# Network requirements

What your network needs to allow for Studio, Hive and the add-ins, how proxies are used, and why TLS inspection must skip Swarmix.

Read this page at [docs.swarmix.ai/en/security/network-requirements](https://docs.swarmix.ai/en/security/network-requirements).

Studio and Hive need outbound HTTPS on port 443 to Swarmix and to the services your organization uses. No connection comes in to a person's computer.

## What to allow

| Destination | Port | When |
|---|---|---|
| Swarmix Core (`api.swarmix.ai`), including its WebSockets | 443 | Whenever Studio runs |
| Your organization's storage (Swarmix's or your own) | 443 | When files and chats sync |
| The Hub | 443 | When your organization uses add-ins |
| The AI providers your agents and assistants use | 443 | When agents run |
| The external MCP servers your organization adds | As each server publishes | When agents call them |
| The npm registry | 443 | When an agent CLI is installed or updated |

Swarmix gives your network team the full list of its host names for your organization's setup.

## Proxies

Hive uses the computer's proxy settings: the `HTTPS_PROXY`, `HTTP_PROXY`, `ALL_PROXY` and `NO_PROXY` variables, or the system settings on Windows and macOS. It reads them again at most once a minute, so a network change applies without a restart.

- A proxy that requires a sign-in isn't supported.
- A proxy set in a Swarmix policy isn't used: Hive needs the connection to fetch the policy in the first place.
- Connections on the computer itself (127.0.0.1) stay direct.

## TLS and certificates

Hive trusts the public certificate authorities only. It doesn't read the operating system's certificate store. As a result:

- **Exempt Swarmix's host names from TLS inspection.** A certificate re-signed by an inspection proxy makes Hive's connection fail.
- Swarmix's host names use publicly trusted certificates.

The browsers and Office apps people use follow your operating system's certificate settings as usual.

## No inbound connections

Hive opens its ports on 127.0.0.1 only. You don't need to open any port to people's computers. See [Hive on each computer](./hive.md).

## FAQ

**Studio can't connect through our proxy. Why?**

Check that the proxy needs no sign-in and that it doesn't inspect TLS on Swarmix's host names. Hive reads the proxy from the computer's settings, not from a Swarmix policy.

**Do we need to open ports to people's computers?**

No. Each connection goes out from the computer.

**Which AI providers do we need to allow?**

Only those your organization allows in its policies and members set up. See [AI providers](../work/settings/ai-providers.md).

## Related

- [What the computer sends out](./what-the-computer-sends.md)
- [Hosting options](./hosting-options.md)
