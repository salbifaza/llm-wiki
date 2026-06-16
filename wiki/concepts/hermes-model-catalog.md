---
title: "Hermes Model Catalog"
type: concept
tags: [model-catalog, providers, v16, catalog-refresh, japanese, community, post-v0160]
created: 2026-06-14
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
  - "https://note.com/unique_shrew8980/n/nd6bcdf001c6a"
  - "https://github.com/NousResearch/hermes-agent/commit/bff78a3"
confidence: high
---

## Definition

The Model Catalog is the system [[entities/hermes-agent]] uses to discover, refresh, and serve model metadata across all configured providers. v0.16.0 increased the refresh cadence from daily to hourly, added support for multi-endpoint providers (grouped under a single row in the picker), and introduced persistence of mid-session model switches to the session database. Several new models were added in v0.16.0, including `deepseek-v4-flash`, `MiniMax-M3` (1M context), `qwen3.7-plus`, and `gemini-3.5-flash`.

A Japanese beginner's guide (bonheur, note.com, June 2026, see [[summaries/note-bonheur-hermes-desktop-japanese-guide]]) reports that **300+ AI models** are reachable through Nous Portal, with **GPT-4o** (OpenAI), **Claude** (Anthropic), and **Gemini** (Google) named as the headline third-party options, plus Ollama / vLLM for local inference. This is consistent with the catalog-based model selection model: Nous Portal aggregates upstream provider catalogs and surfaces them through the picker.

## How It Works

- **Discovery**: at startup, Hermes reads the configured provider list and pulls each provider's model list. Provider plugins report model metadata (id, context window, capabilities, pricing tier if known).
- **Refresh cadence**: v0.16.0 increased the catalog refresh TTL from 24 hours to 1 hour. New models appear in the [[concepts/hermes-model-catalog|fuzzy model picker]] within an hour of being added upstream.
- **Multi-endpoint grouping**: providers that expose several model endpoints (e.g. OpenRouter listing many models) collapse into a single picker row, with sub-rows per endpoint. Provider descriptions are surfaced.
- **Persistence**: when a user changes the model mid-session, the new model id is written to the session database. On session resume (after interrupt), the same model is restored.
- **Nous Tool Gateway**: the catalog always surfaces Nous-hosted Tool Gateway backends when an account is connected, so users can reach Nous models without configuring a separate provider.
- **Nous Portal aggregation**: per the Japanese beginner's guide, Nous Portal acts as a unified credentialing + catalog layer that exposes hundreds of models (the article claims 300+) through a single sign-in. The catalog treats the Portal like any other provider plugin: its models are added to the picker with their provider metadata, and switching between them in a session is just a normal mid-session model change.
- **New models in v0.16.0**:
  - `deepseek-v4-flash` — fast DeepSeek model.
  - `MiniMax-M3` — 1M context window.
  - `qwen3.7-plus` — Qwen 3.7 series.
  - `gemini-3.5-flash` — Google Gemini 3.5 Flash.
- **Post-v0.16.0 additions** (landed after the v2026.6.5 tag):
  - `glm-5.2` — [[entities/zhipu-ai]] / Z.AI model, **verified 1,048,576 token (1M) context window** via needle-in-a-haystack retrieval at 789K prompt tokens on `api.z.ai/api/coding/paas/v4` (zero errors, 2026-06-13). Added in commit bff78a3 (0.16.0-post). Older GLM variants (GLM-5, GLM-5.1, GLM-5v-turbo) remain at the generic 202,752-token fallback. See [[summaries/glm-5-2-model-support-with-verified-1m-context-window]].

## Key Parameters

