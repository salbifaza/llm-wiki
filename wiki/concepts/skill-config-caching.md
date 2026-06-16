---
title: "Skill Config Caching in Hermes Agent"
type: concept
tags: [caching, performance, skills, config, startup, internal-architecture, v16-1]
created: 2026-06-15
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/commit/4e6d05c"
confidence: high
---

# Skill Config Caching in Hermes Agent

## Definition

**Skill config caching** is the in-process memoization pattern used by `agent/skill_utils.py` to avoid re-reading and re-parsing `config.yaml` on every function call. After commit `4e6d05c` (v0.16.0-post), three previously independent call sites in the module are refactored to share a single `_load_raw_config()` helper, which keys a module-level dict on `(config_path_str, mtime_ns)` and returns the parsed YAML tree. The cache is implicit — an editor's change to `config.yaml` is picked up on the next call because the mtime-ns key changes — and the cached lists are returned as copies so callers cannot mutate the shared entries. The pattern's purpose is purely startup-latency reduction: with ~120 skills each triggering a category lookup during banner construction, the redundant YAML parsing was the dominant cost of `hermes` cold start (the source-file comment describes it as "10+ seconds of pure waste").

## How It Works

The cache is a single module-level dict in `skill_utils.py`:

```python
# (config_path_str, mtime_ns) -> resolved external dirs list.
_EXTERNAL_DIRS_CACHE: Dict[Tuple[str, int], List[Path]] = {}
```

For the `get_external_skills_dirs()` site, the flow is:

