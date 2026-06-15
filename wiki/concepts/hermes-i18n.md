---
title: "Hermes i18n (Internationalization)"
type: concept
tags: [i18n, localization, chinese, japanese, ui, v16, translation]
created: 2026-06-14
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
  - "https://note.com/unique_shrew8980/n/nd6bcdf001c6a"
confidence: high
---

## Definition

The internationalization framework introduced in v0.16.0 that ships with a typed i18n layer and full Simplified Chinese (简体中文) translation of the [[entities/hermes-agent]] interface across all surfaces (desktop, web, TUI, CLI). English remains the default; users switch language in Appearance settings and the choice persists in the `display.language` config key. The architecture is designed so additional locales can be added without code changes — only translation files.

The wiki's first Japanese-language source ([[summaries/note-bonheur-hermes-desktop-japanese-guide]], June 2026) confirms that the i18n architecture is what enables a third-party Japanese beginner's guide to ship alongside the product: the desktop-app UI, the settings panels, and the wizard are all readable in their current English form, but the article is itself a localization artefact for Japanese readers that works around the absence of an in-product Japanese locale.

## How It Works

- **Typed i18n layer**: in the desktop app, the i18n layer is implemented in TypeScript with type-safe translation keys — every key is checked at compile time, and a missing key surfaces as a build error rather than a runtime fallback.
- **Translation keys**: UI strings are mapped to translation keys (e.g. `chat.send_button`); the actual string is looked up from a JSON catalog for the current locale.
- **Locale catalog**: each locale ships a `translations/<locale>.json` file with the key→string mapping.
- **Default locale**: `"en"` (English). When `display.language` is unset or set to `"en"`, English is used.
- **Switching language**: user opens Settings > Appearance > Language, picks a locale; the UI re-renders immediately and the choice is persisted to `display.language`.
- **Cross-surface consistency**: the same translation key is used across desktop, web, TUI, and CLI so a single translation file update applies everywhere.
- **Model output is unaffected**: the UI is translated, but model-generated content remains in whatever language the model produces. Localization is for chrome, not for LLM outputs. The Japanese beginner's guide works around this by using the model's English output directly and letting the UI chrome stay in English.
- **Natural-language scheduler is locale-independent**: scheduler commands can be phrased in any language because the parser is not locale-specific. The Japanese guide's example commands (e.g. "毎朝始業前に今日のスケジュールと優先タスクをLINEに通知して") work because the agent's intent parser handles Japanese input.

## Key Parameters

- `display.language` config key (string): the persisted locale.
- Default: `"en"` (English).
- Available in v0.16.0: `"en"` (English), `"zh-CN"` (Simplified Chinese).
- Translation file format: JSON, key = dotted path, value = translated string.

## When To Use

- Deploying Hermes for Simplified Chinese-speaking users.
- China-market deployments where English UI is a barrier.
- Japan-market deployments: in-product Japanese is not yet shipped, but [[summaries/note-bonheur-hermes-desktop-japanese-guide]] is a community reference for end-to-end Japanese usage of the desktop app. The article reads as a localization artefact that complements the missing `translations/ja.json`.
- Evaluating the i18n architecture before adding a new locale (the same pattern works for any language).
- As a developer adding a new locale: copy `translations/en.json` to `translations/<locale>.json`, translate, and add the locale to the locale list. The i18n architecture is explicitly designed to make this a translation-only change, with no code edits.

## Risks & Pitfalls

- Limited locale set: only English and Simplified Chinese are built-in in v0.16.0. Other locales (Japanese, Traditional Chinese, Spanish, etc.) require community translation files.
- Model output: agent responses remain in the model's output language, which may differ from the UI language. Users must set the model's system prompt language if they want consistent responses. The Japanese beginner's guide does not switch the model to Japanese and works fine; the article's user-facing content is in Japanese but the agent responses would default to English.
- Community translations: not yet supported in v0.16.0 — community PRs for additional locales require release-side acceptance. The Japanese guide is not a translation PR; it is a third-party tutorial that lives on note.com.
- Translation drift: a UI change without updating the translation catalogs shows the key or the English fallback.
- **Locale confusion in scheduler commands**: the natural-language scheduler accepts commands in any language, but the cron output (notification text, scheduled message body) will be in the language the user typed it in. A Japanese "毎朝始業前に…" schedule will produce Japanese notifications.

## Related Concepts

- [[entities/hermes-desktop-app]] — primary surface for the i18n feature.
- [[entities/hermes-agent]] — the i18n layer is part of the core.
- [[summaries/hermes-agent-v0160-surface-release]] — release context for i18n.
- [[summaries/hermes-multi-agent-workflow-overview]] — community context for UI affordances.
- [[summaries/note-bonheur-hermes-desktop-japanese-guide]] — first Japanese-language source; demonstrates that the i18n architecture (locale-independent intent parser, Markdown+SQLite local memory) is what makes a third-party Japanese tutorial possible even before a `translations/ja.json` ships.

## Sources

- Hermes Agent v0.16.0 release notes — https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5 (Simplified Chinese, typed i18n layer, `display.language` config).
- Item vault file: `vault/items/hermes-agent-v0160-surface-release.md`.
- Japanese beginner's guide: https://note.com/unique_shrew8980/n/nd6bcdf001c6a (bonheur, 2026-06) — corroborates locale-independent intent parsing and serves as a Japanese-language community reference for the desktop app.
