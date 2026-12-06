# Web Studio for your organization

Learn why organizations run Studio in Web Studio, how each member's pod works, and what Swarmix sets and what your admins set.

**Limited availability.** Swarmix turns this on for each organization.

Read this page at [docs.swarmix.ai/en/run/web-studio-and-pods/web-studio-for-your-organization](https://docs.swarmix.ai/en/run/web-studio-and-pods/web-studio-for-your-organization).

**Web Studio** runs Swarmix Studio for your members in a browser. Each member who uses it gets their own **pod** on Swarmix's servers, with Studio, Hive and their agents. Their computers need only a browser.

## Why organizations use Web Studio

- **Regulated industries.** Your members' agents work in an environment Swarmix runs for your organization, under your policies, instead of on each person's computer.
- **A controlled environment.** You decide who uses Web Studio and where their pods run. Swarmix can give your organization its own placement, such as a region or dedicated machines.
- **No desktop apps.** IT doesn't install Studio on members' computers. Members open Web Studio in a browser.
- **Large teams under internal rules.** IT and security apply one setup to the whole team, in line with your internal framework and compliance rules.

## What a pod is

A **pod** is one member's workspace on Swarmix's servers, a computer that Swarmix runs for that member. It holds:

- Studio, Hive and the member's agents, the same programs as on a desktop;
- the member's own disk, which keeps its contents while the pod doesn't run;
- the AI tools and plugins, from a shared, read-only store that Swarmix keeps up to date. A pod doesn't install software.

A pod serves one member. It serves each of the member's organizations that run in the same placement.

```mermaid
flowchart LR
browser["Member's browser"] -->|"sign in"| entrance["Web Studio entrance"]
entrance --> studio

subgraph pod["Member's pod"]
  direction TB
  studio["Studio"]
  hive["Hive"]
  agents["AI agents"]
  studio --> agents
  agents --> hive
end

disk[("Member's disk")] --- pod
store[("Shared store<br/>AI tools and plugins")] -.->|"read-only"| pod
hive <-->|"settings, sync, policies, audit"| core["Swarmix Core"]
addins["Add-ins"] -->|"through Hub"| hive
hive -->|"masked requests"| providers["AI providers"]:::external

classDef external stroke-dasharray: 5 4
```

*A member's pod and the parts around it. The dashed box is outside Swarmix.*

## How it works

1. A member opens Web Studio in a browser and signs in through Swarmix Core, with your single sign-on or with email and password.
2. Swarmix Core checks that the member may use Web Studio for the organization, and decides where the member's pod runs.
3. Swarmix starts the member's pod, or connects the member to the pod already running.
4. Studio opens in the browser. The member works with the organization's projects, agents and chats.

Your policies, Data Shield and the audit trail apply in the pod as on a computer, because the same Hive runs in the pod. A pod stops after a time without use and keeps the member's disk.

When a member's computer is off, the add-ins can start the member's Web Studio and work with its agents.

## What Swarmix sets and what you set

| Swarmix sets | Your organization admins set |
|---|---|
| Whether Swarmix offers Web Studio to your organization | Whether your organization uses it (**Turn pods on**) |
| How many pods run at once, and the idle time before a pod stops | Which members may use it: the whole organization, or some groups |
| Pod size, pod-hours each month, and prices | Where each group runs, among your organization's placements |
| Placements: shared pods, a region, dedicated machines | Policies that turn Web Studio off for some members |
| | Whether members' Web Studios may use the organization's AI subscriptions |

To change a value Swarmix sets, contact Swarmix. Your admin screens show the current values.

## Differences for admins

In a browser, organization admins can read Members, Policies, the AI provider settings for all members, Connections, Sharing, API access and external MCP servers. Changing them needs the Studio desktop app. Organization admins can also change Policies in the Swarmix web dashboard.

> [!NOTE]
> **Before you start**
> Swarmix turns Web Studio on for each organization. Contact Swarmix to offer it to yours. Web Studio isn't available for personal organizations.

## FAQ

**Do members share a pod?**

No. Each member has their own pod and disk. A member of several organizations that run in the same place uses one pod for those organizations.

**Can members use the desktop app and Web Studio at the same time?**

Yes. Web Studio counts as one more of the member's devices.

**Do our policies apply in Web Studio?**

Yes. The same Hive runs in the pod, with your organization's policies and Data Shield, and sends its audit records to Swarmix Core.

## Related

- [Set up Web Studio](./set-up-web-studio.md)
- [How Web Studio works](../../work/web-studio/how-web-studio-works.md), for members