- Catalog TTL: 1 hour (changed from 24h in v0.16.0).
- Provider config: list of provider plugins + API keys.
- Session model field: stored in the session database per session.
- Nous Tool Gateway: a special provider keyed by the user's Nous account.
- Nous Portal: a meta-provider that aggregates many upstream model endpoints. Count of reachable models is reported as 300+ by community sources; the canonical count is maintained upstream by Nous Research.
- **Context window resolution**: uses **longest-key-first substring matching** on model id strings. Specific variants (e.g. `glm-5.2` with its 1M context) are matched before generic fallbacks (e.g. `glm` at 202K). This ensures post-release model additions with distinct context windows do not override older variants. Implemented in `agent/model_metadata.py`; pinned by the `test_glm_52_context_1m` unit test.

## When To Use

- Adding a new model: configure the provider; the catalog picks it up on the next refresh (or restart).
- Verifying that a newly released model is available: check the picker; the model appears within the TTL.
- Reaching Nous models: sign in with a Nous account; the catalog automatically exposes Nous Tool Gateway models.
- Reaching third-party models without configuring each provider individually: sign in to Nous Portal once; the catalog exposes all Portal-aggregated models in the picker.
- Local-only operation: configure an Ollama or vLLM provider; the catalog picks up the locally-served models. Local models have first-class support (provider description, model id, context window all surfaced).
- Long-context tasks (codebase-scale or multi-document RAG): pick a model with a verified 1M context window — `MiniMax-M3` (community-reported) or `glm-5.2` (empirically verified via needle-in-a-haystack at 789K tokens).

## Risks & Pitfalls

- Catalog lag: new models can take up to an hour to appear.
- Provider outage: if a provider is down, its models remain in the catalog (but the picker will surface a connection error on use). Run `hermes models refresh` to force a refresh.
- Multi-endpoint confusion: a grouped row may hide the per-endpoint model id; users must expand the row to see the exact id.
- Persistence scope: the mid-session model switch is per-session; a new session reverts to the profile default model.
- **Nous Portal count is community-reported**: the "300+ models" figure comes from a third-party Japanese beginner's guide and should be cross-checked against the official Nous Portal page. The exact count moves as new models are added.
- **Model output language is independent of picker language**: picking a model that does not natively speak the user's language produces responses in the model's training language. Users who want Japanese model output should pick a model with Japanese training coverage (e.g. recent Claude / GPT / Gemini), not just any Portal-aggregated model.
- **Context-window reporting depends on provider metadata**: the catalog reports the context length the provider says the model supports, which is sometimes conservative. The `glm-5.2` 1M claim was verified empirically (needle-in-a-haystack at 789K tokens with zero errors); other models' context lengths are accepted from the provider without independent verification.

## Related Concepts

- [[concepts/hermes-model-catalog|fuzzy model picker]] — primary UI into the catalog.
- [[entities/hermes-agent]] — the catalog is part of the core.
- [[concepts/hermes-quick-setup]] — first-run setup uses the catalog.
- [[summaries/hermes-agent-v0160-surface-release]] — release context for catalog changes.
- [[summaries/note-bonheur-hermes-desktop-japanese-guide]] — Japanese beginner's source for the 300+ Portal-models claim and the local-Ollama / vLLM model lineup.
- [[summaries/glm-5-2-model-support-with-verified-1m-context-window]] — source summary for the GLM-5.2 post-release addition and its verified 1M context window.
- [[entities/zhipu-ai]] — the provider behind the GLM model family surfaced through the `zai` provider plugin.

## Sources

- Hermes Agent v0.16.0 release notes — https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5 (new models, hourly catalog refresh, multi-endpoint provider grouping, mid-session model persistence).
- Item vault file: `vault/items/hermes-agent-v0160-surface-release.md`.
- Japanese beginner's guide: https://note.com/unique_shrew8980/n/nd6bcdf001c6a (bonheur, 2026-06) — community report of 300+ Portal-aggregated models and the local-runtime options (Ollama, vLLM).
- Commit bff78a3 — https://github.com/NousResearch/hermes-agent/commit/bff78a3 (GLM-5.2 model support with verified 1M context window, post-v0.16.0).
