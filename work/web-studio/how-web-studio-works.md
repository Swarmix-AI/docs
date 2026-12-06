# How Web Studio works

Use Swarmix Studio in your browser, with Studio, Hive and your agents running in your own pod on Swarmix's servers.

**Limited availability.** Swarmix turns this on for each organization.

Read this page at [docs.swarmix.ai/en/work/web-studio/how-web-studio-works](https://docs.swarmix.ai/en/work/web-studio/how-web-studio-works).

**Web Studio** is Swarmix Studio in your browser. Studio, Hive and your agents run in your own **pod**, a workspace on Swarmix's servers, so your computer needs only a browser.

## What a pod is

A **pod** is your own workspace on Swarmix's servers. It works like a computer that Swarmix runs for you:

- **Studio, Hive and your agents run in it.** These are the same programs as in the desktop app. Your browser only shows Studio's screens.
- **It has your own disk.** The disk keeps your agents' work and your working copies of project files while your pod doesn't run.
- **It reads its software from a shared store.** Your pod reads the AI tools, such as Claude Code or Codex, and the plugins from a read-only store that Swarmix keeps up to date. Your pod doesn't install software.
- **It is yours alone.** No colleague uses your pod or your disk. One pod serves each of your organizations that run in the same place.

```mermaid
flowchart LR
browser["Your browser"] -->|"sign in"| entrance["Web Studio entrance"]
entrance --> studio

subgraph pod["Your pod"]
  direction TB
  studio["Studio"]
  hive["Hive"]
  agents["AI agents"]
  studio --> agents
  agents --> hive
end

disk[("Your disk")] --- pod
store[("Shared store<br/>AI tools and plugins")] -.->|"read-only"| pod
hive <-->|"settings, sync, policies, audit"| core["Swarmix Core"]
addins["Add-ins"] -->|"through Hub"| hive
hive -->|"masked requests"| providers["AI providers"]:::external

classDef external stroke-dasharray: 5 4
```

*Your pod and the parts around it. The dashed box is outside Swarmix.*

## How your pod works

1. You open Web Studio and sign in with your Swarmix account. Swarmix Core checks that your organization allows Web Studio for you.
2. Swarmix starts your pod and attaches your disk. This takes about a minute. If your pod is already running, Studio opens at once.
3. You work as in the desktop app, with the same projects, agents, crews and chats. Your settings, keys and project files reach your pod the way they reach a second computer.
4. You close the tab. Your agents keep working in your pod.
5. After a time without use, your pod stops and your disk stays. The next time you open Web Studio, Swarmix starts your pod again with the same disk.

Your organization's policies and Data Shield apply in your pod as on a computer, because the same Hive checks each agent action there. See [How Hive checks agent actions](../chats/how-hive-checks-agent-actions.md).

When your computer is off, an add-in can start your pod and chat with its agents. See [How the add-ins work](../add-ins/how-add-ins-work.md).

> [!NOTE]
> **Before you start**
> Swarmix turns Web Studio on for each organization, and your organization admin decides who may use Web Studio. Web Studio isn't available for personal organizations. If you can't open Web Studio, ask your organization admin.

## Why your company uses Web Studio

Companies choose Web Studio for these reasons:

- **No desktop app to install.** People work from a browser, and IT doesn't install Studio on their computers.
- **A controlled environment.** Each person's work runs in their own pod on Swarmix's servers, in the place your organization chose, under your organization's policies.
- **Internal rules for large teams.** IT and security keep a large team's work within the company's internal framework and compliance rules.

## What differs from the desktop app

Web Studio runs on Swarmix's servers, not on your computer. Because of this, a few things work differently:

- Files from your computer reach your agents by upload, and files you save reach you as downloads.
- Agents use API keys. Signing in with your own AI subscription works only in the desktop app.
- Plugins that drive programs on your computer, such as Blender or GIMP, need the desktop app.
- Organization admins can read the organization's settings in Web Studio, and change them in the desktop app.

See [Work in the browser](./work-in-the-browser.md) for each difference.

To start, stop and restart your Web Studio, see [Open Web Studio](./open-web-studio.md).

## FAQ

**Can I use the desktop app and Web Studio at the same time?**

Yes. Web Studio counts as one of your devices, like a second computer. Your settings, keys and project work reach both. See [Your files and settings](./your-files-and-settings.md).

**Does closing the browser tab stop my agents?**

No. Your agents keep working in your pod. When you open Web Studio again, Studio reconnects to your running chats.

**Do my colleagues share my pod?**

No. Each person has their own pod and their own disk. Colleagues see your work only where you share it in a project, as in the desktop app.

**Why can't I open Web Studio for my personal organization?**

Swarmix offers Web Studio only to company organizations. Use the desktop app for your personal organization.

## Related

- [Open Web Studio](./open-web-studio.md)
- [Web Studio for your organization](../../run/web-studio-and-pods/web-studio-for-your-organization.md), for admins
