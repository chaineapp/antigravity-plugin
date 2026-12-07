<p align="center">
  <a href="https://www.trychain.com" target="_blank" rel="noopener noreferrer">
    <img width="64" src="assets/logo.svg" alt="Chain logo">
  </a>
</p>
<h1 align="center">
  Chain MCP Plugin
</h1>
<h3 align="center">
  Bring your Chain freight &amp; logistics workspace into Antigravity, Cursor, Claude Code, and any MCP client
</h3>
<p align="center">
  Search shipments, check live tracking, look up bookings and carriers,<br/>
  pull reports, and manage workspace settings via Chain's hosted MCP server.
</p>

## Overview

[Chain](https://www.trychain.com) is a freight visibility and automation platform for freight brokers. This repository packages Chain's hosted remote MCP server (`https://mcp.chaineapp.com/mcp`) for **Google Antigravity**, **Cursor**, **Claude Code**, and the **Official MCP Registry** (VS Code, GitHub Copilot, Windsurf, JetBrains, and other MCP clients).

Sign in once with your normal Chain account (email or phone + one-time code)—no API key or local server is required. Calls run as your Chain user with the exact same workspace permissions as the Chain web app, and destructive write actions ask for your approval before running.

## Quick start

### Google Antigravity

1. Open **Customizations → Marketplace** in Antigravity, find **Chain**, and click **Add**.
2. Open **Customizations → Installed → Chain** and click **Authenticate** next to the `chain` MCP server.
3. Sign in to Chain in your browser with your email or phone and one-time code, then approve access.
4. If Antigravity prompts for the authorization code from your browser, paste it into the authentication field in settings and click **Submit**.

### Cursor

1. Open **Customize** in Cursor's sidebar (or browse [cursor.com/marketplace](https://cursor.com/marketplace)), find **Chain**, and click **Install**.
2. Open **Settings → Tools & MCP** (or **Customize → MCP**), click **Connect** on `chain`, and finish the browser OAuth sign-in.

### Claude Code

Add Chain directly from your terminal:

```bash
claude mcp add --transport http chain https://mcp.chaineapp.com/mcp
```

Then run `/mcp` in Claude Code and complete the browser OAuth sign-in.

### VS Code, GitHub Copilot, Windsurf & other MCP clients

Search for **Chain** (`io.github.chaineapp/chain`) in your editor's MCP Registry gallery, or configure the remote Streamable HTTP endpoint directly:

```json
{
  "mcpServers": {
    "chain": {
      "type": "streamable-http",
      "url": "https://mcp.chaineapp.com/mcp"
    }
  }
}
```

## Try it out

Once connected, ask your assistant:

- *"List my Chain workspaces and show today's active shipments."*
- *"Check live tracking status for my in-transit shipments in Chain."*
- *"Search recent bookings and look up carriers by MC or DOT number."*
- *"Pull this week's tracking, POD, and booking report numbers from Chain."*
- *"Review my workspace's Autopilot rules, notification alerts, or location geofences."*

## What you can do

- **Find & check loads:** Search shipments by status, customer, carrier, lane, equipment, appointment date, or PO/BOL; see loads running late today or delivering tomorrow; inspect stops, ETAs, last known location, tracking links, and shipment chat.
- **Bookings & carriers:** View load posts and carrier offers, and look up carriers by name, MC, or DOT number.
- **Reports:** Pull tracking, POD, and booking reports filtered by date, carrier, or rep, along with the underlying loads.
- **Workspace settings:** Read and manage Autopilot rules, booking agent settings, notifications and email alerts, tracking geofences, driver verification, members and invitations, API keys, locations, carrier hub access, and read-only integration configurations.

## Troubleshooting

### Installed, but Chain tools are unavailable

Make sure the **Chain** plugin is enabled, then authenticate/connect its `chain` MCP server. Installing the plugin does not sign you in automatically.

### The connection stopped working

Reconnect or refresh the `chain` MCP server and complete sign-in again if your Chain session was revoked or expired.

## Support

- **Documentation & Help Center:** https://help.trychain.com
- **Privacy Policy:** https://www.trychain.com/privacy
- **Support Email:** [support@trychain.com](mailto:support@trychain.com)

## Development

For local installation, validation, and release steps, see [RELEASING.md](RELEASING.md).
