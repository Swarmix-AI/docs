# Document Tools

Let agents read, write and convert PDF, Word, Excel and PowerPoint files, and turn on deep parsing for scanned pages and tables.

Read this page at [docs.swarmix.ai/en/work/plugins/document-tools](https://docs.swarmix.ai/en/work/plugins/document-tools).

Document Tools lets your agents work with office documents on your computer. They read and write PDF, Word, Excel and PowerPoint files, convert them to text, fill PDF forms, and search the documents of a chat.

> [!NOTE]
> **Before you start**
> Install **Document Tools** from the [Marketplace](./plugins-and-the-marketplace.md). Your organization admin switches it on for your agents' role.

## What agents can do with it

- Read a PDF page by page, a Word document as text or Markdown, the sheets of an Excel file, and the slides and speaker notes of a presentation.
- Write a new PDF, Word document, Excel file or presentation, with headings, lists, tables and slide layouts.
- Fill the form fields of a PDF, such as text fields and checkboxes.
- Convert a document to Markdown, HTML, plain text or JSON.
- List, search and reread the documents of the current chat.

Agents use these tools on PDF, Word, Excel, PowerPoint, CSV, text and Markdown files, and on pictures for text recognition.

## Tools for agents

The Document Tools plugin gives agents 17 tools. Studio's agents run a tool as a command, for example `swarmix-tool documents pdf-read`. Agents outside Studio, such as Claude Code connected through Hive, call it as an MCP tool, for example `mcp__documents__pdf:read`. See [Document Tools plugin tools](../../reference/studio-plugins/document-tools.md) for each tool's two names, whether it only reads, and how to block it for a role.

## Choose what happens when you drop a file

When you drop a file into a chat, the agent's settings decide what Studio does with it.

1. Open the agent's settings and go to **Plugins** → **Document Tools**.
2. Under **When a file is dropped in chat**, choose one:
   - **Ask each time**: Studio asks you how to handle each file.
   - **Auto-route**: Studio hands supported files to Document Tools.
   - **Let LLM decide**: the agent learns what the plugin can do with the file and chooses.

## Turn on deep parsing

The built-in readers handle ordinary documents. For scanned PDFs, pictures with text, complex tables, charts and formulas, turn on Docling, a parsing engine that runs on your computer.

1. Open **Settings** → **Extensions** → **Document Tools**.
2. Under **Deep Parsing (Docling)**, click **Install Docling**. Studio creates the environment, installs the packages and downloads the models.
3. Click **Enable Docling**.

Docling needs Python 3.10 or newer and 2 to 4 GB of disk space. Without a graphics card that supports CUDA, it reads text on the processor, which is slower.

Once Docling runs, you can set:

- **OCR Engine** and **OCR Languages**, for example `en, de, fr`;
- **Table Extraction** and **Table Mode** (**Accurate** or **Fast**);
- **Chart Extraction**, **Formula Extraction** and **Picture Classification**;
- **VLM Image Description**, which describes pictures in words and downloads another 1 to 2 GB.

In [Web Studio](../web-studio/how-web-studio-works.md), your workspace provides Docling, and the section says "Provided by your workspace".

## Best practices

- **Turn on Docling for scanned documents.** The built-in readers don't read text in pictures.
- **Use Ask each time while you learn the plugin.** You see what each file goes to.

## FAQ

**The agent can't read text in a scanned PDF.**

Install and enable Docling under **Settings** → **Extensions** → **Document Tools**. Reading text in pictures needs Docling running.

**A large file is refused.**

**Max File Size (MB)** limits the files the plugin processes on your computer. The default is 100 MB.

**Docling shows "Python 3.10+ required".**

Install Python 3.10 or newer on your computer, then click **Install Docling** again.

## Related

- [Chat with an agent](../chats/chat-with-an-agent.md)
- [Import documents](../knowledge/import-documents.md)
