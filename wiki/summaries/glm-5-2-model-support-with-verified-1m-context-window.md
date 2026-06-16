---
title: "GLM-5.2 Model Support with Verified 1M Context Window"
type: summary
tags: [zai, zhipu-ai, glm-5.2, context-window, model-metadata, v0160-post, release]
created: 2026-06-15
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/commit/bff78a3"
confidence: high
---

# GLM-5.2 Model Support with Verified 1M Context Window

## Key Points

- **Model added**: GLM-5.2 from [[entities/zhipu-ai]] (Z.AI / Zhipu AI / 智谱AI) is now supported in [[entities/hermes-agent]] with a **1,048,576 token (1M)** context window.
- **Empirical verification**: the 1M context window was verified on 2026-06-13 with a **needle-in-a-haystack retrieval at 789,000 prompt tokens** on the `api.z.ai/api/coding/paas/v4` endpoint — **zero errors** observed.
- **Context-window resolution uses longest-key-first substring matching**: the model_metadata.py fallback iterates model-id patterns from longest to shortest, so the specific `glm-5.2` pattern (1,048,576 tokens) is matched before the generic `glm` fallback (202,752 tokens). Older GLM variants (GLM-5, GLM-5.1, GLM-5v-turbo) are unaffected and continue to resolve to 202K.
- **Vendor-prefixed forms resolve correctly**: `glm-5.2`, `zai/glm-5.2`, and `zhipu/glm-5.2` all return the 1,048,576-token context length. The unit test `test_glm_52_context_1m` in `tests/agent/test_model_metadata.py` pins this behaviour and verifies that older variants still return 202,752.
- **Files changed in commit bff78a3**:
  - `agent/model_metadata.py` — context length entry for `glm-5.2`
  - `hermes_cli/auth.py` — Z.AI provider wiring updates
  - `hermes_cli/models.py` — curated Z.AI model list, `glm-5.2` first
  - `hermes_cli/setup.py` — `zai` provider option in `hermes setup`
  - `plugins/model-providers/zai/__init__.py` — provider plugin (probe models, fallback models)
  - `tests/agent/test_model_metadata.py` — `test_glm_52_context_1m` unit test
- **Z.AI model lineup now in Hermes** (curated): `glm-5.2`, `glm-5.1`, `glm-5`, `glm-5v-turbo`, `glm-4.7`, `glm-4.5`, `glm-4.5-flash`. GLM-5.2 is the first probe model for both the Global coding endpoint (`api.z.ai/api/coding/paas/v4`) and the China coding endpoint (`open.bigmodel.cn`).
- **Post-release classification**: this addition is tagged **0.16.0-post** — it landed in the repo **after** the v2026.6.5 (v0.16.0 "Surface Release") tag. The v0.16.0 release notes therefore do not list GLM-5.2; the [[concepts/hermes-model-catalog]] page has been updated separately to record this post-release addition.
- **Why this matters**: GLM-5.2 gives Hermes users a **second model** with a verified 1M context window alongside [[concepts/hermes-model-catalog|MiniMax-M3]] (which is also 1M but community-reported rather than empirically verified). For long-document tasks — codebases, transcripts, multi-document RAG — the choice of model now includes a Chinese-developed option with empirical evidence of working at scale.

## Relevant Concepts

- [[concepts/hermes-model-catalog]] — the [[concepts/hermes-model-catalog|fuzzy model picker]] is the entry point; GLM-5.2 appears under the `zai` provider with its 1M context length surfaced.
- [[concepts/hermes-quick-setup]] — `hermes setup` lists `zai` as a provider option; `glm-5.2` is the first model in the Z.AI curated list.
- [[concepts/hermes-agent-loop]] — model selection in mid-session now resolves through the longest-key-first substring pattern, so picking `glm-5.2` mid-session uses the full 1M context budget.

## Relevant Entities

- [[entities/zhipu-ai]] — the Chinese AI company behind the GLM model family; this is the first wiki coverage of Zhipu AI as an entity.
- [[entities/hermes-agent]] — the agent itself, which gains GLM-5.2 as a supported model.
- [[entities/hermes-desktop-app]] — the desktop app's status-bar fuzzy picker surfaces GLM-5.2 in the Z.AI provider group.

## Source Metadata

- **Type**: Commit (release; post-v0.16.0).
- **Authors**: am423, teknium1.
- **Verified date**: 2026-06-13 (needle-in-a-haystack).
- **Ingested date**: 2026-06-15.
- **Repository**: NousResearch/hermes-agent.
- **Commit**: [bff78a3](https://github.com/NousResearch/hermes-agent/commit/bff78a3) — `feat(zai): add GLM-5.2 with verified 1M context window`.
- **Version context**: Post-v0.16.0 (0.16.0-post). The v0.16.0 "Surface Release" tag (v2026.6.5, 2026-06-05) does not include GLM-5.2; this commit is the post-release addition.
