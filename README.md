# QuickLocalization

External Chinese localization loader, incremental pack updater, and untranslated mod auditor for **Pathfinder: Wrath of the Righteous** (UMM & Owlcat mods).

> This repository serves as the lightweight release mirror for **ModFinder**. Source code, Chinese localization packs, and full documentation live in the main repository: [nixgnot/WOTR-CONTENTS-MODS-CN](https://github.com/nixgnot/WOTR-CONTENTS-MODS-CN).

### Installing v1.7.1

Install [QuickLocalization-1.7.1.zip](https://github.com/NoFires/QuickLocalization/releases/download/v1.7.1/QuickLocalization-1.7.1.zip) with ModFinder or Unity Mod Manager. Use the in-game updater or get the [optional offline translation pack](https://github.com/nixgnot/WOTR-CONTENTS-MODS-CN/releases/tag/v1.7.1) from the main repository. Back up and compare existing files before merging an offline pack.

### Features
- **ModMenu and ModKit** — Update ModMenu for save warnings and each mod for its own options. Includes support for custom ModKit checkboxes in Expanded Content and Levelable Aivu.
- **UMM settings in Chinese** — Update the matching TTT packs and open the Base, Reworks or Flanking settings in Simplified Chinese. [Rule reference](https://github.com/nixgnot/WOTR-CONTENTS-MODS-CN#tabletoptweaks-base)
- **External Localization Loading**: Loads regular `MultiLocaleString` and TTT `SimpleName`-mapped JSON packs without modifying original mods.
- **Incremental Auto-Update**: Checks and downloads updated Chinese localization packs directly from `nixgnot/WOTR-CONTENTS-MODS-CN` with SHA256 diffing, atomic UTF-8 replacement, and mirror fallback.
- **Untranslated Mod Detection & Feedback**: Scans installed UMM and Owlcat mods (disk & embedded resources), matches them against the repository, and provides a toggleable runtime English-text recorder to export Markdown summaries and ready-to-translate JSON templates.
- **Safe Upgrades**: Release archives contain only `Info.json`, `QuickLocalization.dll`, and `config.json`, preserving your `Localization/`, `TTTLocalization/`, `Settings.xml`, and `Feedback/` directories on update.

---

# QuickLocalization（正义之怒外挂汉化工具）

面向《开拓者：正义之怒》的外挂式 Mod 汉化加载、增量更新与未汉化检测工具。源码、汉化文本与完整文档见主仓库：[nixgnot/WOTR-CONTENTS-MODS-CN](https://github.com/nixgnot/WOTR-CONTENTS-MODS-CN)。

### 安装 v1.7.1

通过 ModFinder 或 UMM 安装[本体](https://github.com/NoFires/QuickLocalization/releases/download/v1.7.1/QuickLocalization-1.7.1.zip)。在游戏内按 `Ctrl+F10` 检查更新，也可从[汉化库](https://github.com/nixgnot/WOTR-CONTENTS-MODS-CN/releases/tag/v1.7.1)获取离线汉化包。手动合并前请备份并核对同名文件。

在“生效译文”页可搜索键、译文和来源。个人补丁放在 `Mods/QuickLocalization/Custom`，重载后优先生效。空白译文会跳过，自动更新会保留本地修改。手动确认覆盖时会备份原文件。

### 主要功能
- **游戏选项 → 模组**。更新 ModMenu 包补齐存档依赖提示，各 MOD 的设置需另更新对应汉化包。UMM 内也支持 Expanded Content 和 Levelable Aivu 的 ModKit 复选框。
- **UMM 设置菜单汉化**。选择简体中文，更新对应汉化包后打开 TTT 的 Base、Reworks 或 Flanking 设置。改动规则后需重启游戏。主库提供按菜单分类的 [578 条规则对照](https://github.com/nixgnot/WOTR-CONTENTS-MODS-CN#tabletoptweaks-base)。
- **外挂加载与热重载**：无需修改原 Mod，支持标准 `MultiLocaleString` 与 TTT `SimpleName` 动态重映射（O(N+M) 索引优化），支持切换语言及蓝图加载后自动覆盖。
- **汉化包增量更新与本体自检**：支持基于 SHA256 哈希的精确差分更新、镜像故障转移、启动自动检查更新及可选启动静默自动更新。
- **未汉化 Mod 检测与反馈导出**：结合静态扫描（含 DLL 嵌入资源）与运行时追踪识别已安装 Mod 的汉化状态；提供「记录未汉化文本（用于反馈）」开关，可一键复制 Markdown 反馈摘要或导出待翻译 JSON 模板。
- **无损覆盖升级**：通过 ModFinder 或 UMM 覆盖升级时仅替换核心插件文件，不会覆盖本地 `Localization/`、`TTTLocalization/`、`Settings.xml` 与 `Feedback/` 目录。
