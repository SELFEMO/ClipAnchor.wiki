# Download

Published installers and portable archives are on [Releases](https://github.com/SELFEMO/ClipAnchor/releases). The website at [selfemo.github.io/ClipAnchor](https://selfemo.github.io/ClipAnchor/) detects the desktop platform and points at a matching asset. You can still pick another file from the release list.

已发布的安装包和便携包在 [Releases](https://github.com/SELFEMO/ClipAnchor/releases)。[官网](https://selfemo.github.io/ClipAnchor/) 会识别桌面平台并指向匹配的文件。你仍可以在发布列表里另选。

Back up `data` before you upgrade or replace a portable install. See [Data](Data) for the real directory on each system.

升级或替换便携版之前先备份数据目录。各系统的实际路径见 [数据](Data)。

## English

### Choose a package

| System | Typical asset | Notes |
|---|---|---|
| Windows x64 | `ClipAnchor_Windows_x64.exe` | NSIS installer. MSI builds may exist for manual install. In-app update uses the EXE. |
| macOS Apple Silicon | `ClipAnchor_macOS_arm64.dmg` | Not notarized. Intel Mac packages are not published. |
| Linux x64 | `ClipAnchor_Linux_x64.deb` or `.rpm` | Needs WebKitGTK, GTK 3, and Ayatana AppIndicator, or equivalents. ARM64 packages are not published. |

Release tags should look like `pre-release-v...` or `release-v...`.

### Windows one-command install

The script picks the highest `pre-release-v` or `release-v` tag and silently installs `ClipAnchor_Windows_x64.exe` into the directory you choose. If the tag lookup fails, it downloads that same file name from the latest release. This works after `scripts/install-windows.ps1` is on the `main` branch.

PowerShell:

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/SELFEMO/ClipAnchor/main/scripts/install-windows.ps1))) -Destination 'D:\ClipAnchor' -Package 'ClipAnchor_Windows_x64.exe'
```

Command Prompt:

```cmd
powershell -NoProfile -ExecutionPolicy Bypass -Command "& ([scriptblock]::Create((irm https://raw.githubusercontent.com/SELFEMO/ClipAnchor/main/scripts/install-windows.ps1))) -Destination 'D:\ClipAnchor' -Package 'ClipAnchor_Windows_x64.exe'"
```

`-Package` defaults to `ClipAnchor_Windows_x64.exe`. Another published file name is looked up in that same release.

Launch at startup on Windows keeps both the `Run` command and the Task Manager startup-approved state. Turning autostart off inside ClipAnchor leaves the Task Manager entry present and disabled, so you can enable it again from Windows. The next manual launch syncs that system state back into Settings. The startup command includes `--clipanchor-startup`, which is Lite mode: tray and services only, no main window.

### Homebrew

Apple Silicon:

```bash
brew tap SELFEMO/clipanchor https://github.com/SELFEMO/ClipAnchor.git
brew trust selfemo/clipanchor
brew install --cask clipanchor
```

Linux x86_64:

```bash
brew tap SELFEMO/clipanchor https://github.com/SELFEMO/ClipAnchor.git
brew trust selfemo/clipanchor
brew install clipanchor
```

The macOS cask clears the quarantine attribute after install. If macOS still says ClipAnchor.app is damaged:

```bash
xattr -dr com.apple.quarantine /Applications/ClipAnchor.app
```

Linux packages need `libwebkit2gtk-4.1-0`, `libgtk-3-0`, and `libayatana-appindicator3-1`, or the names your distribution uses.

### Check the installed version

```powershell
clipanchor.exe --version
clipanchor.exe -V
```

On macOS and Linux, pass the same flags to the installed `clipanchor` binary. The process prints the version and exits. It does not open the window or start clipboard monitoring.

### Build from source

Use this when no compatible package exists. Tooling and scripts are on [Development](Development).

## 简体中文

### 选择安装包

| 系统 | 常见文件 | 说明 |
|---|---|---|
| Windows x64 | `ClipAnchor_Windows_x64.exe` | NSIS 安装包。本地构建仍可能生成 MSI，供手动安装。应用内更新使用 EXE。 |
| macOS Apple Silicon | `ClipAnchor_macOS_arm64.dmg` | 尚未公证。没有发布 Intel Mac 安装包。 |
| Linux x64 | `ClipAnchor_Linux_x64.deb` 或 `.rpm` | 需要 WebKitGTK、GTK 3 和 Ayatana AppIndicator，或发行版里的等价库。没有发布 ARM64 包。 |

发布标签应类似 `pre-release-v...` 或 `release-v...`。

### Windows 一条命令安装

脚本在 `pre-release-v` 和 `release-v` 里选择版本号最高的发布，把 `ClipAnchor_Windows_x64.exe` 静默装到你指定的目录。标签查询失败时，用同一个文件名从最新发布下载。`scripts/install-windows.ps1` 进入 `main` 分支后，下面的地址才能用。

PowerShell：

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/SELFEMO/ClipAnchor/main/scripts/install-windows.ps1))) -Destination 'D:\ClipAnchor' -Package 'ClipAnchor_Windows_x64.exe'
```

命令提示符：

```cmd
powershell -NoProfile -ExecutionPolicy Bypass -Command "& ([scriptblock]::Create((irm https://raw.githubusercontent.com/SELFEMO/ClipAnchor/main/scripts/install-windows.ps1))) -Destination 'D:\ClipAnchor' -Package 'ClipAnchor_Windows_x64.exe'"
```

省略 `-Package` 时默认就是 `ClipAnchor_Windows_x64.exe`。换成其他已发布文件名时，仍在同一次发布里查找。

Windows 开机启动会同时维护注册表 `Run` 命令和任务管理器的启动批准状态。在软件里关闭自启动后，任务管理器里的启动项仍在，只是显示为已禁用，你可以从系统界面再打开。下次手动启动时，设置页会同步系统里的实际状态。启动命令带 `--clipanchor-startup`，也就是轻量模式：只有托盘和服务，不弹出主窗口。

### Homebrew

Apple Silicon：

```bash
brew tap SELFEMO/clipanchor https://github.com/SELFEMO/ClipAnchor.git
brew trust selfemo/clipanchor
brew install --cask clipanchor
```

Linux x86_64：

```bash
brew tap SELFEMO/clipanchor https://github.com/SELFEMO/ClipAnchor.git
brew trust selfemo/clipanchor
brew install clipanchor
```

macOS cask 会在安装后去掉隔离标记。如果系统仍提示 ClipAnchor.app 已损坏：

```bash
xattr -dr com.apple.quarantine /Applications/ClipAnchor.app
```

Linux 安装包需要 `libwebkit2gtk-4.1-0`、`libgtk-3-0` 和 `libayatana-appindicator3-1`，或该发行版使用的对应包名。

### 查看已安装版本

```powershell
clipanchor.exe --version
clipanchor.exe -V
```

macOS 和 Linux 把同样的参数传给已安装的 `clipanchor`。进程打印版本后退出，不打开窗口，也不启动剪贴板监听。

### 从源码构建

当前平台没有合适安装包时再走这条路。工具链和脚本见 [开发](Development)。
