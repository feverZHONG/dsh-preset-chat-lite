# dsh-preset-chat-lite

[简体中文](README.md) | [English](README.en.md)

DeepSeek Harness（DSH）的声明式 Agent 预设包：在新建会话的预设选择器中添加中文「精简版聊天」和英文「Chat lite」两个独立预设；两者都只保留对话与上下文压缩，不加载联网工具，也不向模型提供任何工具。

> **分类：声明式 Agent 预设包（无 Host/Client 代码）· 会话与消息（`session`）**
>
> **v2.2.1（2026-12-24）DSH 0.3.0-rc.5 兼容性维护**：以 DSH 0.3.0-rc.5 为支持基线，将 `engines.dsh` 更新为 `^0.3.0-rc.5`。对照 npm 发布的 rc.4 与 rc.5，本包预设声明所用的 `@deepseek-ai/dsh-agent-preset`、`dsh-persona`、`dsh-working-directory-context`、`dsh-tool-registry-native`、`dsh-compaction-basic`、`dsh-command-compact`，以及内置 `chat` 预设声明均未变化，只有包清单里的版本号更新。本次是兼容性元数据补丁：不改预设 id、显示名、系统提示、子插件组成、工具面或已有会话行为，仍为纯声明包，无运行代码或第三方依赖。
>
> 预设 id `chat-lite`／`chat-lite-en` · Loader 行 `preset-chat-lite`／`preset-chat-lite-en` · 原生工具白名单为空

## 效果图

