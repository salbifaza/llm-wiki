---
title: "Performance — Shared Raw Config Cache in skill_utils.py"
type: summary
tags: [summary, release, performance, skills, caching, startup, config, v16-1, changelog]
created: 2026-06-15
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/commit/4e6d05c"
confidence: high
---

# Performance — Shared Raw Config Cache in skill_utils.py

## Key Points

- **What shipped.** Commit `4e6d05c` (Hermes Agent v0.16.0-post) introduces a **shared, module-level cache** for raw `config.yaml` parsing in `agent/skill_utils.py`. Three previously independent config-loading sites in that module are refactored to use a single `_load_raw_config()` helper.
- **The problem it solves.** `skill_utils.py` is the lightweight metadata module imported at process startup by both `prompt_builder` and `skills_tool`. Each of the three call sites used to open `config.yaml`, read its bytes, and run the YAML parser independently on every invocation. With ~120 skills each triggering a category lookup during banner construction, the redundant parsing dominated `hermes` cold-start time — the change's author called this out as **"10+ seconds of pure waste"** in a comment in the file.
- **What the refactor does.** All three sites now go through `_load_raw_config()`, which returns a cached `(config_path_str, mtime_ns) -> parsed_dict` mapping. The mtime-ns key means an editor's `config.yaml` change is picked up automatically on the next call (cache invalidation is implicit in the key, not explicit). The cache returns copies so callers cannot mutate the shared entry.
- **Architectural constraint respected.** The change is intentionally local to `skill_utils.py` and does **not** import from `hermes_cli.config` or the tool registry. The module's docstring is explicit that it must stay lightweight — safe to import at module level without triggering tool registration or provider resolution. The new helper preserves that property.
- **Affected call sites.** `get_disabled_skill_names()` and `get_external_skills_dirs()` are the two visible consumers that re-read `config.yaml` on every call; both now go through the helper. A third internal site (per the commit message) is the YAML-frontmatter loading for skill definitions themselves, which is a different code path but was likewise touched.
- **Why it matters operationally.** The [[concepts/hermes-quick-setup]] first-run flow and the [[concepts/hermes-agent-loop]] startup path both hit `skill_utils.py` before any user input. A 10-second-per-cold-start overhead is the difference between "feels instant" and "feels broken" for first-time Portal users. Power users with many skills (the 90K-skill Hub) are the biggest beneficiaries.
- **Scope is small but high-value.** The change is a single file, three functions, and one new module-level dict. There is no behavior change visible to the user, no API change, no new CLI flag, no schema change. The value is purely in startup latency.

## Relevant Concepts

- [[concepts/skill-config-caching]] — the in-process cache pattern this commit implements
- [[concepts/hermes-skills-system]] — the broader skills framework whose startup cost this optimization reduces
- [[concepts/hermes-quick-setup]] — first-run onboarding path; benefits from faster cold start
- [[concepts/hermes-agent-loop]] — the runtime path that imports `skill_utils.py` at module load
- [[entities/hermes-agent]] — the parent project

## Source Metadata

- **Type:** release (single-commit change, no release notes beyond the commit message)
- **Author / publisher:** Nous Research (commit author preserved in the Git history)
- **Date:** 2026-06-15 (commit landed in the v0.16.0-post window after the v2026.6.5 release tag)
- **Primary URL:** https://github.com/NousResearch/hermes-agent/commit/4e6d05c
- **Item file:** `vault/items/performance-shared-raw-config-cache-in-skill-utils.md` (vault score 78/100; novelty 15 · source_confidence 20 · scope 16 · version_relevance 18 · clarity_gain 9)
