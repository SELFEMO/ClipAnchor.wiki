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
| **I can’t find Quick Entry** | Stable v2.0.1 lacks this feature. The v2.1.0 development version supports it on Windows and macOS. | Check the version and platform before changing shortcuts. [Usage](Usage#quick-entry) |
| **Quick Entry opens but does not paste** | The field may be read-only, protected or no longer focused. A Mac may have access to only certain apps. | Click an editable non-password field in an authorized app. On Mac, check the [permission guide](Platforms#quick-entry-permissions). If you see **Copied**, use `Ctrl+V` or `⌘V`. |
| **Are `f_*` files logs?** | They are typically WebView2 cache files on Windows. | Check the current profile path. For rotating application logs use Log management, with seven days of retention by default. [Data](Data#english) |

### Languages and translation

| Symptom | Likely cause | What to do |
|---|---|---|
| **Generation pauses or a language is unavailable** | The provider may be rate-limited or the pack may contain invalid JSON. | Retry later, change providers or repair the file. Reload language files after a manual edit. [Language packs](Language-packs#english) |
| **A key works only until restart** | Credential storage may be locked or unavailable. | Check Keychain, DPAPI or Secret Service and save again. Never include the key in an issue. [Privacy](Privacy#english) |

### Updates and distribution

| Symptom | Likely cause | What to do |
|---|---|---|
| **No matching update package** | The stable release may lack the running app’s architecture or package format. Windows requires the NSIS EXE. Linux also checks package ownership. | Check the version in Settings or with `--version` or `-V`. Compare the [release assets](Download#english) with your installation. Wait for a matching package or build from source. The updater will not switch architectures or formats. |
| **Update verification fails** | The GitHub asset’s SHA-256 digest may be missing, malformed or different from the downloaded file’s hash. | Stop installation. Check the exact release asset and logs. If verification still fails, report the version and filename. [Updates](Updates#english) |
| **Version 1.0.2 cannot upgrade automatically** | This client requires a separate checksum file. | For the first release without that file, install the matching package manually or upgrade a Homebrew copy through Homebrew. The v2.0.1 updater uses GitHub asset digests directly. [Updates](Updates#english) |
| **Homebrew shows a different version** | The Tap tracks stable releases. A new Cask requires both DMGs. The Linux Formula can list different versions for x64 and ARM64. | Check the [live recipe](Download#homebrew) for your CPU and Tap. Publishers must release changed binaries under a new version. Sync rejects a changed digest for the same published tag. |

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
| **找不到快捷键入** | 正式版 v2.0.1 尚无此功能。v2.1.0 开发版仅在 Windows 与 macOS 上提供。 | 先确认应用版本与平台，再检查[快捷键入用法](Usage#快捷键入)。 |
| **快捷键入浮窗打开后没有粘贴** | 输入框可能只读、受保护或已失去焦点。Mac 可能只允许控制部分应用。 | 点回已授权应用中可编辑的非密码输入框。Mac 用户可查看[授权引导](Platforms#快捷键入授权)。若提示「已复制」，按 `Ctrl+V` 或 `⌘V` 手动粘贴。 |
| **`f_*` 是日志吗？** | Windows 上这些文件通常是 WebView2 缓存。 | 先核对当前配置目录。应用日志请在日志管理中查看，默认保留七天。 [数据管理](Data#简体中文) |

### 语言与翻译

| 现象 | 可能原因 | 如何处理 |
|---|---|---|
| **生成暂停或语言不可用** | 服务可能限流，语言包也可能有 JSON 错误。 | 稍后重试、切换服务商或修复文件，手动修改后刷新语言文件。 [扩展语言包](Language-packs#简体中文) |
| **密钥重启后失效** | 凭据存储可能被锁定或不可用。 | 检查钥匙串、DPAPI 或 Secret Service 后重新保存。反馈问题时不要提供密钥。 [隐私保护](Privacy#简体中文) |

### 更新与分发

| 现象 | 可能原因 | 如何处理 |
|---|---|---|
| **没有匹配的更新包** | 正式版可能缺少与运行程序架构或包格式匹配的文件。Windows 需要 NSIS EXE，Linux 还会检查系统包归属。 | 在设置中或用 `--version`、`-V` 查看版本，对照[可下载的包](Download#简体中文)。请等待匹配的包或从源码构建，更新器不会切换架构或包格式。 |
| **自动更新校验失败** | GitHub 发布资产的 SHA-256 摘要可能缺失、格式错误或与下载文件的哈希不符。 | 停止安装，核对该版本对应的文件和日志。若仍无法通过校验，请反馈版本号和文件名。[软件更新](Updates#简体中文) |
| **1.0.2 无法自动升级** | 旧版客户端依赖独立的校验文件。 | 首次升级到不带该文件的版本时，请手动安装匹配的包，Homebrew 用户通过原渠道升级。v2.0.1 更新器直接使用 GitHub 资产摘要。[软件更新](Updates#简体中文) |
| **Homebrew 显示的版本不同** | Tap 跟踪正式版。新版 Cask 需要两种 DMG 齐备，Linux Formula 中 x64 和 ARM64 的版本可能不同。 | 核对来源 Tap 和对应架构的[线上配方](Download#homebrew-1)。禁止同号重建并替换已发布的包，修复须发布新版本。同一标签下已记录的摘要若发生变化，同步会被拒绝。 |

[首次使用](Workflow#简体中文) · [设置详解](Settings#简体中文) · [数据管理](Data#简体中文) · [首页](Home#简体中文)
