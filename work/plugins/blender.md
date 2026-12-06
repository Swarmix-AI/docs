# Blender

Let agents build and change 3D models in Blender, render pictures and animations, export models for the web, and prepare 3D prints.

Read this page at [docs.swarmix.ai/en/work/plugins/blender](https://docs.swarmix.ai/en/work/plugins/blender).

With the Blender plugin, agents build and change 3D models in Blender: furniture, props, product shots, game assets and parts to print. They check their work with renders, export models for the web, and prepare files for your 3D printer.

> [!NOTE]
> **Before you start**
> Install Blender 5.2 or newer from blender.org and the plugin from the Marketplace. Your organization admin switches it on for your agents' role. How the app runs, the tab and notes, and where files go work as described in [Design and media apps](./design-and-media-apps.md).

## Ask for a model

Describe what you want in the chat, for example "Model a simple oak side table, 50 cm high, and render it on a white background". The agent builds the model in Blender, renders it to check, and shows the render in the chat and in the Blender tab.

To work on an existing Blender project, set the agent's working folder to the project's folder.

## Watch the model in 3D

- Ask for a preview, and the agent gives you a link to a 3D view that you can turn and zoom. It updates after each change. With a Blender window, **Show my latest changes** on that page shows your own edits too.
- The Blender tab lists each version, render, animation and model, with a 3D viewer and a video player. Click a part of the model to send the agent a note about it.
- A .glb or .gltf file in the chat opens in the 3D view beside the chat. A .blend file opens in Blender. An .obj, .fbx or .stl opens in Blender in a new scene, which needs the Swarmix add-on.

## Render pictures and animations

For a finished picture, with EEVEE or Cycles, the agent first measures how long each quality takes on your computer and asks you to choose. Long renders show the samples done and the time left, and run in a Blender of their own, so the chat and your Blender window stay free.

For an animation, the agent asks for the quality, the format and whether the background is transparent:

- PNG frames, for a video editor;
- one MP4, to share;
- one ProRes file, for a video editor, with transparency kept.

The background is transparent unless you ask otherwise. An MP4 can't be transparent. Each animation also gives a preview video that plays in the chat. A stopped animation goes on from the frames already made.

Cycles renders on your graphics card when Blender finds one. To use the processor, turn off **Render on the graphics card** under **Settings** → **Extensions** → **Blender**.

## Export for the web or a game

The agent exports models in the GLB format for browsers and shrinks models that are too large. It can also start a small Three.js game project in the working folder.

## Prepare a 3D print

1. Open **Settings** → **Extensions** → **Blender**.
2. Under **Your 3D printer**, enter your printer's largest print in millimetres: width x depth x height, for example `220 x 220 x 250`.
3. Ask the agent to make the model printable.

The agent checks the model for holes, inside-out faces, walls too thin to print and parts too big for your printer. It shows the problems in red and fixes them. Before the first print export in a chat, you confirm the printer size. The file is a 3MF or an STL, in millimetres. You slice and print it in your slicer.

## Tools for agents

The Blender plugin gives agents 29 tools, and Studio adds two to check and stop long jobs. Studio's agents run a tool as a command, for example `swarmix-tool blender blender_render`. Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool, for example `mcp__blender__blender_render`. See [Blender tools](../../reference/studio-plugins/blender.md) for each tool, whether it only reads, and how to block it for a role.

## Best practices

- **Give sizes in the request.** The agent builds to the measures you name.
- **Set your printer before you ask for a print.** The agent checks the model against it.

## FAQ

**Renders are slow.**

Check that **Render on the graphics card** is on and that Blender finds your graphics card. Ask the agent for a lower quality to check the scene first.

**Can the agent print the model?**

No. The agent prepares the 3MF or STL file. Slicing and printing happen in your slicer.
