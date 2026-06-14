---
title: "Hermes Remote Gateway"
type: entity
tags: [gateway, remote, websocket, oauth, v16, multi-profile]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Overview

The Hermes Remote Gateway is the connectivity layer that lets [[entities/hermes-desktop-app]] (and other clients) connect to a remote [[entities/hermes-agent]] instance over a secure WebSocket. Introduced in v0.16.0 as part of the "Surface Release" surface expansion. Supports OAuth and username/password authentication, per-profile remote gateway hosts, concurrent multi-profile sessions, and cross-profile `@session` links. Primary use cases: homelab → laptop, hosted box → desktop, teammate's server → local client.

## Characteristics

- **Secure WebSocket transport**: the gateway speaks a Hermes-specific WebSocket subprotocol; traffic is encrypted in transit (TLS via reverse proxy or built-in).
- **Authentication**:
  - OAuth (recommended for self-hosted).
  - Username / password (with refresh token rotation).
  - No `--insecure` flags in production paths (legacy `--insecure` retained for the older session-token auth flow).
- **Per-profile remote gateway hosts**: each profile can be bound to a different remote gateway.
- **Concurrent multi-profile sessions**: a single desktop can run sessions against multiple remote gateways simultaneously.
- **Cross-profile `@session` links**: a session on one remote gateway can be linked from a session on another, with the link resolving at display time.
- **WebSocket ticket re-mint on reconnect**: a fresh ticket is minted on gateway reconnect so a stale session token cannot be replayed.
- **Remote sign-in on gated-gateway boot failure**: if a gated gateway fails to boot, the desktop offers a remote sign-in flow to recover.
- **OAuth client registration**: `hermes dashboard register` registers a self-hosted OAuth client.
- **Session routing**: the gateway routes inbound WebSocket traffic to the correct profile and session based on the auth ticket and session id.

## How to Use

1. **On the remote host** (e.g. a homelab server, a hosted box, a teammate's machine):
   - Run `hermes gateway` (or start Hermes normally; the gateway is enabled by default in v0.16.0+).
   - Configure authentication (OAuth client or username/password) via the [[entities/hermes-dashboard]] or `hermes config`.
   - Bind to a reachable address: `--host 0.0.0.0 --port 9119` (or behind a reverse proxy).
2. **On the local desktop**:
   - Open Settings > Connections.
   - Add a remote gateway host: hostname/IP, port, auth method.
   - Authenticate.
   - Pick a profile; sessions run on the remote machine; the UI renders locally.
3. **Switching gateways**: click the profile selector to switch between local and remote profiles.

## Related Entities

- [[entities/hermes-agent]] — the agent behind the gateway.
- [[entities/hermes-desktop-app]] — primary client consuming the remote gateway.
- [[entities/hermes-dashboard]] — for browser-based gateway administration.
- [[concepts/hermes-undo-command]] — `/undo` works across remote sessions.
- [[summaries/hermes-agent-v0160-surface-release]] — release context.