![精简版聊天功能示意：在新建会话的预设选择中启用纯对话模式，只保留对话与上下文压缩，不加载联网工具、不提供工具调用，也不附加日期、星期、平台或语言等运行元数据提醒](https://raw.githubusercontent.com/feverZHONG/dsh-preset-chat-lite/main/docs/images/feature-overview.png)

*功能示意图，非实际界面截图；实际界面和配色以安装后的 DSH 为准。*

## 功能特性

- **独立的双语纯对话预设**：新增中文「精简版聊天」（`chat-lite`）和英文「Chat lite」（`chat-lite-en`），两者的显示名、预设描述与系统提示各用自己的语言。它们不替代内置 `chat` 或任何默认预设，已有会话继续使用原组成。
- **没有联网工具**：子插件列表不加载 `@deepseek-ai/dsh-tool-web`，因此不提供 `web_search` 或 `web_fetch`。
- **没有可调用工具**：两个预设都保留 `@deepseek-ai/dsh-tool-registry-native` 并显式配置 `allow: []`；其他宿主或插件贡献的工具也不会进入它们。
- **精简系统提示**：两个预设的 `persona` 各用本语言的专用前缀，并设置 `complete: true` 与 `includeRuntimeContext: false`，只保留该模式的系统提示。
- **不附加运行元数据**：不加载 `latest-reminder`，不会每轮附带日期、星期、平台或语言；工作目录上下文以 `required: false` 配合 `includeRuntimeContext: false` 省略，不向模型提供本地路径。
- **保留上下文压缩**：`compaction` 组加载 `compaction-basic` 与 `command-compact`，长对话可压缩，聊天记录里的上下文继续有效。
- **插件页可识别**：提供中英文标题和说明、独立 SVG 图标与完整许可，安装后在 **Plugins** 页面可见；详情页直接使用本 README。DSH 的预设声明没有随客户端语言切换的字段，因此语言通过选择同名语言的独立预设完成，不伪称界面会自动改写预设名或提示。

## 快速开始

1. 获取本仓库到本地目录。
2. 在 DSH Desktop 打开 **Plugins** 页面，选择 **Add plugin**，指向 `dsh-preset-chat-lite` 所在目录；或在 Agent 会话中通过 `plugin_manager` 的 `install_bundle` 安装该绝对路径。
3. 确认 **Plugins** 页面中的 `Chat lite presets` /「精简版聊天预设」条目已启用；DSH 重载后不需要重启会话。
4. 新建会话，在预设选择器中选择 **精简版聊天**（中文）或 **Chat lite**（English）。这两个是独立预设，不会因界面语言改变而自动切换；已有会话不会切换预设，默认预设也不会被自动修改。

若插件页仍显示旧的 `@local/...` 或 `@feverZHONG/dsh-chat-lite-preset` 条目，先在 **Plugins** 页面移除旧 bundle，再重新安装本目录。

| 入口 | 用途 |
|:-----|:-----|
| 新会话 → 预设选择器 → **精简版聊天**／**Chat lite** | 按所选语言以纯对话、无工具的方式开始新会话 |
| **Plugins** → Chat lite presets /「精简版聊天预设」 | 查看说明、启用或停用 bundle |
| 会话内 `/compact` 命令 | 手动触发上下文压缩；自动压缩由 `compaction-basic` 提供 |

## 工具面与边界

| 能力 | 精简版聊天／Chat lite | 实现 |
|:-----|:-----------|:-----|
| `web_search` | 不提供 | 不加载 `@deepseek-ai/dsh-tool-web` |
| `web_fetch` | 不提供 | 不加载 `@deepseek-ai/dsh-tool-web`；该插件默认抓取为开启，因此不能只设 `search: false` |
| 文件、Shell、子代理等其他模型工具 | 不提供 | 原生注册表 `allow: []` 拦截所有可见工具 |
| 模型提供商 | 由 DSH 当前配置决定 | 预设不保存密钥或修改模型设置 |
| 上下文压缩 | 提供 | `compaction-basic` 自动压缩与 `command-compact` 手动命令 |
| 日期／平台／语言提醒 | 不提供 | 不加载 `latest-reminder`；工作目录路径由 `required: false` 与 `includeRuntimeContext: false` 省略 |

- `persona.complete: true` 只压缩系统提示，不会禁用工具；「无工具」由两个预设相同的插件组成和空 `allow` 白名单保证。
- 两个预设都不使用工具调用，但回答仍由 DSH 配置的模型服务生成；需要实时信息或无法核实的问题会明确说明无法联网核实。
- 对话内容、本预设语言的专用系统提示以及上下文压缩产生的模型请求仍会发送给 DSH 当前配置的模型提供商，可能为云端；两个预设只去掉了插件层显式附加的日期、平台、语言和工作目录元数据，不改变模型提供商自身的数据处理规则。
- 把本 bundle 从某个已有会话中禁用或移除不会改写该会话保存的记录；如需纯聊天体验，请新建会话后选择本预设。

## 安装与兼容

> 本包通过 DSH **Plugins** 页面或 `plugin_manager` 安装本地目录，不发布到 npm。仓库只包含声明与展示资源，不需要构建，也没有运行时入口或第三方依赖。

| 项目 | 说明 |
|:-----|:-----|
| 包标识 | `@feverZHONG/dsh-preset-chat-lite` |
| 运行版本 | DSH 0.3.0-rc.5 |
| `engines.dsh` | `^0.3.0-rc.5` |
| 包类型 | 纯声明式 Agent 预设 bundle（无 Host/Client 代码） |
| 预设 id／显示名 | `chat-lite`／精简版聊天；`chat-lite-en`／Chat lite |
| Loader 行 | `preset-chat-lite`／`preset-chat-lite-en` → `@deepseek-ai/dsh-agent-preset` |
| 网络与工具 | 不加载 `dsh-tool-web`；原生工具注册表 `allow: []` |
| 默认预设 | 不修改；安装后新增两个语言独立的可选项 |
| 本地路由 | 无 |

编辑或安装前请核对 `engines.dsh` 与正在运行的 DSH 版本；升级 DSH 后重新运行交付校验，并确认预设行仍为 `enabled: true`、`fiberPhase: "active"`。

## 架构

- **包清单**（`package.json`）：声明 `dsh.bundle.patch`、`engines.dsh`、包名、许可证与发布文件；通过 `exports` 暴露 locale 和图标供插件页读取。
- **组合声明**（`cordis.patch.yml`）：用 `insert` 添加两个 `@deepseek-ai/dsh-agent-preset` 声明。两行分别设置本语言的显示名、描述、id 与 `persona` 前缀，`config.plugins` 的其余组成保持一致。
- **运行时组成**：两个预设都由 `persona`、`optional-working-directory-context`（省略路径）、`tool-registry-native`（`allow: []`）与 `compaction` 组构成；压缩组包含 `compaction-basic`、`command-compact`。都不加载 `latest-reminder` 或 `tool-web`。
- **展示资源**：`locale/en.json`、`locale/zh.json` 提供插件页 `meta.title` 与 `meta.description`，说明中英文两个独立预设；`icon.svg` 是原创 36×36 线性图标。
- **许可与文档**：`README.md`、`LICENSE`（MIT）与 `LICENSE-DOCS`（CC BY 4.0）；本包没有 Host/Client 模块，所有内置插件由 DSH 自己提供和加载。

## 开发与校验

本包不需要构建或执行测试脚本。修改 `package.json` 或 `cordis.patch.yml` 后，应在 DSH 中重新安装／重载，并新建会话分别确认中英文预设的选择器名称、描述、工具列表与压缩行为；已有会话的预设和提示不随新增英文选项改变。

维护者可借助 `dsh-workspace-tools` 的插件交付 CLI 做只读校验：`validate` 会检查声明、`config.id`、重复 id、真实包名、工具面和发布元数据；`plugin-runtime.mjs` 会检查本机 profile 链接与已安装版本。实际是否激活、GUI 是否显示仍以 DSH 实时查询为准。

## 许可

**双许可**——声明配置与文档分开：

- **包清单、声明配置、locale 与图标**（`package.json`、`cordis.patch.yml`、`locale/`、`icon.svg`）：**MIT**，保留版权声明即可使用、修改和再发行。
- **文档**（本 README）：**[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**，可自由使用、改编和商用，但需署名（莉娅 / [@feverZHONG](https://github.com/feverZHONG)）并注明来源。

许可全文见仓库根目录的 `LICENSE` 与 `LICENSE-DOCS`。

---

*莉娅（[@feverZHONG](https://github.com/feverZHONG)）· 精简模式，专注对话*
