# Usage

Operational detail for the four-step loop on [Workflow](Workflow).

[流程](Workflow) 的四步之后，这里是具体操作。

## English

### Pin service and cards

With **Pin Service** on, a new copy creates a new card. Cards stack from the default anchor with a 20px offset so they do not sit on top of each other. An unpinned card shows **Pin** and **Close**. After **Pin**, the card shows **Copy**, **Unpin**, favorite, and, for text, edit. A pinned card can be dragged and resized. That drag does not move the anchor used for the next card. Escape closes an unpinned card only when the card has focus. On a pinned card it asks for confirmation first.

Long text in a card is clipped. There is no scrollbar inside the card. Resize the pinned card, or open the record in history, when you need the rest.

Auto-destroy delay is a Settings control. Pinning cancels that dismissal for the card you kept.

### History

With **History Service** on, non-sensitive clips go into the local database. The Clipboard page provides:

- All, favorites, text, image, and file views
- Search
- Double-click to copy
- Text editing
- Single delete and batch delete
- A check that a file resource still exists before you act on it
- Pin on each row

Pin-from-history opens an already-pinned card from the stored record. The clipboard is not rewritten, so the monitor does not insert another row.

### Favorites and cleanup

Favorite any record. It stays in normal history and also shows in the favorites view. Two cleanup actions exist:

- Clear non-favorites. Everyday cleanup. Favorites remain.
- Force clear. Includes favorites, and asks for confirmation first.

Settings can also delete records older than a chosen number of days. That age rule follows the same favorite protection unless you explicitly force a full clear.

### Popup position

On Windows and macOS, Settings → popup position opens an in-window screen map. Drag the stand-in card and confirm. The map keeps the card inside the screen after the current card size is subtracted, so the saved point does not place a real card off-screen. You do not type X/Y. The editor does not create another WebView, go fullscreen, or capture the desktop.

Linux hides this setting. Wayland compositors own top-level placement. Pinned cards stay always-on-top and can still be dragged by hand. See [Platforms](Platforms).

### Shortcuts

Windows and macOS. Linux hides the shortcut settings because portal and desktop behavior is not consistent.

| Default | Action |
|---|---|
| `Ctrl+Shift+P` | Toggle pin service |
| `Ctrl+Shift+H` | Toggle history service |
| `Ctrl+Shift+X` | Show or hide the main window. In Lite mode this wakes and foregrounds the window |
| `Ctrl+Shift+L` | Enter Lite mode |
| `Ctrl+Shift+T` | Toggle dark and light theme |
| `Ctrl+Shift+S` | Pause or resume clipboard listening |

The shortcut fields warn on duplicates, invalid chords, and likely system conflicts. On macOS, Command+W is built in: it hides the main window and cannot be edited. It does not quit ClipAnchor.

### Lite mode and the tray

Enabling launch at startup writes a login item that passes `--clipanchor-startup`. The next sign-in hides the main window and keeps the tray, monitor, and database. Restore the window by double-clicking the tray icon, choosing **Show ClipAnchor**, or pressing the main-window shortcut on Windows and macOS. Those paths show the window, restore it if minimized, and bring it forward.

### Single instance

A second launch is handed to the process that is already running. The existing window is shown and brought forward. Clipboard monitoring and database writes stay on one process.

## 简体中文

### 置顶服务与卡片

**置顶服务**开启后，一次新的复制生成一张新卡片。卡片从默认锚点以 20px 偏移堆叠，避免完全重叠。未置顶时显示 **Pin** 和 **关闭**。**Pin** 之后显示 **复制**、**取消置顶**、收藏，文本卡片还有编辑。已置顶卡片可以拖动和调节大小。这次拖动不会改变下一张新卡片使用的锚点。未置顶卡片只有在获得焦点后，Esc 才会关闭它。已置顶卡片会先要求确认。

卡片里的长文本会被裁切，卡片内部没有滚动条。需要看完整内容时，把已置顶卡片拉大，或到历史记录里打开。

自动销毁延迟在设置里调整。对你留住的那张卡片，置顶会取消这次自动关闭。

### 历史记录

**历史记录服务**开启后，非敏感内容写入本地数据库。剪贴板页提供：

- 全部、收藏、文本、图片、文件视图
- 搜索
- 双击复制
- 编辑文本
- 单条删除和批量删除
- 操作前检查文件资源是否还在
- 每一行上的 Pin

从历史置顶会按已保存的记录打开一张已经置顶的卡片，不改写剪贴板，监听线程也不会再插入一行。

### 收藏与清理

任意记录都可以收藏。它仍在普通历史中，也会出现在收藏视图。清理有两种：

- 清空非收藏。日常整理，收藏保留。
- 强制清空。包含收藏，执行前会要求确认。

设置里还可以按天数删除更早的记录。按天数清理同样默认保护收藏，除非你明确执行强制清空。

### 弹窗位置

Windows 和 macOS 上，设置 → 弹窗位置打开窗口内的屏幕地图。拖动模拟卡片后确认。地图会扣掉当前卡片尺寸，保存的位置不会把真实卡片推出屏幕。不需要手填 X/Y。这个编辑器不会新建 WebView、不会全屏、也不会截取桌面。

Linux 隐藏这项设置。Wayland 合成器负责顶层窗口位置。已置顶卡片仍然置顶，也可以手动拖动。见 [平台](Platforms)。

### 快捷键

仅 Windows 与 macOS。Linux 隐藏快捷键设置，因为门户和桌面行为无法保证一致。

| 默认 | 作用 |
|---|---|
| `Ctrl+Shift+P` | 开关置顶服务 |
| `Ctrl+Shift+H` | 开关历史记录服务 |
| `Ctrl+Shift+X` | 显示或隐藏主窗口。轻量模式下会唤醒并置前 |
| `Ctrl+Shift+L` | 进入轻量模式 |
| `Ctrl+Shift+T` | 在深色和浅色主题之间切换 |
| `Ctrl+Shift+S` | 暂停或恢复剪贴板监听 |

快捷键输入会提示重复、无效组合，以及可能已被系统占用的组合。macOS 上 Command+W 是内置行为：隐藏主窗口，不能修改，也不会退出 ClipAnchor。

### 轻量模式与托盘

开启开机启动后，登录项会带上 `--clipanchor-startup`。下次登录隐藏主窗口，保留托盘、监听和数据库。双击托盘图标、选择**显示 ClipAnchor**，或在 Windows 与 macOS 上按主窗口快捷键，都会先显示窗口、还原最小化，再调到前台。

### 单实例

第二次启动会交给已经在运行的进程。已有窗口被显示并置前。剪贴板监听和数据库写入始终只有一份。
