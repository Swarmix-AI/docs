# AI Provider Catalog

Choose which AI providers and models your organization uses, set the default for new agents, and pick the assistant's AI provider.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/ai-providers/provider-catalog](https://docs.swarmix.ai/en/run/ai-providers/provider-catalog).

The AI Provider Catalog decides which AI providers and models your members can use. It also sets the default for new agents and the AI provider of the assistant.

> [!NOTE]
> **Before you start**
> You need the organization admin role. Make changes in the Swarmix Studio desktop app. In a browser, Studio shows the catalog view only. The web dashboard's **AI Providers** page offers the same lists, the default and the **Company assistant**, without the [settings for all members](./keys-for-all-members.md).

## Open the catalog

1. In Studio, click **Settings**, then **AI providers** in the **AI** group.
2. Click **Admin**.

**AI Provider Catalog** opens. Click **← Local AI providers** to go back to the AI providers on your computer.

## Set the default for new agents

1. Under **Default AI Provider**, choose an AI provider and a model.
2. Click **Save**.

New agents in your organization use this default when no other setting chooses. To use Swarmix's default instead, choose **Inherit from platform**. The section shows **Inherited** while Swarmix's default applies, and **Override** while yours does. If neither exists, members choose an AI provider when they create an agent. See [How an agent's AI provider and model are chosen](./how-a-model-is-chosen.md).

## Choose the assistant's AI provider

The assistant helps members start tasks, on Home and in workflows.

1. Under **Assistant**, choose an AI provider and a model.
2. Click **Save**.

Members can still choose their own AI provider for the assistant. To lock the choice for a group, use a policy, as described in [AI provider and model rules in policies](./provider-rules-in-policies.md).

## Turn AI providers and models on or off

**Platform AI providers** lists the AI providers Swarmix offers.

- To turn an AI provider off for your organization, click its switch.
- To turn a single model off, expand the AI provider and click the model's switch.

Members don't see what you turn off. Each model row shows its tier, a **default** badge for the provider's default model, and its price. Click the price to see the full price and the context window. See [Model prices and limits](./model-prices.md).

Swarmix refuses to turn off the AI provider that is your organization's default. Studio asks for a new default, or **Inherit from platform**, before you click **Disable**.

## What members see

Each member's list holds the AI providers and models Swarmix offers, minus what you turned off, plus the [AI providers and models you add](./own-providers-and-models.md). A policy can narrow the list further for a group.

**Accept self-signed certificates** on a platform AI provider shows a setting Swarmix makes. You can't change it.

## Best practices

- **Turn off the AI providers your company hasn't approved**, so members don't set them up.
- **Choose the default from the providers most members already use.** New agents without their own choice run on it.
- **Give the assistant's AI provider a key in the settings for all members.** The assistant needs a sign-in or a key for its AI provider, and members then need neither.

## FAQ

**Why don't I see the Admin button?**

**Admin** shows only to organization admins. Ask an organization admin to give you the role, or to make the change.

**I turned a model off. What happens to agents that use it?**

At the next start, Studio uses the AI provider's default model instead and says so. A fixed crew whose model isn't available doesn't start until you change the crew template.

**Can I change a platform model's price?**

No. Swarmix sets the prices of platform models. You set the prices of the models you add.

## Related

- [Your own AI providers and models](./own-providers-and-models.md)
- [Keys and settings for all members](./keys-for-all-members.md)
