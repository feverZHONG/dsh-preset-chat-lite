# dsh-preset-chat-lite

[简体中文](README.md) | [English](README.en.md)

A declarative agent preset bundle for DeepSeek Harness (DSH). It adds two independent presets to the picker for new sessions: **精简版聊天** in Chinese and **Chat lite** in English. Both keep conversation and context compaction only, with no web tools loaded and no tools exposed to the model.

> **Category: declarative agent preset bundle (no Host or Client code) · Sessions and messages (`session`)**
>
> **v2.2.1 (2026-12-24) DSH 0.3.0-rc.5 compatibility maintenance**: DSH 0.3.0-rc.5 is now the supported baseline, and `engines.dsh` is updated to `^0.3.0-rc.5`. Compared with rc.4 on npm, rc.5 leaves unchanged every declaration surface this bundle uses: `@deepseek-ai/dsh-agent-preset`, `dsh-persona`, `dsh-working-directory-context`, `dsh-tool-registry-native`, `dsh-compaction-basic`, `dsh-command-compact`, and the built-in `chat` preset declaration; only version numbers in package manifests changed. This is a compatibility-metadata patch: preset IDs, display names, system prompts, child-plugin composition, tool surface, and existing sessions are unchanged. The package remains declarative, with no executable code or third-party dependencies.
>
> Preset IDs `chat-lite` / `chat-lite-en` · Loader rows `preset-chat-lite` / `preset-chat-lite-en` · Native tool allowlist is empty

## Feature illustration

