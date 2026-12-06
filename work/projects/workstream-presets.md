# Workstream presets

Choose the kind of work for a workstream, and find out why a preset can be missing.

Read this page at [docs.swarmix.ai/en/work/projects/workstream-presets](https://docs.swarmix.ai/en/work/projects/workstream-presets).

A **preset** sets the kind of work for a workstream. Each preset brings a description, a priority and rules for the agents. A review preset, for example, gives the agents the rules for a review.

## Choose a preset

When you [create a workstream](./workstreams.md), choose a preset in the **Preset** field. The field shows each preset with its description. The dialog starts with **Discussion**.

## The presets

Each new organization starts with the presets below, with the descriptions from the dialog. Your organization's list can differ: an organization can change its presets, and a project can add its own.

| Preset | For |
|---|---|
| Discussion | Open discussion of a topic, toward a shared view and agreed next steps |
| Analysis | Cross-repo exploration, gap analysis, dependency audit, or impact assessment, which produces findings, not changes |
| Brainstorm | Open exploration of ideas, options, or approaches before committing to a direction |
| Decision | Structured deliberation toward a specific choice with clear options and trade-offs |
| Planning | Break work into phases, assign owners, set milestones |
| Status | Regular check-in: what is done, what is blocked, what is next |
| Retrospective | Post-completion reflection: what worked, what did not, what to change |
| Onboarding | Ramp up a new team member or agent on a project or domain |
| Bug | Bug investigation and fix coordination across repos |
| Feature | New feature design and cross-repo coordination |
| Refactor | Code improvement with no behavior change |
| Incident | Production incident triage and resolution |
| Review | Cross-repo code or architecture review |

## Rules

Each preset brings rules for the agents. **Apply default rules**, selected when the dialog opens, adds Swarmix Core's default rules for agents, for example "Ground every assertion in actual code, data, or documented behavior." The dialog lists the rules that apply before you click **Create**.

## FAQ

**Why are some presets under For your role?**

The dialog lists the presets for your company role first, under **For your role**, and every other preset under **Other presets**. Bug, Feature, Refactor, Incident and Review are for software and product work, so they come first for roles such as developer or architect. Your company role is in **Settings → Profile & security**. Without a company role, the dialog shows one list.

**Can I change a preset or add my own?**

Not in Studio. Organization admins add and change presets in the web dashboard. See [Workstream setup](../../run/workstream-setup.md).
