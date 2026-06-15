---
title: "Hermes Interfaces Comparison (v0.16.0)"
type: synthesis
tags: [interfaces, comparison, desktop, web, tui, cli, v16]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Comparison

v0.16.0 ships four distinct user-facing surfaces for [[entities/hermes-agent]]: the native Desktop app, the Web Dashboard (Admin Panel), the TUI, and the CLI. The table below compares them across installation, feature coverage, use case, and authentication.

| Dimension | [[entities/hermes-desktop-app]] | [[entities/hermes-dashboard]] | TUI | CLI |
|---|---|---|---|---|
| **Install** | Native installer (macOS/Linux/Windows) | Bundled with Hermes | Bundled | `pip install` / Docker |
| **Primary use** | Day-to-day chat, multi-profile sessions | Administration, MCP, channels | Interactive terminal session | Scripting, automation, CI |
| **Auth** | Local profile + remote gateway OAuth | Pluggable OIDC, username/password | Local profile | Local profile or remote gateway |
| **Multi-profile** | Yes (concurrent sessions) | Yes (profile switcher) | Yes | Yes (per-invocation flag) |
| **Model picker** | Status bar ([[concepts/hermes-model-catalog|fuzzy model picker]]) | Web UI picker | Keybind picker | `--model` flag + interactive picker |
| **Drag-and-drop** | Yes | Yes (file upload) | No (terminal) | No |
| **Clipboard image paste** | Yes (with dedupe) | Yes | No | No |
| **Cmd+K command palette** | Yes | No (menu-driven) | No | No (slash commands) |
| **YOLO toggle** | Yes | No | Yes (`--yolo` flag) | Yes (`--yolo` flag) |
| **MCP catalog UI** | Read-only summary | Full enable/disable + credentials | No | No (CLI) |
| **Channels page** | No | Yes (Telegram/Discord/Slack) | No | No |
| **System page (Debug Share)** | No | Yes | No | No |
| **Webhook / hook management** | No | Yes | No | Yes (CLI) |
| **Remote gateway client** | Yes | No (it IS the gateway control surface) | No | Yes (config only) |
| **Multi-language UI** | Yes ([[concepts/hermes-i18n]] Simplified Chinese) | Yes (inherits i18n) | No | No |
| **Cross-platform** | macOS, Linux, Windows | Any browser | macOS, Linux, Windows (terminal) | Any |
| **Best for** | Power users, multi-machine setups | Admins, channel setup, MCP curation | SSH-only environments | CI, automation, scripting |

## Analysis

The four surfaces are complementary, not competing. They form a layered model: the **CLI** is the foundation (scriptable, automatable, CI-friendly). The **TUI** is a richer interactive layer for terminal lovers. The **Web Dashboard** is the admin control plane — designed for occasional, deliberate configuration (MCP toggles, channel setup, auth). The **Desktop App** is the daily-driver experience — multi-profile, multi-machine, the surface where most end-users will spend their time.

v0.16.0's headline strategy is to give every user a "home surface" — Desktop for end-users, Dashboard for admins, TUI/CLI for power users — without forcing anyone to abandon the surface they already know. Cross-surface consistency ([[concepts/hermes-model-catalog|fuzzy model picker]] everywhere, [[concepts/hermes-undo-command]] in all chat surfaces, the same `display.language` setting) is the technical enabler.

The **remote gateway** is the glue: a single Desktop app on a laptop can drive sessions against multiple remote Hermes instances (a homelab box, a hosted VM, a teammate's server) without re-installing locally. This is the architecture that makes "Hermes in the cloud, controlled from a laptop" actually work.

## Recommendations

- **New users**: start with the [[entities/hermes-desktop-app]] and [[concepts/hermes-quick-setup]]. The wizard takes you from install to first message in minutes.
- **Admins / channel setup**: use the [[entities/hermes-dashboard]] for MCP and channel configuration. Don't try to edit `config.yaml` by hand.
- **CI / automation**: use the CLI. It is the canonical scripting surface and exposes every feature the agent supports.
- **Terminal-native users**: use the TUI. Same agent, same loop, no Electron overhead.
- **Multi-machine setups**: install the Desktop app on your laptop, run Hermes on the homelab box or hosted VM, connect via the [[entities/hermes-remote-gateway]].
- **Power users running multiple profiles**: Desktop + remote gateway, with cross-profile `@session` links.

## Pages Compared

- [[entities/hermes-agent]] — the core.
- [[entities/hermes-desktop-app]] — native desktop.
- [[entities/hermes-dashboard]] — web admin.
- [[entities/hermes-remote-gateway]] — remote connectivity.
- [[concepts/hermes-model-catalog|fuzzy model picker]] — cross-surface picker.
- [[concepts/hermes-i18n]] — language support.
- [[concepts/hermes-quick-setup]] — onboarding.
- [[concepts/hermes-agent-loop]] — the loop behind every surface.
- [[summaries/hermes-agent-v0160-surface-release]] — release context.
