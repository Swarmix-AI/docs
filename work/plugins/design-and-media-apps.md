# Design and media apps

Let agents work in Blender, GIMP, Inkscape, Unreal Engine and DaVinci Resolve on your computer, follow their work in a tab, and send notes on a picture.

Read this page at [docs.swarmix.ai/en/work/plugins/design-and-media-apps](https://docs.swarmix.ai/en/work/plugins/design-and-media-apps).

Five plugins let agents work in creative apps on your computer: [Blender](./blender.md) for 3D, [GIMP](./gimp.md) for pictures, [Inkscape](./inkscape.md) for vector drawings, [Unreal Engine](./unreal-engine.md) for real-time scenes and [DaVinci Resolve](./davinci-resolve.md) for video. They work with the AI models your organization allows, and you follow the work in the chat and in a tab beside it.

## Before you start

1. Install the app on your computer:

   | App | Version |
   |---|---|
   | Blender | 5.2 or newer |
   | GIMP | 3 |
   | Inkscape | 1.2 or newer |
   | Unreal Engine | 5.6 or newer, through the Epic Games launcher |
   | DaVinci Resolve Studio | 21.2 or newer, activated |

2. Install the plugin from the [Marketplace](./plugins-and-the-marketplace.md).
3. Ask your organization admin to switch the plugin on for your agents' role. Each plugin adds a ready-made role, such as "Image Editing (GIMP)".

Studio finds the app in the usual install folders. If it's somewhere else, open **Settings** → **Extensions** → the plugin, and choose the app's folder. When the app is too old, the page says so.

## Confirm what leaves your computer

Before agents use Blender, GIMP, Inkscape or Unreal Engine, you confirm once on this computer what leaves it. To see their work, agents send pictures of your scene, image or drawing, and the names in it, to the AI model your organization chose. Data Shield masks sensitive text, but it doesn't read pictures. Don't use agents on work you may not share with that model.

Click **I understand** when an agent first asks in a chat, or on the plugin's settings page. DaVinci Resolve asks you to confirm a line of its licence instead.

## Choose how the app runs

In the plugin's settings, under **How Blender runs** (with your app's name), choose one:

- **Without a window** (the default): Studio starts the app for each chat, out of sight, and stops it when the chat ends. Your own files and app settings stay as they are.
- **Open Blender for me**: Studio opens the app, and the agent works in that window while you watch.
- **I open Blender myself**: the agent works in the app you have open, on your file. Each change the agent makes is one step that Ctrl+Z takes back. The agent saves over your file only when you agree.

The two window choices need a small Swarmix part inside the app: an add-on in Blender, a plug-in in GIMP, an extension in Inkscape or a start script in Unreal. Install it from the plugin's settings page, then save.

DaVinci Resolve works only in the Resolve you have open. On a Mac, Inkscape runs without a window for now.

## Follow the work and send notes

- Pictures of the work and the files the agent exports appear in the chat, each with a button to open it.
- The app's tab beside the chat lists each version and export. Click **Before / after** to compare a version with the one before it.
- To send a note, drag on the picture to mark an area, or click an object. Type what should change and click **Send to the agent**. For a movie, stop it at the moment your note is about.
- A file in the chat offers to open it in the app on your computer. The agent isn't told.

## Where the files go

The agent's files go in its working folder, in a folder named after the app: `blender/`, `gimp/`, `inkscape/`, `unreal/` or `resolve/`. Studio keeps the newest 50 versions. When they take more than 1 GB, the oldest go, and the newest 10 stay.

To work on files you already have, set the agent's working folder to their folder. See [Set up an agent](../agents/set-up-an-agent.md).

## Tools for agents

Each app plugin gives agents its own tools, and Studio adds two to each, `tasks_get` and `tasks_cancel`, to check and stop long jobs such as renders. Studio's agents run a tool as a command, for example `swarmix-tool blender blender_render`. Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool, for example `mcp__blender__blender_render`. See [Blender tools](../../reference/studio-plugins/blender.md), [GIMP tools](../../reference/studio-plugins/gimp.md), [Inkscape tools](../../reference/studio-plugins/inkscape.md), [Unreal Engine tools](../../reference/studio-plugins/unreal-engine.md) and [DaVinci Resolve tools](../../reference/studio-plugins/davinci-resolve.md) for each tool, whether it only reads, and how to block it for a role.

## Best practices

- **Start without a window.** Your own files stay apart from the agent's work.
- **Mark the area you mean.** A note on the picture tells the agent exactly where to change.
- **Check the model choice for confidential work.** The pictures go to your organization's AI model.

## FAQ

**The plugin says the app wasn't found.**

Open **Settings** → **Extensions** → the plugin, click **Browse** and choose the app's folder. Then click **Look again**.

**Do these plugins work in Web Studio?**

No. They need the app on your computer, so they run in the Studio desktop app.

**Can I take back what the agent did in my open file?**

Yes, with Ctrl+Z, one change at a time. DaVinci Resolve has no undo for scripts; see [DaVinci Resolve](./davinci-resolve.md).
