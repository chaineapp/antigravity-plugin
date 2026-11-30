<p align="center">
  <a href="https://www.trychain.com" target="_blank" rel="noopener noreferrer">
    <img width="64" src="assets/logo.svg" alt="Chain logo">
  </a>
</p>
<h1 align="center">
  Chain for Antigravity
</h1>
<h3 align="center">
  Bring your Chain freight &amp; logistics workspace into Antigravity
</h3>
<p align="center">
  Search shipments, check live tracking, look up bookings and carriers,<br/>
  and manage workspace settings directly from Antigravity.
</p>

## Overview

The Chain plugin connects Antigravity to your Chain workspace using Chain's hosted remote MCP server (`https://mcp.chaineapp.com/mcp`). Sign in once with your Chain account (email or phone + one-time code)—no API key or local server is required.

Calls run as your Chain user with the exact same workspace permissions as the Chain web app. Read operations run freely, and write or destructive actions ask for your approval before executing.

## Quick start

### 1. Install from the Marketplace

Open **Customizations → Marketplace** in Antigravity, find **Chain**, and click **Add**.

### 2. Connect your Chain account

**Installing the plugin is the first step. Sign in to Chain before using Chain tools.**

1. Open **Customizations → Installed** in Antigravity and select **Chain**.
2. Click **Authenticate** next to the `chain` MCP server.
3. Sign in to Chain in your browser with your email or phone and one-time code, then approve access.
4. If Antigravity prompts for the authorization code from your browser, paste it into the authentication field in settings and click **Submit**.

Antigravity reconnects automatically after sign-in and silently refreshes your session. You can revoke access anytime from your Chain sessions list.

### 3. Try it out

Ask Antigravity:

> List my Chain workspaces and show today's active shipments.

Once Antigravity returns your workspaces and shipments, you're connected. You can also try:

- Check live tracking status for my in-transit shipments in Chain.
- Search recent bookings and carriers in my Chain workspace.
- Look up shipment details, stops, and tracking links by load number.
- Review my workspace notification shifts, email alerts, or location geofences.

## What you can do

- **Find & check loads:** Search shipments by status, customer, carrier, lane, equipment, appointment date, or PO/BOL; see loads running late today or delivering tomorrow; inspect stops, ETAs, last known location, tracking links, and shipment chat.
- **Bookings & carriers:** View load posts and carrier offers, and look up carriers by name, MC, or DOT number.
- **Reports:** Pull tracking, POD, and booking reports filtered by date, carrier, or rep, along with the underlying loads.
- **Workspace settings:** Read and manage Autopilot rules, booking agent settings, notifications and email alerts, tracking geofences, driver verification, members and invitations, API keys, locations, carrier hub access, and read-only integration configurations.

## Troubleshooting

### Installed, but Chain tools are unavailable

Make sure the **Chain** plugin is enabled under **Customizations → Installed**, then authenticate its `chain` MCP server. Installing the plugin does not sign you in automatically.

### Browser sign-in finished, but Antigravity is still waiting

Copy the authorization code shown in the browser, paste it into the authentication field in Antigravity's plugin settings (not in chat), and click **Submit**.

### The connection stopped working

Reconnect or refresh the `chain` MCP server in Antigravity and complete sign-in again if your Chain session was revoked or expired. For support, visit [help.trychain.com](https://help.trychain.com) or email [support@trychain.com](mailto:support@trychain.com).

## Development

For local installation, validation, and release steps, see [RELEASING.md](RELEASING.md).
