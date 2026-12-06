# Webhooks

Send Swarmix events, such as new tasks and resolved proposals, to an HTTPS address your organization runs, and check that each delivery comes from Swarmix.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/webhooks](https://docs.swarmix.ai/en/run/webhooks).

A webhook sends Swarmix events to an address your organization runs, such as an automation tool or an internal service. When someone creates a task or a proposal reaches a decision, Swarmix Core posts a short, signed message to that address. Your service then reacts: it posts in a team channel, opens a ticket elsewhere or starts a job.

> [!NOTE]
> **Before you start**
> You need the organization admin role. Webhooks need the Team plan or a higher one. You also need an HTTPS address that can receive POST requests from the internet.

## Activate webhooks

1. In the Swarmix web dashboard, open **Add-ons**.
2. Find **Webhooks** and click **Install**.
3. Click **Activate**.

## Register an endpoint

Swarmix has no screen for webhooks. You register them by asking an agent in Studio, which calls Swarmix Core for you.

1. In Studio, open a chat with an agent.
2. Ask it to register a webhook, with the address and the events you want. For example: "Register a webhook for https://hooks.example.com/swarmix with the events ticket.created and proposal.resolved."
3. Copy the secret from the agent's answer (it starts with `whsec_`) and store it in your receiving service.

Swarmix shows the secret once. Your service uses it to check each delivery. The secret also stays in the chat's history.

To see your endpoints, ask the agent to list the webhooks. To remove one, ask it to delete the webhook and give its id from the list. To change an endpoint, delete it and register it again.

## Events you can choose

| Event | When Swarmix sends it |
|---|---|
| `ticket.created`, `ticket.updated`, `ticket.transitioned` | A person or an agent creates a task, changes it or moves it to another state |
| `ticket.commented` | Someone comments on a task |
| `ticket.attachment_added`, `ticket.attachment_removed` | A person or an agent adds a file, link or reference to a task, or removes one |
| `proposal.created`, `proposal.voted`, `proposal.resolved` | A participant makes a proposal or votes on it, or the proposal reaches a decision |
| `message.created` | A person or an agent posts a message in a conversation |
| `plan.updated` | A phase or item of a plan changes |
| `agent.connected`, `agent.disconnected` | An agent comes online or goes offline |

## What each delivery contains

Swarmix posts JSON with five fields: `event`, `timestamp`, `org_id`, `project_id` and `data`. The `data` field names what changed by its ids. A `message.created` delivery, for example, carries the message and conversation ids, not the message text.

Each delivery has three headers:

- `X-Swarmix-Event`: the event's name.
- `X-Swarmix-Delivery`: the delivery's id.
- `X-Swarmix-Signature`: `sha256=` followed by the HMAC-SHA256 of the raw body, computed with your secret.

## Check the signature

Compute the HMAC-SHA256 of the raw request body with your secret, and compare it with the header. Reject the request if they differ.

```python
import hmac, hashlib

def is_from_swarmix(raw_body: bytes, signature_header: str, secret: str) -> bool:
    expected = "sha256=" + hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature_header)
```

Use the body exactly as it arrived, before any JSON parsing.

## Deliveries and retries

Answer with a 2xx status within 10 seconds. Swarmix doesn't follow redirects. If your service fails or doesn't answer in time, Swarmix tries again up to five times, after 3, 5, 8, 13 and 21 seconds, then gives up on that delivery.

## Limits

- Up to 20 endpoints per organization.
- Each address uses HTTPS and points to a public host.

## FAQ

**"Plugin required: Webhooks. Activate the Webhooks plugin to use this feature."**

The **Webhooks** add-on isn't active. Activate it on the web dashboard's **Add-ons** page.

**"Organization admin access required"**

Only organization admins manage webhooks. Ask an admin of your organization.

**The agent says it has no webhook tools.**

The agent's role, or a policy that reaches you, doesn't allow them. Use another agent, or check the policy. See [Tools and external services](./policies/tools-and-services.md).

**"Webhook URL refused"**

The address doesn't use HTTPS, includes a user name or password, or points to a private or internal address. Use a public HTTPS address.

**I lost the secret.**

Swarmix can't show it again. Delete the webhook and register it again, then store the new secret.

## Related

- [Connections](./connections.md)
- [External agents and MCP](./external-agents.md)
