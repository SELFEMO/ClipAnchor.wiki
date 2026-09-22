# FAQ

Short answers. Longer explanations live on the linked pages.

短答案。更完整的说明在链接页面里。

## English

### Where is my data stored?

Not always beside the executable.

- Windows: `data\` next to the program.
- macOS: `~/Library/Application Support/ClipAnchor`.
- Linux: beside the program when that folder is writable; otherwise `~/.local/share/ClipAnchor/data` or `$XDG_DATA_HOME/ClipAnchor/data`. Homebrew sets `CLIPANCHOR_DATA_DIR`.

Details, including what each subdirectory holds, are on [Data](Data).

### What happens at startup if autostart is on?

Lite mode. The main window stays hidden. The tray, clipboard monitor, and database keep running. Double-click the tray icon or choose **Show ClipAnchor**. Windows and macOS can also use `Ctrl+Shift+X`.

### Can I export history?

Yes. JSON keeps the full records. CSV includes metadata: type, paths, timestamps, size, hash, and favorite state. Files go to the `exports/` directory inside the data folder.

### Why does a normal clear leave favorites?

Favorites are the records you asked to keep. Normal clear and the default age cleanup skip them. Unfavorite a row, or use force clear, which warns first. See [Usage](Usage).

### Does pinning from history create another history row?

No. The card is built from the stored record. The clipboard is not rewritten, so the monitor does not treat it as a new copy.

### Why is there no scrollbar on a popup?

The card is a short-lived desktop surface. Long text is clipped. Pin the card and resize it, or open the record in history. The main window uses thin scrollbars that appear when you hover a scroll area.

### The main window did not appear after login. Is that a failure?

No, when launch at startup is enabled. That path is Lite mode. Use the tray, or the main-window shortcut on Windows and macOS.

### What if I start ClipAnchor twice?

The second launch wakes the instance that is already running and brings its window forward. Monitoring and database writes stay on one process.

### Autostart stopped working after I moved the app.

On Windows, the next manual launch repairs the executable path and keeps the enabled or disabled state from Task Manager. On macOS or Linux, turn launch at startup off and on again so the login item points at the new path. Linux details are on [Platforms](Platforms).

### Why are there many `f_*` files under AppData?

Those are WebView2 or Chromium cache blocks, not clipboard history. Current builds store the WebView2 profile in `data\webview2\`. An older `AppData\Local\com.clipanchor.desktop\EBWebView` folder is left in place during upgrade. Quit every ClipAnchor process, then delete that old folder yourself if you want the space back.

### How do I see the version from a terminal?

```powershell
clipanchor.exe --version
clipanchor.exe -V
```

macOS and Linux pass the same flags to `clipanchor`. The process prints the version and exits. It does not open the window.

### Do logs grow without a limit?

The active log rotates, and archives are deleted by age and by count. The default retention is 7 days. Settings → Log management can change retention, open the folder, or clear logs. Clipboard body text is not written to the log. See [Privacy](Privacy).

### How do updates choose a package?

Windows in-app update uses `ClipAnchor_Windows_x64.exe`, not a silent MSI. macOS uses an architecture-matched DMG. Linux uses DEB or RPM. A prompt at startup appears when a compatible package is already downloaded. See [Updates](Updates).

### The updater says there is no matching package.

The release exists, but no asset name fits this OS and CPU. Publish names such as `ClipAnchor_Windows_x64.exe`, `ClipAnchor_macOS_arm64.dmg`, `ClipAnchor_Linux_x64.deb`, and `ClipAnchor_Linux_x64.rpm`. Windows ARM64, Intel Mac, and Linux ARM64 packages are not in the verified set.

### `desktop:dev` says the port is unavailable.

Windows may reserve a TCP port, or another program may hold it. The dev launcher selects another loopback port and points Vite and Tauri at that address. See [Development](Development).

### Why are shortcuts or popup position missing?

You are on Linux. Those controls are hidden because Wayland and desktop portals cannot guarantee them. Use the tray, the main window, and drag a pinned card. See [Platforms](Platforms).

### A copied file became plain text.

File clipboard formats differ by operating system. ClipAnchor reads path lists and `file://` text. Some platform-specific formats are not available everywhere.

### How do I add another language?

Put a BCP 47 JSON pack in the active `locales/` directory and click **Reload language packs**. See [Language packs](Language-packs).

## 简体中文

### 数据存在哪里？

并不总是在程序旁边。

