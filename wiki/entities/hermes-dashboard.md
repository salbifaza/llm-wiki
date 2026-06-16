---
title: "Hermes Dashboard (Web Admin Panel)"
type: entity
tags: [web, dashboard, admin, mcp, channels, v16, oidc, docker]
created: 2026-06-14
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
  - "https://github.com/NousResearch/hermes-agent/pull/46487"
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
- **Machine-Dashboard Reroute**: when a named profile is active (`active_profile` ≠ `default`) and `--isolated` is not passed, the dashboard automatically re-execs itself as the **machine dashboard**, binding to the actual machine root. The root is resolved via `get_default_hermes_root()`, which correctly handles both standard installs (`~/.hermes`) and Docker layouts (`HERMES_HOME=/opt/data` → resolves to `/opt/data`). This guarantees the rerouted child sees the same profiles, config, and install stamp as the parent CLI.
- **Docker regression (v0.16.0, fixed in v0.16.0-post)**: the initial v0.16.0 implementation dropped `HERMES_HOME` from the child environment with the assumption the child would bind to `$HOME/.hermes`. In Docker this caused the child to resolve to `/opt/data/.hermes` — an empty auto-seeded home with no profiles, no install stamp. **Symptoms**: dashboard Profiles page showed only an empty `default` profile (while `hermes profile list` on the CLI showed the real profiles); the "Update Hermes" button triggered a container-internal `pip install` loop because the Docker install stamp was at the wrong path. Fixed by PR [#46487](https://github.com/NousResearch/hermes-agent/pull/46487) — see [[summaries/hermes-agent-v0160-surface-release]] for the release context.

## How to Use

1. Start the dashboard: `hermes dashboard` (opens the browser automatically) or `hermes dashboard --no-open --host 0.0.0.0 --port 9119` for a remote bind.
2. Authenticate via the configured OIDC provider or username/password.
3. Use the left sidebar to navigate: MCP, Channels, System, Sessions, Settings, Gateway.
4. To register a self-hosted OAuth client: `hermes dashboard register` from the CLI; the dashboard then trusts that client.
5. For TLS, terminate at a reverse proxy (Caddy, nginx) in front of the dashboard port.

## Risks & Pitfalls

- **Docker named-profile reroute (fixed v0.16.0-post, PR [#46487](https://github.com/NousResearch/hermes-agent/pull/46487))**: if you ran an active named profile inside the published Docker image (`nousresearch/hermes-agent:latest`) on v0.16.0, the machine-dashboard reroute would resolve the child to the wrong machine root. This was a common deployment pattern — Docker + gateway running `-p <named-profile>`. Two visible symptoms: (1) the Profiles page showed only an empty `default` profile (the real profiles under `/opt/data/profiles` were invisible to the rerouted child); (2) the "Update Hermes" button triggered a container-internal `pip install` loop because the Docker install-method stamp was at the misresolved path. **Fix**: upgrade to v0.16.0-post or later, which pins the child environment to the correct machine root via `get_default_hermes_root()`. **Workaround for unpatched v0.16.0**: bind-mount the host data directory to **both** `/opt/data` and `/opt/data/.hermes` (creates self-referential symlinks; not recommended).
- **Standard installs are unaffected**: the PR #46487 fix is a no-op when `HERMES_HOME` is unset (standard install) — `get_default_hermes_root()` still resolves to `~/.hermes`. The Docker layout is the only path that was broken.

## Related Entities

- [[entities/hermes-agent]] — the agent the dashboard administers.
- [[entities/hermes-desktop-app]] — the native desktop app, complement to the dashboard.
- [[entities/hermes-remote-gateway]] — the dashboard controls gateway settings.
- [[concepts/hermes-i18n]] — the dashboard UI is translatable.
- [[summaries/hermes-agent-v0160-surface-release]] — release context (PR #46487 noted as a post-v0.16.0 fix).
