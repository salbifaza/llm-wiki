---
title: "Hermes Desktop"
type: entity
tags: [desktop, ui, community, multi-agent, well-established]
created: 2026-06-14
updated: 2026-06-14
sources: []
confidence: medium
---

## Overview

Hermes Desktop is a community-built desktop application that wraps
[[entities/hermes-agent]] in a native UI. It is positioned as an
alternative to running the CLI in a terminal: a chat surface, a tools
panel, profile management, and visual feedback for long-running agent
runs. As of June 2026 it has emerged as one of the most visible
community projects in the [[concepts/hermes-ecosystem]] — a Medium
feature (tentenco, 2026) and a Hermes Atlas entry both treat it as a
reference for "what a Hermes UI can look like."

Hermes Desktop is not an official Nous Research product. It is published
and maintained by the community. The product is distinct from any
official dashboard that may ship with the CLI in a future version.

## Characteristics

- **Native desktop client** — Cross-platform wrapper (the exact
  distribution channels are not documented in the sources we have)
  that talks to a local or remote [[entities/hermes-agent]] CLI.
- **Chat surface** — A rendering of the agent's session with
  message-stream updates, tool-call cards, and inline file
  attachments. Mirrors the structure of a `hermes chat` terminal
  session but with rich formatting.
- **Tools panel** — A side panel listing installed skills, MCP
  servers, and active hooks. Lets the user toggle, reorder, and
  inspect each plugin's manifest without editing the profile
  config file.
- **Profile management** — Visual switcher between configured
  profiles, with one-click authentication for the supported
  providers. Avoids the need to hand-edit `~/.hermes/profiles/`.
- **Run inspector** — A timeline view of long-running kanban
  dispatches and delegated tasks, showing worker profile, model
  used, and last tool call. Useful for debugging stuck cards.
- **Self-improving loop UI** — Surfaces the CLI's self-improvement
  features (skill authoring from session history, cron job
  suggestions) as buttons rather than shell commands.

## How to Use

The exact install path depends on the project's distribution model.
The general flow (per the June 2026 Medium article) is:

1. Download the Hermes Desktop binary for your platform from the
   project's release page.
2. On first launch, point the desktop app at a running
   [[entities/hermes-agent]] CLI — either a local install or a
   remote backend (in which case a token is required).
3. Pick a profile in the profile switcher. The desktop app
   inherits the profile's model, skills, and MCP configuration.
4. Use the chat surface for interactive runs and the tools panel
   to manage plugins.

If the project ships a CLI command, it will be `hermes desktop`
or similar. The wiki will be updated as the install path is
documented in primary sources.

## Related Entities

- [[entities/hermes-agent]] — The core CLI that Hermes Desktop
  wraps.
- [[entities/hermes-atlas]] — A community discovery surface that
  also lists Hermes Desktop.
- [[entities/awesome-hermes-agent]] — A curated awesome-list that
  features Hermes Desktop.
- [[concepts/hermes-ecosystem]] — The community context that
  produced Hermes Desktop.
- [[concepts/plugin-architecture]] — The contract that lets
  Hermes Desktop introspect installed plugins.

## Sources

- Item `hermes-ecosystem-188k-stars-90k-skills` (vault) — June 2026
  ecosystem overview that named Hermes Desktop as a community
  product and linked the tentenco Medium article.
- https://medium.com/@tentenco/hermes-agent-desktop-app-everything-you-need-to-know-about-nous-researchs-self-improving-ai-agent-3cb59bd31e5f
  — Medium feature article on Hermes Desktop (2026).
