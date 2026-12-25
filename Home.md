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
| Work with sensitive content or pause capture | [Privacy](Privacy#english) |
| Back up history or change computers | [Data and recovery](Data#english) |
| Add a language or repair a translation | [Language packs](Language-packs#english) |
| Check OS differences or choose an upgrade method | [Platforms](Platforms#english) · [Updates](Updates#english) |
| Work on the app or distribute a build | [Development](Development#english) · [Publishing](Publishing#english) |

### What was checked

This handbook describes **v2.0.1**. The latest stable release at the time of writing is [release-v1.0.2](https://github.com/SELFEMO/ClipAnchor/releases/tag/release-v1.0.2). Check [Releases](https://github.com/SELFEMO/ClipAnchor/releases) for available downloads. A successful local build alone does not verify installation, launch or upgrade.

| Target | Current build and runtime evidence |
|---|---|
| Windows x64 and ARM64 | `desktop:build:windows:all` succeeded and produced six installers in total. |
| Linux x64 and ARM64 | `desktop:build:linux:all` succeeded and produced four packages in total, one DEB and one RPM per architecture. |
| macOS ARM64 and x64 | Local app bundles and DMGs exist for both architectures. Only Apple Silicon has a recorded run. Testing on an Intel Mac is pending. |

**Earlier checks**

- Earlier builds produced Windows x86 installers and Linux portable directories for x64 and ARM64. These passed offline checks. This round did not cover them.
- Earlier versions passed desktop smoke checks on Windows x64 and Ubuntu x64. Those checks did not cover the 1.0.1 packages.
- On Apple Silicon, the local 1.0.1 app and DMG were built. Checks covered both copies of the app, their versions and icons, the Finder layout, the Applications link and the DMG checksum. Installation and launch were outside that check.

The [SELFEMO Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) lists v1.0.2 for Apple Silicon and Linux x64. Check the current [macOS Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/clipanchor.rb) or [Linux Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb) for supported versions and architectures. Installation, upgrade and migration through the Tap remain unverified here.

[Workflow](Workflow#english) · [FAQ](FAQ#english) · [Home](Home#english)

## 简体中文

**把复制的内容钉在屏幕上，切换窗口也能看见。** 可以从本地历史找回之前复制的文本、图片、文件和文件夹。希望在日常清理后继续保留的记录，可以加入收藏。

[下载与安装](Download#简体中文) · [试用第一张卡片](Workflow#简体中文) · [使用指南](Usage#简体中文) · [常见问题](FAQ#简体中文)

### 按任务查找

| 我想做什么 | 从这里开始 |
|---|---|
| 选择哪些内容弹窗、哪些写入历史 | [功能特性](Features#简体中文) · [设置详解](Settings#简体中文) |
| 复制敏感内容前暂停监听 | [隐私保护](Privacy#简体中文) |
| 备份历史或迁移到新电脑 | [数据管理与恢复](Data#简体中文) |
| 添加语言或修复译文 | [扩展语言包](Language-packs#简体中文) |
| 了解系统差异或选择升级方式 | [平台差异](Platforms#简体中文) · [软件更新](Updates#简体中文) |
| 参与开发或制作发行包 | [开发指南](Development#简体中文) · [构建与发布](Publishing#简体中文) |

### 验证范围

本手册对应 **v2.0.1**。撰写时最新正式版为 [release-v1.0.2](https://github.com/SELFEMO/ClipAnchor/releases/tag/release-v1.0.2)，可下载的安装包以 [Releases](https://github.com/SELFEMO/ClipAnchor/releases) 为准。本地构建通过不能证明安装、启动或升级已通过验证。

| 平台 | 本轮构建与已有运行记录 |
|---|---|
| Windows x64 和 ARM64 | `desktop:build:windows:all` 构建通过，共生成 6 个安装包。 |
| Linux x64 和 ARM64 | `desktop:build:linux:all` 构建通过，每种架构各生成 1 个 DEB 和 1 个 RPM，共 4 个包。 |
| macOS ARM64 和 x64 | 两种架构均有本地 APP 和 DMG 产物。仅 Apple Silicon 有运行记录，Intel Mac 仍待真机验证。 |

**历史验证记录**

- Windows x86 安装包和 Linux x64、ARM64 便携目录此前已完成构建和离线检查，本轮未覆盖。
- Windows x64 和 Ubuntu x64 上的历史版本通过了桌面冒烟检查，当时未验证这两个平台的 1.0.1 安装包。
- macOS Apple Silicon 曾在本机构建 1.0.1 独立应用和 DMG，核对了两份应用的版本、图标、Finder 布局、应用程序快捷入口和 DMG 校验值。该次检查未安装或启动应用。

[SELFEMO Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) 已提供 Apple Silicon 和 Linux x64 的 v1.0.2 配方。当前可用版本和架构请查看 [macOS Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/clipanchor.rb) 或 [Linux Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb)。本次未验证通过 Tap 安装、升级和迁移。

[首次使用](Workflow#简体中文) · [常见问题](FAQ#简体中文) · [首页](Home#简体中文)
