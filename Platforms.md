# Platforms · 平台差异

[English](#english) | [简体中文](#简体中文)

## English

See [Download](Download#english) for installers and [Data](Data#english) for the storage paths. At login, use the tray menu to restore the main window or quit completely.

### Windows

Windows builds and acceptance checks for v2.1.0 are pending. An earlier build produced six installers across x64 and ARM64. Earlier x86 installers passed offline checks. Prior x64 smoke checks covered the desktop, tray, clipboard, history, updates and CLI. ARM64 and x86 still await hardware testing.

- In v2.1.0, focus an editable, non-password text field and press `Ctrl+Alt+J` for [Quick Entry](Usage#quick-entry). If the panel reports that it only copied the text, return to the field and press `Ctrl+V`.

- Install with the NSIS EXE or a localized MSI. [In-app updates](Updates#english) require an EXE matching the running app’s architecture. Review the portable update notes before uninstalling an old MSI entry.
- Launch at startup writes a `Run` command with `--clipanchor-startup` and keeps the Task Manager startup approval in sync. Disabling autostart inside the app leaves the Task Manager row disabled, not deleted. Moving the program repairs the executable path and keeps the enabled or disabled choice you made in Task Manager.
- Sign-in starts Lite mode with the main window hidden.
- WebView2 Runtime is required. The profile is in `webview2\` under the [active data directory](Data#english). Windows v2.0.1 uses `%LOCALAPPDATA%\ClipAnchor\data` unless the empty `ClipAnchor.portable` marker sits beside the executable. Only that marker selects the adjacent `data\` folder.
- Global shortcuts and the popup-position map are available.

### macOS

The local v2.1.0 Apple Silicon app and DMG were built. Both the standalone app and the app inside the image passed strict signature checks. First launch after installation, permissions and Quick Entry still need testing. Earlier builds produced app bundles and DMGs for Apple Silicon and Intel. Only Apple Silicon has runtime smoke checks. The 1.0.1 check covered the local app, DMG and Finder layout. [release-v1.0.2](https://github.com/SELFEMO/ClipAnchor/releases/tag/release-v1.0.2) included both DMGs. Testing on an Intel Mac is pending.

- Install and update with the DMG for your CPU. If the [Homebrew Cask](Download#homebrew) lists your CPU and you installed through it, use `brew upgrade --cask selfemo/tap/clipanchor`.
- ClipAnchor lacks Developer ID signing and notarization. The Cask preserves quarantine. Gatekeeper may block the first launch. Verify the source and follow [Apple’s guidance](https://support.apple.com/en-us/102445).
- Data lives in `~/Library/Application Support/ClipAnchor`, so replacing the `.app` does not wipe history.
- Launch at login uses the helper in `~/Library/Application Support/ClipAnchor/LoginItems/ClipAnchor.app` and starts in Lite mode.
- Command+W hides the main window. It does not quit.
- Global shortcuts and the popup-position map are available.

#### Quick Entry permissions

In v2.1.0, choose **Open permission guide** in Settings or on the [Quick Entry](Usage#quick-entry) page. The guide stays above other windows while you work in System Settings. You can move it aside or close it and manage snippets without granting access.

| macOS | Privacy pane | How to add ClipAnchor |
|---|---|---|
| Before 27 | Accessibility | Turn on ClipAnchor. If missing, drag the installed app’s icon from the guide into the list or use **+** to choose the running copy of `ClipAnchor.app`. |
| 27.0–27.2 | Device Control and Data Access | Use the same switch, drag or **+** steps. |
| 27.3 and later | System & App Protection Override | Click **+** and choose ClipAnchor under recent requests. If missing, use **Choose App…** to select the running copy. Then select only the apps you want to paste into and confirm. |

Use **Show in Finder** to locate the running copy. If a development process runs without an app bundle, the guide shows its executable instead. Approve only the matching request shown by macOS.

When the guide detects access, try `Control+Option+J` in an editable field in an app you authorized. Access can be limited to individual apps. If the panel reports **Copied**, use `⌘V`. This permission cannot resolve a Gatekeeper “damaged” alert at launch.

### Linux

Quick Entry is unavailable on Linux. Linux builds and acceptance checks for v2.1.0 are pending. An earlier build produced a DEB and an RPM for each of x64 and ARM64. Earlier portable directories for both passed offline checks. Prior Ubuntu x64 smoke checks covered launch, the tray, clipboard, history, autostart and core settings. Linux ARM64 awaits hardware testing.

- Choose a [DEB or RPM](Download#linux-system-packages) for your architecture and distribution. [In-app updates](Updates#english) require a matching architecture, package format and confirmed package ownership. Update portable copies manually. For [Homebrew](Download#homebrew), check the Formula entry for your CPU and use `brew upgrade --formula selfemo/tap/clipanchor`.
- Install `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `libayatana-appindicator3-1` or your distribution’s equivalents.
- **Popup position is hidden.** Under Wayland the compositor places top-level windows. ClipAnchor does not show a control that cannot be relied on. Pinned cards stay always-on-top and can be dragged.
- **Global shortcuts are hidden.** Portal availability, permission prompts, and GNOME shortcut behavior differ by session. Use the tray and the main window.
- Autostart uses `$XDG_CONFIG_HOME/autostart/clipanchor.desktop` or `~/.config/autostart/clipanchor.desktop`. It records the [active data directory](Data#english) in `CLIPANCHOR_DATA_DIR` and launches Lite mode with `--clipanchor-startup`, without `--portable`. After moving a portable copy, open it and toggle autostart off and on to refresh both paths.
- The Homebrew desktop entry and autostart use `opt/clipanchor/bin/clipanchor` under the Homebrew prefix across upgrades.

File clipboard formats are not identical across desktops. ClipAnchor reads path lists and `file://` text when offered by the source application. A file that copies on one system may arrive as plain text on another.

[Download](Download#english) · [Settings](Settings#english) · [Data](Data#english) · [Home](Home#english)

## 简体中文

安装步骤见[下载与安装](Download#简体中文)，各平台目录见[数据管理](Data#简体中文)。登录后可通过托盘菜单恢复主窗口或完全退出。

### Windows

v2.1.0 的 Windows 构建与验收尚待完成。此前 x64 和 ARM64 共构建 6 个安装包。x86 安装包此前已通过离线检查。x64 历史冒烟检查覆盖桌面、托盘、剪贴板、历史、更新和命令行。ARM64 和 x86 仍待真机验证。

- 在 v2.1.0 中，将光标放入可编辑的非密码文本框，按 `Ctrl+Alt+J` 打开[快捷键入](Usage#快捷键入)。若浮窗提示仅完成复制，点回输入框后按 `Ctrl+V`。

- 安装可选 NSIS EXE 或本地化 MSI。[应用内更新](Updates#简体中文)需要与当前运行程序架构匹配的 EXE。更新便携版后，请先查看更新说明，再决定是否卸载旧 MSI 条目。
- 开机启动写入带 `--clipanchor-startup` 的 `Run` 命令，并和任务管理器的启动批准状态保持同步。在软件里关闭自启动后，任务管理器里的那一行变为已禁用，不会被删掉。移动程序目录后，可执行文件路径会被修好，你在任务管理器里选的启用或禁用会保留。
- 登录后进入轻量模式，主窗口保持隐藏。
- 需要 WebView2 Runtime，配置保存在[当前数据目录](Data#简体中文)下的 `webview2\`。Windows v2.0.1 默认使用 `%LOCALAPPDATA%\ClipAnchor\data`，只有可执行文件旁存在空文件 `ClipAnchor.portable` 时才使用同级 `data\`。
- 可以使用全局快捷键和弹窗位置地图。

### macOS

本机已构建 v2.1.0 的 Apple Silicon 应用和 DMG，独立应用与镜像内的应用均通过严格验签。安装后的首次启动、实际授权和快捷键入仍待验收。此前 Apple Silicon 和 Intel 均有本地应用和 DMG 产物，仅 Apple Silicon 有运行冒烟记录。1.0.1 的检查覆盖本地应用、DMG 和 Finder 布局。[release-v1.0.2](https://github.com/SELFEMO/ClipAnchor/releases/tag/release-v1.0.2) 已提供两种 DMG，Intel Mac 仍待真机验证。

- 用对应架构的 DMG 安装和更新。若 [Homebrew Cask](Download#homebrew-1) 支持当前架构且已通过它安装，请用 `brew upgrade --cask selfemo/tap/clipanchor` 升级。
- 应用尚未使用 Developer ID 签名，也未公证。Cask 保留隔离属性，Gatekeeper 可能阻止首次打开。请核实来源并参阅 [Apple 官方指引](https://support.apple.com/zh-cn/102445)。
- 数据在 `~/Library/Application Support/ClipAnchor`。替换 `.app` 不会清掉历史。
- 登录时由 `~/Library/Application Support/ClipAnchor/LoginItems/ClipAnchor.app` 辅助程序启动轻量模式。
- Command+W 隐藏主窗口，不退出。
- 可以使用全局快捷键和弹窗位置地图。

#### 快捷键入授权

在 v2.1.0 的设置或[快捷键入](Usage#快捷键入)页选择「打开授权引导」。切换到系统设置后，引导窗会保持置顶。可将它拖到一旁，也可关闭引导，暂不授权仍能管理片段。

| macOS 版本 | 隐私设置页面 | 如何添加 ClipAnchor |
|---|---|---|
| 27 以前 | 辅助功能 | 打开 ClipAnchor 旁的开关。若未列出，可将引导窗中的已安装应用图标拖入列表，或点「＋」选取当前运行的 `ClipAnchor.app`。 |
| 27.0–27.2 | 设备控制和数据访问 | 同样可打开开关、拖入应用或点「＋」添加。 |
| 27.3 及以上 | 系统与 App 保护覆盖 | 点「＋」，从最近请求中选择 ClipAnchor。若未列出，点「选择 App…」选取当前运行的副本。然后仅选择需要粘贴到的目标应用并确认。 |

点「在访达中显示」可定位当前副本。若开发进程没有应用包，引导会定位实际运行的可执行文件，请按系统列出的对应请求授权。

看到「已检测到授权」后，在已授权应用的可编辑输入框中试用 `Control+Option+J`。授权范围可能仅限部分应用。若浮窗提示「已复制」，可按 `⌘V`。这项权限无法解决 Gatekeeper 在启动时提示的「应用已损坏」问题。

### Linux

Linux 不提供快捷键入。v2.1.0 的 Linux 构建与验收尚待完成。此前 x64 和 ARM64 各构建 1 个 DEB 和 1 个 RPM。两种架构的便携目录此前均通过离线检查。Ubuntu x64 历史冒烟检查覆盖启动、托盘、剪贴板、历史、自启动和基础设置。Linux ARM64 仍待真机验证。

- 按架构和发行版选择 [DEB 或 RPM](Download#linux-系统包)。[应用内更新](Updates#简体中文)要求架构和包格式匹配，且能确认程序所属的系统包。便携版手动更新。[Homebrew](Download#homebrew-1) 用户请查看 Formula 对应架构的条目，用 `brew upgrade --formula selfemo/tap/clipanchor` 升级。
- 请安装 `libwebkit2gtk-4.1-0`、`libgtk-3-0` 和 `libayatana-appindicator3-1` 或发行版对应的等价库。
- **弹窗位置被隐藏。** Wayland 下顶层窗口由合成器摆放。ClipAnchor 不展示一个无法保证生效的开关。已置顶卡片仍然置顶，也可以拖动。
- **全局快捷键被隐藏。** 门户是否存在、授权提示和 GNOME 的快捷键行为随会话变化。请用托盘和主窗口。
- 自启动文件是 `$XDG_CONFIG_HOME/autostart/clipanchor.desktop`，未设置时为 `~/.config/autostart/clipanchor.desktop`。自启动项将[当前数据目录](Data#简体中文)写入 `CLIPANCHOR_DATA_DIR`，登录时用 `--clipanchor-startup` 启动轻量模式，不带 `--portable`。移动便携版后请打开新位置的程序，先关再开自启动以更新程序和数据路径。
- Homebrew 的桌面入口和自启动在升级前后均使用 Homebrew 前缀下的 `opt/clipanchor/bin/clipanchor`。

各桌面提供的文件剪贴板格式不同。ClipAnchor 读取路径列表和 `file://` 文本，具体取决于来源应用提供的格式。在一个系统上按文件复制的内容，到另一个系统可能只剩纯文本。

[下载与安装](Download#简体中文) · [设置详解](Settings#简体中文) · [数据管理](Data#简体中文) · [首页](Home#简体中文)
