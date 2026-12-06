# People's profiles

Give each member their units, location and tags, answer their reports of a wrong value, and let your identity provider fill profiles.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/users/people-profiles](https://docs.swarmix.ai/en/run/users/people-profiles).

A profile says who a member is in your organization: the units they belong to, where they work, and their tags. Rule groups read profiles, so a profile decides which policies reach a member, which external MCP servers they can use, and where their Web Studio runs.

> [!NOTE]
> **Before you start**
> You need the organization admin role, in the Swarmix web dashboard. Add levels, units, locations and tag keys first, as described in [Organization chart](./organization-chart.md).

## Find people

In the web dashboard, open **Organization**, then the **People** tab. Search by **Name or email**, or filter by unit, location, group or tag. The filter **Not in any unit** or **Without a location** finds the profiles still to fill in.

Each row shows the person's units, with the primary one marked ★, their location, tags and groups.

## Change a person's profile

1. On the **People** tab, click the person.
2. Under **Units**, add a unit with "Add to a unit…". Choose which unit is **primary**.
3. Under **Location**, pick a location.
4. Under **Tags**, click **Add tag**, choose a key and enter a value. Swarmix suggests the values other people have as you type.
5. Click **Save**.

The person's rule groups change at once, and so do the policies and settings that follow those groups.

## Change a person's list groups

At the bottom of the person's panel, **Groups** lists the rule groups the person is in through their profile, and a checkbox for each list group. Tick or clear a list group to add or remove the person. See [Groups](./groups.md).

## Answer a member's report

Members see their own profile: in Studio under **Settings → Your details**, and in the web dashboard's account settings under "Your place in" followed by the organization's name. When a value is wrong, they report it to you.

1. On the **People** tab, look for a row marked with flags.
2. Click the person. Their reports show above the profile.
3. Correct the profile and click **Save**.
4. Click **Resolved** next to the report.

**Resolved** marks the report as done and leaves the profile as it is.

## Let your identity provider fill profiles

With [SCIM provisioning](./scim.md), your identity provider can fill units and a tag from the department, division, organization and cost center it sends.

1. Open **Organization**. Under SCIM Provisioning, find **Profiles from your identity provider**.
2. Choose which level each of **Department**, **Division** and **Organization** fills, and which tag **Cost center** fills.
3. Click **Turn on**.

Swarmix places each value in the unit whose external id or name matches it. It creates no units. Values it can't place appear in a list: add the unit, or give an existing unit that external id, and the next update from your identity provider places them.

While the mapping is on, you can't change the units and tag it fills for the people your identity provider manages. Turn the mapping off to edit them again. The profiles stay as they are.

## Best practices

- **Choose the primary unit with care.** It marks the person's main unit: the People tab marks it with ★, and Studio's **Your details** marks it "main".
- **Fill locations before you build rule groups by region or country.** A person without a location matches no location, region or country condition.
- **Use the identity provider for the units it knows**, and the dashboard for the rest.

## FAQ

**Why can't I change some of a person's units?**

Your identity provider fills those units. The panel says so. Change the value in your identity provider, or turn off the mapping.

**Can members change their own profile?**

Members read their profile and report a wrong value. Only organization admins change it.

**What happens to a profile when someone leaves?**

When a person's membership ends, Swarmix deletes their profile and their list group memberships in that organization.
