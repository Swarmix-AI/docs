# GIMP

Let agents edit pictures in GIMP, export them for a web page or for print, and process a whole folder of pictures.

Read this page at [docs.swarmix.ai/en/work/plugins/gimp](https://docs.swarmix.ai/en/work/plugins/gimp).

With the GIMP plugin, agents make and change pictures in GIMP: photos, layers, filters and text. They export pictures for a web page or for print, and can do the same change to a whole folder of pictures.

> [!NOTE]
> **Before you start**
> Install GIMP 3 from gimp.org and the plugin from the Marketplace. Your organization admin switches it on for your agents' role. How the app runs, the tab and notes, and where files go work as described in [Design and media apps](./design-and-media-apps.md).

## Edit a picture

1. Set the agent's working folder to the folder with your pictures.
2. Ask, for example: "Brighten product-12.jpg, remove the background and add a soft shadow."
3. Check the pictures in the chat and in the GIMP tab. Show one layer alone, or compare a version with the one before it.
4. Drag on the picture to mark an area and send a note, for example "the shadow is too dark here".

The agent doesn't write over pictures it opens. Saving makes a layered GIMP file (.xcf) next to them.

## How GIMP runs here

Without a window, Studio's own GIMP uses the fonts, brushes, patterns, gradients and palettes you added to your GIMP. The first start after you install the plugin takes about half a minute, later ones a few seconds.

In your open GIMP, pictures the agent makes or opens appear in their own windows. **Filters** → **Swarmix Studio** in GIMP connects or disconnects the Swarmix plug-in.

## Export for a web page

Ask for the widths the page needs and, if you want, a size limit per file. The agent exports WebP, AVIF, JPEG or PNG in the colours browsers expect (sRGB), and writes the lines for the page. It also makes a site's icons, with the manifest file that phones and browsers read.

## Export for print

Ask for the print size and resolution. The agent exports a PDF, TIFF or JPEG. For a CMYK file, it asks for your print shop's colour profile (an .icc file); without one, it uses your computer's own. GIMP writes PDFs in RGB only.

## Process a folder of pictures

Ask the agent to do the same to each picture in a folder: make them smaller, crop them to a shape, add a watermark, change their format, or run its own steps.

1. The agent can try the first picture and show it to you.
2. Confirm, and it does the rest in a GIMP of its own, so the chat stays free.
3. Ask how far it has got at any time.

The new files go in a new folder. With subfolders, it keeps the same folders for the new files. Your pictures stay unchanged.

## How the agent finds its way in GIMP

The agent reads the description GIMP gives of itself: each procedure, filter and setting of your GIMP. It also reads GIMP's manual and API reference online. It keeps the pages it read, and it doesn't send your requests to those sites.

## Tools for agents

The GIMP plugin gives agents 23 tools, and Studio adds two to check and stop long jobs. Studio's agents run a tool as a command, for example `swarmix-tool gimp gimp_export_for_web`. Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool, for example `mcp__gimp__gimp_export_for_web`. See [GIMP tools](../../reference/studio-plugins/gimp.md) for each tool, whether it only reads, and how to block it for a role.

## FAQ

**GIMP isn't found.**

Studio looks in the usual install folders. Open **Settings** → **Extensions** → **GIMP** and choose GIMP's folder, the one with `bin` in it.

**The first picture takes a long time.**

The first start after installing reads GIMP's plug-ins, which takes about half a minute.