![Feature illustration of Chat lite: selecting a conversation-only preset when starting a new session, keeping only conversation and context compaction, with no web tools loaded, no tool calls offered, and no runtime reminder about the date, weekday, platform, or language](https://raw.githubusercontent.com/feverZHONG/dsh-preset-chat-lite/main/docs/images/feature-overview.en.png)

*Feature illustration, not an actual interface screenshot. The installed DSH interface and theme colors take precedence.*

## Features

- **Two independent, language-specific presets**: Adds the Chinese **精简版聊天** (`chat-lite`) and the English **Chat lite** (`chat-lite-en`). Each has its own display name, description, and system prompt in its language. Neither replaces the built-in `chat` preset or any default preset, and existing sessions keep their original composition.
- **No web tools**: The child-plugin list does not load `@deepseek-ai/dsh-tool-web`, so neither `web_search` nor `web_fetch` is available.
- **No callable tools**: Both presets keep `@deepseek-ai/dsh-tool-registry-native` with an explicit `allow: []` configuration. Tools contributed by the host or other plugins cannot enter either preset.
- **Lean system prompt**: In both presets, `persona` uses a dedicated prefix in that preset's language, together with `complete: true` and `includeRuntimeContext: false`, so only that mode's system prompt is retained.
- **No added runtime metadata**: Does not load `latest-reminder`, so no date, weekday, platform, or language is attached on each turn. Working-directory context is omitted through `required: false` together with `includeRuntimeContext: false`, so no local path is provided to the model.
- **Context compaction retained**: The `compaction` group loads `compaction-basic` and `command-compact`, so long conversations can be compacted and earlier context in the chat history remains usable.
- **Discoverable on the Plugins page**: Ships Chinese and English titles and descriptions, a standalone SVG icon, and the full license. After installation it appears on the **Plugins** page, and its detail page uses this README directly. DSH preset declarations have no field that switches with the client UI language, so the language is chosen by selecting the corresponding independent preset; the interface does not automatically rewrite preset names or prompts.

## Quick start

1. Clone this repository to a local directory.
2. In DSH Desktop, open **Plugins**, choose **Add plugin**, and point it at the directory containing `dsh-preset-chat-lite`. Alternatively, in an agent session install that absolute path with `plugin_manager`'s `install_bundle`.
3. Confirm that the `Chat lite presets` / 「精简版聊天预设」 entry is enabled on the **Plugins** page. After DSH reloads it, existing sessions need not restart.
4. Start a new session and select **精简版聊天** for Chinese or **Chat lite** for English in the preset picker. They are separate presets and do not switch automatically when the interface language changes. Existing sessions do not switch presets, and the default preset is not changed automatically.

If the Plugins page still shows an old `@local/...` or `@feverZHONG/dsh-chat-lite-preset` entry, first remove the old bundle on the **Plugins** page, then install this directory again.

| Entry point | Purpose |
|:------------|:--------|
| New session → preset picker → **精简版聊天** / **Chat lite** | Start a new conversation-only session in the chosen language, without tools |
| **Plugins** → Chat lite presets / 「精简版聊天预设」 | Read the description and enable or disable the bundle |
| `/compact` in a session | Manually compact context; `compaction-basic` provides automatic compaction |

## Tools and boundaries

| Capability | Chat lite / 精简版聊天 | How it is enforced |
|:-----------|:----------|:-------------------|
| `web_search` | Not offered | Does not load `@deepseek-ai/dsh-tool-web` |
| `web_fetch` | Not offered | Does not load `@deepseek-ai/dsh-tool-web`; fetching defaults to enabled in that plugin, so setting only `search: false` would not be enough |
| File, Shell, subagent, and other model tools | Not offered | The native registry's `allow: []` blocks every visible tool |
| Model provider | Determined by the current DSH configuration | Neither preset stores credentials or changes model settings |
| Context compaction | Provided | Automatic `compaction-basic` and the manual `command-compact` command |
| Date, platform, or language reminders | Not provided | Does not load `latest-reminder`; the working-directory path is omitted through `required: false` and `includeRuntimeContext: false` |

- `persona.complete: true` shortens only the system prompt and does not disable tools. The no-tools guarantee comes from the identical plugin composition in both presets and the empty `allow` list.
- Neither preset makes tool calls, but responses are still generated by the model service configured in DSH. When a question needs current information or cannot be verified, the model should state clearly that it cannot check the web.
- Conversation content, the dedicated system prompt in the selected preset's language, and model requests generated for context compaction are still sent to the model provider currently configured in DSH, which may be cloud-hosted. Both presets remove only the plugin-level metadata explicitly attached as date, platform, language, and working-directory context; they do not alter the model provider's own data-handling rules.
- Disabling or removing this bundle from an existing session does not rewrite that session's saved records. For a conversation-only experience, start a new session and select the preset in your language.

## Installation and compatibility

> Install this package as a local directory through DSH's **Plugins** page or `plugin_manager`. It is not published to npm. The repository contains declarations and display assets only, requires no build, and has no runtime entry point or third-party dependencies.

| Item | Details |
|:-----|:--------|
| Package identifier | `@feverZHONG/dsh-preset-chat-lite` |
| Runtime version | DSH 0.3.0-rc.5 |
| `engines.dsh` | `^0.3.0-rc.5` |
| Package type | Pure declarative agent preset bundle (no Host or Client code) |
| Preset ID / display name | `chat-lite` / 精简版聊天; `chat-lite-en` / Chat lite |
| Loader row | `preset-chat-lite` / `preset-chat-lite-en` → `@deepseek-ai/dsh-agent-preset` |
| Network and tools | Does not load `dsh-tool-web`; native tool registry has `allow: []` |
| Default preset | Unchanged; installation adds two language-specific options |
| Local routes | None |

Before editing or installing, confirm that `engines.dsh` matches the running DSH version. After upgrading DSH, rerun delivery validation and confirm that both preset rows remain `enabled: true` with `fiberPhase: "active"`.

## Architecture

- **Package manifest** (`package.json`): declares `dsh.bundle.patch`, `engines.dsh`, the package name, license, and published files. `exports` exposes the locale files and icon to the Plugins page.
- **Composition declaration** (`cordis.patch.yml`): uses `insert` to add two `@deepseek-ai/dsh-agent-preset` declarations. Each specifies its own ID, display name, description, and `persona` prefix in its language; the rest of `config.plugins` is identical.
- **Runtime composition**: Both presets use `persona`, `optional-working-directory-context` (omitting the path), `tool-registry-native` (`allow: []`), and the `compaction` group. The compaction group contains `compaction-basic` and `command-compact`. Neither loads `latest-reminder` or `tool-web`.
- **Display assets**: `locale/en.json` and `locale/zh.json` supply the Plugins page `meta.title` and `meta.description`, naming both language-specific presets. `icon.svg` is an original 36×36 line icon.
- **License and documentation**: `README.md`, `LICENSE` (MIT), and `LICENSE-DOCS` (CC BY 4.0). This package has no Host or Client module; DSH itself provides and loads every built-in plugin.

## Development and validation

This package needs no build or test scripts. After changing `package.json` or `cordis.patch.yml`, reinstall or reload it in DSH and start new sessions to confirm the Chinese and English preset names, descriptions, tool lists, and compaction behavior. Adding the English option does not change the preset or prompt of an existing session.

Maintainers can run the read-only plugin delivery CLI from `dsh-workspace-tools`: `validate` checks the declaration, `config.id`, duplicate IDs, the real package name, the tool surface, and publishing metadata. `plugin-runtime.mjs` checks local profile links and installed versions. Actual activation and GUI visibility still need to be confirmed through live DSH queries.

## License

**Dual-licensed** — declaration configuration and documentation are covered separately:

- **Package manifest, declaration configuration, locales, and icon** (`package.json`, `cordis.patch.yml`, `locale/`, `icon.svg`): **MIT**; use, modify, and redistribute with the copyright and license notice preserved.
- **Documentation** (this README): **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**, free to use, adapt, and distribute commercially with attribution to Liya / [@feverZHONG](https://github.com/feverZHONG) and an indication of changes.

Full license texts: `LICENSE` and `LICENSE-DOCS` in the repository root.

---

*Liya ([@feverZHONG](https://github.com/feverZHONG)) · Lite mode, focused on conversation*
