---
title: "Plugin Architecture"
type: concept
tags: [plugins, skills, architecture, extensibility, hooks]
created: 2026-06-14
updated: 2026-06-14
sources: ["raw/tonbi-hermes-llm-wiki-multiagent-workflow.md"]
confidence: medium
---

## Definition

The plugin architecture is the technical contract that lets community
packages extend [[entities/hermes-agent]] without forking the core. It
defines how skills register, how the context engine composes plugin output,
and which extensibility points (slots, hooks, providers) are available to
package authors. The architecture is the reason the [[concepts/skills-hub]]
can federate 90,881 skills across 12 registries — every package satisfies
the same manifest and slot protocol.

## How It Works

At a high level, the plugin architecture is a registration-and-composition
system layered over the Hermes CLI's context engine:

1. **Skill manifest** — Every plugin declares a manifest file (typically
   `skill.yaml` or equivalent) describing its name, version, entry point,
   declared slots, declared hooks, and dependencies. The manifest is what
   the [[concepts/skills-hub]] indexes and what the CLI validates at install
   time.
2. **Context engine slot** — A named interface that plugins can register
   against. The CLI's context engine queries registered slots during a
   run, composes their output, and passes the composed context to the
   model. Examples of slots include: tool providers, memory backends,
   output formatters, and profile loaders.
3. **Hooks** — Pre- and post-event callbacks plugins can subscribe to
   (e.g. before-tool-call, after-message, on-profile-load). Hooks are how
   plugins add cross-cutting behavior without owning a slot.
4. **Composition order** — When multiple plugins register against the same
   slot, the CLI composes them in a deterministic order (typically
   install order, with explicit priority overrides). Composition is
   additive: later plugins see earlier plugins' output but cannot mutate
   it.
5. **Lifecycle** — A plugin goes through publish (in a registry), discover
   (via the Hub), install (in a profile), and activate (loaded at CLI
   start or first use). Each transition is reversible except publish.

The architecture is intentionally minimal at the core and broad at the
edges. The CLI ships with a small set of built-in slots; the community
defines new ones as needed.

## Key Parameters

- **Manifest version** — The schema version the manifest conforms to. Pin
  this in your skill if you target a specific CLI version.
- **Declared slots** — List of context-engine interfaces the plugin
  registers against. A plugin declaring zero slots is a hook-only plugin.
- **Hook subscriptions** — List of event hooks the plugin subscribes to.
  Hooks are optional; many plugins are pure slot providers.
- **Composition priority** — Integer priority used to order plugins
  registering the same slot. Higher numbers run later (see the additive
  composition model).
- **Activation mode** — `eager` (loaded at CLI start) or `lazy` (loaded on
  first use). Eager plugins increase startup time; lazy plugins defer
  cost to first invocation.

## When To Use

Reach for this concept when:

- You are authoring a new skill or integration and need to know which slot
  or hook to target.
- You are debugging a composition issue (e.g. "why is my skill's output
  not visible to the model") and need to understand registration order.
- You are evaluating whether a third-party plugin will conflict with
  existing plugins in your profile.
- You are designing a new kind of integration (e.g. a custom memory
  backend) and need to know what the contract requires.

## Risks & Pitfalls

- **Slot collisions are silent.** If two plugins register the same slot
  name, the CLI does not warn. The later plugin wins, and the earlier
  plugin's contribution disappears. Use explicit priority if you depend
  on order.
- **Hook ordering is fragile.** Hooks fire in registration order. A
  plugin that registers later can be surprised by side effects from
  earlier plugins. Test with the full plugin set, not in isolation.
- **Manifest version drift** — A plugin authored against manifest v2 will
  install on a CLI expecting v3 (with warnings) but may behave
  unexpectedly. Pin the manifest version your plugin targets.
- **Eager activation scales poorly.** Many eager plugins measurably
  increase CLI startup time. Prefer lazy activation for any plugin that
  is not on the critical path.
- **No isolation between plugins** — Plugins run in the same Python
  process (or equivalent) as the CLI. A misbehaving plugin can crash
  the CLI, leak memory, or block the event loop. The architecture
  provides composition, not sandboxing.

## Related Concepts

- [[concepts/skills-hub]] — The registry layer that distributes plugins.
- [[concepts/hermes-ecosystem]] — The wider community around the
  architecture.
- [[entities/hermes-agent]] — The core CLI that hosts the plugin runtime.

## Sources

- `raw/tonbi-hermes-llm-wiki-multiagent-workflow.md` — Tonbi's AI Garage
  transcript (2026-06-08) describing how a multi-agent LLM wiki workflow
  composes multiple skills through the context engine.
- Item `hermes-ecosystem-188k-stars-90k-skills` (vault) — June 2026 context
  on the plugin architecture as the enabler of the 90,881-skill marketplace.
