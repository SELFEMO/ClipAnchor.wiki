# Development · 开发指南

[English](#english) | [简体中文](#简体中文)

```mermaid
flowchart TD
    A["React · 主窗口与卡片"] --> B["src/api.js · Tauri IPC"]
    B --> C["Rust commands · 命令"]
    C --> D["AppState · 共享状态"]
    D --> E["Clipboard monitor · 剪贴板监听"]
    E --> F["Privacy checks · 隐私过滤"]
    F --> G["SQLite and resources · 历史与资源"]
    F --> H["Popup windows · 弹窗"]
    D --> I["Tray and autostart · 托盘与自启动"]
    D --> J["Updates and verification · 更新与校验"]
    D --> K["Quick Entry · 快捷键入"]
    K --> L["Recent text and saved snippets · 最近文本与常用片段"]
    L --> M["Paste selection into the original field · 将所选文本粘贴回原输入框"]
    G -->|history-updated| A
```

## English

### Requirements

This guide covers the **unreleased v2.1.0 source**. See [Home](Home#what-was-checked) for current build results. Install Git, npm, stable Rust and a Node.js version supported by the locked Vite release (`^20.19.0 || >=22.12.0`). For installation commands, see the Windows build tools and Linux installer sections of `README.md` in your checkout.

- **Windows** requires WebView2, Visual Studio Build Tools with C++ and the Windows SDK. Install the Rust MSVC target and MSVC tools for each requested architecture. Add NASM for x86 and `clang-cl` for ARM64. NASM is optional for x64. To inspect installers on the build host, put the full 7-Zip installation (`7z.exe`) on `PATH` and enable JScript in Windows Script Host so `cscript.exe` can read MSI metadata through Windows Installer COM.
- **macOS** requires the native development tools and a logged-in Finder session for DMG builds.
- **GNU/Linux** requires a native build toolchain, `pkg-config` and development libraries for GTK 3, WebKitGTK 4.1, Ayatana AppIndicator, librsvg and D-Bus. Collecting DEB and RPM packages requires binutils, dpkg, tar, rpm, rpm2cpio and cpio.
- **Linux ARM64** uses the `aarch64-unknown-linux-gnu` target. To cross-compile from Ubuntu amd64, also run `bash scripts/prepare-linux-arm64.sh` once as a regular user to prepare the compiler and target libraries. Native ARM64 hosts use their own libraries and skip this script.

### Run the desktop app

```bash
git clone https://github.com/SELFEMO/ClipAnchor.git
cd ClipAnchor
```

Before installing dependencies, select the branch or tag for your version. A clone starts on the default branch. Check that its `package.json` lists the scripts you need. The default branch and older releases may lack `desktop:build:windows:all` or `desktop:build:linux:all`.

```bash
npm install --registry=https://registry.npmmirror.com
npm run desktop:dev
```

Run project commands from the directory containing `package.json` and `src-tauri/`. The desktop launcher starts Vite and Tauri together, switching both to a free loopback port if necessary. `npm run dev` serves only the web UI. The Rust registry uses the sparse index. For a clean start, `npm run clean` removes `node_modules/` and `src-tauri/target/` and retains lockfiles. Reinstall before starting again.

### How a copy reaches the UI

The Rust entry point handles version-only requests before desktop startup. `AppState::new` resolves storage and loads settings. Tauri registers commands and initializes the tray, single-instance handling, database and clipboard monitor. The monitor applies capture and privacy rules, then handles history and popup creation according to the two switches. A successful history write emits `history-updated`, which refreshes the React list. The main window and popup views share one frontend entry.

### Layout

| Path | Role |
|---|---|
| `src/index.html` | Vite entry. Production emits `dist/index.html` for the main window and popups |
| `src/` | React shell, Clipboard, Favorites, Quick Entry, Settings, clipboard cards, Quick Entry panel, macOS permission guide, API wrapper, locales, hooks and styles |
| `src/locales/` | Built-in English and Simplified Chinese |
| `src-tauri/` | Clipboard monitor, database, tray, autostart, shortcuts, native Quick Entry on Windows and macOS, single instance, updates and windows |
| `data/` | Local runtime data when this platform uses a sibling data directory |
| `docs/index.html` | Static website for GitHub Pages. Not part of the desktop runtime |
| `docs/i18n/` | Language-pack guide and JSON template |
| `scripts/` | Dev launcher, cleanup, release collection, portable packaging and Windows installation |
| `release/` | Installers and macOS app bundles collected for the host or explicit targets. Windows and Linux collectors print each installer’s SHA-256 in the current build log |
| `portable/ClipAnchor/` | Default portable output after a regular host build |
| `release/portable/` | Default parent directory for portable packages prepared with an explicit Linux `--target` |

### Build installers

See [Publishing](Publishing#english) for target commands, portable packaging, version sync, 4K assets, GitHub release asset verification and Homebrew. `npm run build` alone only creates the Vite frontend.

### Contributing

1. Fork the [source repository](https://github.com/SELFEMO/ClipAnchor) and use a focused branch. Keep the Wiki checkout separate.
2. Update both built-in locales together. When English keys change, check how [extension packs](Language-packs#english) handle additions, edits and removals.
3. Review the diff and verify the behavior on the platforms you claim. Describe scope, actual checks and remaining gaps in your pull request.

Example commit subjects

```text
feat: add clipboard filter
fix: preserve manually edited translations
docs: improve language-pack guide
```

### Issues

Include the OS, app version, installation channel, steps, expected and actual result, and sanitized logs. For layout problems attach a redacted screenshot. Never share clipboard text, tokens or private paths.

The project uses AI-assisted development and the [Apache 2.0 license](https://github.com/SELFEMO/ClipAnchor/blob/main/LICENSE). Review code and third-party licensing before distribution.

[Publishing](Publishing#english) · [Language packs](Language-packs#english) · [FAQ](FAQ#english) · [Home](Home#english)

## 简体中文

### 环境

本页对应**尚未发布的 v2.1.0 开发版源码**。当前构建结果见[首页](Home#验证范围)。安装 Git、npm、稳定版 Rust 和符合当前锁定版 Vite 要求的 Node.js（`^20.19.0 || >=22.12.0`）。具体安装命令见所选源码版本的 `README.zh-CN.md` 中的“Windows 构建工具”和“Linux 安装包构建”。

- **Windows** 需要 WebView2、含 C++ 组件的 Visual Studio Build Tools 和 Windows SDK。按目标架构安装对应的 Rust MSVC 目标和 MSVC 工具。x86 另需 NASM，ARM64 另需 `clang-cl`，x64 可选装 NASM。构建机核验安装包还需将完整 7-Zip 的 `7z.exe` 加入 `PATH`，并在 Windows Script Host 中启用 JScript，以便 `cscript.exe` 通过 Windows Installer COM 读取 MSI 元数据。
- **macOS** 需要原生开发工具，制作 DMG 时应登录 Finder 图形桌面。
- **GNU/Linux** 需要本机编译工具链、`pkg-config` 以及 GTK 3、WebKitGTK 4.1、Ayatana AppIndicator、librsvg 和 D-Bus 开发库。收集 DEB 和 RPM 还需 binutils、dpkg、tar、rpm、rpm2cpio 和 cpio。
- **Linux ARM64** 使用 `aarch64-unknown-linux-gnu` 目标。在 Ubuntu amd64 上交叉编译时，还需以普通用户身份执行一次 `bash scripts/prepare-linux-arm64.sh`，准备交叉编译器和目标库。ARM64 原生构建直接使用本机库，跳过此脚本。

### 运行桌面应用

```bash
git clone https://github.com/SELFEMO/ClipAnchor.git
cd ClipAnchor
```

克隆后默认位于仓库的默认分支。安装依赖前，先切换到所需版本的分支或标签，核对该版本 `package.json` 中的脚本。默认分支和旧版源码可能没有 `desktop:build:windows:all` 或 `desktop:build:linux:all`。

```bash
npm install --registry=https://registry.npmmirror.com
npm run desktop:dev
```

项目命令在同时包含 `package.json` 与 `src-tauri/` 的仓库根目录执行。桌面启动器会同时启动 Vite 和 Tauri，必要时让两者共同切换到可用的回环端口。`npm run dev` 仅提供网页前端。Rust 依赖使用 sparse 索引。需要清理时，`npm run clean` 会删除 `node_modules/` 和 `src-tauri/target/` 并保留锁文件，之后需要重新安装依赖。

### 一次复制如何到达界面

Rust 入口会在桌面程序启动前处理版本查询。`AppState::new` 解析存储路径并加载设置。Tauri 注册命令，初始化托盘、单实例逻辑、数据库和剪贴板监听。监听服务执行捕获类型与隐私过滤，再根据两个开关分别处理历史和弹窗。历史写入成功后发出 `history-updated` 事件，React 刷新列表。主窗口和弹窗共用一个前端入口。

### 目录

| 路径 | 作用 |
|---|---|
| `src/index.html` | Vite 入口。构建后输出 `dist/index.html`，供主窗口和弹窗加载 |
| `src/` | React 主界面、剪贴板、收藏夹、快捷键入、设置、剪贴板卡片、快捷键入浮窗、macOS 授权引导、接口、语言、Hooks、样式 |
| `src/locales/` | 内置英文和简体中文 |
| `src-tauri/` | 剪贴板监听、数据库、托盘、自启动、快捷键、Windows 和 macOS 原生快捷键入、单实例、更新、窗口 |
| `data/` | 该平台使用程序同级数据目录时的运行数据 |
| `docs/index.html` | GitHub Pages 用的静态官网，不参与桌面程序运行 |
| `docs/i18n/` | 语言包说明和 JSON 模板 |
| `scripts/` | 开发启动、清理、发布收集、便携打包和 Windows 安装脚本 |
| `release/` | 按宿主架构或指定目标收集的安装包及 macOS 应用包。Windows 和 Linux 收集脚本在本轮构建日志中逐包输出 SHA-256 |
| `portable/ClipAnchor/` | 普通宿主构建后打包便携版的默认输出目录 |
| `release/portable/` | Linux 便携打包显式指定 `--target` 时各架构输出目录的默认上级目录 |

### 构建安装包

各平台命令、便携打包、版本同步、4K 素材、GitHub 发布资产核验和 Homebrew 维护见[构建与发布](Publishing#简体中文)。单独执行 `npm run build` 只生成 Vite 前端。

### 参与修改

1. Fork [源码仓库](https://github.com/SELFEMO/ClipAnchor)，使用范围明确的分支。Wiki 独立维护。
2. 同步修改两份内置语言。英文键变化时，检查[扩展语言包](Language-packs#简体中文)对新增、变更和删除的处理。
3. 审阅改动，在声明支持的平台上核对相关行为。提交 Pull Request 时写明范围、实际验证结果和仍待验证的事项。

提交标题示例

```text
feat: add clipboard filter
fix: preserve manually edited translations
docs: improve language-pack guide
```

### 提交问题

请提供操作系统、软件版本、安装渠道、操作步骤、预期结果、实际结果与脱敏日志。界面问题可附脱敏截图，请勿提供剪贴板正文、令牌或私人路径。

项目使用 AI 辅助开发，采用 [Apache 2.0 许可证](https://github.com/SELFEMO/ClipAnchor/blob/main/LICENSE)。分发前请审阅代码与第三方许可。

[构建与发布](Publishing#简体中文) · [扩展语言包](Language-packs#简体中文) · [常见问题](FAQ#简体中文) · [首页](Home#简体中文)
