# Artifacts

Find, open, share and delete the files you give agents and the files they make for you in a project.

Read this page at [docs.swarmix.ai/en/work/project-information/artifacts](https://docs.swarmix.ai/en/work/project-information/artifacts).

**Artifacts** are your files in a project: the files you give agents and the files agents and plugins make for you, such as a converted PDF or a generated presentation. Only you see your artifacts. Each colleague in the project has their own.

## Where artifacts come from

- **Files you give agents.** When you attach a file to an agent chat, Studio adds it to your artifacts. Its card says "You added this file".
- **Files agents and plugins make.** An agent's output and the result of a plugin tool, for example a PDF reader, land in your artifacts. Their cards say "Created by an agent".

Hive keeps your artifacts in the project's folder on your computer and syncs them, encrypted with your own key, to your other devices, Web Studio included.

## Open your artifacts

1. On the [project overview](../projects/project-overview.md), click the **Artifacts** card. You can also click **Artifacts** in the side menu.
2. The pane opens on the right with your artifacts in this project.

To see the artifacts of all your projects, click **Show all**. Studio opens the full library in a tab.

## Find a file

- Enter part of the file name in **Search...**. Click **Search inside files** to also search the text of the files on this computer.
- Choose a type: **Documents**, **Spreadsheets**, **Presentations**, **Images** or **Code**.
- Switch between **Card view**, **List view** and **Tree view**. Tree view shows each file made from another file under its original, for example a converted document under the PDF it came from.

## Open a file

Click **Open** on the file's card. Studio opens PDFs, Office files, images, text files and videos in a viewer tab. Other files open in the app your computer uses for them.

## Give a file to an agent

To send a file to a chat that is open now:

1. On the file's card, click **Send to session**.
2. Optionally, enter instructions under **Message**.
3. Click the agent or crew.

The agent receives the file with your message in its chat. With no agent or crew chat open, the picker says "No active sessions". Open an agent or crew chat, then send the file.

To let an agent read a file in later chats, click **Add agent** on the card and choose the agent. For an agent in another project, Studio copies the file to that project.

## Share a file with the project

Your colleagues cannot see your artifacts. To share a file with the project's members, add a copy to the project's Knowledge Center:

1. On the file's card, click **Add to the project's Knowledge Center**.
2. Complete the import. See [Import documents](../knowledge/import-documents.md).

The copy goes to this project's [Knowledge Center](../knowledge/knowledge-center.md). The artifact stays private to you.

## Export a file

Click **Export** on the file's card and choose a folder. Studio copies the file into that folder. In Web Studio, your browser downloads the file.

## Delete artifacts

- To delete one file, click **Delete** on its card and confirm.
- To delete several files, click **Select**, choose the cards, then click **Delete selected**.

> [!WARNING]
> Studio deletes the files on each of your devices. Deleted files do not go to a bin, and agents and chats that used them lose them. **Delete all** deletes your artifacts in all your projects, apart from files still in progress.

## Best practices

- **Share finished work through the Knowledge Center.** Only you see your artifacts. The project's members see the Knowledge Center.
- **Use Tree view for converted files.** It keeps each converted file with the original it came from.

## FAQ

**Why can't my colleagues see my files?**

Artifacts belong to you alone. To share a file, add it to the project's Knowledge Center from its card.

**A file says In the cloud only or Waiting to upload.**

Hive is still syncing the file between your devices. "In the cloud only" means the file comes from another of your devices. Studio downloads it the first time you open it on this computer.

**A file says On this device only.**

Your organization has no cloud storage for artifacts. Hive keeps the file on this computer. Ask your IT team about storage.

**A file is marked Conflict.**

The file changed on two devices at the same time. Studio keeps both versions: the current one and a copy named after the other device. Compare them and keep the one you need.

**Why does Export fail?**

Your organization can block saving files from Swarmix to your computer. Studio then says "Your organization does not allow saving files from Swarmix to this computer."

**Are my artifacts encrypted?**

Hive encrypts your artifacts in the cloud and in transit. The copies in your projects folder on this computer are plain files, like any other file on it.
