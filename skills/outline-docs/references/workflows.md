# Documentation workflows

Read the section matching the requested operation.

## Create or publish

1. Resolve the collection and parent from `.outline.yaml` and the current hierarchy.
2. Search for the proposed title and nearby synonyms to avoid duplicates.
3. Put the document title in the Outline title field. Draft the body in Markdown using the project's language and terminology, starting with body text or an H2 rather than a duplicate H1.
4. Pass the publish state explicitly. Use `false` unless publication is requested or configured, because the server may otherwise publish by default.
5. Read back the created document, then add its stable ID to an existing mapping only when local project configuration is part of the request.

## Update an existing document

1. Resolve by mapped document ID; use title search only to discover the ID.
2. Read the latest complete content and use changed-since information when collaborators may have edited it.
3. Prefer patch mode with exact existing Markdown as the match text. Use full replacement only when the entire document is intentionally regenerated; replacement can discard rich formatting that Markdown does not represent.
4. Read back and check the changed section plus adjacent headings.

## Reconcile repository and Outline

Interpret `defaults.sync` as direction, not blanket write permission:

- `repo-to-outline`: repository Markdown is canonical for mapped content.
- `outline-to-repo`: Outline is canonical for mapped content.
- `manual`: compare both and ask which side wins for each conflict.

Build an inventory before editing. Classify each mapped item as unchanged, local-only, Outline-only, conflicting, or missing. Present conflicts and broad change sets before mutation. Preserve Outline-only collaboration content such as comments and child documents unless the user explicitly includes them.

After synchronization, verify each destination and report counts for created, updated, unchanged, conflicted, and skipped items.

## Batch operations

Resolve all document IDs before the first write. Keep operations within the configured scope, process a small first item when the transformation is new, verify it, then continue. Stop on authorization, schema, or placement errors instead of repeating the same mutation.

## Move, archive, and restore

Treat moves as destructive because they change hierarchy and links. Show source and destination titles and IDs before a broad move. After moving, verify the new parent and URL.

Use archive for recoverable removal. Restore only after confirming the original or intended destination. Permanent deletion requires a separate, explicit user request and is not part of routine document management.
