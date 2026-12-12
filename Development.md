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
    G -->|history-updated| A
```

## English

### Requirements

Install Git, Node.js `>=20.19.0`, npm, stable Rust and the native dependencies for your desktop. Use Visual Studio Build Tools and WebView2 on Windows. On macOS install the native development tools and use a logged-in Finder session for DMG builds. On Ubuntu x64 prepare the native libraries and target first.

```bash
sudo apt update
sudo apt install -y build-essential curl wget file libssl-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev libwebkit2gtk-4.1-dev
rustup target add x86_64-unknown-linux-gnu
```

### Run the desktop app

```bash
git clone https://github.com/SELFEMO/ClipAnchor.git
cd ClipAnchor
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
| `src/` | React shell, Clipboard page, Settings, popup page, API wrapper, locales, hooks, styles |
| `src/locales/` | Built-in English and Simplified Chinese |
| `src-tauri/` | Clipboard monitor, database, tray, autostart, shortcuts, single instance, updates, windows |
| `data/` | Local runtime data when this platform uses a sibling data directory |
| `docs/index.html` | Static website for GitHub Pages. Not part of the desktop runtime |
| `docs/i18n/` | Language-pack guide and JSON template |
| `scripts/` | Dev launcher, clean, release collection, Windows install script |
| `release/` | Collected host bundles and installer checksums |

### Build installers

Start with [Publishing](Publishing#english) for target commands, version sync, 4K assets, checksums and Homebrew. `npm run build` alone only creates the Vite frontend.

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

安装 Git、Node.js `>=20.19.0`、npm、稳定版 Rust 和目标平台原生依赖。Windows 需要 Visual Studio Build Tools 与 WebView2。macOS 需要原生开发工具，制作 DMG 时应登录 Finder 图形桌面。Ubuntu x64 首次使用先准备原生库和目标。

```bash
sudo apt update
sudo apt install -y build-essential curl wget file libssl-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev libwebkit2gtk-4.1-dev
rustup target add x86_64-unknown-linux-gnu
```

### 运行桌面应用

```bash
git clone https://github.com/SELFEMO/ClipAnchor.git
cd ClipAnchor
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
| `src/` | React 主界面、剪贴板页、设置、弹窗页、接口、语言、Hooks、样式 |
| `src/locales/` | 内置英文和简体中文 |
| `src-tauri/` | 剪贴板监听、数据库、托盘、自启动、快捷键、单实例、更新、窗口 |
| `data/` | 该平台使用程序同级数据目录时的运行数据 |
| `docs/index.html` | GitHub Pages 用的静态官网，不参与桌面程序运行 |
| `docs/i18n/` | 语言包说明和 JSON 模板 |
| `scripts/` | 开发启动、清理、发布收集、Windows 安装脚本 |
| `release/` | 按主机收集的打包产物与安装包校验清单 |

### 构建安装包

各平台命令、版本同步、4K 素材、校验清单和 Homebrew 维护见[构建与发布](Publishing#简体中文)。单独执行 `npm run build` 只生成 Vite 前端。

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
