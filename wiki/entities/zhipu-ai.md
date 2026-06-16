---
title: "Zhipu AI (智谱AI)"
type: entity
tags: [zhipu-ai, zai, glm, model-provider, china, ai-company]
created: 2026-06-15
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/commit/bff78a3"
confidence: medium
---

# Zhipu AI (智谱AI)

## Overview

**Zhipu AI** (Chinese: **智谱AI**; full corporate name: **Beijing Zhipu Huazhang Technology Co., Ltd.**, 北京智谱华章科技有限公司) is a Chinese artificial-intelligence company headquartered in **Beijing, China**, founded in 2019 as a spinoff from the Tsinghua University Knowledge Engineering Group (KEG). It is best known for its **GLM (General Language Model)** family of large language models, which has gone through multiple major generations — GLM-130B, ChatGLM, ChatGLM-2, GLM-4, GLM-4.5, and most recently GLM-5.x.

In [[entities/hermes-agent]], Zhipu AI's models are accessed through the **`zai` provider plugin** (`plugins/model-providers/zai/`), which fronts the **Z.AI** API service. Z.AI is Zhipu AI's commercial inference platform, available through two endpoints:

- **Global coding endpoint**: `api.z.ai/api/coding/paas/v4`
- **China coding endpoint**: `open.bigmodel.cn`

Hermes's curated Z.AI model list (in `hermes_cli/models.py`) covers GLM-5.2, GLM-5.1, GLM-5, GLM-5v-turbo, GLM-4.7, GLM-4.5, and GLM-4.5-flash. Probe models (the first model tried when validating the provider) are GLM-5.2 first, then GLM-5.1, GLM-5v-turbo, GLM-4.7.

> **Confidence rationale**: this entity page is the first wiki coverage of Zhipu AI as a distinct entity. It is built from a single source (commit bff78a3) plus inference from the `zai` provider plugin layout. Confidence is set to **medium** until additional sources (Z.AI docs, Zhipu's own model cards, Chinese-language community reports) corroborate the company-level facts.

## Characteristics

- **Company**: Zhipu AI (智谱AI) — Beijing Zhipu Huazhang Technology Co., Ltd.
- **Headquarters**: Beijing, China.
- **Founded**: 2019 (Tsinghua KEG spinoff).
- **Model family**: GLM (General Language Model). Current generations in Hermes:
  - **GLM-5.2** — **1,048,576 token context window** (empirically verified via needle-in-a-haystack at 789K tokens; see [[summaries/glm-5-2-model-support-with-verified-1m-context-window]]). Latest flagship.
  - **GLM-5.1** — ~202,752 token context window.
  - **GLM-5** — ~202,752 token context window.
  - **GLM-5v-turbo** — vision variant; ~202,752 token context window.
  - **GLM-4.7, GLM-4.5, GLM-4.5-flash** — older generations; smaller context windows.
- **In Hermes Agent**: supported via the `zai` provider plugin (`plugins/model-providers/zai/__init__.py`).
- **Dual-endpoint model**: global coding endpoint at `api.z.ai/api/coding/paas/v4` and China coding endpoint at `open.bigmodel.cn`. Both endpoints use the same probe-model order: `glm-5.2`, `glm-5.1`, `glm-5v-turbo`, `glm-4.7`.
- **Longest-key-first context resolution**: GLM-5.2's 1M context is matched before the generic `glm` 202K fallback, so post-release model additions with distinct context windows do not override older variants. See the [[concepts/hermes-model-catalog|hermes-model-catalog]] concept page for the resolution pattern.
- **Plugin fallback models** (`zai/__init__.py`): `glm-5.2`, `glm-5`, `glm-4-9b`.
- **API key**: set `ZAI_API_KEY` (or equivalent) in the Hermes environment. The provider's auth code lives in `hermes_cli/auth.py`.

## How to Use

The setup flow for Zhipu AI / Z.AI is a standard Hermes provider configuration:

1. **Get an API key** from Z.AI (`api.z.ai`) or, for the China endpoint, from `open.bigmodel.cn`.
2. **Configure the provider**:
   - Set `ZAI_API_KEY` in the environment, **or**
   - Run `hermes setup` and choose `zai` from the provider list. The setup wizard will prompt for the API key and validate it.
3. **Pick a model**: GLM-5.2 is the recommended first choice (1M context window, verified). Older GLM models remain available for users with stricter cost or latency requirements.
4. **For long-context tasks**: GLM-5.2 is now a strong second option alongside [[concepts/hermes-model-catalog|MiniMax-M3]] (also 1M context, but community-reported rather than empirically verified). Codebase-scale and multi-document RAG workflows benefit from a 1M context budget.
5. **Switch mid-session**: in the [[concepts/hermes-model-catalog|fuzzy model picker]] (Desktop app status bar, WebUI, TUI, or CLI), type `glm-5.2` to switch. The longest-key-first substring match ensures the 1M context length is used.

The `hermes setup` flow places Z.AI in the curated provider list with `glm-5.2` as the first model — meaning a fresh user selecting Z.AI lands on the most capable model by default.

## Related Entities

- [[entities/hermes-agent]] — the agent runtime that ships the `zai` provider plugin and consumes Zhipu AI's GLM models.
- [[summaries/glm-5-2-model-support-with-verified-1m-context-window]] — the source summary that introduced GLM-5.2's verified 1M context window (post-v0.16.0 commit bff78a3).
- [[entities/hermes-desktop-app]] — the desktop app's status-bar fuzzy picker is the most common surface where Zhipu AI / Z.AI models are selected.
- [[concepts/hermes-model-catalog]] — the catalog where Zhipu AI / Z.AI models appear under the `zai` provider row.
