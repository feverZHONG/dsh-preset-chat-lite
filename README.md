# dsh-preset-chat-lite

[简体中文](README.md) | [English](README.en.md)

DeepSeek Harness（DSH）的声明式 Agent 预设包：在新建会话的预设选择器中添加中文「精简版聊天」和英文「Chat lite」。两者都只保留对话与上下文压缩，不向模型提供任何工具。

> **分类：声明式 Agent 预设包（无 Host/Client 代码）· 会话与消息（`session`）**
>
> **v2.2.3（2026-12-27）DSH 0.4.0-rc.1 兼容维护**：以 DSH 0.4.0-rc.1 为支持基线，更新 `engines.dsh`。预设 id、显示名、系统提示、子插件组成与无工具边界不变；自动压缩随 DSH 0.4 采用新的默认阈值。
>
> 预设 id `chat-lite`／`chat-lite-en`

## 效果图

![精简版聊天功能示意：新建会话时选择纯对话预设，只保留对话与上下文压缩，不提供模型工具，也不附加日期、平台或语言提醒](https://raw.githubusercontent.com/feverZHONG/dsh-preset-chat-lite/main/docs/images/feature-overview.png)

*功能示意图，非实际界面截图；实际界面和配色以安装后的 DSH 为准。*

## 功能特性

- **两个独立的语言预设**：中文「精简版聊天」（`chat-lite`）和英文「Chat lite」（`chat-lite-en`）各有本语言的显示名、说明和系统提示。它们不替代内置 `chat` 或任何默认预设。
- **只保留对话与上下文压缩**：长对话可以自动压缩，也可在会话中输入 `/compact` 手动触发；对话记录仍留在原会话中。
- **不提供任何模型工具**：没有联网搜索、网页抓取、文件、Shell、子代理或其他插件贡献的工具。两个预设都显式使用空工具白名单。
- **不附加运行提醒**：每轮不附带日期、星期、平台或语言，也不把工作目录路径交给模型。
- **插件页可识别**：提供中英文标题、说明和独立图标，安装后可在 **Plugins** 页面查看、启用或停用。

## 快速开始

1. 获取本仓库到本地，在 DSH Desktop 打开 **Plugins → Add plugin**，选择 `dsh-preset-chat-lite` 目录；或在 Agent 会话中用 `plugin_manager` 的 `install_bundle` 安装该绝对路径。
2. 确认 **Plugins** 中的 **Chat lite presets／精简版聊天预设** 已启用；按 DSH 提示重载后，已有会话不必重启。
3. 新建会话，在预设选择器中选择 **精简版聊天**（中文）或 **Chat lite**（English）。两者是独立预设，不会随界面语言自动切换，也不会改变默认预设或已有会话。
4. 若插件页仍显示旧的 `@local/...` 或 `@feverZHONG/dsh-chat-lite-preset` 条目，先移除旧 bundle，再重新安装本目录。

## 边界与隐私

- **无工具不等于离线**：回答仍由 DSH 当前配置的模型服务生成。需要实时信息或无法核实的问题，模型应说明无法联网核实；本包不保存密钥，也不修改模型设置。
- **请求仍会发给模型提供商**：对话内容、所选预设的系统提示和上下文压缩产生的模型请求会发送给 DSH 当前配置的提供商，可能为云端。不附加日期、平台、语言和工作目录资料，不改变提供商自身的数据处理规则。
- **移除不重写历史**：禁用或移除本 bundle 不会改写已有会话保存的记录；要使用纯对话模式，请新建会话后再选择对应语言的预设。

## 安装与兼容

| 项目 | 说明 |
|:-----|:-----|
| 包标识 | `@feverZHONG/dsh-preset-chat-lite` |
| 运行版本／`engines.dsh` | DSH 0.4.0-rc.1／`^0.4.0-rc.1` |
| 包类型 | 纯声明式 Agent 预设 bundle，无 Host/Client 代码；作为本地目录安装，不发布到 npm |
| 预设 id／显示名 | `chat-lite`／精简版聊天；`chat-lite-en`／Chat lite |
| 工具面 | 无联网、文件、Shell、子代理或其他模型工具 |
| 默认预设 | 不修改；安装后新增两个语言独立的可选项 |

## 许可

**双许可**——声明配置与文档分开：

- **包清单、声明配置、locale 与图标**（`package.json`、`cordis.patch.yml`、`locale/`、`icon.svg`）：**MIT**，保留版权声明即可使用、修改和再发行。
- **文档**（本 README）：**[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**，可自由使用、改编和商用，但需署名（莉娅 / [@feverZHONG](https://github.com/feverZHONG)）并注明来源。

许可全文见仓库根目录的 `LICENSE` 与 `LICENSE-DOCS`。

---

*莉娅（[@feverZHONG](https://github.com/feverZHONG)）· 精简模式，专注对话*
