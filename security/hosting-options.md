# Hosting options

Where Swarmix runs, with Swarmix Core and the Hub in Swarmix's cloud, Web Studio on Google Kubernetes Engine, and Studio and Hive on your computers.

Read this page at [docs.swarmix.ai/en/security/hosting-options](https://docs.swarmix.ai/en/security/hosting-options).

Swarmix runs in two places: Swarmix's cloud, which hosts Swarmix Core, the Hub and Web Studio, and your people's computers, which run Studio and Hive.

## Swarmix's cloud

| Part | Runs on |
|---|---|
| Swarmix Core, the web dashboard and the Hub | A Google Cloud virtual machine, behind a reverse proxy that serves HTTPS |
| The database | PostgreSQL on the same machine, with a separate database for the audit trail |
| Files and synced storage | Cloudflare R2, or your organization's own S3-compatible storage |
| Search | An embedding model that Swarmix runs on the same machine |
| Keys | Wrapped by Google Cloud KMS |

Your organization can use its own storage for synced files instead of Swarmix's. See [Projects folder](../work/settings/projects-folder.md) for what members see.

## Web Studio

Web Studio runs on Google Kubernetes Engine, one pod per person. Swarmix sets up placement groups, each a cluster with its own machines and storage, and can place an organization's pods in a chosen region. See [Placement and regions](../run/web-studio-and-pods/placement-and-regions.md).

## On your computers

Studio and Hive run on each person's Windows, macOS or Linux computer. Hive keeps chats, settings and keys on the computer, sealed with the person's key, and checks and masks what agents send. See [Hive on each computer](./hive.md).

```mermaid
flowchart LR
subgraph you["Your computers"]
  s["Studio and Hive"]
end
subgraph cloud["Swarmix's cloud"]
  c["Swarmix Core, dashboard, Hub<br/>(Google Cloud)"]
  w["Web Studio pods<br/>(Google Kubernetes Engine)"]
  r[("Files (Cloudflare R2)")]
end
s --> c
s --> r
w --> c
```

*Where each part of Swarmix runs.*

## FAQ

**Can we keep synced files in our own storage?**

Yes. Your organization can connect its own S3-compatible storage; Hive encrypts what it uploads either way.

**Where do the AI providers run?**

Wherever the providers your organization chooses run them. Swarmix Core doesn't call them; agents reach them from each computer or pod through Hive.

## Related

- [What each part sends and stores](./what-each-part-sends-and-stores.md)
- [Network requirements](./network-requirements.md)
- [Security and isolation](../run/web-studio-and-pods/security-and-isolation.md)
