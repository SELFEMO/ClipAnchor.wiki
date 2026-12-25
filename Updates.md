# Updates · 软件更新

[English](#english) | [简体中文](#简体中文)

## English

Check **Settings → Version and updates** for your installed version. [GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases) lists the packages for each tag.

> [!IMPORTANT]
> ClipAnchor 1.0.2 still requires `SHA256SUMS` for in-app installation. For your first upgrade to a release without that manifest, [install the matching package manually](Download#english). If you installed through Homebrew, use the upgrade command for your platform below.

### When you are told

**Auto update** in Settings runs a silent check at startup. That check does not open a card for "still checking", "no update", a generic failure, or a release that has no package for this system.

A foreground prompt appears when a compatible package is ready to install. Network and download failures stay on the manual check. They do not repeat as a startup prompt.

**Check update** opens the status card immediately. It shows progress, availability and any installation or download error.

### Which file is chosen

**Windows** uses the NSIS installer `ClipAnchor_Windows_<arch>.exe` for the running app’s architecture (`x64`, `x86` or `arm64`). MSI packages are for manual installation. Installed copies use `/S`. Only a portable copy with `ClipAnchor.portable` beside the executable and an active adjacent `data/` directory uses `/S /NS /D=<original directory>`.

If the app still runs from a portable folder after an NSIS update, do not uninstall an old ClipAnchor entry in Windows Apps. That old WiX product can delete the portable files.

**macOS** selects `ClipAnchor_macOS_arm64.dmg` or `ClipAnchor_macOS_x64.dmg` to match the running app. Before replacement, the updater checks the bundle identifier and verifies the staged app’s ad-hoc signature with `codesign`. If it detects a Homebrew cask, it skips the DMG download. Use `brew upgrade --cask selfemo/tap/clipanchor`.

**Linux** selects a DEB or RPM for the running architecture (`x64` or `arm64`) only when the system installation path, bundle type, distribution and package manager’s ownership record agree. It verifies the downloaded package’s name (`clip-anchor`), version and architecture. RPM also requires epoch `0` and release `1`.

- With `pkexec`, authorize the system package manager to install the verified package. Without it, ClipAnchor opens the package with `xdg-open`. Finish the installation and restart ClipAnchor manually.
- For a detected Homebrew formula, use `brew upgrade --formula selfemo/tap/clipanchor`. Update portable or unpacked copies manually. If the installation channel is unclear, the app also prompts for a manual update.

If package selection, download or verification fails, use the matching tag on [ClipAnchor’s GitHub Releases page](https://github.com/SELFEMO/ClipAnchor/releases) to check availability. Opening the release page does not launch an installer.

If the Linux installer cannot verify the cached package, installation stops. When ClipAnchor can confirm a trusted tag for a newer stable release, it offers a link to that release page. Download a fresh copy and never install the damaged package.

### Stable releases, previews and rebuilds

The app skips drafts and releases marked as prereleases on GitHub. Tags must match `release-vX.Y.Z` exactly, with three decimal numbers and no leading zeros. The app compares major, minor and patch numbers in order and picks the highest version above the installed one.

Neither `pre-release-vX.Y.Z` nor `release-vX.Y.Z-rebuild` triggers an automatic upgrade, even if the numbers are higher. The shared tap also requires an exact stable tag.

### Download safety

The updater requires exactly one matching GitHub release asset with `state` set to `uploaded`. Its download URL must match the ClipAnchor repository, release tag and filename. The updater checks the downloaded file against that asset’s GitHub `digest` (`sha256:` followed by 64 hexadecimal digits). A missing or invalid digest or a hash mismatch blocks automatic installation. If the hash differs, wait for a verified package.

A file already in the active `updates/` folder is reused only when the release-asset fingerprint, expected size, and SHA-256 all match. Downloads use HTTPS GitHub hosts and are written to a temporary sibling file before rename.

**Install now** refuses a path outside the active `updates/` folder and refuses status metadata that does not match the downloaded file. Where the platform supports it, ClipAnchor restarts after a successful replacement.

After handoff, reopen **Version and updates** to confirm the result. If the version did not change, check the application path and logs before retrying. For shared tap migration, follow [Download](Download#homebrew).

[Download](Download#english) · [FAQ](FAQ#english) · [Publishing](Publishing#english) · [Home](Home#english)

## 简体中文

在**设置 → 版本与更新**查看当前版本。[GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases) 列出每个标签下的安装包。

> [!IMPORTANT]
> ClipAnchor 1.0.2 的应用内安装仍依赖 `SHA256SUMS`。首次升级到不附该清单的版本时，请[手动安装对应平台的安装包](Download#简体中文)。如果原先通过 Homebrew 安装，请使用下方对应平台的升级命令。

### 什么时候提示

设置里的**自动更新**会在启动时静默检查。检查中、没有更新、普通失败，或云端版本没有当前系统的安装包时，不会弹出卡片。

只有兼容安装包已经准备好，才会主动提示。网络和下载失败留在手动检查里，不会变成反复出现的启动提示。

点击**检查更新**可立即查看进度、是否有可用版本以及下载或安装错误。

### 选哪个文件

**Windows** 根据正在运行的应用架构（`x64`、`x86` 或 `arm64`）选择 NSIS 安装包 `ClipAnchor_Windows_<arch>.exe`。MSI 供手动安装。安装版使用 `/S`。仅当可执行文件旁有 `ClipAnchor.portable` 标记且当前使用同目录下的 `data/` 时，便携版才使用 `/S /NS /D=<原目录>`。

NSIS 更新成功后，如果程序还在便携目录里，不要在“已安装的应用”里卸载残留的 ClipAnchor 项。那个旧的 WiX 产品可能会删掉便携目录中的文件。

**macOS** 根据正在运行的应用架构选择 `ClipAnchor_macOS_arm64.dmg` 或 `ClipAnchor_macOS_x64.dmg`。替换前核对应用标识符，并用 `codesign` 验证待替换副本的 ad-hoc 签名。若识别为 Homebrew Cask 安装，应用会跳过 DMG 下载，请执行 `brew upgrade --cask selfemo/tap/clipanchor`。

**Linux** 仅在系统安装路径、应用包类型、发行版和包管理器记录的文件归属一致时，才选择与运行架构（`x64` 或 `arm64`）匹配的 DEB 或 RPM。下载后核对包名 `clip-anchor`、版本和架构。RPM 还要求 Epoch 为 `0`、Release 为 `1`。

- 有 `pkexec` 时，按提示授权系统包管理器安装已校验的包。没有 `pkexec` 时，ClipAnchor 通过 `xdg-open` 打开安装包，请手动完成安装并重启 ClipAnchor。
- 若识别为 Homebrew Formula 安装，请执行 `brew upgrade --formula selfemo/tap/clipanchor`。便携版、解压版请手动更新。无法确认安装来源时，应用也会提示手动更新。

选包、下载或校验失败时，请在 [ClipAnchor 的 GitHub 发布页](https://github.com/SELFEMO/ClipAnchor/releases)查找对应标签，核对安装包是否可用。打开发布页不会启动安装程序。

Linux 安装时若缓存包校验失败，安装会停止。若能确认可信的更高正式版标签，ClipAnchor 会显示对应发布页入口。请重新下载安装包，切勿使用损坏的缓存包继续安装。

### 正式版、预发布版和同号重建

应用跳过 GitHub 草稿和标记为预发布的版本。标签必须严格符合 `release-vX.Y.Z`，三段十进制数字均不带前导零。应用按主版本、次版本和补丁版本依次比较数字，选取高于当前安装版本的最高正式版。

即使数字版本更高，`pre-release-vX.Y.Z` 和 `release-vX.Y.Z-rebuild` 也不会触发自动升级。统一 Tap 同样只接受严格匹配的正式版标签。

### 下载是否可信

GitHub 发布资产中必须恰好有一个匹配的安装包，且 `state` 为 `uploaded`。下载地址必须与 ClipAnchor 仓库、发布标签和文件名完全对应。应用根据该资产的 GitHub `digest`（`sha256:` 后接 64 位十六进制数字）校验下载文件。摘要缺失、格式无效或哈希不符时均无法自动安装。若哈希不符，请等待经过验证的安装包。

当前数据目录下的 `updates/` 里已有的文件，只有在发布资产指纹、预期大小和 SHA-256 都一致时才会复用。下载只走 HTTPS 的 GitHub 主机，先写入同目录临时文件，再改名。

**立即更新**会拒绝当前数据目录下的 `updates/` 以外的路径，也会拒绝与已下载文件不一致的状态元数据。平台支持时，覆盖成功后会重启 ClipAnchor。

交接安装后，重新打开**版本与更新**确认结果。若版本未变，先检查正在使用的程序路径和日志，再重试。旧 Tap 用户请参阅[切换步骤](Download#homebrew-1)。

[下载与安装](Download#简体中文) · [常见问题](FAQ#简体中文) · [构建与发布](Publishing#简体中文) · [首页](Home#简体中文)
