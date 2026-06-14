---
title: "Hermes Quick Setup"
type: concept
tags: [setup, quick-start, onboarding, v16, portal, hermes-cli]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Definition

The first-run setup experience introduced in v0.16.0 that gives new users a guided path from installation to first message. Two clear onboarding paths are offered: **Quick Setup** (minimal defaults, sign in with Nous Portal, pick a model, start chatting) and **Full Setup** (a detailed wizard for power users who want to configure profiles, integrations, and skills up front). The Quick Setup is exposed via the `hermes portal` command (alias of the longer wizard). The design goal: a brand-new user should not need to read documentation to send their first message.

## How It Works

- **Trigger**: invoked as `hermes portal` from the CLI, or as the welcome flow in [[entities/hermes-desktop-app]].
- **Path selection**: the user is asked to pick Quick Setup or Full Setup.
  - **Quick Setup**:
    - Prompts for a Nous Portal sign-in (OAuth-style).
    - Asks the user to pick a model from the [[concepts/hermes-model-catalog]].
    - Selects a sensible default profile.
    - Lands the user in the chat.
  - **Full Setup**:
    - Walks through profile creation, provider/API key configuration, skill installation, MCP setup, and channel setup.
    - Allows the user to skip steps and return later.
- **Cancellable install**: the user can abort the wizard at any point; partial configuration is preserved.
- **Live API-key validation**: when an API key is entered (Quick or Full), Hermes validates it against the provider before proceeding. Invalid keys surface an error inline.
- **Multi-profile**: Quick Setup creates a default profile; the user can add more profiles from the desktop or CLI.

## Key Parameters

- `hermes portal` command: entry point.
- Nous Portal: OAuth-based sign-in used by Quick Setup.
- Profile name: auto-generated or user-chosen; can be renamed.
- Default model: chosen during setup; can be changed later via [[concepts/hermes-model-catalog|fuzzy model picker]].

## When To Use

- First-time installation of [[entities/hermes-agent]].
- Onboarding a new user (or yourself on a new machine).
- Setting up a minimal Hermes instance for a single user / single model.
- Power users should skip Quick Setup and go straight to Full Setup, or use `hermes config` directly.

## Risks & Pitfalls

- Quick Setup assumes Nous Portal: users without a Nous Portal account must use Full Setup or sign up first.
- Live API-key validation requires network access: an offline first run cannot validate keys; Hermes surfaces a warning and proceeds.
- Cancelling mid-wizard: partial state may exist; run `hermes setup` to resume.
- Default model choice: the user may pick a model that is later unavailable; the picker surfaces a warning at use time.

## Related Concepts

- [[entities/hermes-agent]] — Quick Setup is the on-ramp to the agent.
- [[entities/hermes-desktop-app]] — Quick Setup is the default flow in the desktop app.
- [[concepts/hermes-model-catalog|fuzzy model picker]] — used inside Quick Setup for model selection.
- [[concepts/hermes-model-catalog]] — the model catalog feeds Quick Setup.
- [[summaries/hermes-agent-v0160-surface-release]] — release context.

## Sources

- Hermes Agent v0.16.0 release notes — https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5 (Quick Setup, Nous Portal, `hermes portal` alias, full setup wizard, live API-key validation, cancellable install).
- Item vault file: `vault/items/hermes-agent-v0160-surface-release.md`.
