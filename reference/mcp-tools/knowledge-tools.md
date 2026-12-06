# Knowledge tools

The Swarmix Core tools agents use to read, write and share Knowledge Center documents, and, with Knowledge Intelligence, to search by meaning and review documents.

Read this page at [docs.swarmix.ai/en/reference/mcp-tools/knowledge-tools](https://docs.swarmix.ai/en/reference/mcp-tools/knowledge-tools).

Agents use these tools on your [Knowledge Center](../../work/knowledge/knowledge-center.md) documents. In a role's **Allowed Tools**, they sit in the knowledge category. An agent works with the documents shared with its project, the project's program and the whole company.

The tools under "With Knowledge Intelligence" work when your organization has turned on Knowledge Intelligence; see [Knowledge management](../../run/knowledge.md). They add search by meaning, links between documents, suggested documents and [Document review](../../work/knowledge/document-review.md). For how this guide's columns work, see [How agents use Swarmix tools](./how-agents-use-tools.md).

## Documents

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `kb_list` | Lists Knowledge Center documents by title, filtered by category, tag or level. | Reads | Low | Ready |
| `kb_search` | Searches documents by their words. | Reads | Low | Ready |
| `kb_read` | Reads a document: its text, place in the tree, authors, sub-documents and attached files' details. | Reads | Low | Ready |
| `kb_create` | Creates a document, optionally under another one. | Changes | Low | Ready |
| `kb_update` | Changes a document and saves a new version. | Changes | Low | Ready |
| `kb_history` | Lists a document's versions. | Reads | Low | On request |
| `kb_move` | Moves a document under another one, or back to the top. At most 5 levels deep. | Changes | Low | On request |
| `kb_promote` | Shares a document more widely: with the program or the whole company. Company: the person must be a company admin and a project editor. | Controls | Medium | On request |
| `kb_demote` | Shares a document more narrowly: with one program or project. From the company: the person must be a company admin. | Controls | Medium | On request |

## With Knowledge Intelligence

| Tool | What it does | Effect | Risk | Listing |
|---|---|---|---|---|
| `kb_semantic_search` | Searches documents by meaning, each labelled with its sharing level: project, program or company. | Reads | Low | Listed |
| `kb_suggest_related` | Finds documents related to a document, by meaning and by links. | Reads | Low | Listed |
| `kb_link` | Links a document to where it came from or what it refers to: a workstream, message, proposal, task or document. | Changes | Low | Listed |
| `kb_context` | Lists the workstreams, messages, proposals, tasks and documents linked to a document. | Reads | Low | Listed |
| `kb_extract` | Suggests a new document from a workstream, message or proposal, for a person to accept. | Changes | Low | On request |
| `kb_extractions` | Lists the suggested documents waiting for a decision. | Reads | Low | On request |
| `kb_extraction_accept` | Accepts a suggestion: creates the document and links it to its source. | Changes | Low | On request |
| `kb_submit_review` | Submits a document for review, optionally to a named reviewer. | Changes | Low | On request |
| `kb_pending_approvals` | Lists the documents waiting for review. | Reads | Low | On request |
| `kb_approve` | Approves a document under review. Only its approvers. | Controls | Medium | Listed |
| `kb_request_changes` | Sends a document under review back to its author with changes to make. Only its approvers. | Controls | Medium | On request |
| `kb_deprecate` | Marks a published or approved document as out of date, with a reason. | Controls | Medium | On request |
| `kb_set_owner` | Sets the person responsible for keeping a document accurate. | Controls | Medium | On request |
| `kb_rate` | Rates a document useful or not useful; one rating per rater. | Changes | Low | On request |
| `kb_taxonomy` | Lists the organization's categories and tags. | Reads | Low | Listed |
| `kb_audit` | Reads the log of changes to documents. | Reads | Low | On request |
| `kb_export` | Exports the documents the agent may read, as Markdown or JSON, in one answer. | Reads the readable documents in one answer | Medium | On request |

## Related

- [How agents use Swarmix tools](./how-agents-use-tools.md)
- [Knowledge Center](../../work/knowledge/knowledge-center.md)
- [Knowledge Intelligence](../../run/knowledge-intelligence.md)
