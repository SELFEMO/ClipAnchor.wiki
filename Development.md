# Development

Build and change ClipAnchor from the source repository: [github.com/SELFEMO/ClipAnchor](https://github.com/SELFEMO/ClipAnchor).

从源码构建和修改 ClipAnchor。仓库：[github.com/SELFEMO/ClipAnchor](https://github.com/SELFEMO/ClipAnchor)。

The product version is set only in `src-tauri/Cargo.toml`. Installers inherit it. npm package files are synced from it.

产品版本只写在 `src-tauri/Cargo.toml`。安装包继承这个版本，npm 的版本号也从这里同步。

## English

### Requirements

- Git
- Node.js and npm. The repository asks for Node `>=20.19.0`
- Rust toolchain
- Tauri's platform libraries
- Windows: Microsoft Visual Studio Build Tools and WebView2 Runtime
- macOS or Linux: the native packaging tools for that host

### Run the desktop app

```bash
git clone https://github.com/SELFEMO/ClipAnchor.git
cd ClipAnchor
npm install
npm run desktop:dev
```

Run `npm install` and `npm run desktop:dev` inside the cloned `ClipAnchor` directory. The parent directory has no `package.json`.

`desktop:dev` starts Vite and the Tauri shell. `npm run dev` is the web frontend only.

The dev launcher tries the configured loopback port, then picks another free one if that port is reserved, busy, or refused. Vite and Tauri are pointed at the same address.

`.cargo/config.toml` selects the sparse crates index used for Rust dependencies.

For a clean dependency and build cache, keeping lockfiles:

```bash
npm run clean
```

### Build installers

```bash
npm run desktop:build
```

Host-specific scripts:

```bash
npm run desktop:build:windows-x64
npm run desktop:build:macos-arm64
npm run desktop:build:macos-x64
npm run desktop:build:linux-x64
```

On Ubuntu, before the first Linux x64 build:

```bash
sudo apt update
sudo apt install -y build-essential curl wget file libssl-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev libwebkit2gtk-4.1-dev
rustup target add x86_64-unknown-linux-gnu
npm run desktop:build:linux-x64
```

On an Apple Silicon Mac, before the first ARM64 build:

```bash
rustup target add aarch64-apple-darwin
npm run desktop:build:macos-arm64
```

Tauri writes bundles under `src-tauri/target/release/bundle/`, or `src-tauri/target/<target-triple>/release/bundle/` for a named target. Project scripts then copy distributable files into the repository `release/` folder.

Linux produces DEB and RPM. Windows produces NSIS and MSI. macOS produces APP and DMG. Create macOS DMG files on macOS. Sign and notarize them before public distribution.

Collected names look like:

```text
ClipAnchor_Windows_x64.exe
ClipAnchor_Windows_x64.msi
ClipAnchor_macOS_arm64.dmg
ClipAnchor_Linux_x64.deb
ClipAnchor_Linux_x64.rpm
```

The actual set depends on the host OS, CPU, and the Tauri bundler that is installed.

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
| `release/` | Installers and portable archives after a build |

### Contributing

1. Fork and use a focused branch.
2. Install dependencies and confirm `desktop:dev` starts.
3. Keep English and Simplified Chinese message keys in sync.
4. When UI copy changes, update both built-in language files.
5. After adding or changing English keys, check extension-pack incremental updates. See [Language packs](Language-packs).
6. Run the project's build, format, and static checks before you commit.
7. Open a pull request with the change and how you verified it.

Commit style:

```text
feat: add clipboard filter
fix: preserve manually edited translations
docs: improve language-pack guide
```

This repository was written with AI-assisted programming. Review the diff, and test clipboard capture, popups, history, autostart, installers, and updates on the platforms you claim.

### Issues

Include the OS version, ClipAnchor version, steps, expected result, actual result, and sanitized logs. Add a screenshot when the layout is the bug. Do not paste clipboard body text, tokens, or private paths.

License: Apache License 2.0. See `LICENSE` in the repository root.

## 简体中文

### 环境

- Git
- Node.js 与 npm。仓库要求 Node `>=20.19.0`
- Rust 工具链
- Tauri 在该平台需要的库
- Windows：Microsoft Visual Studio Build Tools 和 WebView2 Runtime
- macOS 或 Linux：该主机上的原生打包工具

### 运行桌面应用

```bash
git clone https://github.com/SELFEMO/ClipAnchor.git
cd ClipAnchor
npm install
npm run desktop:dev
```

在克隆出来的 `ClipAnchor` 目录里执行。上一级目录没有 `package.json`。

`desktop:dev` 会同时拉起 Vite 和 Tauri 桌面壳。`npm run dev` 只有网页前端。

开发启动器会先试配置好的回环端口。端口被系统保留、占用或拒绝时，再选一个空闲端口，并让 Vite 与 Tauri 使用同一个地址。

`.cargo/config.toml` 指定解析 Rust 依赖时使用的 sparse 索引。

需要清掉依赖和构建缓存、同时保留 lockfile 时：

```bash
npm run clean
```

### 构建安装包

```bash
npm run desktop:build
```

按主机区分的脚本：

```bash
npm run desktop:build:windows-x64
npm run desktop:build:macos-arm64
npm run desktop:build:macos-x64
npm run desktop:build:linux-x64
```

Ubuntu 上第一次构建 Linux x64 之前：

```bash
sudo apt update
sudo apt install -y build-essential curl wget file libssl-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev libwebkit2gtk-4.1-dev
rustup target add x86_64-unknown-linux-gnu
npm run desktop:build:linux-x64
```

Apple Silicon 的 Mac 上第一次构建 ARM64 之前：

```bash
rustup target add aarch64-apple-darwin
npm run desktop:build:macos-arm64
```

Tauri 把安装包写到 `src-tauri/target/release/bundle/`。指定 target 时写到 `src-tauri/target/<target-triple>/release/bundle/`。项目脚本再把可分发文件收集到仓库根目录的 `release/`。

Linux 产出 DEB 和 RPM。Windows 产出 NSIS 和 MSI。macOS 产出 APP 和 DMG。DMG 要在 macOS 上生成，公开分发前完成签名和公证。

收集后的文件名类似：

```text
ClipAnchor_Windows_x64.exe
ClipAnchor_Windows_x64.msi
ClipAnchor_macOS_arm64.dmg
ClipAnchor_Linux_x64.deb
ClipAnchor_Linux_x64.rpm
```

实际有哪些文件，取决于主机系统、CPU 和已安装的 Tauri 打包器。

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
| `release/` | 构建后的安装包和便携包 |

### 参与修改

1. Fork，并使用范围明确的分支。
2. 安装依赖，确认 `desktop:dev` 能启动。
3. 让英文和简体中文的文案键保持同步。
4. 界面文案有改动时，两份内置语言一起改。
5. 新增或修改英文键之后，检查扩展语言包的增量更新。见 [语言包](Language-packs)。
6. 提交前运行仓库里的构建、格式和静态检查。
7. 发起 Pull Request，写清改了什么、如何验证。

提交说明风格：

```text
feat: add clipboard filter
fix: preserve manually edited translations
docs: improve language-pack guide
```

这个仓库使用了 AI 辅助编程。请审阅 diff，并在你声称支持的平台上测试剪贴板捕获、弹窗、历史、自启动、安装包和更新。

### 提交问题

请写上操作系统版本、ClipAnchor 版本、步骤、期望结果、实际结果，以及脱敏后的日志。界面问题附上截图。不要粘贴剪贴板正文、令牌或私人路径。

许可证：Apache License 2.0。正文见仓库根目录的 `LICENSE`。
