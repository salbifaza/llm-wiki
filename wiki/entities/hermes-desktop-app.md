---
title: "Hermes Desktop App"
type: entity
tags: [desktop, electron, native-app, ui, v16, installer, japanese, pricing, scheduler, sub-agents]
created: 2026-06-14
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
  - "https://note.com/unique_shrew8980/n/nd6bcdf001c6a"
confidence: high
---

## Overview

The Hermes Desktop App is the native Electron-based GUI client for [[entities/hermes-agent]]. Headline feature of v0.16.0 "The Surface Release". Ships with native installers for macOS, Linux, and Windows. Provides a full chat experience, multi-profile concurrent sessions, drag-and-drop file handling, a Cmd+K command palette, a status-bar [[concepts/hermes-model-catalog|fuzzy model picker]], and a YOLO toggle. Connects to local or remote Hermes instances via [[entities/hermes-remote-gateway]].

The desktop app's value proposition for non-technical users is captured by a Japanese beginner's guide (bonheur, note.com, June 2026, see [[summaries/note-bonheur-hermes-desktop-japanese-guide]]): "インストールからセットアップまで、コマンドを一行も打たずに済む" (you can go from install to setup without typing a single command). The desktop app is a thin Electron+React GUI shell around the same Python agent engine that powers the CLI — memory and skills built up on the command line are inherited by the desktop app and vice versa.

## Characteristics

- **Cross-platform native installers**:
  - **macOS**: signed native installer (`.dmg`); in-app self-update (rebuild-and-relaunch on update); requires macOS 12 Monterey or later.
  - **Windows**: bootstrap installer (`.exe`); corrupt-cache recovery on launch; supports Windows 10 and 11.
  - **Linux**: Electron sandbox; arm64 support; GPU acceleration fix. (Community note: the Linux install path still requires a terminal as of the v0.15.x → v0.16.0 transition; macOS and Windows are the click-to-install surfaces.)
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
- **Localization**: full Simplified Chinese translation; see [[concepts/hermes-i18n]]. Japanese is a candidate for community translation but is not yet shipped (see the beginner's-guide summary for an end-to-end Japanese workflow reference).
- **Remote connectivity**: connects to a [[entities/hermes-remote-gateway]] via OAuth or username/password.
- **Node version requirement**: Node >=20.19 or >=22.12 for builds (development only; end users do not need Node).
- **Skill Manager UI**: in-app panel for installing, updating, and pruning skills ([[concepts/hermes-skills-system]]). Supports [[concepts/hermes-skills-system|Skill Bundles]] (v0.15+) for packaging related skills together (e.g. bookkeeping pack, sales-report automation pack) with progressive disclosure for token efficiency.
- **Built from `apps/desktop/`** in the Hermes monorepo.
- **Persistent memory**: the desktop app stores conversation history, working-style preferences, and user-stated conventions in local Markdown files plus a SQLite database on the user's own PC — not in a cloud. This is the storage model [[concepts/hermes-skills-system]] and the desktop app share with the CLI.
- **22 messaging-platform integrations**: the desktop app can be controlled from external chat clients via the [[entities/hermes-remote-gateway]]'s `hermes gateway` one-time setup. Named platforms include **LINE** (headline Japan-market integration), Slack, Microsoft Teams, Telegram, Discord, WhatsApp, Signal, and email.
- **Natural-language scheduler**: users describe a schedule in plain language and the desktop app handles the cron wiring. Example commands (Japanese): "毎週月曜の朝7時に今週のニュースをまとめてメールして" (every Monday at 7am, summarize this week's news and email it), "毎朝始業前に今日のスケジュールと優先タスクをLINEに通知して" (every morning before work, send today's schedule and priority tasks to LINE). The scheduler works in any language — the natural-language parser is not locale-specific.
- **Sub-agent delegation**: a single user request can be split into multiple sub-agents that run in parallel and merge results, e.g. "競合5社の今月の動向を調べて比較レポートにまとめて" (research 5 competitors' activity this month and produce a comparison report) spawns 5 sub-agents, each researching one competitor, and merges into a single report. See [[concepts/hermes-agent-loop]].

## How to Use

1. Download the installer for your platform from the v0.16.0 release page (`hermes-agent.nousresearch.com`).
2. Install and launch (double-click on macOS / Windows; terminal install on Linux).
3. The [[concepts/hermes-quick-setup]] wizard runs automatically — sign in, pick a model, start chatting. The wizard's recommended path is:
   1. Pick a **free model** first.
   2. Choose the **local** runtime.
   3. Leave agent detail settings at their defaults.
   4. Skip messaging-platform and tools setup; both are deferrable and can be added later.
4. For a remote Hermes instance: open Settings > Connections, add a remote gateway host, authenticate.
5. Switch profiles: click the profile selector in the top bar; multiple profiles run concurrently.
6. Switch language: Settings > Appearance > Language (`display.language`).

### Cost (per the June 2026 Japanese beginner's guide)

The desktop app itself is **free and open-source** (MIT license). Total cost-of-ownership in JPY terms:

| Component | Typical cost |
|-----------|-------------|
| Hermes Desktop + agent core | $0 (MIT) |
| Free model (Hermes 3 405B free tier, Ollama local) | $0 + electricity |
| Paid model (Claude, GPT-4o, etc.) | provider list price |
| Home-PC hosting | <¥500/month electricity |
| VPS hosting | ¥1,000–3,000/month |
| Railway / Render hosting | $5–10/month |
| **Nous Portal subscription** (optional) | 4-tier: Free / Plus / Super / Ultra — credit and model-access scope scale up per tier |

Indicative monthly totals: <¥1,000 for free-model use; ¥3,000–8,000 for individual heavy use; ¥5,000–15,000 for a 5–10 person team. These figures are community estimates and are sensitive to exchange rates and provider pricing.

## Related Entities

- [[entities/hermes-agent]] — the agent that the desktop app hosts.
- [[entities/hermes-remote-gateway]] — for connecting to remote instances and for the 22 messaging-platform integrations.
- [[entities/hermes-dashboard]] — for browser-based admin.
- [[concepts/hermes-model-catalog|fuzzy model picker]] — wired into the status bar.
- [[concepts/hermes-quick-setup]] — default first-run flow.
- [[concepts/hermes-i18n]] — language support.
- [[concepts/hermes-skills-system]] — Skill Bundles packaging and SKILL.md portability.
- [[concepts/hermes-agent-loop]] — powers sub-agent delegation.
- [[summaries/hermes-agent-v0160-surface-release]] — release context.
- [[summaries/note-bonheur-hermes-desktop-japanese-guide]] — first Japanese-language beginner's guide (Japanese target-user framing, JPY pricing, scheduler examples, LINE integration).
