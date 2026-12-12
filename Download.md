# Download · 下载与安装

[English](#english) | [简体中文](#简体中文)

## English

Choose an asset from [GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases) or use the [website](https://selfemo.github.io/ClipAnchor/) to identify your platform. Check the release notes and [back up your active data folder](Data#english) before replacing a copy. See [Homebrew](#homebrew) if you already use a tap.

### Choose a package

| System | Typical asset | Notes |
|---|---|---|
| Windows x64 | `ClipAnchor_Windows_x64.exe` | NSIS installer. MSI builds may exist for manual install. In-app update uses the EXE. |
| macOS Apple Silicon | `ClipAnchor_macOS_arm64.dmg` | Not notarized. Intel Mac packages are not published. |
| Linux x64 | `ClipAnchor_Linux_x64.deb` or `.rpm` | Needs WebKitGTK, GTK 3, and Ayatana AppIndicator, or equivalents. ARM64 packages are not published. |

### macOS drag and drop

1. Open the DMG. The standalone `ClipAnchor_macOS_arm64.app` is a separate local build output. You only need the DMG for these steps.
2. Drag **ClipAnchor.app** on the left to **Applications** on the right. Wait for the copy to finish.
3. Eject the volume. Start ClipAnchor from Applications. This build lacks Developer ID signing and notarization. If Gatekeeper intervenes, verify the source and follow [Apple’s instructions](https://support.apple.com/en-us/102445).

![The local 1.0.1 Finder window. Drag the pinned-note icon to Applications.](assets/macos-dmg-install.png)

### Windows one-command install

For a manual install, open the NSIS EXE or an available MSI and follow the prompts. For a silent install, review the [installer script](https://github.com/SELFEMO/ClipAnchor/blob/main/scripts/install-windows.ps1) and run the following from the repository root in Command Prompt. Change the destination as required.

```cmd
powershell.exe -NoProfile -File scripts\install-windows.ps1 -Destination "D:\ClipAnchor" -Package "ClipAnchor_Windows_x64.exe"
```

The script accepts an EXE only. The default filename is `ClipAnchor_Windows_x64.exe`. It compares numeric versions across both `release-v` and `pre-release-v` tags. Failed lookups, a missing installer or manifest, or an ambiguous or mismatched SHA-256 entry stop installation. For a particular stable release, choose that asset manually.

### Linux system packages

Open the DEB on a Debian-family system or the RPM on an RPM-based system with the distribution’s package installer. Resolve the [runtime dependencies](Platforms#linux) before launching. Use a single installation channel to avoid opening an older copy.

### Homebrew

<a href="https://github.com/SELFEMO/homebrew-tap"><img src="https://raw.githubusercontent.com/SELFEMO/homebrew-tap/main/docs/assets/selfemo-brew-tap.svg" width="56" height="56" alt="SELFEMO Homebrew Tap"></a>

[SELFEMO Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) distributes stable ClipAnchor releases. Review the [macOS Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/clipanchor.rb) or [Linux Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb) before installing.

| Task | macOS · Apple Silicon | Linux · x86_64 |
|---|---|---|
| Install | `brew install --cask selfemo/tap/clipanchor` | `brew install selfemo/tap/clipanchor` |
| Upgrade | `brew upgrade --cask selfemo/tap/clipanchor` | `brew upgrade --formula selfemo/tap/clipanchor` |
| Uninstall | `brew uninstall --cask selfemo/tap/clipanchor` | `brew uninstall --formula selfemo/tap/clipanchor` |

You can register the tap first with `brew tap selfemo/tap`. Installing by full name trusts just that item. To grant [explicit trust](https://docs.brew.sh/Tap-Trust), use `brew trust --cask selfemo/tap/clipanchor` on macOS or `brew trust --formula selfemo/tap/clipanchor` on Linux.

- **macOS** — The app lacks Developer ID signing and notarization. The new cask preserves quarantine, so Gatekeeper may block the first launch. Verify the source and follow [Apple’s guidance](https://support.apple.com/en-us/102445).
- **Linux** — Install `libwebkit2gtk-4.1-0`, `libgtk-3-0` and `libayatana-appindicator3-1` or their distribution equivalents before launching.

#### Moving from selfemo/clipanchor

Quit ClipAnchor completely and back up the active data folder. On macOS this is `~/Library/Application Support/ClipAnchor`. On Linux keep the same `CLIPANCHOR_DATA_DIR` or its default `${XDG_DATA_HOME:-$HOME/.local/share}/ClipAnchor/data`.

1. Run `brew uninstall --cask selfemo/clipanchor/clipanchor` on macOS or `brew uninstall --formula selfemo/clipanchor/clipanchor` on Linux. **Do not use `--zap`**. It removes macOS data and login helper files.
2. Run `brew untap selfemo/clipanchor`, then use the install command above.
3. Open ClipAnchor and check history, settings, language packs, resources and launch at login.

### Check the installed version

Open **Settings → Version and updates**, or use the command for your installed location. Both `--version` and `-V` print the version and exit without starting the monitor.

| Platform | Command |
|---|---|
| Windows, in the app directory | `clipanchor.exe --version` |
| macOS, default Applications folder | `/Applications/ClipAnchor.app/Contents/MacOS/clipanchor --version` |
| Linux, on PATH | `clipanchor --version` |

### Build from source

If a package is unavailable, see [Development](Development#english) for prerequisites and [Publishing](Publishing#english) for build targets.

[Workflow](Workflow#english) · [Platforms](Platforms#english) · [Updates](Updates#english) · [Home](Home#english)

## 简体中文

请到 [GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases) 选择文件，也可通过[官网](https://selfemo.github.io/ClipAnchor/)识别平台。替换旧版前先看发行说明并[备份实际数据目录](Data#简体中文)。已经使用 Tap 的用户请先看 [Homebrew](#homebrew-1)。

### 选择安装包

| 系统 | 常见文件 | 说明 |
|---|---|---|
| Windows x64 | `ClipAnchor_Windows_x64.exe` | NSIS 安装包。本地构建仍可能生成 MSI，供手动安装。应用内更新使用 EXE。 |
| macOS Apple Silicon | `ClipAnchor_macOS_arm64.dmg` | 尚未公证。没有发布 Intel Mac 安装包。 |
| Linux x64 | `ClipAnchor_Linux_x64.deb` 或 `.rpm` | 需要 WebKitGTK、GTK 3 和 Ayatana AppIndicator，或发行版里的等价库。没有发布 ARM64 包。 |

### macOS 拖放安装

1. 打开 DMG。本地构建还会生成独立的 `ClipAnchor_macOS_arm64.app`。按以下步骤安装只需 DMG。
2. 将左侧的 **ClipAnchor.app** 拖到右侧的 **Applications（应用程序）**，等待复制完成。
3. 推出磁盘映像，从“应用程序”启动 ClipAnchor。当前构建未使用 Developer ID 签名，也未公证。如 Gatekeeper 拦截，请核实来源并查看 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。

![1.0.1 本地构建的 Finder 实际窗口。将左侧便签图标拖到右侧应用程序。](assets/macos-dmg-install.png)

### Windows 一条命令安装

手动安装可打开 NSIS EXE 或已有的 MSI，按提示操作。静默安装前请查看[安装脚本](https://github.com/SELFEMO/ClipAnchor/blob/main/scripts/install-windows.ps1)，在命令提示符中从仓库根目录执行下列命令，按需更换目标路径。

```cmd
powershell.exe -NoProfile -File scripts\install-windows.ps1 -Destination "D:\ClipAnchor" -Package "ClipAnchor_Windows_x64.exe"
```

脚本仅接受 EXE，默认文件名为 `ClipAnchor_Windows_x64.exe`。它在 `release-v` 和 `pre-release-v` 两类标签中比较数字版本。查询失败、缺少安装包或清单、SHA-256 条目不唯一或校验不符时都会停止安装。如需指定正式版，请在发布页手动选择对应资产。

### Linux 系统包

Debian 系发行版使用 DEB，采用 RPM 的发行版使用 RPM。用系统软件包安装器打开文件，启动前补齐[运行依赖](Platforms#linux-1)。请保持单一安装渠道，避免误开旧副本。

### Homebrew

<a href="https://github.com/SELFEMO/homebrew-tap"><img src="https://raw.githubusercontent.com/SELFEMO/homebrew-tap/main/docs/assets/selfemo-brew-tap.svg" width="56" height="56" alt="SELFEMO Homebrew Tap"></a>

[SELFEMO Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) 提供 ClipAnchor 正式版。安装前可查看对应的 [macOS Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/clipanchor.rb) 或 [Linux Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb)。

| 操作 | macOS · Apple Silicon | Linux · x86_64 |
|---|---|---|
| 安装 | `brew install --cask selfemo/tap/clipanchor` | `brew install selfemo/tap/clipanchor` |
| 升级 | `brew upgrade --cask selfemo/tap/clipanchor` | `brew upgrade --formula selfemo/tap/clipanchor` |
| 卸载 | `brew uninstall --cask selfemo/tap/clipanchor` | `brew uninstall --formula selfemo/tap/clipanchor` |

也可先执行 `brew tap selfemo/tap` 注册仓库。使用完整名称安装时，Homebrew 只信任该安装项。如需[显式授予信任](https://docs.brew.sh/Tap-Trust)，macOS 使用 `brew trust --cask selfemo/tap/clipanchor`，Linux 使用 `brew trust --formula selfemo/tap/clipanchor`。

- **macOS** — 应用尚未使用 Developer ID 签名，也未公证。新 Cask 保留隔离属性，Gatekeeper 可能阻止首次打开。请核实来源并参阅 [Apple 官方指引](https://support.apple.com/zh-cn/102445)。
- **Linux** — 启动前请安装 `libwebkit2gtk-4.1-0`、`libgtk-3-0` 和 `libayatana-appindicator3-1` 或发行版对应的等价库。

#### 从 selfemo/clipanchor 切换

完全退出 ClipAnchor，备份实际使用的数据目录。macOS 目录为 `~/Library/Application Support/ClipAnchor`。Linux 请保持原有 `CLIPANCHOR_DATA_DIR` 或其默认路径 `${XDG_DATA_HOME:-$HOME/.local/share}/ClipAnchor/data`。

1. macOS 执行 `brew uninstall --cask selfemo/clipanchor/clipanchor`，Linux 执行 `brew uninstall --formula selfemo/clipanchor/clipanchor`。**不要使用 `--zap`**，它会移除 macOS 用户数据和登录辅助程序文件。
2. 执行 `brew untap selfemo/clipanchor`，再使用上表中的安装命令。
3. 启动 ClipAnchor，检查历史记录、设置、语言包、资源和开机自启动。

### 查看已安装版本

可在**设置 → 版本与更新**查看，也可按实际安装位置使用下列命令。`--version` 与 `-V` 都会输出版本后立即退出，不启动监听。

| 平台 | 命令 |
|---|---|
| Windows，在程序目录中 | `clipanchor.exe --version` |
| macOS，默认应用程序目录 | `/Applications/ClipAnchor.app/Contents/MacOS/clipanchor --version` |
| Linux，已加入 PATH | `clipanchor --version` |

### 从源码构建

缺少适用安装包时，请先查看[开发环境](Development#简体中文)和[构建目标](Publishing#简体中文)。

[首次使用](Workflow#简体中文) · [平台差异](Platforms#简体中文) · [软件更新](Updates#简体中文) · [首页](Home#简体中文)
