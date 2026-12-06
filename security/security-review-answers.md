# Answers for security reviews

Short answers to the questions security and compliance teams ask about Swarmix, each with the page that explains it.

Read this page at [docs.swarmix.ai/en/security/security-review-answers](https://docs.swarmix.ai/en/security/security-review-answers).

Short answers to common review questions. Each links to the page with the detail.

## Data and storage

**Where do our chats with agents live?**

On each person's computer, sealed with the person's key. Project chats sync encrypted to your organization's storage. With [Transcript Sync](../work/settings/transcript-sync.md), transcripts are also uploaded encrypted. See [What each part sends and stores](./what-each-part-sends-and-stores.md).

**What does Swarmix Core store?**

Your organization's shared work and settings, the agent audit trail in its own database, and people's keys wrapped by Google Cloud KMS. Each organization's data is separated by row-level security. See [What each part sends and stores](./what-each-part-sends-and-stores.md).

**Can audit records be changed?**

No. Each event carries the hash of the one before, and the audit tables refuse changes. Records are kept 90 days by default, up to 3,650 days.

**Where is Swarmix hosted?**

Swarmix Core and the Hub on Google Cloud, files on Cloudflare R2 or your own storage, Web Studio on Google Kubernetes Engine in the region of your placement group. See [Hosting options](./hosting-options.md).

## AI providers and masking

**What does the AI provider see?**

What agents send it. [Data Shield](./data-shield.md) masks typed messages and tool results first. Agents' instructions, including the project brief, go as written.

**Does Swarmix Core call AI models?**

Only an embedding model for search, which Swarmix runs itself. Agents and assistants reach AI providers from each computer through Hive.

**Which AI providers do we use?**

The ones your organization allows and members set up. See [AI providers](../work/settings/ai-providers.md).

## Keys and access

**Who holds the encryption keys?**

Swarmix Core keeps your keys wrapped by Google Cloud KMS and releases them only to your signed-in devices; each release is logged. See [Encryption and keys](./encryption-and-keys.md).

**Can our admins read a person's data?**

Organization admins see what features show them; they don't see draft chat summaries or a person's own chats. Through Transcript Sync's escrow, they can open a transcript with a stated reason; Swarmix Core records it and the member is notified.

**Are add-in sessions encrypted?**

Yes, end to end between the add-in and Hive. The Hub can't read them, and an add-in ends a session rather than send plain text.

**How do people sign in?**

With email and password and optional two-step sign-in, or with your single sign-on. SCIM keeps members in step with your directory. See [Single sign-on](../run/users/sso.md) and [SCIM provisioning](../run/users/scim.md).

## The computer and the network

**What does the computer send out, and does it listen?**

Outbound HTTPS to Swarmix, your storage, the Hub, AI providers, external MCP servers and the npm registry. Hive listens on 127.0.0.1 only. See [What the computer sends out](./what-the-computer-sends.md).

**Does Studio collect telemetry?**

When Swarmix's server turns it on, Studio sends traces of its web requests and usage metrics, with the account and organization ids, the operating system and a hashed computer name, without message texts. Studio calls no third-party crash-reporting service.

**What do we allow on our network?**

Outbound HTTPS on 443, and no TLS inspection on Swarmix's host names. See [Network requirements](./network-requirements.md).

**Where are agent actions checked?**

In Hive, on the computer, before each tool call runs, against roles, your policies and the person's rules. See [How Hive checks agent actions](../work/chats/how-hive-checks-agent-actions.md).

## Third parties

**Which third parties does Swarmix's cloud use?**

Google Cloud (machines, key management, Web Studio), Cloudflare R2 (files), Resend (email) and Grafana Cloud (Swarmix Core's own operational telemetry), plus the AI providers your organization chooses.
