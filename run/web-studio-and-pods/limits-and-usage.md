# Limits and usage

See the limits that decide whether a member's Web Studio starts, what members see when a limit is reached, and your organization's monthly hours and amounts.

**Limited availability.** Swarmix turns this on for each organization.

Read this page at [docs.swarmix.ai/en/run/web-studio-and-pods/limits-and-usage](https://docs.swarmix.ai/en/run/web-studio-and-pods/limits-and-usage).

Swarmix sets your organization's Web Studio limits and prices. A member can start Web Studio while your organization is within its limits. Otherwise the member sees why, and what to do. Swarmix doesn't queue starts.

## The limits

Three limits decide whether a new Web Studio starts:

| Limit | What it counts | When it's reached |
|---|---|---|
| Pods running at once | Your organization's running pods | Members can't start a pod until one stops |
| Room in the placement | The pods running in your placement | Members can't start a pod until there is room |
| Pod-hours each month | The hours your members' pods ran this calendar month (UTC) | Members can't start a pod until the 1st of next month |

The limits that apply are those of the organization the member chose when opening Web Studio. Pods already running keep running when a limit is reached.

A pod also stops after a time without use. Swarmix sets this time for your organization. A pod with a running agent or a busy project keeps running.

The **Pods** page in the web dashboard shows your organization's limits, and how often Swarmix refused members a pod in the last 7 days.

## What members see

When a limit stops a start, the member's browser shows "Cloud Studio can't open right now" with the reason:

- **Your organization's limit**: the message says that your organization's cloud Studio places are in use. The member can try again later or use the desktop app.
- **No room in the placement**: "The cloud is full right now." The member can try again in a few minutes.
- **Monthly hours used**: "Your organization has used this month's cloud Studio hours." The page gives the date when members can start Web Studio next. Swarmix keeps members' files.

## Read your monthly usage

1. In Studio, open **Settings → Organization → Cloud Studio usage**.
2. Read the hours your members' pods ran this month, against your organization's monthly hours.

When Swarmix set prices for your organization, the section also shows the amount for each pod size and the total. A notice appears when most of the month's hours are used, and another when none are left.

Your organization admins also get two emails each month: one at the warning level Swarmix set, and one when your members use up the month's hours.

## Raise a limit

Contact Swarmix to change the number of pods running at once, the monthly hours, the idle time or the prices. Your admin screens then show the new values.

## FAQ

**What happens to running pods when the month's hours are used?**

They keep running until they stop. Members can't start a new Web Studio for your organization until the 1st of next month (UTC).

**Does a closed browser tab count toward the hours?**

A pod counts while it runs. A pod with no tab, no running agent and no busy project stops after your organization's idle time.

**Why don't I see Cloud Studio usage in Settings?**

The section is for organization admins only.
