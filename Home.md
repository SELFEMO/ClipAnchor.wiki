# ClipAnchor · 剪贴锚

[English](#english) | [简体中文](#简体中文)

<p align="center"><img src="assets/clipanchor-logo.png" alt="ClipAnchor · 剪贴锚" width="128" height="128"></p>

[Website · 官网](https://selfemo.github.io/ClipAnchor/) · [Source · 源码](https://github.com/SELFEMO/ClipAnchor) · [Releases · 下载](https://github.com/SELFEMO/ClipAnchor/releases) · [Issues · 反馈](https://github.com/SELFEMO/ClipAnchor/issues)

## English

**Keep a copied snippet in sight while you work.** Pin a card above your windows, search previous copies in local history, or favorite a record to keep it through routine cleanup. Text, images, files and folders are supported.

[Download and install](Download#english) · [Try your first card](Workflow#english) · [User guide](Usage#english) · [Troubleshooting](FAQ#english)

### Find a task

| I want to… | Start here |
|---|---|
| Decide which clips to save or show | [Features](Features#english) · [Settings](Settings#english) |
| Paste a saved snippet into another app on Windows or macOS | [Quick Entry](Usage#quick-entry) · [Mac permissions](Platforms#quick-entry-permissions) |
| Work with sensitive content or pause capture | [Privacy](Privacy#english) |
| Back up history or change computers | [Data and recovery](Data#english) |
| Add a language or repair a translation | [Language packs](Language-packs#english) |
| Check OS differences or choose an upgrade method | [Platforms](Platforms#english) · [Updates](Updates#english) |
| Work on the app or distribute a build | [Development](Development#english) · [Publishing](Publishing#english) |

### What was checked

The latest stable release is [v2.0.1](https://github.com/SELFEMO/ClipAnchor/releases/tag/release-v2.0.1). **v2.1.0 is in development.** Quick Entry, the macOS permission guide and the updated settings menus described here are part of that unreleased version.

The local v2.1.0 macOS ARM64 app and DMG were built. The standalone app and the copy inside the DMG passed strict code signature checks. First launch through Homebrew, permission handling and pasting into other apps still need verification. Windows and Linux builds and acceptance checks are pending.

| Target | Earlier build and runtime evidence |
|---|---|
| Windows x64 and ARM64 | `desktop:build:windows:all` succeeded and produced six installers in total. |
| Linux x64 and ARM64 | `desktop:build:linux:all` succeeded and produced four packages in total, one DEB and one RPM per architecture. |
| macOS ARM64 and x64 | Local app bundles and DMGs exist for both architectures. Only Apple Silicon has a recorded run. Testing on an Intel Mac is pending. |

**Earlier checks**

- Earlier builds produced Windows x86 installers and Linux portable directories for x64 and ARM64. These passed offline checks. This round did not cover them.
- Earlier versions passed desktop smoke checks on Windows x64 and Ubuntu x64. Those checks did not cover the 1.0.1 packages.
- On Apple Silicon, the local 1.0.1 app and DMG were built. Checks covered both copies of the app, their versions and icons, the Finder layout, the Applications link and the DMG checksum. Installation and launch were outside that check.

The [SELFEMO Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) offered v1.0.2 for Apple Silicon and Linux x64. The earlier checks did not cover installation, upgrade or migration through the Tap. Check the current [macOS Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/clipanchor.rb) or [Linux Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb) for supported versions and architectures.

[Workflow](Workflow#english) · [FAQ](FAQ#english) · [Home](Home#english)

## 简体中文

**把复制的内容钉在屏幕上，切换窗口也能看见。** 可以从本地历史找回之前复制的文本、图片、文件和文件夹。希望在日常清理后继续保留的记录，可以加入收藏。

[下载与安装](Download#简体中文) · [试用第一张卡片](Workflow#简体中文) · [使用指南](Usage#简体中文) · [常见问题](FAQ#简体中文)

### 按任务查找

| 我想做什么 | 从这里开始 |
|---|---|
| 选择哪些内容弹窗、哪些写入历史 | [功能特性](Features#简体中文) · [设置详解](Settings#简体中文) |
| 在 Windows 或 macOS 上将常用片段粘贴到其他应用 | [快捷键入](Usage#快捷键入) · [Mac 授权](Platforms#快捷键入授权) |
| 复制敏感内容前暂停监听 | [隐私保护](Privacy#简体中文) |
| 备份历史或迁移到新电脑 | [数据管理与恢复](Data#简体中文) |
| 添加语言或修复译文 | [扩展语言包](Language-packs#简体中文) |
| 了解系统差异或选择升级方式 | [平台差异](Platforms#简体中文) · [软件更新](Updates#简体中文) |
| 参与开发或制作发行包 | [开发指南](Development#简体中文) · [构建与发布](Publishing#简体中文) |

### 验证范围

最新正式版为 [v2.0.1](https://github.com/SELFEMO/ClipAnchor/releases/tag/release-v2.0.1)。**v2.1.0 仍在开发，尚未发布。** 本手册介绍的快捷键入、macOS 授权引导和新版设置下拉菜单属于 v2.1.0。

本机已构建 v2.1.0 的 macOS ARM64 应用和 DMG，独立应用与镜像内的应用均通过严格代码验签。Homebrew 首次启动、实际授权及跨应用粘贴仍待验收。Windows 和 Linux 尚待构建与验收。

| 平台 | 历史构建与运行记录 |
|---|---|
| Windows x64 和 ARM64 | `desktop:build:windows:all` 构建通过，共生成 6 个安装包。 |
| Linux x64 和 ARM64 | `desktop:build:linux:all` 构建通过，每种架构各生成 1 个 DEB 和 1 个 RPM，共 4 个包。 |
| macOS ARM64 和 x64 | 两种架构均有本地 APP 和 DMG 产物。仅 Apple Silicon 有运行记录，Intel Mac 仍待真机验证。 |

**历史验证记录**

- Windows x86 安装包和 Linux x64、ARM64 便携目录此前已完成构建和离线检查，本轮未覆盖。
- Windows x64 和 Ubuntu x64 上的历史版本通过了桌面冒烟检查，当时未验证这两个平台的 1.0.1 安装包。
- macOS Apple Silicon 曾在本机构建 1.0.1 独立应用和 DMG，核对了两份应用的版本、图标、Finder 布局、应用程序快捷入口和 DMG 校验值。该次检查未安装或启动应用。

[SELFEMO Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) 曾提供 Apple Silicon 和 Linux x64 的 v1.0.2 配方。当时未验证通过 Tap 安装、升级和迁移。当前可用版本和架构请查看 [macOS Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/clipanchor.rb) 或 [Linux Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb)。

[首次使用](Workflow#简体中文) · [常见问题](FAQ#简体中文) · [首页](Home#简体中文)