- Windows：程序旁边的 `data\`。
- macOS：`~/Library/Application Support/ClipAnchor`。
- Linux：安装目录可写时在程序旁边；否则是 `~/.local/share/ClipAnchor/data` 或 `$XDG_DATA_HOME/ClipAnchor/data`。Homebrew 会设置 `CLIPANCHOR_DATA_DIR`。

每个子目录里有什么，见 [数据](Data)。

### 开启自启动后，开机时会发生什么？

进入轻量模式。主窗口保持隐藏。托盘、剪贴板监听和数据库继续运行。双击托盘图标或选择**显示 ClipAnchor**。Windows 和 macOS 也可以按 `Ctrl+Shift+X`。

### 可以导出历史记录吗？

可以。JSON 保留完整记录。CSV 包含类型、路径、时间、大小、哈希和收藏状态。文件写到数据目录里的 `exports/`。

### 为什么普通清空不会删除收藏？

收藏是你明确要求留下的记录。普通清空和默认的按天数清理都会跳过它们。先取消收藏，或使用会事先警告的强制清空。见 [使用](Usage)。

### 从历史置顶会不会再写一条历史？

不会。卡片来自已保存的记录，剪贴板不会被改写，监听也不会把它当成一次新的复制。

### 为什么弹窗没有滚动条？

卡片是短停留的桌面表面。长文本会被裁切。把卡片置顶后拉大，或在历史里打开这条记录。主窗口的滚动条很细，悬停在可滚动区域上才会出现。

### 登录后没有主窗口，是不是坏了？

开启了开机启动时，这是预期行为，也就是轻量模式。用托盘打开；Windows 和 macOS 也可以用主窗口快捷键。

### 重复启动会怎样？

第二次启动会唤醒已经在运行的实例，并把窗口调到前台。监听和数据库写入仍然只有一个进程。

### 移动程序之后自启动失效了。

Windows 上，下次手动打开会修好可执行文件路径，并保留你在任务管理器里选的启用或禁用。macOS 或 Linux 上，把开机启动关掉再打开，登录项才会指向新路径。Linux 细节见 [平台](Platforms)。

### AppData 里为什么有很多 `f_*` 文件？

那是 WebView2 或 Chromium 的缓存块，不是剪贴板历史。当前版本把 WebView2 配置放在 `data\webview2\`。升级不会自动删除旧的 `AppData\Local\com.clipanchor.desktop\EBWebView`。完全退出所有 ClipAnchor 进程后，可以自己删掉那个旧目录。

### 怎样在终端里看版本？

```powershell
clipanchor.exe --version
clipanchor.exe -V
```

macOS 和 Linux 把同样的参数传给 `clipanchor`。进程打印版本后退出，不打开窗口。

### 日志会不会一直变大？

当前日志会轮转，归档按天数和数量删除。默认保留 7 天。设置 → 日志管理可以改保留天数、打开目录或清空日志。日志不写剪贴板正文。见 [隐私](Privacy)。

### 更新怎样选择安装包？

Windows 应用内更新使用 `ClipAnchor_Windows_x64.exe`，不用静默 MSI。macOS 使用架构匹配的 DMG。Linux 使用 DEB 或 RPM。启动时只有兼容安装包已经下载好，才会主动提示。见 [更新](Updates)。

### 更新提示没有匹配的安装包。

发布存在，但没有适合当前系统和 CPU 的文件名。发布时使用 `ClipAnchor_Windows_x64.exe`、`ClipAnchor_macOS_arm64.dmg`、`ClipAnchor_Linux_x64.deb`、`ClipAnchor_Linux_x64.rpm` 这类名字。Windows ARM64、Intel Mac 和 Linux ARM64 不在已验证的发布集合里。

### `desktop:dev` 提示端口不可用。

Windows 可能把某个 TCP 端口留给系统，或其他程序占用了它。开发启动器会改选另一个回环端口，并让 Vite 和 Tauri 使用这个地址。见 [开发](Development)。

### 为什么没有快捷键或弹窗位置？

你在 Linux 上。这两项被隐藏，是因为 Wayland 和桌面门户无法保证它们生效。请用托盘、主窗口，以及拖动已置顶卡片。见 [平台](Platforms)。

### 复制的文件变成了纯文本。

各系统的文件剪贴板格式不一样。ClipAnchor 读取路径列表和 `file://` 文本。有些平台专用格式并不是到处都有。

### 怎样增加一种语言？

把 BCP 47 风格的 JSON 语言包放到当前的 `locales/`，然后点击**刷新语言包**。见 [语言包](Language-packs)。
