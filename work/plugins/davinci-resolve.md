# DaVinci Resolve

Let agents edit, title, mix, grade and deliver video in your open DaVinci Resolve Studio, with your own projects and timelines protected.

Read this page at [docs.swarmix.ai/en/work/plugins/davinci-resolve](https://docs.swarmix.ai/en/work/plugins/davinci-resolve).

With the DaVinci Resolve plugin, agents do post-production in DaVinci Resolve Studio beside you. They bring in footage, renders and pictures, build and trim timelines, add titles, sound and colour, and deliver files for the web, social media and broadcast.

> [!NOTE]
> **Before you start**
> You need DaVinci Resolve Studio 21.2 or newer, activated. The free edition doesn't allow the scripting agents use. Install the plugin from the Marketplace; your organization admin switches it on for your agents' role. The tab and notes work as described in [Design and media apps](./design-and-media-apps.md).

## Set up Resolve

1. In DaVinci Resolve, open **Preferences** → **System** → **General**.
2. Set **External scripting using** to **Local**. Don't choose **Network**.
3. Restart Resolve.

The first time an agent uses Resolve, you confirm a line of Resolve's licence: you take the risk for what an AI agent does in Resolve. You can also confirm or withdraw it under **Settings** → **Extensions** → **DaVinci Resolve**.

## Open Resolve before you ask

Agents work in the DaVinci Resolve you have open and can't start it themselves. Open Resolve first. With Resolve closed, each step waits a few seconds and then says so.

## How agents treat your projects

- Agents make their own projects in a project folder named **Swarmix** in your project database. They don't close or save your projects.
- When you ask an agent to work in your project, Swarmix asks you before each change, as your organization's policy says.
- Before the first change to one of your timelines, Resolve keeps a copy named "… (before Swarmix)".
- A look on one of your clips goes into a new colour version. Your grade stays in the version you had.
- Swarmix asks before an agent runs a script, because a script can change the open project.

## Take back a change

Resolve's scripting has no undo. The agent keeps each change to a timeline as a version in its working folder: the timeline as a .drt file and a frame. Ask the agent to undo, and it brings the version you want back as a new timeline beside yours.

## Deliver

An agent renders into its working folder as a render job of its own and removes the job when it's done. It doesn't touch your jobs in the render queue, and it waits while Resolve renders something else. A render uses the project's settings on the Deliver page, so in your project Swarmix asks you first.

To deliver one edit in several shapes, ask for them, for example 16:9 and 9:16 for Reels, TikTok and Shorts, 1:1 and 4:5. The agent copies your timeline at each size, keeps the subject in frame when you ask, and renders them into one folder. Your timeline itself stays as it is, and the copies stay in the project for you to adjust.

## Files and long work

- Open a file from the chat to bring it into Resolve: a project (.drp) goes into the Swarmix folder, a timeline (.drt) into the open project, and clips, sound and pictures into the open project's Swarmix bin.
- Transcription, subtitles from speech, scene cuts and renders keep running in Resolve. The agent tells you how far they are.
- Some features need Resolve's extras, AI models of several GB. The agent and Swarmix ask you before installing one.

## What agents can't do in Resolve

- Undo a script's change, other than through the versions above.
- Add nodes to a grade: a look goes on a node the clip has.
- Import an SVG into Fusion: a logo comes in as a picture with a transparent background.
- Stop an analysis or a download once it runs. You can stop a render.

## Tools for agents

The DaVinci Resolve plugin gives agents 41 tools, and Studio adds two to check and stop long jobs. Studio's agents run a tool as a command, for example `swarmix-tool davinci-resolve resolve_render`. Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool, for example `mcp__davinci-resolve__resolve_render`. See [DaVinci Resolve tools](../../reference/studio-plugins/davinci-resolve.md) for each tool, whether it only reads, and how to block it for a role.

## FAQ

**The agent says it can't reach Resolve.**

Open DaVinci Resolve Studio, check that **External scripting using** says **Local**, and restart Resolve.

**Does it work with the free DaVinci Resolve?**

No. The free edition doesn't allow external scripting. You need DaVinci Resolve Studio.
