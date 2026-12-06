# Import documents

Bring files, folders and ZIP archives into a project's Knowledge Center.

Read this page at [docs.swarmix.ai/en/work/knowledge/import-documents](https://docs.swarmix.ai/en/work/knowledge/import-documents).

Import brings existing files into the [Knowledge Center](./knowledge-center.md): single files, whole folders or ZIP archives. Each file becomes a document, and each folder becomes a parent document with its files under it.

> [!NOTE]
> **Before you start**
> Importing needs the project admin or editor role.

## Import files or folders

1. Open the [Knowledge Center](./knowledge-center.md) and click **Open Knowledge Explorer**.
2. Click **Import files or folders**. You can also drop files or folders on the explorer.
3. Click **Choose files** or **Choose folder**, or drop files, folders or ZIP archives on the dialog. Studio reads the files and shows the list of documents it will create.
4. Check the list under **Review**. **Not imported** lists each file Studio cannot import, with the reason.
5. Enter a **Category**, or choose an existing one.
6. Click **Import** with the number of documents, for example **Import 12 documents**.

When the import ends, the dialog shows **Import finished** with any warnings. Click **Close**.

The **New document** popover offers the same import: click **Choose files** there, or drop files on it.

## What Studio does with each file

- **Text files** become documents with their text.
- **Other files**, such as PDFs or Office files, stay as their original file inside the document.
- **Folders** become parent documents, with their files and subfolders under them.
- **ZIP archives** need one more click: click **Unpack and include** to import what is inside.

## Convert files to text

For a file type that a plugin can read, the dialog shows **Convert to text** with a choice per type:

- **Keep the original file**: the document holds the file unchanged.
- **Convert with** a plugin: the plugin turns the file into text, for example the text of a PDF.

A document stored as its original file also offers **Convert to text** later, on the document's page.

## Choose who sees the documents

Imported documents belong to the project. Organization admins also see **Share with** and can import documents for the whole organization. A file added from your [Artifacts](../project-information/artifacts.md) goes to the project only.

## Limits

- Studio skips files larger than 50 MB.
- Studio skips anything deeper than five folder levels.
- Studio skips hidden files and does not follow links.

## FAQ

**Why is a file under Not imported?**

The dialog gives the reason next to the file: larger than 50 MB, deeper than five levels, a hidden file, a link, or a type Studio cannot import.

**Why don't I see Convert to text?**

No plugin in your Studio converts that file type. Studio keeps the original file.

**Why can't I import?**

Viewers cannot add documents. Ask a project admin to make you an editor.

**Can I stop an import?**

Yes. Click **Cancel** while Studio imports. The dialog says "Import cancelled." and shows the count of imported documents.
