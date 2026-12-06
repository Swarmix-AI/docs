# Knowledge Intelligence

Find Knowledge Center documents that need attention, accept documents agents suggest, set your categories and tags, and read what people search.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/knowledge-intelligence](https://docs.swarmix.ai/en/run/knowledge-intelligence).

With Knowledge Intelligence on, the Swarmix web dashboard adds a **Knowledge Intelligence** entry below **Knowledge Center**. It helps you keep your organization's Knowledge Center documents current: a health report, the documents agents suggest, the review requests, your categories and tags, a log of changes and the searches people ran.

> [!NOTE]
> **Before you start**
> Turn on Knowledge Intelligence first; see [Knowledge management](./knowledge.md). Members see the page too, with the documents they may read. Changing categories and tags and reading **Search Analytics** need the organization admin role.

## Find documents that need attention

1. In the Swarmix web dashboard, open **Knowledge Intelligence**.
2. Click **Health & Analytics**. When documents are out of date, a banner at the top says how many and offers **View Health Report**.
3. Open the **Critical** group, then click a document's title to open it in the Knowledge Center.
4. Update the document, or mark it deprecated if it is out of use. See [Document review](../work/knowledge/document-review.md).

Each document gets a health score from four parts: how recently someone changed it (40%), how recently someone reviewed it (30%), how often people opened it in the last 30 days (20%) and how often someone edited it in the last 90 days (10%). **Critical** means below 40%, **Warning** 40 to 70%, **Healthy** above 70%. A document counts as out of date 90 days after its last change.

## Accept documents agents suggest

Agents can suggest a new Knowledge Center document from a workstream when they find something worth keeping.

1. Click **Extractions**. **Pending** lists each suggestion with its title, the agent's confidence and the start of the text.
2. Click **Accept & Create Doc** to add the document, or **Reject**.

Accepting creates the document in the suggestion's project and links it to the conversation, message or proposal it came from. You need the editor or admin role in that project. For a suggestion with no project, you need the organization admin role.

## Decide review requests

**Approvals** lists the documents waiting for a review. The list names each document by its id, so approve or ask for changes in Studio, where you read the document first. See [Document review](../work/knowledge/document-review.md).

## Set your categories and tags

1. Click **Taxonomy**.
2. Under "Add Taxonomy Term", choose **Category** or **Tag**, enter the value and, if you want, a description.
3. Click **Add**.

Studio suggests these categories when someone creates or imports a document. To remove a term, click **Delete** next to it.

## See what changed and what people search

- **Audit Trail** lists the last 50 changes to the documents you may read, with the time and the action.
- **Search Analytics** groups the searches by meaning that people ran on this page and in the dashboard's Knowledge Center, and the ones agents ran. Queries with zero results come first. The Knowledge Assistant's questions don't appear here.

## Search by meaning

Under **Semantic Search**, describe what you are looking for. Each result shows its match as a percentage. In the dashboard's **Knowledge Center**, press Ctrl+K (⌘+K on a Mac) to run the same search and open a result.

This search doesn't find documents marked "No embed", and it matches documents marked "Stale embed" on an older text. Click **Embed** in the Knowledge Center, or **Embed All** on the empty **Semantic Search** tab, to index them.

## Best practices

- **Write a document for each query with zero results.** **Search Analytics** shows what people look for and don't find.
- **Add your categories before members import documents.** Studio then suggests them, and documents sort into the same groups.

## FAQ

**"Embeddings unavailable"**

Knowledge Intelligence has no model for search by meaning. Check **Embedding Provider** in its settings; see [Knowledge management](./knowledge.md).

**Why does each document say "Reviewed: never"?**

Approving a document doesn't count as a review in the health score. The review part of the score stays at zero.

**"No search history yet."**

Your organization has no searches by meaning yet. Members see the same text, because **Search Analytics** is for organization admins.

## Related

- [Knowledge management](./knowledge.md)
- [Knowledge Center](../work/knowledge/knowledge-center.md)
- [Document review](../work/knowledge/document-review.md)
