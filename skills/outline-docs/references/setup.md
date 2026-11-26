# Outline MCP setup

Read this only when the requested Outline server is unavailable, authentication fails, or a new workspace must be connected.

## Prerequisites

- In Outline, an admin enables MCP under **Settings → Workspace → AI**.
- Use the official built-in server. Cloud workspaces use `https://<workspace>.getoutline.com/mcp`; self-hosted workspaces use `https://<outline-host>/mcp`.
- Outline's built-in MCP uses Streamable HTTP. Codex supports it directly when the endpoint has a trusted TLS certificate. Use the process-scoped Node proxy below only as a temporary private-CA exception.

Official guide: <https://docs.getoutline.com/s/guide/doc/mcp-6j9jtENNKL>

## Connect Codex

Choose a stable, lowercase server name. Use `outline` for the primary workspace or a qualified name such as `outline-product` when several workspaces are needed.

```bash
codex mcp add outline --url "https://<workspace>.getoutline.com/mcp"
codex mcp login outline
```

OAuth is preferred because the token stays in Codex's credential storage and uses the signed-in user's Outline permissions. The login command opens the browser; `codex mcp login outline --no-browser` supports a manual callback flow.

For API-key authentication, create a scoped, expiring key in Outline and expose it only through an environment variable:

```bash
codex mcp add outline \
  --url "https://<workspace>.getoutline.com/mcp" \
  --bearer-token-env-var OUTLINE_API_KEY
```

Never put the key in `.outline.yaml`, `AGENTS.md`, shell history, source control, or skill files.

## Temporary untrusted TLS

When a self-hosted endpoint temporarily uses an untrusted certificate, Codex's direct HTTP transport will reject it. Route only this MCP connection through the Node-based `mcp-remote` proxy and scope the bypass to that subprocess:

```bash
codex mcp remove outline
codex mcp add outline \
  --env NODE_TLS_REJECT_UNAUTHORIZED=0 \
  -- npx -y mcp-remote https://outline.example.com/mcp
```

This disables certificate verification for every HTTPS request made by that proxy process. Use it only for a known internal endpoint and remove it as soon as the certificate is trusted. Do not export `NODE_TLS_REJECT_UNAUTHORIZED=0` globally.

After the trusted certificate is installed, restore the direct transport and OAuth login:

```bash
codex mcp remove outline
codex mcp add outline --url "https://outline.example.com/mcp"
codex mcp login outline
```

## Multiple Outline workspaces

Register each endpoint under a distinct server name, then set the matching name in each project's `.outline.yaml`:

```bash
codex mcp add outline-product --url "https://product.getoutline.com/mcp"
codex mcp add outline-client --url "https://client.getoutline.com/mcp"
```

The skill remains global; only project routing changes.

## Verify and diagnose

```bash
codex mcp list
codex mcp get outline --json
codex mcp login outline
```

After adding or changing a server, start a new Codex session if its tools do not appear. If connection still fails, verify the exact `/mcp` URL, workspace-level MCP setting, user access to the target collection, and OAuth or API-key validity. Stop after reporting the failing layer; do not retry write operations against an uncertain connection.
