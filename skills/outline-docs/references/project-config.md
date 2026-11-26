# Project configuration

`.outline.yaml` is an optional, non-secret mapping from a repository to its Outline location. Put it at the project root. Create it only when the user asks to initialize Outline for the project or approves the discovered destination.

Use [the bundled template](../assets/outline.project.yaml) as a starting point, replacing the example URL and IDs only with values verified from the connected Outline workspace.

## Schema

```yaml
version: 1
server: outline
workspace_url: https://product.getoutline.com

scope:
  collection_id: 11111111-1111-1111-1111-111111111111
  root_document_id: 22222222-2222-2222-2222-222222222222

defaults:
  language: zh-TW
  publish: false
  sync: manual

mappings:
  - local: README.md
    document_id: 33333333-3333-3333-3333-333333333333
  - local: docs/
    parent_document_id: 44444444-4444-4444-4444-444444444444
    include:
      - "**/*.md"
    exclude:
      - "archive/**"
```

## Fields

- `version`: Required; currently `1`.
- `server`: Codex MCP server name. Defaults to `outline`.
- `workspace_url`: Optional human-readable validation guard. It must not contain credentials.
- `scope.collection_id`: Default collection and write boundary.
- `scope.root_document_id`: Optional subtree boundary inside the collection.
- `defaults.language`: Preferred language for newly drafted content.
- `defaults.publish`: Whether new documents are published by default. Omit or use `false` for drafts.
- `defaults.sync`: One of `manual`, `repo-to-outline`, or `outline-to-repo`. It selects direction; it does not authorize a write by itself.
- `mappings[].local`: Project-relative file or directory.
- `mappings[].document_id`: Stable Outline document corresponding to one file.
- `mappings[].parent_document_id`: Outline parent for documents generated from a directory.
- `include` and `exclude`: Project-relative glob filters for directory mappings.

`collection_id` and `root_document_id` may both be omitted for workspace-wide read-only discovery. At least `collection_id` is required before creating a top-level document. A nested create also needs an unambiguous parent.

## Initialization

1. Confirm the connected server identity and workspace URL.
2. List accessible collections and select the intended collection from user context; ask when several are plausible.
3. Inspect that collection's hierarchy and select or create the project root only when authorized.
4. Write only verified IDs into the config.
5. Run a scoped read to prove the mapping resolves before any document mutation.

Do not commit credentials or inferred IDs. If an ID cannot be verified through Outline, leave that mapping out until it can be resolved.
