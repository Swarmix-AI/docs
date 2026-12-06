# Set up Web Studio

Turn pods on for your organization, choose who may use Web Studio, turn it off for some members with a policy, and stop a member's pod.

**Limited availability.** Swarmix turns this on for each organization.

Read this page at [docs.swarmix.ai/en/run/web-studio-and-pods/set-up-web-studio](https://docs.swarmix.ai/en/run/web-studio-and-pods/set-up-web-studio).

Swarmix turns Web Studio on for your organization. Then an organization admin turns pods on, chooses who may use them and watches the members' pods. Studio's screens call Web Studio "cloud Studio", and the admin screens call a member's Web Studio a "pod".

> [!NOTE]
> **Before you start**
> You need the organization admin role. If the **Pods** page says "Pods aren't offered to this organization yet", contact Swarmix.

## Turn pods on

1. In the Swarmix web dashboard, open **Pods**.
2. Under **Use pods**, click **Turn pods on**.

Members can now start Web Studio for your organization. **Turn pods off** stops pods serving your organization. Members keep their synced files and chats. Each pod deletes its local data for your organization.

## Choose who may use Web Studio

1. On the **Pods** page, find **Who may use pods**.
2. Choose **Everyone in the organization**, or **Only people in these groups**.
3. For groups, choose a group under **Add a group** and click **Add**. Repeat for each group.
4. Click **Save**.

The groups come from the dashboard's **Groups** page. If a change moves people to another placement, the dashboard shows the change before saving. See [Placement and regions](./placement-and-regions.md).

## Turn Web Studio off with a policy

In a managed organization, a policy can turn Web Studio off for the members it targets:

1. In the Swarmix web dashboard, open **Policies** and the policy.
2. Set **Swarmix-hosted pods** to **Off**.
3. Save the policy.

The members the policy targets can't start Web Studio for your organization, even with pods turned on. When several policies apply, off wins.

## Keep AI subscriptions out of Web Studio

Swarmix decides for which AI providers your organization's subscription can work in Web Studio. To keep your organization's subscription out of members' Web Studios:

1. In the Studio desktop app, open **Settings → AI providers** and click **Admin**.
2. Expand the AI provider's card.
3. Under **Settings for all members**, turn off **Members may use their subscription in their cloud Studio, where the platform allows it**.
4. Click **Save**.

Members' Web Studios then use API keys only for that AI provider. Members' computers keep working as before. The switch covers your organization's subscription. Members can't sign in with their own subscription in Web Studio.

## Watch and stop members' pods

**Members' pods** lists the pods started from your organization, with their state, size, hours this month and last activity. The section also shows your limits and how often Swarmix refused members a pod in the last 7 days.

To stop a member's pod:

1. In the member's row, click **Stop**.
2. Click **Stop now**.

The pod ends its current session and its agents. The member keeps their data and can start Web Studio later. To keep a member out, change **Who may use pods** or use a policy.

## FAQ

**A member's pod isn't in Members' pods.**

The member started the pod from another of their organizations. That pod can also serve yours. To stop it serving your organization, turn pods off or use a policy.

**Members are refused because the limit is reached.**

Swarmix sets how many of your organization's pods run at once. Ask Swarmix to raise the limit. See [Limits and usage](./limits-and-usage.md).

**How long does a change take to reach running pods?**

Swarmix checks running pods a few minutes apart. A member who loses access loses your organization in their pod at the next check.
