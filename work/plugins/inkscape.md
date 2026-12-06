# Inkscape

Let agents make and change vector drawings in Inkscape, and deliver them for a web page, for print or for a cutting machine.

Read this page at [docs.swarmix.ai/en/work/plugins/inkscape](https://docs.swarmix.ai/en/work/plugins/inkscape).

With the Inkscape plugin, agents make and change vector drawings in Inkscape: logos, icons, illustrations, diagrams, layouts and files for cutting machines. They deliver the drawings for a web page, for print or for a cutter.

> [!NOTE]
> **Before you start**
> Install Inkscape 1.2 or newer from inkscape.org and the plugin from the Marketplace. Your organization admin switches it on for your agents' role. How the app runs, the tab and notes, and where files go work as described in [Design and media apps](./design-and-media-apps.md).

## Make or change a drawing

Ask in the chat, for example: "Draw a flat icon of a bicycle, 24 by 24 pixels, two colours." The agent adds and changes shapes, text, styles, layers and gradients, and uses Inkscape's own operations, such as joining shapes or turning text into paths. It looks at each change as Inkscape draws it.

In the Inkscape tab, drag on the picture to mark an area, or click an object, and send a note. The note names the area in the drawing's units and the objects in it.

## What the agent asks first

The agent asks you before it deletes objects or runs an installed extension. You can allow either for the whole chat. It asks before each script it writes.

## In your open Inkscape

The agent works on the drawing you used last, with what you selected, or on another open drawing by its number. Each change is one step that Ctrl+Z takes back. Keep in mind:

- Redo (Ctrl+Shift+Z) after an agent's change has no effect. Ask the agent to make the change again.
- The agent can't zoom to its change, switch Inkscape's tools or use Inkscape's own Save.
- On a large drawing, each change takes a few seconds.
- On a Mac, Inkscape runs without a window for now.

## Deliver the drawing

- **For a web page**: an optimised SVG, and pictures at the widths the page needs (WebP, PNG, JPEG) within a size limit, with the HTML that uses them. Or a site's icons: an SVG favicon, the .ico file, the Apple and Android icons and the web app manifest.
- **For print**: a PDF of each page with the bleed your print shop asks for, an EPS, or a PNG at print resolution. Inkscape writes RGB only, and the agent says what to tell the print shop.
- **For a cutter or plotter**: DXF or HPGL in millimetres, with text as paths. First the agent checks for open paths, shapes cut twice, shapes crossing each other and shapes off the page.

Each delivery works on a copy, so the drawing itself stays as it is.

## Change many drawings

Ask the agent to do the same to a folder of drawings, for example recolour them, add a mark, turn text into paths, or convert them to PDF or PNG. It tries the change on the first drawing and shows you. Then it runs the rest as a task you follow in the chat, such as "Drawing 37 of 300". The new files go in a new folder.

## Tools for agents

The Inkscape plugin gives agents 25 tools, and Studio adds two to check and stop long jobs. Studio's agents run a tool as a command, for example `swarmix-tool inkscape inkscape_export_for_print`. Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool, for example `mcp__inkscape__inkscape_export_for_print`. See [Inkscape tools](../../reference/studio-plugins/inkscape.md) for each tool, whether it only reads, and how to block it for a role.

## FAQ

**The settings say this Inkscape has no Python of its own.**

Agents change drawings with the Python that sits next to Inkscape. Choose another Inkscape install in the plugin's settings.

**Why can't the agent work in my open Inkscape on a Mac?**

Studio can't reach Inkscape's window on a Mac yet. On a Mac, agents use Inkscape without a window.
