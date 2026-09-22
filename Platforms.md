# Platforms

The same product, with the places each desktop cannot pretend to behave the same.

同一套产品。各桌面做不到一致的地方，单独写在这里。

Shared behavior is on [Usage](Usage). Install steps are on [Download](Download). Data paths are on [Data](Data).

共同行为见 [使用](Usage)。安装见 [下载](Download)。数据路径见 [数据](Data)。

## English

### Windows

Verified for x64. ARM64 packages are not verified yet.

- NSIS `.exe` is the install and in-app update path. MSI can be built for a manual install. See [Updates](Updates) before you remove an old Apps entry after a portable update.
- Launch at startup writes a `Run` command with `--clipanchor-startup` and keeps the Task Manager startup approval in sync. Disabling autostart inside the app leaves the Task Manager row disabled, not deleted. Moving the program repairs the executable path and keeps the enabled or disabled choice you made in Task Manager.
- Lite mode is the login behavior: tray only, until you show the window.
- WebView2 Runtime is required. Its profile is `data\webview2\`, not a growing `EBWebView` folder under AppData.
- Global shortcuts and the popup-position map are available.

### macOS

Verified for Apple Silicon. Intel packages are not published.

- Install from the DMG or the Homebrew cask. The published package is not notarized. If Gatekeeper reports a damaged app, clear quarantine as described on [Download](Download).
- Sign and notarize with your own Apple Developer credentials before you redistribute a build.
- Data lives in `~/Library/Application Support/ClipAnchor`, so replacing the `.app` does not wipe history.
- Login launch uses Lite mode.
- Command+W hides the main window. It does not quit.
- Global shortcuts and the popup-position map are available.

### Linux

Verified on Ubuntu x64. ARM64 packages are not published.

- DEB, RPM, or the Homebrew formula. Runtime libraries: `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `libayatana-appindicator3-1`, or your distribution's equivalents.
- **Popup position is hidden.** Under Wayland the compositor places top-level windows. ClipAnchor does not show a control that cannot be relied on. Pinned cards stay always-on-top and can be dragged.
- **Global shortcuts are hidden.** Portal availability, permission prompts, and GNOME shortcut behavior differ by session. Use the tray and the main window.
- Autostart is `$XDG_CONFIG_HOME/autostart/clipanchor.desktop`, or `~/.config/autostart/clipanchor.desktop`. Login goes straight into Lite mode. The entry does not pass `--portable`. After you move a portable binary, turn autostart off and on again so the desktop entry points at the new path.
- Data directory rules, including Homebrew's `CLIPANCHOR_DATA_DIR`, are on [Data](Data).

File clipboard formats are not identical across desktops. ClipAnchor reads path lists and `file://` text, and keeps room for platform-specific formats. A file that copies on one system may arrive as plain text on another.

## 简体中文

### Windows

x64 已验证。ARM64 安装包尚未验证。

- NSIS `.exe` 是安装和应用内更新的路径。MSI 可以打出来供手动安装。便携目录更新之后，先看 [更新](Updates)，再决定要不要卸载“已安装的应用”里的旧项。
- 开机启动写入带 `--clipanchor-startup` 的 `Run` 命令，并和任务管理器的启动批准状态保持同步。在软件里关闭自启动后，任务管理器里的那一行变为已禁用，不会被删掉。移动程序目录后，可执行文件路径会被修好，你在任务管理器里选的启用或禁用会保留。
- 登录后的行为是轻量模式：只有托盘，直到你打开窗口。
- 需要 WebView2 Runtime。配置目录是 `data\webview2\`，而不是 AppData 里不断变大的 `EBWebView`。
- 可以使用全局快捷键和弹窗位置地图。

### macOS

Apple Silicon 已验证。没有发布 Intel 安装包。

- 用 DMG 或 Homebrew cask 安装。已发布的包尚未公证。如果 Gatekeeper 提示应用已损坏，按 [下载](Download) 里的方式清除隔离标记。
- 对外再分发之前，用你自己的 Apple Developer 凭据签名并公证。
- 数据在 `~/Library/Application Support/ClipAnchor`。替换 `.app` 不会清掉历史。
- 登录启动进入轻量模式。
- Command+W 隐藏主窗口，不退出。
- 可以使用全局快捷键和弹窗位置地图。

### Linux

已在 Ubuntu x64 上验证。没有发布 ARM64 包。

- 使用 DEB、RPM 或 Homebrew。运行库：`libwebkit2gtk-4.1-0`、`libgtk-3-0`、`libayatana-appindicator3-1`，或发行版里的等价包。
- **弹窗位置被隐藏。** Wayland 下顶层窗口由合成器摆放。ClipAnchor 不展示一个无法保证生效的开关。已置顶卡片仍然置顶，也可以拖动。
- **全局快捷键被隐藏。** 门户是否存在、授权提示和 GNOME 的快捷键行为随会话变化。请用托盘和主窗口。
- 自启动文件是 `$XDG_CONFIG_HOME/autostart/clipanchor.desktop`，未设置时为 `~/.config/autostart/clipanchor.desktop`。登录后直接进入轻量模式。这一项不会带 `--portable`。移动便携程序之后，先关再开自启动，桌面项才会指向新路径。
- 数据目录规则，包括 Homebrew 的 `CLIPANCHOR_DATA_DIR`，见 [数据](Data)。

各桌面暴露文件剪贴板的方式不一样。ClipAnchor 读取路径列表和 `file://` 文本，并为平台专用格式留了位置。在一个系统上按文件复制的内容，到另一个系统可能只剩纯文本。
