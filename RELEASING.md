# Developing and releasing the Chain plugin

## Package contents

This repository ships manifests for **Google Antigravity**, **Cursor**, **Claude Code**, and the **Official MCP Registry** pointing to Chain's hosted remote MCP server (`https://mcp.chaineapp.com/mcp`, Streamable HTTP + OAuth 2.1 with PKCE and Dynamic Client Registration):

- `.antigravity-plugin/plugin.json`: Antigravity Marketplace metadata (`https://antigravity.google/schemas/v1/plugin.json`).
- `mcp_config.json`: Antigravity MCP server connection.
- `.cursor-plugin/plugin.json`: Cursor Marketplace metadata and MCP server connection.
- `mcp.json`: Cursor / Agent Plugins standard MCP server definition.
- `.claude-plugin/plugin.json`: Claude Code plugin manifest with remote HTTP MCP server config.
- `server.json`: Official MCP Registry manifest (`io.github.chaineapp/chain`), published via `.github/workflows/publish-mcp-registry.yml` using GitHub OIDC.
- `assets/logo.svg` & `assets/logo.png`: 1:1 square Chain icon (SVG + 512×512 PNG) with ~10% transparent padding, legible on both Light and Dark themes.
- `README.md`: Pre-install overview rendered on Marketplace detail pages.

The hosted Chain MCP server implementation and user credentials are not part of this package.

## Local installation

### Google Antigravity

With the Antigravity CLI (`agy`):

```bash
agy plugin validate .
agy plugin install .
agy plugin list
```

Without the CLI:

```bash
mkdir -p ~/.gemini/config/plugins/chain
cp -R .antigravity-plugin mcp_config.json README.md RELEASING.md assets ~/.gemini/config/plugins/chain/
```

### Cursor

Copy the plugin into `~/.cursor/plugins/local/chain` (Cursor skips symlinks pointing outside `~/.cursor/plugins/local`) and run **Developer: Reload Window**:

```bash
mkdir -p ~/.cursor/plugins/local/chain
cp -R .cursor-plugin mcp.json assets README.md ~/.cursor/plugins/local/chain/
```

## Pre-publish verification checklist

1. Confirm `.antigravity-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `.claude-plugin/plugin.json`, `mcp_config.json`, `mcp.json`, and `server.json` are valid JSON and `mcp-publisher validate server.json` passes.
2. Confirm the **Chain** card and `assets/logo.svg` / `assets/logo.png` render cleanly on both Light and Dark themes.
3. Complete a fresh Chain OAuth sign-in and verify `chaine_whoami`, `chaine_list_workspaces`, and a shipment/tracking read succeed.
4. Verify destructive write tools prompt for approval before executing.
5. Increment `version` across `.antigravity-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `.claude-plugin/plugin.json`, and `server.json` for subsequent releases, then tag `vX.Y.Z` (or run the **Publish to Official MCP Registry** workflow) to publish the new version.
