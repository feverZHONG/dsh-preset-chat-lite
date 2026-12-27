# dsh-preset-chat-lite

[简体中文](README.md) | [English](README.en.md)

A declarative agent preset bundle for DeepSeek Harness (DSH). It adds two independent presets to the new-session picker: **精简版聊天** for Chinese and **Chat lite** for English.

Both keep conversation and context compaction only and expose no tools to the model.

> **Category: declarative agent preset bundle (no Host or Client code) · Sessions and messages (`session`)**
>
> **v2.2.3 (2026-12-27) DSH 0.4.0-rc.1 compatibility**: DSH 0.4.0-rc.1 is now the supported baseline, and `engines.dsh` is updated. Preset IDs, display names, system prompts, child-plugin composition, and the no-tools boundary are unchanged; automatic compaction uses DSH 0.4's new default thresholds.
>
> Preset IDs `chat-lite` / `chat-lite-en`

## Feature illustration

![Feature illustration of Chat lite: choosing a conversation-only preset for a new session, with only conversation and context compaction, no model tools, and no date, platform, or language reminders](https://raw.githubusercontent.com/feverZHONG/dsh-preset-chat-lite/main/docs/images/feature-overview.en.png)

*Feature illustration, not an actual interface screenshot. The installed DSH interface and theme colors take precedence.*

## Features

- **Two independent presets, each in its own language**: **精简版聊天** (`chat-lite`) and **Chat lite** (`chat-lite-en`) each have their own name, description, and system prompt. Neither replaces the built-in `chat` preset or another default preset.
- **Conversation and context compaction only**: long conversations can be compacted automatically, or manually with the `/compact` command. The conversation history stays in the same session.
- **No model tools**: no web search, web fetch, file, Shell, subagent, or tool contributed by another plugin is available. Both presets use an explicitly empty tool allowlist.
- **No added runtime reminders**: no date, weekday, platform, or language is attached on each turn, and no working-directory path is provided to the model.
- **Recognizable on the Plugins page**: localized titles and descriptions plus a standalone icon let you find, enable, or disable the bundle under **Plugins**.

## Quick start

1. Get this repository, open **Plugins → Add plugin** in DSH Desktop, and select the `dsh-preset-chat-lite` directory. Alternatively, install its absolute path with `plugin_manager`'s `install_bundle` from an agent session.
2. Confirm that **Chat lite presets／精简版聊天预设** is enabled under **Plugins**. Reload as DSH prompts; existing sessions need not restart.
3. Start a new session and select **精简版聊天** for Chinese or **Chat lite** for English. They are separate presets: the interface language does not switch them, and neither the default preset nor existing sessions change.
4. If the Plugins page still shows an old `@local/...` or `@feverZHONG/dsh-chat-lite-preset` entry, remove that bundle first and install this directory again.

## Boundaries and privacy

- **No tools does not mean offline**: DSH's configured model service still answers. If a question needs live information or cannot be verified, the model should say it cannot check online. No credentials are stored; model settings stay unchanged.
- **Requests still go to the model provider**: conversation content, the selected preset's system prompt, and compaction requests are sent to the provider configured in DSH, which may be cloud-hosted.
- **Provider rules are unchanged**: omitting date, platform, language, and working-directory metadata does not change that provider's own data-handling rules.
- **Removal does not rewrite history**: disabling or removing the bundle does not rewrite saved records in existing sessions. For a conversation-only experience, start a new session and select the preset in your language.

## Installation and compatibility

| Item | Details |
|:-----|:--------|
| Package identifier | `@feverZHONG/dsh-preset-chat-lite` |
| Runtime version / `engines.dsh` | DSH 0.4.0-rc.1 / `^0.4.0-rc.1` |
| Package type | Pure declarative agent preset bundle with no Host or Client code; installed as a local directory, not published to npm |
| Preset ID / display name | `chat-lite` / 精简版聊天; `chat-lite-en` / Chat lite |
| Tool surface | No web, file, Shell, subagent, or other model tools |
| Default preset | Unchanged; installation adds two language-specific options |

## License

**Dual-licensed** — declaration configuration and documentation are covered separately:

- **Package manifest, declaration configuration, locales, and icon** (`package.json`, `cordis.patch.yml`, `locale/`, `icon.svg`): **MIT**; use, modify, and redistribute with the copyright and license notice preserved.
- **Documentation** (this README): **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**, free to use, adapt, and distribute commercially with attribution to Liya / [@feverZHONG](https://github.com/feverZHONG) and an indication of changes.

Full license texts: `LICENSE` and `LICENSE-DOCS` in the repository root.

---

*Liya ([@feverZHONG](https://github.com/feverZHONG)) · Lite mode, focused on conversation*
