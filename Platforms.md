# Platforms · 平台差异

[English](#english) | [简体中文](#简体中文)

## English

See [Download](Download#english) for installers and [Data](Data#english) for the storage paths. At login, use the tray menu to restore the main window or quit completely.

### Windows

Earlier Windows x64 checks covered the desktop, tray, clipboard, history, updates and CLI. Windows ARM64 awaits real-device checks.

- NSIS `.exe` is the install and in-app update path. MSI can be built for a manual install. See [Updates](Updates) before you remove an old Apps entry after a portable update.
- Launch at startup writes a `Run` command with `--clipanchor-startup` and keeps the Task Manager startup approval in sync. Disabling autostart inside the app leaves the Task Manager row disabled, not deleted. Moving the program repairs the executable path and keeps the enabled or disabled choice you made in Task Manager.
- Sign-in starts Lite mode with the main window hidden.
- WebView2 Runtime is required. Its profile is `data\webview2\`.
- Global shortcuts and the popup-position map are available.

### macOS

For 1.0.1 the Apple Silicon check covered the app and DMG build and Finder layout. Earlier Apple Silicon smoke checks also covered runtime behavior. Intel Mac packages remain unverified.

- Use the DMG or, once published, the [shared Homebrew cask](Download#homebrew). ClipAnchor lacks Developer ID signing and notarization. The new cask leaves quarantine in place. Gatekeeper may block the first launch. Verify the source and follow [Apple’s guidance](https://support.apple.com/en-us/102445).
- Data lives in `~/Library/Application Support/ClipAnchor`, so replacing the `.app` does not wipe history.
- Launch at login uses the helper in `~/Library/Application Support/ClipAnchor/LoginItems/ClipAnchor.app` and starts in Lite mode.
- Command+W hides the main window. It does not quit.
- Global shortcuts and the popup-position map are available.

### Linux

Earlier Ubuntu x64 checks covered launch, the tray, clipboard, history, autostart and core settings. Linux ARM64 awaits real-device checks.

- Use DEB, RPM or, once published, the shared Homebrew formula for x86_64. Install `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `libayatana-appindicator3-1` or your distribution’s equivalents.
- **Popup position is hidden.** Under Wayland the compositor places top-level windows. ClipAnchor does not show a control that cannot be relied on. Pinned cards stay always-on-top and can be dragged.
- **Global shortcuts are hidden.** Portal availability, permission prompts, and GNOME shortcut behavior differ by session. Use the tray and the main window.
- Autostart is `$XDG_CONFIG_HOME/autostart/clipanchor.desktop`, or `~/.config/autostart/clipanchor.desktop`. Login goes straight into Lite mode. The entry does not pass `--portable`. After you move a portable binary, turn autostart off and on again so the desktop entry points at the new path.
- The Homebrew desktop entry and autostart use `opt/clipanchor/bin/clipanchor` under the Homebrew prefix across upgrades. Autostart records the active `CLIPANCHOR_DATA_DIR`. See [Data](Data).

File clipboard formats are not identical across desktops. ClipAnchor reads path lists and `file://` text when offered by the source application. A file that copies on one system may arrive as plain text on another.

[Download](Download#english) · [Settings](Settings#english) · [Data](Data#english) · [Home](Home#english)

## 简体中文

安装步骤见[下载与安装](Download#简体中文)，各平台目录见[数据管理](Data#简体中文)。登录后可通过托盘菜单恢复主窗口或完全退出。

### Windows

Windows x64 历史检查覆盖桌面、托盘、剪贴板、历史、更新和命令行。Windows ARM64 仍待真机验证。

- NSIS `.exe` 是安装和应用内更新的路径。MSI 可以打出来供手动安装。便携目录更新之后，先看 [更新](Updates#简体中文)，再决定要不要卸载“已安装的应用”里的旧项。
- 开机启动写入带 `--clipanchor-startup` 的 `Run` 命令，并和任务管理器的启动批准状态保持同步。在软件里关闭自启动后，任务管理器里的那一行变为已禁用，不会被删掉。移动程序目录后，可执行文件路径会被修好，你在任务管理器里选的启用或禁用会保留。
- 登录后进入轻量模式，主窗口保持隐藏。
- 需要 WebView2 Runtime。配置目录是 `data\webview2\`。
- 可以使用全局快捷键和弹窗位置地图。

### macOS

Apple Silicon 的 1.0.1 验收覆盖独立应用和 DMG 构建及 Finder 布局。历史版本还做过运行冒烟检查。Intel Mac 安装包仍待验证。

- 使用 DMG 安装，也可在[统一 Tap 的 Cask](Download#homebrew-1) 发布后通过 Homebrew 安装。应用尚未使用 Developer ID 签名，也未公证。新 Cask 保留隔离属性，Gatekeeper 可能阻止首次打开。请核实来源并参阅 [Apple 官方指引](https://support.apple.com/zh-cn/102445)。
- 数据在 `~/Library/Application Support/ClipAnchor`。替换 `.app` 不会清掉历史。
- 登录时由 `~/Library/Application Support/ClipAnchor/LoginItems/ClipAnchor.app` 辅助程序启动轻量模式。
- Command+W 隐藏主窗口，不退出。
- 可以使用全局快捷键和弹窗位置地图。

### Linux

Ubuntu x64 历史检查覆盖启动、托盘、剪贴板、历史、自启动和基础设置。Linux ARM64 仍待真机验证。

- 使用 DEB 或 RPM，也可在统一 Tap 的 x86_64 Formula 发布后使用 Homebrew。请安装 `libwebkit2gtk-4.1-0`、`libgtk-3-0` 和 `libayatana-appindicator3-1` 或发行版对应的等价库。
- **弹窗位置被隐藏。** Wayland 下顶层窗口由合成器摆放。ClipAnchor 不展示一个无法保证生效的开关。已置顶卡片仍然置顶，也可以拖动。
- **全局快捷键被隐藏。** 门户是否存在、授权提示和 GNOME 的快捷键行为随会话变化。请用托盘和主窗口。
- 自启动文件是 `$XDG_CONFIG_HOME/autostart/clipanchor.desktop`，未设置时为 `~/.config/autostart/clipanchor.desktop`。登录后直接进入轻量模式。这一项不会带 `--portable`。移动便携程序之后，先关再开自启动，桌面项才会指向新路径。
- Homebrew 的桌面入口和自启动在升级前后均使用 Homebrew 前缀下的 `opt/clipanchor/bin/clipanchor`。自启动项会记录当前 `CLIPANCHOR_DATA_DIR`。详见[数据](Data#简体中文)。

各桌面提供的文件剪贴板格式不同。ClipAnchor 读取路径列表和 `file://` 文本，具体取决于来源应用提供的格式。在一个系统上按文件复制的内容，到另一个系统可能只剩纯文本。

[下载与安装](Download#简体中文) · [设置详解](Settings#简体中文) · [数据管理](Data#简体中文) · [首页](Home#简体中文)
