# Download · 下载与安装

[English](#english) | [简体中文](#简体中文)

## English

Choose an asset from [GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases) or use the [website](https://selfemo.github.io/ClipAnchor/) to identify your platform. Check the release notes and [back up your active data folder](Data#english) before replacing a copy. See [Homebrew](#homebrew) if you already use a tap.

### Choose a package

The latest stable version is [v2.0.1](https://github.com/SELFEMO/ClipAnchor/releases/tag/release-v2.0.1). The v2.1.0 [Quick Entry](Usage#quick-entry) feature is still in development and is absent from these downloads.

The table shows what the **v2.0.1 source** can build. Choose a file that actually appears under the release you want. For example, [release-v1.0.2](https://github.com/SELFEMO/ClipAnchor/releases/tag/release-v1.0.2) includes both macOS DMGs and only x64 packages for Windows and Linux. Its Homebrew recipes cover Apple Silicon and Linux x64.

| System | Architecture | Package to choose |
|---|---|---|
| Windows | `x64` and `arm64` by default, `x86` optional | For each architecture, choose the NSIS `ClipAnchor_Windows_<arch>.exe` or a manual installer ending in `_en-US.msi` or `_zh-CN.msi`. In-app updates require the EXE. |
| macOS | Apple Silicon or Intel | Use `ClipAnchor_macOS_arm64.dmg` for Apple Silicon or `ClipAnchor_macOS_x64.dmg` for Intel. |
| Linux | `x64` or `arm64` | Choose `ClipAnchor_Linux_<arch>.deb` or `ClipAnchor_Linux_<arch>.rpm` for your [distribution](#linux-system-packages). |

### macOS drag and drop

1. Open the DMG for your Mac. The standalone `.app` is a separate local build output. You only need the DMG for these steps.
2. Drag **ClipAnchor.app** on the left to **Applications** on the right. Wait for the copy to finish.
3. Eject the volume. Start ClipAnchor from Applications. This build lacks Developer ID signing and notarization. If Gatekeeper intervenes, verify the source and follow [Apple’s instructions](https://support.apple.com/en-us/102445).

![The local 1.0.1 Finder window. Drag the pinned-note icon to Applications.](assets/macos-dmg-install.png)

### Windows one-command install

For a manual install, open the matching NSIS EXE or MSI and follow the prompts. For a silent **first install**, use the local `scripts\install-windows.ps1` from the **v2.0.1 source**. The script on `main` may differ. From the repository root in Command Prompt (`cmd.exe`), invoke the PowerShell script with your chosen destination.

```cmd
powershell.exe -NoProfile -File scripts\install-windows.ps1 -Destination "D:\ClipAnchor"
```

Omit `-Package` to select the EXE for the native Windows architecture from the highest stable `release-vX.Y.Z` version. If supplied, the filename must match exactly, including case, such as `-Package "ClipAnchor_Windows_arm64.exe"` on ARM64. The script stops if it cannot find a unique matching EXE or verify the download against the GitHub asset’s SHA-256 digest. It never switches architectures or selects an MSI.

`-Destination` sets the installation folder only. The script does not create the `ClipAnchor.portable` marker. See [Data](Data#english) for portable layouts.

### Linux system packages

On the target GNU/Linux system, run `uname -m`. Choose **x64** for `x86_64` or **ARM64** for `aarch64`. Download the matching package if the release lists it. In the download directory, compare `sha256sum ./ClipAnchor_Linux_x64.deb` (substitute your filename) with the GitHub SHA-256 for that asset. Stop if the digest is missing or differs.

| Package manager | Install on x64 | Install on ARM64 | Uninstall |
|---|---|---|---|
| APT | `sudo apt install ./ClipAnchor_Linux_x64.deb` | `sudo apt install ./ClipAnchor_Linux_arm64.deb` | `sudo apt remove clip-anchor` |
| DNF | `sudo dnf install ./ClipAnchor_Linux_x64.rpm` | `sudo dnf install ./ClipAnchor_Linux_arm64.rpm` | `sudo dnf remove clip-anchor` |

Both formats install `/usr/bin/clipanchor` under the package name `clip-anchor`. Keep the same format for upgrades and use one installation channel at a time. Quit and back up your data before upgrading or uninstalling. Install [GTK 3, WebKitGTK 4.1 and Ayatana AppIndicator](Platforms#linux) or your distribution’s equivalents before launching.

### Homebrew

<a href="https://github.com/SELFEMO/homebrew-tap"><img src="https://raw.githubusercontent.com/SELFEMO/homebrew-tap/main/docs/assets/selfemo-brew-tap.svg" width="56" height="56" alt="SELFEMO Homebrew Tap"></a>

[SELFEMO Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) distributes stable ClipAnchor releases. Review the [macOS Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/clipanchor.rb) or [Linux Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb) before installing.

The macOS Cask now requires both DMGs for a new release. If the live Cask lists only Apple Silicon, use the Intel DMG on an Intel Mac. The Linux Formula tracks x64 and ARM64 separately. Check the entry for your CPU because the available versions can differ.

| Task | macOS · as listed in the Cask | Linux · as listed in the Formula |
|---|---|---|
| Install | `brew install --cask selfemo/tap/clipanchor` | `brew install --formula selfemo/tap/clipanchor` |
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

最新正式版为 [v2.0.1](https://github.com/SELFEMO/ClipAnchor/releases/tag/release-v2.0.1)。[快捷键入](Usage#快捷键入)属于仍在开发的 v2.1.0，当前正式安装包尚未包含该功能。

下表列出 **v2.0.1 源码**能构建的包。下载时请以所选版本实际列出的文件为准。例如，[release-v1.0.2](https://github.com/SELFEMO/ClipAnchor/releases/tag/release-v1.0.2) 提供 macOS 双架构 DMG，Windows 和 Linux 仅有 x64 包。该版本的 Homebrew 配方支持 Apple Silicon 和 Linux x64。

| 系统 | 架构 | 如何选择 |
|---|---|---|
| Windows | 默认 `x64` 和 `arm64`，可选 `x86` | 每种架构都可选择 NSIS 安装包 `ClipAnchor_Windows_<arch>.exe`，或手动安装以 `_en-US.msi`、`_zh-CN.msi` 结尾的英文、简中 MSI。应用内更新需要 EXE。 |
| macOS | Apple Silicon 或 Intel | Apple Silicon 选 `ClipAnchor_macOS_arm64.dmg`，Intel 选 `ClipAnchor_macOS_x64.dmg`。 |
| Linux | `x64` 或 `arm64` | 按[发行版](#linux-系统包)选择 `ClipAnchor_Linux_<arch>.deb` 或 `ClipAnchor_Linux_<arch>.rpm`。 |

### macOS 拖放安装

1. 打开适用于当前 Mac 的 DMG。本地构建还会生成独立的 `.app`，按以下步骤安装只需 DMG。
2. 将左侧的 **ClipAnchor.app** 拖到右侧的 **Applications（应用程序）**，等待复制完成。
3. 推出磁盘映像，从“应用程序”启动 ClipAnchor。当前构建未使用 Developer ID 签名，也未公证。如 Gatekeeper 拦截，请核实来源并查看 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。

![1.0.1 本地构建的 Finder 实际窗口。将左侧便签图标拖到右侧应用程序。](assets/macos-dmg-install.png)

### Windows 一条命令安装

手动安装可打开对应架构的 NSIS EXE 或 MSI，按提示操作。**首次静默安装**请使用 **v2.0.1 源码**中的本地脚本 `scripts\install-windows.ps1`，`main` 分支上的脚本可能不同。在命令提示符（`cmd.exe`）中从仓库根目录调用该 PowerShell 脚本，按需更换目标路径。

```cmd
powershell.exe -NoProfile -File scripts\install-windows.ps1 -Destination "D:\ClipAnchor"
```

省略 `-Package` 时，脚本会识别 Windows 原生架构，从版本号最高的 `release-vX.Y.Z` 正式版选择对应的 EXE。若显式指定，文件名和大小写必须完全匹配，例如 ARM64 系统使用 `-Package "ClipAnchor_Windows_arm64.exe"`。找不到唯一匹配的 EXE，或无法通过 GitHub 发布资产的 SHA-256 摘要校验时，脚本会停止，不会切换架构或改用 MSI。

`-Destination` 只指定安装目录。脚本不会创建 `ClipAnchor.portable` 标记文件。便携版目录规则详见[数据管理](Data#简体中文)。

### Linux 系统包

在目标 GNU/Linux 系统执行 `uname -m`。`x86_64` 选 **x64**，`aarch64` 选 **ARM64**。在发布页确认有对应的包后再下载。在下载目录中执行 `sha256sum ./ClipAnchor_Linux_x64.deb`，将文件名换成实际下载的文件，核对 GitHub 上该资产的 SHA-256 摘要。若摘要缺失或不符，请停止安装。

| 包管理器 | 安装 x64 版本 | 安装 ARM64 版本 | 卸载 |
|---|---|---|---|
| APT | `sudo apt install ./ClipAnchor_Linux_x64.deb` | `sudo apt install ./ClipAnchor_Linux_arm64.deb` | `sudo apt remove clip-anchor` |
| DNF | `sudo dnf install ./ClipAnchor_Linux_x64.rpm` | `sudo dnf install ./ClipAnchor_Linux_arm64.rpm` | `sudo dnf remove clip-anchor` |

两种格式的系统包名均为 `clip-anchor`，程序路径为 `/usr/bin/clipanchor`。升级时保持包格式一致，不要混用安装渠道。升级或卸载前请退出程序并备份数据。启动前请安装 [GTK 3、WebKitGTK 4.1 和 Ayatana AppIndicator](Platforms#linux-1) 或发行版中的等价库。

### Homebrew

<a href="https://github.com/SELFEMO/homebrew-tap"><img src="https://raw.githubusercontent.com/SELFEMO/homebrew-tap/main/docs/assets/selfemo-brew-tap.svg" width="56" height="56" alt="SELFEMO Homebrew Tap"></a>

[SELFEMO Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) 提供 ClipAnchor 正式版。安装前可查看对应的 [macOS Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/clipanchor.rb) 或 [Linux Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb)。

新版 macOS Cask 需等两种 DMG 齐备后才能更新。若线上 Cask 仍只列出 Apple Silicon，Intel Mac 请直接使用 x64 DMG。Linux Formula 按 x64 和 ARM64 独立维护，两个架构的可用版本可能不同，请查看对应 CPU 的条目。

| 操作 | macOS · 以 Cask 所列架构为准 | Linux · 以 Formula 所列架构为准 |
|---|---|---|
| 安装 | `brew install --cask selfemo/tap/clipanchor` | `brew install --formula selfemo/tap/clipanchor` |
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
