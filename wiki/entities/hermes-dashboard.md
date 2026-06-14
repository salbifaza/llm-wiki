---
title: "Hermes Dashboard (Web Admin Panel)"
type: entity
tags: [web, dashboard, admin, mcp, channels, v16, oidc]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Overview

The Hermes Dashboard (a.k.a. Web Admin Panel) is the browser-based administration surface for [[entities/hermes-agent]]. In v0.16.0 it evolved from a simple session viewer into a full admin panel: it can manage the MCP catalog, configure messaging channels (Telegram/Discord/Slack), expose system settings, handle webhook and hook management, and act as the auth and gateway control center. Replaces the older workflow of SSH-ing into the host and editing `config.yaml`.

## Characteristics

- **MCP Catalog page**: enable/disable toggles per MCP tool; credential management; pairing workflow.
- **Channels page**: configure Telegram, Discord, and Slack from the browser — no `config.yaml` editing required.
- **System page**: check-before-update flow; one-click Debug Share for sharing diagnostics.
- **General settings**: webhook creation, hook management, memory configuration, gateway controls.
- **Authentication**:
  - Pluggable OIDC (generic self-hosted OIDC providers).
  - Username / password (Option B legacy).
  - Refresh token rotation on long-lived sessions.
  - `hermes dashboard register` for self-hosted OAuth client registration.
- **Remote binds**: supports desktop WebSocket origins when binding to non-loopback addresses.
- **Theme**: nous-blue default theme; configurable terminal background.
- **Bulk operations**: bulk session view, bulk archive.
- **Surface**: served by the same Hermes process that runs the agent; defaults to a local port.
- **CLI flags**: `hermes dashboard [--tui] [--no-open] [--insecure] [--host 0.0.0.0] [--port 9119]`. The `--tui` flag was added in v0.16.0 for terminal-style access.

## How to Use

1. Start the dashboard: `hermes dashboard` (opens the browser automatically) or `hermes dashboard --no-open --host 0.0.0.0 --port 9119` for a remote bind.
2. Authenticate via the configured OIDC provider or username/password.
3. Use the left sidebar to navigate: MCP, Channels, System, Sessions, Settings, Gateway.
4. To register a self-hosted OAuth client: `hermes dashboard register` from the CLI; the dashboard then trusts that client.
5. For TLS, terminate at a reverse proxy (Caddy, nginx) in front of the dashboard port.

## Related Entities

- [[entities/hermes-agent]] — the agent the dashboard administers.
- [[entities/hermes-desktop-app]] — the native desktop app, complement to the dashboard.
- [[entities/hermes-remote-gateway]] — the dashboard controls gateway settings.
- [[concepts/hermes-i18n]] — the dashboard UI is translatable.
- [[summaries/hermes-agent-v0160-surface-release]] — release context.
