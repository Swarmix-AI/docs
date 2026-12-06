# Hive on each computer

What Hive, the local service beside Studio, does on each computer, where it listens, and what it checks before agents act.

Read this page at [docs.swarmix.ai/en/security/hive](https://docs.swarmix.ai/en/security/hive).

Hive is a local service that runs beside Studio on each computer, and inside each Web Studio pod. Studio and the agents it starts reach the outside through Hive, so the checks, the masking and the records happen on the computer, before anything leaves it.

## What Hive does

- **Checks agent actions.** Before an agent's tool call runs, Hive checks it against the agent's role, your organization's policies and the person's own rules, asks the person where your organization wants, and records the decision. See [How Hive checks agent actions](../work/chats/how-hive-checks-agent-actions.md).
- **Masks data.** Hive runs [Data Shield](./data-shield.md): sensitive values become tokens before they reach an AI provider.
- **Carries model traffic.** Each agent's requests to its AI provider go through a local proxy that Hive runs for that provider.
- **Seals the person's data.** Hive encrypts chats, settings and keys on the computer with the person's key. See [Encryption and keys](./encryption-and-keys.md).
- **Records the audit trail.** Hive stores audit events on the computer, masks them, then uploads them to Swarmix Core in order, with the signed-in account's token only.
- **Syncs.** Hive carries the person's chats and project files to your organization's storage, sealed, and add-in sessions through the Hub, encrypted end to end.

## Where Hive listens

Hive opens its local ports on 127.0.0.1 only, so other computers on the network can't connect to it. Studio and the agents talk to it on the same computer. In a Web Studio pod, its web listener serves the pod's own network.

## What Hive connects to

Each connection Hive opens leaves through the computer's proxy settings:

- Swarmix Core: the API, live updates, the agents' Swarmix tools and the audit upload;
- your organization's storage;
- the Hub, when your organization uses add-ins;
- the AI providers your agents use;
- the external MCP servers your organization adds;
- downloads Swarmix Core names: app and plugin updates, Data Shield's model.

The full list and what each connection carries: [What the computer sends out](./what-the-computer-sends.md).

```mermaid
flowchart LR
subgraph pc["A person's computer"]
  s["Studio"] <-->|"127.0.0.1"| h["Hive"]
  a["Agent CLIs"] -->|"model requests"| h
end
h -->|"masked"| p["AI providers"]
h --> c["Swarmix Core"]
h -->|"sealed"| b[("Your organization's storage")]
h -->|"encrypted"| hub["Hub"]
h --> x["External MCP servers"]
```

*Hive between Studio, the agents and the outside.*

## How Hive applies your policies

Hive receives your organization's policies from Swarmix Core and applies them to each tool call. It records the version and hash of each policy it applied, so an audit can tell which rules were in force. See [How policies work](../run/policies/how-policies-work.md).

## How Hive is built

Hive is written in Rust, and unsafe code is forbidden in its source. It keeps keys in memory, drops a person's storage key when they sign out, and seals what it stores on disk.

## FAQ

**Does Studio open ports to our network?**

No. Hive's local ports are on 127.0.0.1 only. Inbound connections from other computers can't reach it.

**Can an agent go around Hive?**

Studio starts each agent with Hive as the way to its tools and its AI provider, so the checks and masking apply to its tool calls and model requests.

**Does Hive work offline?**

Hive keeps working on the computer, and stores audit events until Swarmix Core is reachable again. Features that need Swarmix Core, such as projects and sign-in, wait for the connection.

## Related

- [How Hive checks agent actions](../work/chats/how-hive-checks-agent-actions.md)
- [Data Shield](./data-shield.md)
- [What the computer sends out](./what-the-computer-sends.md)
