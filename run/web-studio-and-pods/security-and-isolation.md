# Security and isolation

See how Web Studio keeps each member's pod, data and agents apart, for your security and compliance review.

**Limited availability.** Swarmix turns this on for each organization.

Read this page at [docs.swarmix.ai/en/run/web-studio-and-pods/security-and-isolation](https://docs.swarmix.ai/en/run/web-studio-and-pods/security-and-isolation).

Web Studio gives each member their own pod and keeps pods, data and agents apart in layers. This page describes each layer for security and compliance reviews.

## One pod for each member

Each member who uses Web Studio has their own pod, with their own disk. Members don't share a pod. Organization admins can stop a member's pod, and they can't open it or read its files.

## The way in

Members open Web Studio through one entrance, which signs them in through Swarmix Core with your organization's single sign-on, or with email and password. The entrance then sends each signed-in member to their own pod only. A pod accepts connections only from this entrance and from Swarmix's pod manager. Swarmix encrypts the connection between the entrance and the pod.

## Network rules

A pod can't reach other pods, Swarmix's internal services or the cloud provider's private addresses. A pod reaches out only to name lookups, the Swarmix server and the public internet, for example your AI provider's API.

## Inside the pod

- **Restricted pods.** Pods run without access to the host machine and without special rights. Studio and Hive run as a normal user, with read-only system files.
- **Agents in their folders.** Hive locks each agent and each command it runs to the agent's own folders. Hive's keys and vaults sit outside those folders. A pod that can't lock agents refuses to start agents.
- **Your policies and Data Shield.** The same Hive as on a computer checks each agent action against your policies, masks data with Data Shield and records the audit trail. Hive sends the audit records to Swarmix Core.
- **No external agents.** Hive and Swarmix Core refuse outside tools that connect to a pod as agents.

## Data and keys

- **The disk alone opens no data.** Hive seals the pod's sign-in on its disk with a key that Swarmix keeps apart from the disk. The disk, a snapshot or a copy of it can't open the sign-in without that key.
- **Keys and secrets.** Members' AI provider keys and plugin secrets travel sealed with the member's own key. Swarmix Core keeps members' keys wrapped by Google Cloud KMS and releases them only to each member's signed-in devices; each release is logged.
- **One pod, its own organizations.** A pod's sign-in works only for that pod, and reaches only the organizations it serves.
- **Leaving an organization.** When a member loses access to your organization, their pod sends your organization's audit records, then deletes your organization's local data.

## Dedicated machines

Swarmix can run your organization's pods on dedicated machines, with extra protection between pods. See [Placement and regions](./placement-and-regions.md).

## FAQ

**Can one member's agent read another member's files?**

No. Each member has their own pod and disk. Network rules keep pods from reaching each other, and each disk attaches only to its own pod.

**Do our policies and audit trail apply in Web Studio?**

Yes. The same Hive runs in the pod, applies your policies and Data Shield, and sends its audit records to Swarmix Core.
