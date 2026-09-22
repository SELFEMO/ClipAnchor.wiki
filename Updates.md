# Updates

ClipAnchor checks [GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases). Tags should use `pre-release-v...` or `release-v...`.

ClipAnchor 检查 [GitHub Releases](https://github.com/SELFEMO/ClipAnchor/releases)。标签应使用 `pre-release-v...` 或 `release-v...`。

## English

### When you are told

**Auto update** in Settings runs a silent check at startup. That check does not open a card for "still checking", "no update", a generic failure, or a release that has no package for this system.

A foreground prompt appears when a compatible package is ready to install. Network and download failures stay on the manual check. They do not repeat as a startup prompt.

**Check update** opens the status card immediately: checking, downloading, ready to install, already current, no compatible asset, or failed.

### Which file is chosen

- Windows in-app updates use the NSIS installer `ClipAnchor_Windows_x64.exe`. Silent install passes `/S`. A portable layout also passes `/D=` so the files land in the current directory. Silent MSI is not used. A leftover WiX product plus a cached SourceList makes unattended `msiexec` fail with 1603. MSI may still be built for a manual install. Do not attach `.msi` to a GitHub Release that older 0.7.3 or 0.7.4 clients might see, because those clients still prefer MSI and would download it. After a successful NSIS update, do not uninstall a leftover ClipAnchor entry in Windows Apps if the app still lives in a portable folder. That old WiX product can delete the portable files.
- macOS uses a DMG and filters the filename by architecture. Apple Silicon selects ARM64 or universal packages, not an Intel-only DMG.
- Linux selects DEB or RPM from the distribution family.

### Download safety

A file already in `data/updates/` is reused only when the release-asset fingerprint, expected size, and SHA-256 all match. Downloads use HTTPS GitHub hosts and are written to a temporary sibling file before rename.

**Install now** refuses a path outside `data/updates/` and refuses status metadata that does not match the downloaded file. The installer is handed off in a detached platform script. Where the platform supports it, ClipAnchor restarts after a successful replacement.

## 简体中文

### 什么时候提示

设置里的**自动更新**会在启动时静默检查。检查中、没有更新、普通失败，或云端版本没有当前系统的安装包时，不会弹出卡片。

只有兼容安装包已经准备好，才会主动提示。网络和下载失败留在手动检查里，不会变成反复出现的启动提示。

**检查更新**会立刻打开状态卡片：正在检查、正在下载、准备安装、已是最新、没有兼容安装包，或失败。

### 选哪个文件

- Windows 应用内更新使用 NSIS 安装包 `ClipAnchor_Windows_x64.exe`。静默参数是 `/S`。便携布局还会加 `/D=`，把文件装回当前目录。不使用静默 MSI。残留的 WiX 产品加上缓存的 SourceList，会让无人值守的 `msiexec` 以 1603 失败。本地仍可以打 MSI，供手动安装。不要把 `.msi` 附到 0.7.3 或 0.7.4 客户端可能看到的 GitHub Release 上，那些版本仍会优先下载 MSI。NSIS 更新成功后，如果程序还在便携目录里，不要在“已安装的应用”里卸载残留的 ClipAnchor 项。那个旧的 WiX 产品可能会删掉便携目录中的文件。
- macOS 使用 DMG，并按文件名过滤架构。Apple Silicon 选择 ARM64 或 universal，不会选仅 Intel 的 DMG。
- Linux 按发行版家族选择 DEB 或 RPM。

### 下载是否可信

`data/updates/` 里已有的文件，只有在发布资产指纹、预期大小和 SHA-256 都一致时才会复用。下载只走 HTTPS 的 GitHub 主机，先写入同目录临时文件，再改名。

**立即更新**会拒绝 `data/updates/` 以外的路径，也会拒绝与已下载文件不一致的状态元数据。安装交给独立的平台脚本。平台支持时，覆盖成功后会重启 ClipAnchor。