1. **Stat the config file.** A `config_path.stat()` call costs roughly 2 microseconds. This is the fast path; the cache key is built from the absolute path string and the file's mtime in nanoseconds.
2. **Look up the cache.** If a `List[Path]` is already stored under that key, return a **copy** of it. Returning a copy is deliberate — the function comment notes that callers could otherwise mutate the cached list and corrupt later lookups.
3. **Read + parse the file.** On a miss, read `config.yaml` (UTF-8), parse with the lazy `yaml_load()` helper (which prefers `CSafeLoader` when PyYAML's C extension is available), and walk the resulting dict to build the validated list of external skill directories.
4. **Store and return.** Save the new list (a copy) under the cache key, then return another copy to the caller. The double-copy is the same defensive pattern as the single-copy-on-return above.

For `get_disabled_skill_names()` and the third (frontmatter) site, the helper is the same `_load_raw_config()` but the **return value** is the parsed dict itself, not a derived list — each site does its own post-processing. The cache layer is shared; the per-site interpretation stays local.

The mtime-ns key is the load-bearing trick. Naïve caches (keyed on the path string alone) go stale silently when the user edits `config.yaml` mid-run. Naïve invalidation (a `config.yaml` watcher) adds I/O and complexity. Keying on `(path, mtime_ns)` gives the best of both: cache hits are still free (~2us stat), and any editor save flips the key and forces a re-parse on the next call.

## Key Parameters

- **Cache scope**: module-level (process-wide). Not persisted across runs. A `hermes` restart re-populates from scratch.
- **Cache key**: `(absolute_path_str, mtime_ns)`. The mtime component is the invalidation signal.
- **Cache value**: the **parsed** YAML tree (or, for the external-dirs site, the post-processed `List[Path]`). Bytes are not cached — re-reading from disk on a miss is the expected cost.
- **Return-by-copy contract**: every cached value is copied on the way out. Callers cannot mutate shared state, which means the cache can be a plain dict with no synchronization (single-threaded process).
- **`_external_dirs_cache_clear()`**: a test hook that drops the cache. Used by the test suite to assert fresh-parse behavior without restarting Python.
- **Architectural guard**: the module's docstring states it must stay lightweight — no imports from `hermes_cli.config`, the tool registry, or any heavy dependency chain. The new helper respects that constraint; `_load_raw_config()` uses only `pathlib`, `os`, and the lazy `yaml_load()` already defined in the module.

## When To Use

The pattern is **not a general API surface** — it is an internal implementation detail of `skill_utils.py`. You use the pattern indirectly every time you:

- Run `hermes` and observe the cold-start banner construction phase. With ~120 skills the cache hit rate is essentially 100% after the first lookup; without the cache, the same work happens 120 times.
- Edit `~/.hermes/config.yaml` and re-run any command that consults skills (e.g. the `skills` slash-command, the model picker, the desktop app's skill list). The next call re-parses because the mtime changed.
- Run the test suite against `skill_utils.py`. The `_external_dirs_cache_clear()` test hook is the entry point for asserting fresh-parse behavior.

You reach for the pattern again, in new code, when:

- A function reads the same config / state file on every call in a hot path.
- The cost of re-reading dominates the cost of the work the function does.
- The file is small and changes are rare and atomic (a single mtime-bump on save).

## Risks & Pitfalls

- **Stale state if the mtime lies.** Some file systems and editors update content without updating mtime (most commonly: editor's "atomic save" that copies a new file in over the old one, depending on the FS). In those cases, the cache would return a stale value until the next "real" mtime change. On Linux ext4 with a normal editor save, the mtime does change and the cache invalidates correctly.
- **Test isolation requires the explicit clear hook.** If a test mutates `config.yaml` but does not call `_external_dirs_cache_clear()`, the next assertion that depends on the parsed result will see a stale cached value. The hook exists for exactly this reason; use it.
- **Single-process assumption.** The cache is a plain dict with no locking. It is safe because the cached values are returned by copy and the cache itself is write-once-per-key. In a multi-threaded scenario where two threads missed on the same key simultaneously, both would parse and both would write — the last write wins, but the *parsed value* is the same in both cases (deterministic YAML parse), so the user-visible result is identical. No data race, only redundant work.
- **Cache miss cost dominates.** The whole point is to make misses rare. If the calling code is structured so that the cache key changes every call (e.g. by passing a different `config_path` object each time), the cache provides zero benefit. In `skill_utils.py` the path is always resolved via `get_config_path()`, which is a stable call, so this is not a real risk in practice.
- **No observability.** There is no hit-rate metric, no log line on a miss, no way for a user to see that the cache is doing its job. The optimization is invisible by design — silence on the happy path is the success signal.
- **Memory footprint is unbounded across distinct paths.** The cache is keyed on `(path_str, mtime_ns)`, so a process that reads many distinct `config.yaml` files (uncommon but possible in test fixtures) will accumulate entries. In the normal single-config-file Hermes case, this is a non-issue.

## Related Concepts

- [[concepts/hermes-skills-system]] — the parent system whose startup cost this cache reduces; the Hub's 90K-skill scale makes the savings matter.
- [[concepts/hermes-quick-setup]] — first-run onboarding; the user-visible surface that benefits from the cold-start improvement.
- [[concepts/hermes-agent-loop]] — the runtime path; `skill_utils.py` is imported at agent-loop module load.
- [[concepts/hermes-ecosystem-growth]] — growth of the skills Hub is the long-term reason the cache exists; without ~120 skills per install, the original cost was tolerable.
- [[entities/hermes-agent]] — the parent project; this is a v0.16.0-post patch to its core.
- [[summaries/performance-shared-raw-config-cache-in-skill-utils]] — the release commit that introduced this cache.

## Sources

- Commit `4e6d05c` in `NousResearch/hermes-agent`: "Introduces a shared, module-level cache for raw config.yaml parsing in agent/skill_utils.py. Three previously independent config-loading sites are refactored to use a single _load_raw_config() helper. This eliminates redundant YAML parsing and disk I/O during startup while keeping the skill utils lightweight by avoiding imports from the heavier hermes_cli.config stack." (https://github.com/NousResearch/hermes-agent/commit/4e6d05c)
- Item vault file: `vault/items/performance-shared-raw-config-cache-in-skill-utils.md` (vault score 78/100; status `approved`; path `ingest_update`).
- In-repo source code at `/opt/hermes/agent/skill_utils.py` — the implementation, the `_EXTERNAL_DIRS_CACHE` dict, the `_external_dirs_cache_clear()` test hook, and the inline comment calling out the 10+ second cold-start cost when the cache is absent.
