# Updates · 软件更新

[English](#english) | [简体中文](#简体中文)

## English

Check **Settings → Version and updates** for your installed version. [GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases) lists the packages for each tag.

### When you are told

**Auto update** in Settings runs a silent check at startup. That check does not open a card for "still checking", "no update", a generic failure, or a release that has no package for this system.

A foreground prompt appears when a compatible package is ready to install. Network and download failures stay on the manual check. They do not repeat as a startup prompt.

**Check update** opens the status card immediately. It shows progress, availability and any installation or download error.

### Which file is chosen

- Windows in-app updates use the NSIS installer `ClipAnchor_Windows_x64.exe`. Silent install passes `/S`. A portable layout also passes `/D=` so the files land in the current directory. Silent MSI is not used. A leftover WiX product plus a cached SourceList makes unattended `msiexec` fail with 1603. MSI may still be built for a manual install. Do not attach `.msi` to a GitHub Release that older 0.7.3 or 0.7.4 clients might see, because those clients still prefer MSI and would download it. After a successful NSIS update, do not uninstall a leftover ClipAnchor entry in Windows Apps if the app still lives in a portable folder. That old WiX product can delete the portable files.
- macOS selects a compatible DMG. For a Homebrew installation, use `brew upgrade --cask selfemo/tap/clipanchor`. The in-app DMG installer can replace the app without updating Homebrew’s version record.
- Linux system installations select DEB or RPM by distribution. Homebrew and unpacked copies prompt for a manual update to avoid installing a second system package. For the shared tap, use `brew upgrade --formula selfemo/tap/clipanchor`.

### Stable releases, previews and rebuilds

The app compares numeric versions from `release-v…` and `pre-release-v…` tags and ignores `-rebuild`. The shared tap only distributes stable releases and treats a rebuild as an upgrade.

For example, a 1.0.1 app sees no higher numeric version in `release-v1.0.1-rebuild`. A published tap revision can still appear in Homebrew. A higher-numbered preview may appear in the app while the tap stays on the latest stable version.

### Download safety

Automatic installation requires a unique matching package entry in a published checksum manifest. A missing or conflicting checksum prevents automatic installation. Use the release page to investigate and wait for a verified package if the hash differs.

A file already in the active `updates/` folder is reused only when the release-asset fingerprint, expected size, and SHA-256 all match. Downloads use HTTPS GitHub hosts and are written to a temporary sibling file before rename.

**Install now** refuses a path outside the active `updates/` folder and refuses status metadata that does not match the downloaded file. The installer is handed off in a detached platform script. Where the platform supports it, ClipAnchor restarts after a successful replacement.

After handoff, reopen **Version and updates** to confirm the result. If the version did not change, check the application path and logs before retrying. For shared tap migration, follow [Download](Download#homebrew).

[Download](Download#english) · [FAQ](FAQ#english) · [Publishing](Publishing#english) · [Home](Home#english)

## 简体中文

在**设置 → 版本与更新**查看当前版本。[GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases) 列出每个标签下的安装包。

### 什么时候提示

设置里的**自动更新**会在启动时静默检查。检查中、没有更新、普通失败，或云端版本没有当前系统的安装包时，不会弹出卡片。

只有兼容安装包已经准备好，才会主动提示。网络和下载失败留在手动检查里，不会变成反复出现的启动提示。

点击**检查更新**可立即查看进度、是否有可用版本以及下载或安装错误。

### 选哪个文件

- Windows 应用内更新使用 NSIS 安装包 `ClipAnchor_Windows_x64.exe`。静默参数是 `/S`。便携布局还会加 `/D=`，把文件装回当前目录。不使用静默 MSI。残留的 WiX 产品加上缓存的 SourceList，会让无人值守的 `msiexec` 以 1603 失败。本地仍可以打 MSI，供手动安装。不要把 `.msi` 附到 0.7.3 或 0.7.4 客户端可能看到的 GitHub Release 上，那些版本仍会优先下载 MSI。NSIS 更新成功后，如果程序还在便携目录里，不要在“已安装的应用”里卸载残留的 ClipAnchor 项。那个旧的 WiX 产品可能会删掉便携目录中的文件。
- macOS 会选择适配当前架构的 DMG。通过统一 Tap 安装时，建议使用 `brew upgrade --cask selfemo/tap/clipanchor`。应用内 DMG 安装程序可能替换应用，却不会同步 Homebrew 的版本记录。
- Linux 系统包安装根据发行版选择 DEB 或 RPM。Homebrew 和解压版会提示手动更新，避免混装系统包。统一 Tap 用户请使用 `brew upgrade --formula selfemo/tap/clipanchor`。

### 正式版、预发布版和同号重建

应用会比较 `release-v…` 和 `pre-release-v…` 两类标签中的数字版本，忽略 `-rebuild`。统一 Tap 只分发正式版，并将同号重建视为可升级版本。

例如，已安装的 1.0.1 在应用内不会把 `release-v1.0.1-rebuild` 判断成更高的数字版本。Homebrew 可以识别已发布的打包修订。应用内也可能看到更高版本的预发布版，此时统一 Tap 仍停留在正式版。

### 下载是否可信

自动安装要求已发布的校验清单中有且仅有一条对应安装包的有效记录。校验信息缺失或冲突时无法自动安装。可打开发布页核查，哈希不符时请等待经过验证的安装包。

当前数据目录下的 `updates/` 里已有的文件，只有在发布资产指纹、预期大小和 SHA-256 都一致时才会复用。下载只走 HTTPS 的 GitHub 主机，先写入同目录临时文件，再改名。

**立即更新**会拒绝当前数据目录下的 `updates/` 以外的路径，也会拒绝与已下载文件不一致的状态元数据。安装交给独立的平台脚本。平台支持时，覆盖成功后会重启 ClipAnchor。

交接安装后，重新打开**版本与更新**确认结果。若版本未变，先检查正在使用的程序路径和日志，再重试。旧 Tap 用户请参阅[切换步骤](Download#homebrew-1)。

[下载与安装](Download#简体中文) · [常见问题](FAQ#简体中文) · [构建与发布](Publishing#简体中文) · [首页](Home#简体中文)
