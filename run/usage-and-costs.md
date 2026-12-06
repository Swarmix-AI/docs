# Usage and costs

Check your plan's limits and usage, your cloud Studio hours, and how Swarmix counts the cost of chats to apply your limits.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/usage-and-costs](https://docs.swarmix.ai/en/run/usage-and-costs).

Swarmix counts three kinds of usage for your organization: what your plan allows, the hours your members' cloud Studios run, and the cost of each chat. This page shows where to read each one.

> [!NOTE]
> **Before you start**
> You need the organization admin role and access to the web dashboard. Cloud Studio hours show in the Swarmix Studio desktop app.

## Check your plan and its limits

1. In the web dashboard, open **Organization**.
2. Scroll to **Usage & Subscription**.

The section shows your plan, its state and, during a trial, the days left. A bar for each limit shows what you use and what the plan allows:

- **Members**
- **Projects**
- **Agents**
- **Workstreams / month**
- **Posts / month**
- **Tickets**
- **Knowledge docs**

A bar changes colour near its limit and at the limit. A limit your plan doesn't set shows as unlimited.

## Change your plan

Click **View plans** to move to a higher plan. **Plans & Pricing** opens:

1. Choose **Monthly** or **Annual**.
2. On the plan you want, click **Upgrade to** and the plan's name. Individual and Team are available online; for Enterprise, click **Contact us**.
3. Pay in the payment form that opens.

Swarmix asks you to verify your email address before you upgrade. The page's **Subscription** section shows your plan, its price, the next charge and **Manage subscription**, with your billing history below. To move to a lower plan, click **Contact us to downgrade**.

On a paid plan, **Manage subscription** in **Usage & Subscription** opens your subscription in a new tab. Where online billing isn't set up for your organization, the section shows "Contact us to upgrade" or "Contact us to manage your subscription" instead.

## Check cloud Studio hours

If your members use [Web Studio](./web-studio-and-pods/set-up-web-studio.md), open **Settings → Organization → Cloud Studio usage** in Studio. It shows the month's hours against your limit and, when Swarmix sets prices, the amount for each size. Swarmix emails organization admins when the hours near the limit and when they run out. See [Limits and usage](./web-studio-and-pods/limits-and-usage.md).

## Understand the cost of chats

The AI providers bill your organization or your members directly, with the keys or plans you use.

Hive counts the cost of each chat so your limits can apply. It takes the cost the AI provider reports, or counts the tokens at the model's price. The cost counts toward a policy's **Max Cost Per Session (USD)**. Hive stops a chat at a limit that a policy locks. Studio's policy editor has no lock for this setting, so a limit set there doesn't stop chats. See [Chat and session policy settings](./policies/chat-and-session-settings.md).

## Best practices

- **Check Usage & Subscription before a rollout** to a new department, and raise the plan before members hit a limit.
- **Set a cost limit per chat** in the policies of groups that run long agent work.
- **Give prices to the models you add**, so their chats count toward your limits.

## FAQ

**Where do I see what we spend on AI providers?**

In each AI provider's own console. Swarmix counts the cost of each chat to apply your limits, and Swarmix Core's dashboard has no report of AI spend.

**Why can't a member see Usage & Subscription?**

Only organization admins see it.

## Related

- [Limits and usage](./web-studio-and-pods/limits-and-usage.md)
- [Model prices and limits](./ai-providers/model-prices.md)
