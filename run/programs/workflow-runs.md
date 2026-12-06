# Workflow runs

See your organization's workflow runs in the web dashboard, filter them by outcome and workflow, and read the steps and decisions of one run.

Read this page at [docs.swarmix.ai/en/run/programs/workflow-runs](https://docs.swarmix.ai/en/run/programs/workflow-runs).

Each time someone runs a workflow, Swarmix records the run: its outcome, the steps it took, the decisions made on the way and the times a person stepped in. The web dashboard lists these runs, so you can see which workflows work and where they fail.

> [!NOTE]
> **Before you start**
> Your organization admin turns on **Program Plans** and **Workflow Engine** under **Experiments**. See [Set up programs and workflows](./set-up-programs-and-workflows.md).

## Open the runs

1. In the Swarmix web dashboard, open **Workflows**.
2. Filter by outcome (**Completed**, **Cancelled**, **Error** or **Timeout**) or by workflow.

**Success rates** at the top shows, for up to six workflows, the share of runs that completed and the number of runs. Each run in the list shows its workflow, its outcome, the request that started it, and how many steps, decisions and human interventions it had.

## Read one run

Click a run to open it.

- **Events**: what happened at each step, in order. Filter by event type, or by step with **Filter by node...**.
- **Decisions**: each branch chosen, by an agent or a person.

Click **Back to runs** to return to the list.

## Who sees which runs

| Run of | Who sees it |
|---|---|
| A published workflow, or one Swarmix provides | Each member of the organization |
| A submitted workflow | Its author and organization admins |
| A draft | Its author |
| Steps not saved as a workflow | The person who ran them |

Each member can read the request that started a run of a published workflow. Tell members to leave personal data out of those requests.

## FAQ

**The page says the workflow engine is an experimental feature.**

**Workflow Engine** is off under **Experiments**. Your organization admin enables it.

**Why is a run I started missing?**

The list shows the runs you may see, by the table above. Check the outcome filter: set it to **All outcomes**.

## Related

- [Workflows](../../work/workflows/workflows.md)
- [Plan and track work](./plan-and-track-work.md)
