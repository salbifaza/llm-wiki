---
title: "Hermes Desktop App"
type: entity
tags: [desktop, electron, native-app, ui, v16, installer]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Overview

The Hermes Desktop App is the native Electron-based GUI client for [[entities/hermes-agent]]. Headline feature of v0.16.0 "The Surface Release". Ships with native installers for macOS, Linux, and Windows. Provides a full chat experience, multi-profile concurrent sessions, drag-and-drop file handling, a Cmd+K command palette, a status-bar [[concepts/hermes-model-catalog|fuzzy model picker]], and a YOLO toggle. Connects to local or remote Hermes instances via [[entities/hermes-remote-gateway]].

## Characteristics

- **Cross-platform native installers**:
  - **macOS**: signed native installer; in-app self-update (rebuild-and-relaunch on update).
  - **Windows**: bootstrap installer; corrupt-cache recovery on launch.
  - **Linux**: Electron sandbox; arm64 support; GPU acceleration fix.
- **One-click install** with live API-key validation during [[concepts/hermes-quick-setup]].
- **In-app self-update** — no separate upgrade process.
- **Boot-failure recovery** — if the app fails to start, it offers to reset state without losing the user's data.
- **Chat UX**:
  - Drag-and-drop file attachments.
  - Clipboard image paste with deduplication.
  - Cmd+K command palette.
  - Status-bar model picker ([[concepts/hermes-model-catalog|fuzzy model picker]]).
  - YOLO toggle (skip confirmation dialogs for trusted operations).
  - Session list with search, archive, and hygiene (close old sessions).
  - Multi-profile concurrent sessions with cross-profile `@session` links.
- **Settings panels**: dedicated Providers / Settings / Accounts panels; persistent.
- **Localization**: full Simplified Chinese translation; see [[concepts/hermes-i18n]].
- **Remote connectivity**: connects to a [[entities/hermes-remote-gateway]] via OAuth or username/password.
- **Node version requirement**: Node >=20.19 or >=22.12 for builds (development only; end users do not need Node).
- **Skill Manager UI**: in-app panel for installing, updating, and pruning skills ([[concepts/hermes-skills-system]]).
- **Built from `apps/desktop/`** in the Hermes monorepo.

## How to Use

1. Download the installer for your platform from the v0.16.0 release page.
2. Install and launch.
3. The [[concepts/hermes-quick-setup]] wizard runs automatically — sign in, pick a model, start chatting.
4. For a remote Hermes instance: open Settings > Connections, add a remote gateway host, authenticate.
5. Switch profiles: click the profile selector in the top bar; multiple profiles run concurrently.
6. Switch language: Settings > Appearance > Language (`display.language`).

## Related Entities

- [[entities/hermes-agent]] — the agent that the desktop app hosts.
- [[entities/hermes-remote-gateway]] — for connecting to remote instances.
- [[entities/hermes-dashboard]] — for browser-based admin.
- [[concepts/hermes-model-catalog|fuzzy model picker]] — wired into the status bar.
- [[concepts/hermes-quick-setup]] — default first-run flow.
- [[concepts/hermes-i18n]] — language support.
- [[summaries/hermes-agent-v0160-surface-release]] — release context.
