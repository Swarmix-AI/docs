# Placement and regions

Decide where each group of members runs Web Studio, among the placements Swarmix sets up for your organization, such as a region or dedicated machines.

**Limited availability.** Swarmix turns this on for each organization.

Read this page at [docs.swarmix.ai/en/run/web-studio-and-pods/placement-and-regions](https://docs.swarmix.ai/en/run/web-studio-and-pods/placement-and-regions).

A **placement** is where your members' pods run. By default, your organization's pods run on Swarmix's shared pods. Swarmix can set up other placements for your organization, such as a region or dedicated machines. Your organization admins then decide which members run where.

## Placements Swarmix sets up

Swarmix creates each placement and decides which organizations may use each placement. A placement can have:

- **A region**, such as EU, US or Switzerland, for where Swarmix keeps its data. Swarmix runs the placement in that region.
- **Dedicated machines**, used only by the organizations Swarmix allows, with extra protection between pods as an option.

Swarmix also decides whether your members may still use the shared pods. Contact Swarmix to set up a placement for your organization.

## Choose where each group runs

**Where they run** appears on the **Pods** page when your organization has two placements or more.

1. In the Swarmix web dashboard, open **Pods**.
2. Under **Where they run**, click **Add rule**.
3. Choose a group after **People in**, and a placement after **run in**.
4. Repeat for each group. Use **Up** and **Down** to order the rules.
5. Under **Everyone else runs in**, choose the placement for the other members, or **Automatic**.
6. Click **Save**.

The first rule that matches a member decides. A member in no rule's group runs in the default placement.

## Check a change before it applies

When a change moves members to another placement, the dashboard shows "This change affects people's pods" before saving. The dialog lists:

- the members whose data moves, from which placement to which;
- a warning for each move between regions;
- the members who lose Web Studio for your organization. Their pods delete their data for your organization.

Click **Save anyway** to apply the change, or **Cancel**. The change applies only after you confirm.

## What members see during a move

A member's data moves at their next pod check. When the member opens Web Studio, the start page shows **Moving your files** with the progress. A move can take a few minutes.

If work is still running in the member's previous pod, the files move when it ends. The member can click **Move now**. If the new placement has no room, the move continues by itself later. The member's files stay safe in the previous pod until the move completes.

## FAQ

**Why don't I see Where they run?**

Your organization has one placement. Contact Swarmix to add a placement, such as a region or dedicated machines.

**A member is in two organizations with different placements.**

The member has one pod in each placement. Each pod serves the member's organizations of that placement.

**Can we keep a group's data in one region?**

Yes. Ask Swarmix for a placement in that region, then add a rule that sends the group to that placement. The dashboard warns before a change moves anyone's data to another region.
