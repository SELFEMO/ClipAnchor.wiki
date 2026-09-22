# ClipAnchor · 剪贴锚

Portable, quiet, pinnable clipboard workspace for modern desktops.

便携、安静、可置顶的跨平台剪贴板工作台。

[Website](https://selfemo.github.io/ClipAnchor/) · [English README](https://github.com/SELFEMO/ClipAnchor/blob/main/README.md) · [简体中文 README](https://github.com/SELFEMO/ClipAnchor/blob/main/README.zh-CN.md) · [Releases](https://github.com/SELFEMO/ClipAnchor/releases)

ClipAnchor turns copied text, images, and files into calm desktop cards. Pin a snippet above your work, recall local history, protect favorites, and keep runtime data on this machine.

ClipAnchor（剪贴锚）会把复制的文本、图片和文件转成安静的桌面卡片。需要时置顶，稍后从本地历史复用，收藏重要内容，运行数据留在本机。

| | |
|---|---|
| Silent startup Lite mode | 开机静默轻量模式 |
| Local SQLite history | 本地 SQLite 历史 |
| JSON and CSV export | JSON 与 CSV 导出 |

> This project is still in active development. Before downloading, installing, or upgrading, read the release notes and back up important data.
>
> 本项目仍在持续迭代。下载、安装或升级前，请先阅读发行说明并备份重要数据。

## How this wiki is organized

The public site and this wiki share the same reading order:

| Page | What it answers |
|---|---|
| [Features](Features) | What ClipAnchor is built to do |
| [Workflow](Workflow) | How a copy becomes a pinned card, then a managed record |
| [Privacy](Privacy) | What stays local, and how sensitive text is filtered |
| [Download](Download) | Which package to install, including Homebrew and source builds |
| [FAQ](FAQ) | Short answers to the questions that come up first |

The handbook goes further:

| Page | What it answers |
|---|---|
| [Usage](Usage) | Popups, history, favorites, shortcuts, Lite mode |
| [Data](Data) | Where the database, settings, logs, and exports actually live |
| [Language packs](Language-packs) | How to add a language beyond English and Simplified Chinese |
| [Updates](Updates) | Startup checks, in-app install, and package selection |
| [Platforms](Platforms) | Windows, macOS, and Linux differences |
| [Development](Development) | Source layout, local run, and contribution notes |

## Designed around the real clipboard loop

Copying is fast. Finding, keeping, and reusing a clip usually is not. ClipAnchor adds a small desktop layer for the content that matters, then gets out of the way.

复制本身很快，找回、保留和再次使用并不总是顺手。ClipAnchor 为重要内容加一层轻量桌面工作区，平时尽量不打扰。

## Current verification

| Platform | Status | Notes |
|---|---|---|
| Windows x64 | Verified | Desktop, tray, clipboard, history, update, and CLI smoke tests passed. |
| Windows ARM64 | Pending | Needs a real-device package and runtime check. |
| macOS ARM64 | Verified | Apple Silicon APP/DMG smoke tests passed. |
| macOS x64 | Pending | Needs an Intel Mac package and runtime check. |
| Linux x64 | Verified | Ubuntu x64 launch, tray, clipboard, history, Lite-mode autostart, and core settings passed. Global shortcuts and popup-position controls are hidden. |
| Linux ARM64 | Pending | Needs an ARM64 Linux package and runtime check. |

Re-test long-running background behavior, Lite-mode autostart, installer handoff, and update delivery before publishing a new build.

## Built with

Rust, Tauri, and React. English and Simplified Chinese ship in the app. The product version is defined in `src-tauri/Cargo.toml`.

This project was implemented with AI-assisted programming. Before public or production use, review the code, test each target platform, and confirm third-party binary licenses.
