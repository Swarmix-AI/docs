# Unreal Engine

Let agents build, light and animate scenes in Unreal Engine, render stills and movies, and package a project as a program.

Read this page at [docs.swarmix.ai/en/work/plugins/unreal-engine](https://docs.swarmix.ai/en/work/plugins/unreal-engine).

With the Unreal Engine plugin, agents build scenes in Unreal Engine. They place and light objects, bring in models, pictures and logos, animate them in sequences and with Motion Design, and render stills and movies. They can also package a project as a program.

> [!NOTE]
> **Before you start**
> Install Unreal Engine 5.6 or newer through the Epic Games launcher, and the plugin from the Marketplace. Unreal needs a strong graphics card, about 30 GB for the engine and several GB for each project. Your organization admin switches the plugin on for your agents' role. The shared steps are in [Design and media apps](./design-and-media-apps.md).

## How Unreal runs

- **Without a window** (the default): each chat gets an Unreal editor of its own, on a project of the agent's own in its working folder. Your own projects stay closed. Each editor takes about 5 GB of memory, so two run at once. To allow more, change **Editors at once** under **Settings** → **Extensions** → **Unreal Engine**. The first start of a new project compiles shaders and takes a few minutes; later starts take about half a minute. Studio saves the project after each change.
- **Open Unreal for me** or **I open Unreal myself**: agents work in your open editor, on your project, while you watch. First install Swarmix's start script from the plugin's settings. Your project needs the Python Editor Script Plugin. Agents save your project only when you ask, and they ask first. **Tools** → **Swarmix Studio** in Unreal connects or disconnects it.

Agents ask you before each Python script they run, before they delete actors and before they empty a sequence.

## Build a scene

Ask, for example: "Place our logo on a turntable, light it like a product shot and add a slow camera move." Follow the versions in the Unreal Engine tab beside the chat. Drag on a picture to mark the area a note is about, or stop a movie at the moment your note is about.

## Render stills and movies

A finished frame takes a few seconds. For a movie, the agent first renders a few frames at each quality on your computer and tells you how long the whole movie takes at each. You choose the quality and the format:

- MP4, to share;
- ProRes or DNxHR, for a video editor (written on Windows only);
- picture frames.

The movie renders as a task that shows the frame it is at and the time left, and you can cancel it. While Unreal renders, that editor can't do anything else, your own open editor included. Renders go in `unreal/renders`, each with an MP4 that plays in the chat.

## Package a program

An agent can package its project as a program for Windows, macOS or Linux, to try out or hand out. It takes a few minutes for a small level and up to an hour for a large one, and about 400 MB for a small level. Your computer needs what Unreal compiles with: Visual Studio Community with "Game development with C++" on Windows, or Xcode on a Mac. The agent tells you if it's missing.

## Limits

- In your open editor, quick pictures can miss Motion Design clones and particles while Unreal isn't the window in front. Renders show them.
- From an SVG, Unreal keeps shapes, colours, holes and outlines, but not text, gradients or see-through parts.
- Unreal sometimes crashes as it finishes a ProRes file. The agent says so and renders again. Save your own work before you ask for ProRes in your open editor.
- One open Unreal works with Studio at a time.

You use Unreal Engine under the licence you accept in the Epic Games launcher. Check that it covers your use.

## Tools for agents

The Unreal Engine plugin gives agents 22 tools, and Studio adds two to check and stop long jobs. Studio's agents run a tool as a command, for example `swarmix-tool unreal unreal_render`. Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool, for example `mcp__unreal__unreal_render`. See [Unreal Engine tools](../../reference/studio-plugins/unreal-engine.md) for each tool, whether it only reads, and how to block it for a role.

## FAQ

**The first scene takes minutes to start.**

A new project compiles its shaders at the first start. Later starts take about half a minute.

**A third chat waits for Unreal.**

Two editors run at once by default. Raise **Editors at once** if your computer has the memory, about 5 GB per editor.
