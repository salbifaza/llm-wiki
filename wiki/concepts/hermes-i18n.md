---
title: "Hermes i18n (Internationalization)"
type: concept
tags: [i18n, localization, chinese, ui, v16, translation]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Definition

The internationalization framework introduced in v0.16.0 that ships with a typed i18n layer and full Simplified Chinese (简体中文) translation of the [[entities/hermes-agent]] interface across all surfaces (desktop, web, TUI, CLI). English remains the default; users switch language in Appearance settings and the choice persists in the `display.language` config key. The architecture is designed so additional locales can be added without code changes — only translation files.

## How It Works

- **Typed i18n layer**: in the desktop app, the i18n layer is implemented in TypeScript with type-safe translation keys — every key is checked at compile time, and a missing key surfaces as a build error rather than a runtime fallback.
- **Translation keys**: UI strings are mapped to translation keys (e.g. `chat.send_button`); the actual string is looked up from a JSON catalog for the current locale.
- **Locale catalog**: each locale ships a `translations/<locale>.json` file with the key→string mapping.
- **Default locale**: `"en"` (English). When `display.language` is unset or set to `"en"`, English is used.
- **Switching language**: user opens Settings > Appearance > Language, picks a locale; the UI re-renders immediately and the choice is persisted to `display.language`.
- **Cross-surface consistency**: the same translation key is used across desktop, web, TUI, and CLI so a single translation file update applies everywhere.
- **Model output is unaffected**: the UI is translated, but model-generated content remains in whatever language the model produces. Localization is for chrome, not for LLM outputs.

## Key Parameters

- `display.language` config key (string): the persisted locale.
- Default: `"en"` (English).
- Available in v0.16.0: `"en"` (English), `"zh-CN"` (Simplified Chinese).
- Translation file format: JSON, key = dotted path, value = translated string.

## When To Use

- Deploying Hermes for Simplified Chinese-speaking users.
- China-market deployments where English UI is a barrier.
- Evaluating the i18n architecture before adding a new locale (the same pattern works for any language).
- As a developer adding a new locale: copy `translations/en.json` to `translations/<locale>.json`, translate, and add the locale to the locale list.

## Risks & Pitfalls

- Limited locale set: only English and Simplified Chinese are built-in in v0.16.0. Other locales (Traditional Chinese, Japanese, Spanish, etc.) require community translation files.
- Model output: agent responses remain in the model's output language, which may differ from the UI language. Users must set the model's system prompt language if they want consistent responses.
- Community translations: not yet supported in v0.16.0 — community PRs for additional locales require release-side acceptance.
- Translation drift: a UI change without updating the translation catalogs shows the key or the English fallback.

## Related Concepts

- [[entities/hermes-desktop-app]] — primary surface for the i18n feature.
- [[entities/hermes-agent]] — the i18n layer is part of the core.
- [[summaries/hermes-agent-v0160-surface-release]] — release context for i18n.
- [[summaries/hermes-multi-agent-workflow-overview]] — community context for UI affordances.

## Sources

- Hermes Agent v0.16.0 release notes — https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5 (Simplified Chinese, typed i18n layer, `display.language` config).
- Item vault file: `vault/items/hermes-agent-v0160-surface-release.md`.
