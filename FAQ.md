# FAQ · 常见问题

[English](#english) | [简体中文](#简体中文)

## English

Start with the symptom. If it persists, include the platform, version, steps and sanitized logs in an [issue](https://github.com/SELFEMO/ClipAnchor/issues).

### Installation and startup

| Symptom | Likely cause | What to do |
|---|---|---|
| **macOS blocks the first launch** | The app lacks Developer ID signing and notarization. | Check the source and follow the linked Apple guidance. For a damaged-file alert, verify the download before proceeding. [Download](Download#english) |
| **The Linux package will not open** | GTK 3, WebKitGTK 4.1 or Ayatana AppIndicator may be missing. | Install the runtime packages for your distribution and check the CPU architecture. [Platforms](Platforms#english) |
| **No main window at login** | Autostart launches Lite mode. A second launch wakes the existing process. | Choose **Show ClipAnchor** in the tray or press `Ctrl+Shift+X` on Windows or macOS. [Usage](Usage#english) |
| **The development port is busy** | Another process or the OS reserved it. | Use the desktop launcher from the project root so Vite and Tauri share the selected loopback port. [Development](Development#english) |

### Clipboard monitoring

| Symptom | Likely cause | What to do |
|---|---|---|
| **No popup after copying** | Pin service may be off, capture paused, the type excluded or a filter matched. | Review Basic and Privacy. Resume, then copy a new harmless line. [Settings](Settings#english) |
| **A card appeared but history is empty** | History service runs independently. A search or filter may also hide the result. | Clear the search, switch to All and enable History service for new copies. [Features](Features#english) |
| **A file appears as text** | The source application may have provided a string instead of a file list. | Copy the file from the system file manager and check that its original path still exists. [Platforms](Platforms#english) |

### Cards and pinning

| Symptom | Likely cause | What to do |
|---|---|---|
| **A card disappears or cuts off long text** | Temporary cards time out and the popup has no internal scrollbar. | Hover, pin and enlarge the card. Adjust the delay for later copies. [Usage](Usage#english) |
| **A repeat copy has no new row or popup** | A matching record can be refreshed and an identical pinned card can suppress a new popup. | Check the existing card. Pinning from history also reuses a record without copying it again. [Usage](Usage#english) |
| **New cards return to the old position** | Dragging a card changes that window only. | Set the start point on the position map on Windows or macOS. Linux uses desktop placement. [Settings](Settings#english) |

### Data and recovery

| Symptom | Likely cause | What to do |
|---|---|---|
| **History looks empty after moving** | The copy may be using a different data folder. | Check the database path. Quit before restoring the full backup, including resources, and keep both copies until verified. [Data](Data#english) |
| **An import stops at a row** | A field may be invalid or an image path unreadable. | Inspect the reported row. Restore the source image and select the matching JSON or CSV action. The save dialog determines where exports go. [Data](Data#english) |
| **Favorites survived a cleanup** | Routine clearing protects them. | Unfavorite only the records you intend to remove. Force clear also deletes favorites. [Usage](Usage#english) |
| **Capture is paused after a settings error** | ClipAnchor could not load settings and started with protective defaults. | Keep the damaged file, restore or save settings and review privacy before resuming. [Data](Data#english) |

### System integration

| Symptom | Likely cause | What to do |
|---|---|---|
| **Autostart stopped after moving the app** | The login entry may reference an old path. | Launch the intended copy. Check Task Manager on Windows or toggle launch at startup on macOS or Linux. [Platforms](Platforms#english) |
| **A shortcut is missing or conflicts** | Linux hides global shortcuts. Other desktops can reserve key combinations. | Use the tray, or change the combination where shortcut settings are available. [Settings](Settings#english) |
| **Are `f_*` files logs?** | They are typically WebView2 cache files on Windows. | Check the current profile path. For rotating application logs use Log management, with seven days of retention by default. [Data](Data#english) |

### Languages and translation

| Symptom | Likely cause | What to do |
|---|---|---|
| **Generation pauses or a language is unavailable** | The provider may be rate-limited or the pack may contain invalid JSON. | Retry later, change providers or repair the file. Reload language files after a manual edit. [Language packs](Language-packs#english) |
| **A key works only until restart** | Credential storage may be locked or unavailable. | Check Keychain, DPAPI or Secret Service and save again. Never include the key in an issue. [Privacy](Privacy#english) |

### Updates and distribution

| Symptom | Likely cause | What to do |
|---|---|---|
| **No package matches my device** | The release may not include the required architecture or format. | Compare the version in Settings with the release assets. The CLI also accepts `--version` and `-V`. [Download](Download#english) |
| **Automatic installation stops** | The manifest or package digest may be missing or inconsistent. | Review the release and logs. Do not install a file with a mismatched hash. [Updates](Updates#english) |
| **Homebrew shows a different version** | The tap tracks stable releases and can publish same-version rebuilds. | Check the source tap and its publication status. Follow the platform upgrade or migration steps for that tap. [Download](Download#english) |

[Workflow](Workflow#english) · [Settings](Settings#english) · [Data](Data#english) · [Home](Home#english)

## 简体中文

请从现象入手。如果问题仍然存在，可在[问题反馈](https://github.com/SELFEMO/ClipAnchor/issues)中附上平台、版本、操作步骤和脱敏日志。

### 安装与启动

| 现象 | 可能原因 | 如何处理 |
|---|---|---|
| **macOS 拦截首次启动** | 应用没有 Developer ID 签名和公证。 | 核实来源并参阅 Apple 指引。若提示文件损坏，请先核查下载文件。 [下载与安装](Download#简体中文) |
| **Linux 安装后打不开** | 可能缺少 GTK 3、WebKitGTK 4.1 或 Ayatana AppIndicator。 | 安装发行版对应的运行库，核对 CPU 架构。 [平台差异](Platforms#简体中文) |
| **登录后看不到主窗口** | 自启动会进入轻量模式。再次启动会唤醒已有进程。 | 在托盘选择**显示 ClipAnchor**，或在 Windows、macOS 按 `Ctrl+Shift+X`。 [使用指南](Usage#简体中文) |
| **开发端口被占用** | 其他进程占用端口，或端口被系统保留。 | 从项目根目录使用桌面启动器，让 Vite 和 Tauri 使用同一个可用回环端口。 [开发指南](Development#简体中文) |

### 剪贴板监听

| 现象 | 可能原因 | 如何处理 |
|---|---|---|
| **复制后不弹窗** | 置顶服务关闭、监听暂停、类型未勾选或命中过滤。 | 检查基础设置与隐私，恢复后复制一段新的普通文本。 [设置详解](Settings#简体中文) |
| **有卡片却找不到历史** | 历史记录服务独立工作，搜索或分类也可能隐藏结果。 | 清空搜索并切到全部，开启历史记录服务后重新复制。 [功能特性](Features#简体中文) |
| **文件显示为文本** | 来源应用可能只提供了文本格式。 | 从系统文件管理器复制文件，并确认原路径仍然有效。 [平台差异](Platforms#简体中文) |

### 弹窗与置顶

| 现象 | 可能原因 | 如何处理 |
|---|---|---|
| **弹窗消失或长文本显示不全** | 临时卡片会超时关闭，内部没有滚动条。 | 移入鼠标，钉住并放大卡片，必要时延长自动销毁时间。 [使用指南](Usage#简体中文) |
| **重复复制没有新行或新卡片** | 已有记录可被刷新，相同内容已置顶时也可能不再弹窗。 | 查看已有卡片。从历史钉住也会复用记录，不会再复制一次。 [使用指南](Usage#简体中文) |
| **新卡片仍在原来的位置** | 拖动只改变当前卡片的位置。 | 在 Windows 或 macOS 的位置地图上设置起点。Linux 由桌面环境安排窗口。 [设置详解](Settings#简体中文) |

### 数据与恢复

| 现象 | 可能原因 | 如何处理 |
|---|---|---|
| **迁移后历史为空** | 新副本可能使用了另一个目录。 | 核对数据库路径。退出后再恢复包含资源的完整备份，核实前保留两份数据。 [数据管理](Data#简体中文) |
| **导入卡在某条记录** | 字段可能无效，或图片路径不可读。 | 查看报错序号，补回图片并选择匹配的 JSON 或 CSV 操作。导出位置由保存对话框决定。 [数据管理](Data#简体中文) |
| **清理后收藏仍在** | 普通清理会保护收藏。 | 只取消需要删除的记录的收藏。强制清空会连收藏一起删除。 [使用指南](Usage#简体中文) |
| **设置报错后监听暂停** | 读取失败时程序使用保护性配置。 | 保留受损文件，恢复或重新保存设置，复核隐私后再恢复监听。 [数据管理](Data#简体中文) |

### 系统集成

| 现象 | 可能原因 | 如何处理 |
|---|---|---|
| **移动程序后无法自启动** | 登录项可能引用旧路径。 | 手动打开目标副本。Windows 检查任务管理器，macOS 或 Linux 重新切换自启动开关。 [平台差异](Platforms#简体中文) |
| **快捷键缺失或冲突** | Linux 隐藏全局快捷键，其他系统可能占用组合键。 | 使用托盘，或在支持快捷键的平台更换组合键。 [设置详解](Settings#简体中文) |
| **`f_*` 是日志吗？** | Windows 上这些文件通常是 WebView2 缓存。 | 先核对当前配置目录。应用日志请在日志管理中查看，默认保留七天。 [数据管理](Data#简体中文) |

### 语言与翻译

| 现象 | 可能原因 | 如何处理 |
|---|---|---|
| **生成暂停或语言不可用** | 服务可能限流，语言包也可能有 JSON 错误。 | 稍后重试、切换服务商或修复文件，手动修改后刷新语言文件。 [扩展语言包](Language-packs#简体中文) |
| **密钥重启后失效** | 凭据存储可能被锁定或不可用。 | 检查钥匙串、DPAPI 或 Secret Service 后重新保存。反馈问题时不要提供密钥。 [隐私保护](Privacy#简体中文) |

### 更新与分发

| 现象 | 可能原因 | 如何处理 |
|---|---|---|
| **没有适用安装包** | 发布可能缺少当前架构或格式。 | 对照设置里的版本和发布资产，命令行也可用 `--version` 或 `-V` 查询。 [下载与安装](Download#简体中文) |
| **自动安装停止** | 可能缺少清单或软件包摘要不一致。 | 检查发布页和日志。不要安装哈希不符的文件。 [软件更新](Updates#简体中文) |
| **Homebrew 显示的版本不同** | 统一 Tap 跟踪正式版，支持同号重建。 | 核对来源 Tap 和发布状态，按对应平台说明升级或切换。 [下载与安装](Download#简体中文) |

[首次使用](Workflow#简体中文) · [设置详解](Settings#简体中文) · [数据管理](Data#简体中文) · [首页](Home#简体中文)
