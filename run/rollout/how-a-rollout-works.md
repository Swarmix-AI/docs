# How a rollout works

Bring Swarmix to your organization in order, from creating the organization and setting up sign-in to a pilot and the wider rollout.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/rollout/how-a-rollout-works](https://docs.swarmix.ai/en/run/rollout/how-a-rollout-works).

A rollout has three stages: you set up the organization once, a small group tries Swarmix, then you open it to more people. Each step below has its own page. The order matters, because some steps need an earlier one.

```mermaid
flowchart LR
subgraph s1["1. Set up"]
  a["Organization"] --> b["Sign-in"] --> c["AI providers"] --> d["Policies in Audit"]
end
subgraph s2["2. Pilot"]
  e["Invite a small group"] --> f["Install Studio"] --> g["First project"]
end
subgraph s3["3. Roll out"]
  h["Enforce policies"] --> i["Add departments"]
end
s1 --> s2 --> s3
```

*The three stages of a rollout.*

## Set up the organization

1. **Create the organization.** Sign up in Studio and enter an organization name. A 14-day trial starts. See [Sign in and join your organization](../../work/get-started/sign-in.md).
2. **Check the requirements** for computers, accounts and networks. See [Requirements](./requirements.md).
3. **Set up sign-in.** Connect your company's identity provider, let people join by email domain, and decide whether passwords stay allowed. See [Single sign-on](../users/sso.md).
4. **Give your members an AI provider.** Choose your organization's default AI provider and give a key for all members, so agents work from the first day. See [AI Provider Catalog](../ai-providers/provider-catalog.md) and [Keys and settings for all members](../ai-providers/keys-for-all-members.md).
5. **Turn policies on in Audit.** Set Distribution Mode to **Managed** and Enforcement to **Audit**, then create policies for your groups. See [How policies work](../policies/how-policies-work.md).

## Run a pilot

1. **Add a small group.** Invite them, or provision them from your identity provider with SCIM. See [Members](../users/members.md) and [SCIM provisioning](../users/scim.md).
2. **Install Studio** on their computers, or let them install it from What's New. See [Install Studio on computers](../install/install-on-computers.md) and [Managed installs](../install/managed-installs.md).
3. **Start a first project** together. See [Your first project](../../work/get-started/first-project.md).
4. **Read what Audit recorded.** Each rule your policies would have refused shows there, so you can adjust policies before they bind.

## Roll out to more people

1. Switch Enforcement to **Enforced**.
2. Describe your organization and build groups for departments and offices. See [Organization chart](../users/organization-chart.md) and [Groups](../users/groups.md).
3. Add people department by department, with the policies for their groups.
4. Decide how updates reach computers. See [Updates](../install/updates.md).

Add what your teams need when they need it: [Web Studio](../web-studio-and-pods/set-up-web-studio.md), [Connections](../connections.md) to issue trackers, [Knowledge management](../knowledge.md) and [Branding and themes](../branding.md).

## Why this order

- **Policies reach no one under Direct.** Turn on **Managed** before people start, so their computers get your rules from the first sign-in.
- **SCIM and joining by email domain need your own sign-in provider.** Set up sign-in before you add people in bulk.
- **Agents need an AI provider.** Without one, members see "No AI provider configured" when they create an agent.
- **Audit changes nothing for members.** It shows what your rules would refuse, so a pilot under Audit doesn't block work.

## Best practices

- **Fill in IT Support Contact** under **Policies → Settings** on the web dashboard. Studio shows it to members who meet a policy restriction.
- **Keep the pilot small and mixed**: a few people from different teams find more gaps than one team.
- **Enforce one group at a time** after the pilot.

## FAQ

**Do we need IT to install Studio?**

No. People can install Studio themselves from What's New on your Swarmix server. On Windows, they need administrator rights. Where they don't have them, IT installs it. See [Managed installs](../install/managed-installs.md).

**What happens when the trial ends?**

Choose a plan under **Usage & Subscription** on the web dashboard's Organization page. See [Usage and costs](../usage-and-costs.md).

## Related

- [Requirements](./requirements.md)
- [How policies work](../policies/how-policies-work.md)
