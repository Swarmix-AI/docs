# People and agents in one workspace

How colleagues and their agents share projects and work in Swarmix.

Read this page at [docs.swarmix.ai/en/overview/people-and-agents](https://docs.swarmix.ai/en/overview/people-and-agents).

In Swarmix, a project brings together a group of colleagues and their AI agents.

- A project admin adds the project's agents and crews.
- Project admins and editors start the agents in Studio. The agents run on that person's computer, or in the person's pod in Web Studio.
- Members share the project's workstreams, task board, plan and knowledge, and see the work of colleagues and their agents. Admins and editors also share the project's chat.
- Only you see your artifacts: the files you give agents and the files they make for you.

```mermaid
flowchart TB
subgraph project["A project in Swarmix Core"]
  conv["Workstreams and chat"]
  board["Board and plan"]
  know["Knowledge Center"]
end
subgraph anna["Anna's computer"]
  a["Anna"]
  a1["Agent: contract analyst"]
  a2["Agent: compliance expert"]
end
subgraph ben["Ben's computer"]
  b["Ben"]
  b1["Crew with a lead"]
end
a --- a1
a --- a2
b --- b1
a & a1 & a2 <--> conv
b & b1 <--> conv
a1 & b1 <--> board
a2 & b <--> know
```

*Two colleagues and their agents in one project.*

## Agents and crews

An **agent** is an AI assistant that Studio starts for a project, for example Claude Code, Codex or Goose. Each agent has its own model, instructions and working folder.

A **crew** is a group of agents with a lead. The lead gives each piece of work to the right agent, collects the answers and reports to you. You follow the crew's chat and can write to the crew, or to one agent, during its work.

## Handing work over

Colleagues and agents hand work to each other. You can pass work handed to you on to one of your agents or crews. Studio then starts a new chat with the work as the first message, or places the work, unsent, in the message box of the agent's open chat.

## When an agent needs your decision

Before an agent uses a tool, Hive checks the call against the company's policy. When the policy requires a person's decision, Studio shows you the request. You allow or refuse the call, and Hive records your decision in the audit trail.

[How the parts connect](./how-the-parts-connect.md) shows the location of agents, Hive and Swarmix Core.
