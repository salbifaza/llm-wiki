---
title: "Hermes Model Catalog"
type: concept
tags: [model-catalog, providers, v16, catalog-refresh]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Definition

The Model Catalog is the system [[entities/hermes-agent]] uses to discover, refresh, and serve model metadata across all configured providers. v0.16.0 increased the refresh cadence from daily to hourly, added support for multi-endpoint providers (grouped under a single row in the picker), and introduced persistence of mid-session model switches to the session database. Several new models were added in v0.16.0, including `deepseek-v4-flash`, `MiniMax-M3` (1M context), `qwen3.7-plus`, and `gemini-3.5-flash`.

## How It Works

- **Discovery**: at startup, Hermes reads the configured provider list and pulls each provider's model list. Provider plugins report model metadata (id, context window, capabilities, pricing tier if known).
- **Refresh cadence**: v0.16.0 increased the catalog refresh TTL from 24 hours to 1 hour. New models appear in the [[concepts/hermes-model-catalog|fuzzy model picker]] within an hour of being added upstream.
- **Multi-endpoint grouping**: providers that expose several model endpoints (e.g. OpenRouter listing many models) collapse into a single picker row, with sub-rows per endpoint. Provider descriptions are surfaced.
- **Persistence**: when a user changes the model mid-session, the new model id is written to the session database. On session resume (after interrupt), the same model is restored.
- **Nous Tool Gateway**: the catalog always surfaces Nous-hosted Tool Gateway backends when an account is connected, so users can reach Nous models without configuring a separate provider.
- **New models in v0.16.0**:
  - `deepseek-v4-flash` — fast DeepSeek model.
  - `MiniMax-M3` — 1M context window.
  - `qwen3.7-plus` — Qwen 3.7 series.
  - `gemini-3.5-flash` — Google Gemini 3.5 Flash.

## Key Parameters

- Catalog TTL: 1 hour (changed from 24h in v0.16.0).
- Provider config: list of provider plugins + API keys.
- Session model field: stored in the session database per session.
- Nous Tool Gateway: a special provider keyed by the user's Nous account.

## When To Use

- Adding a new model: configure the provider; the catalog picks it up on the next refresh (or restart).
- Verifying that a newly released model is available: check the picker; the model appears within the TTL.
- Reaching Nous models: sign in with a Nous account; the catalog automatically exposes Nous Tool Gateway models.

## Risks & Pitfalls

- Catalog lag: new models can take up to an hour to appear.
- Provider outage: if a provider is down, its models remain in the catalog (but the picker will surface a connection error on use). Run `hermes models refresh` to force a refresh.
- Multi-endpoint confusion: a grouped row may hide the per-endpoint model id; users must expand the row to see the exact id.
- Persistence scope: the mid-session model switch is per-session; a new session reverts to the profile default model.

## Related Concepts

- [[concepts/hermes-model-catalog|fuzzy model picker]] — primary UI into the catalog.
- [[entities/hermes-agent]] — the catalog is part of the core.
- [[concepts/hermes-quick-setup]] — first-run setup uses the catalog.
- [[summaries/hermes-agent-v0160-surface-release]] — release context for catalog changes.

## Sources

- Hermes Agent v0.16.0 release notes — https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5 (new models, hourly catalog refresh, multi-endpoint provider grouping, mid-session model persistence).
- Item vault file: `vault/items/hermes-agent-v0160-surface-release.md`.
