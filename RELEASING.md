# Developing and releasing the Chain Antigravity plugin

## Package contents

- `plugin.json`: Plugin identity and Antigravity Marketplace metadata (`https://antigravity.google/schemas/v1/plugin.json`).
- `mcp_config.json`: Hosted Chain MCP server connection (`https://mcp.chaineapp.com/mcp`, Streamable HTTP + OAuth 2.1 with PKCE and Dynamic Client Registration).
- `assets/logo.svg`: 1:1 square Chain icon with ~10% transparent padding, legible on both Light and Dark themes.
- `README.md`: Pre-install overview rendered on the Antigravity Marketplace detail page.

The MCP server implementation (`packages/starport-mcp` in `chaineapp/chain`) and user credentials are not part of this package.

## Local validation and installation

With the Antigravity CLI (`agy`):

```bash
agy plugin validate --strict .
agy plugin install .
agy plugin list
```

Without the CLI (Antigravity App direct local discovery):

```bash
mkdir -p ~/.gemini/config/plugins/chain
cp -R plugin.json mcp_config.json README.md assets ~/.gemini/config/plugins/chain/
```

Antigravity discovers plugins under `~/.gemini/config/plugins/` automatically without a restart.

## Pre-publish verification checklist

Before submitting or releasing a new version:

1. Run `agy plugin validate --strict .` and confirm **0 errors and 0 warnings**.
2. Confirm the **Chain** card, `assets/logo.svg`, display name, and all three starter prompts render cleanly on both Light and Dark themes in Antigravity.
3. Complete a fresh Chain OAuth sign-in from **Customizations → Installed → Chain** and verify that `chain_chain` connects and exposes `chaine_*` tools.
4. Run a smoke test in chat:
   - Call `chaine_whoami` and verify it returns your Chain account.
   - Call `chaine_list_workspaces` and verify it matches your workspaces in `app.trychain.com`.
   - Search shipments or check tracking on a known shipment.
5. Verify a write action asks for approval before executing.
6. Confirm the repository is public on GitHub and submit via the [Antigravity Marketplace partner intake form](https://forms.gle/2EX5RFYPoJe1UgxR9). Increment `version` in `plugin.json` for subsequent releases.
