# Organization chart

Describe your company's shape in Swarmix with levels, units, locations and tags, so groups and policies can follow it.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/users/organization-chart](https://docs.swarmix.ai/en/run/users/organization-chart).

Swarmix keeps a simple model of your company: the units people belong to, where they work, and labels of your own. Groups use it to choose people for policies, external MCP servers and Web Studio, and they follow people when they move.

> [!NOTE]
> **Before you start**
> You need the organization admin role. The organization chart is in the Swarmix web dashboard, under **Organization**. Studio doesn't show it.

## Add your levels

Levels are the kinds of units your company has, from the top down, such as Division, Department and Team.

1. In the web dashboard, open **Organization**, then the **Structure** tab.
2. Under **Levels**, enter your top level and click **Add level**.
3. Add each level below it in the same way.

Drag a level to change the order. The order matters: a unit sits under a unit of a higher level, or at the top.

## Build the org chart

1. Under **Org chart**, click **Add unit** and enter a top-level unit, such as a division.
2. To add a unit under it, hover over the unit and click **+ Add**. Choose its level if more than one fits.
3. Repeat for each unit.

To move a unit, drag it onto another unit, or onto "Drop here for the top level". You can also click the unit and choose a new place under **Under**. Swarmix refuses a move that puts a unit under a lower level or under one of its own units.

Use **Find a unit** to find a unit in a large chart. The number on each unit shows how many people you placed in it and in the units below it.

## Put people in a unit

1. In the org chart, click the unit.
2. Under **People**, search people by name or email and pick several.
3. Click **Add people to** followed by the unit's name.

The list shows the people in the unit and in the units below it. You can remove only the people placed in the unit itself. A person can be in several units, and their first unit becomes their primary one. You can also place people from their profile, as described in [People's profiles](./people-profiles.md).

## Add locations

A location is where people work: an office, a site, or remote. Each person has one location.

1. Open the **Locations** tab and click **Add location**.
2. Enter a **Name**, choose the **Kind** and the **Country**, and enter a **Region** such as EMEA if you use regions.
3. Click **Add location**.
4. In the location's panel, pick people under **People** and set their location.

Setting a location replaces the person's previous location. The region is a label you choose. Swarmix doesn't detect where anyone is.

## Add tags

Tags are your own labels on people, for what levels and locations don't say, such as cost center or contract type. A tag has a key and a value per person.

1. Open the **Tags** tab.
2. Enter a key, such as "Contract", and click **Add tag key**.
3. Give people a value on their profile, such as "external".

Click a key to see its values, how many people have each, and who they are.

## Delete levels, units, locations and tags

Click **Delete**, then **Delete now**. Swarmix refuses to delete:

- a level that still has units;
- a unit with units under it or people in it;
- a location or a tag key that people still have;
- a unit, location or tag key that a rule group uses;
- a level or tag key that your identity provider fills (see [People's profiles](./people-profiles.md)).

Move the units or change the profiles first.

## Best practices

- **Add an external id from your HR system** to units and locations. Imports and your identity provider then match them by id.
- **Keep levels for your reporting lines and tags for everything else**, such as programs or contract types.
- **Build the chart before you build rule groups.** A rule group selects people by unit, location, region, country or tag.

## FAQ

**Can members see the org chart?**

Members see the Overview of the organization only. Each member sees their own units, location and tags, as described in [People's profiles](./people-profiles.md).

**Why does a unit's number look too high?**

The number adds up the people placed in each unit. A person placed in two units under the same unit counts twice.

**Can I load the chart from a spreadsheet?**

Yes. Import units, locations and people's profiles from CSV files. See [Import from a file](./import.md).

## Related

- [Groups](./groups.md)
- [People's profiles](./people-profiles.md)
