# Usage · 使用指南

[English](#english) | [简体中文](#简体中文)

## English

### Work with a card

A new popup starts near the configured position. With several cards open, their positions step by 20 pixels and repeat after six offsets. Move the pointer over a temporary card to pause its timer and reveal **Pin** and **Close**. Pinning cancels that card’s timer.

Drag the pinned card by its body or resize it from its edge. Its controls let you copy, favorite, unpin or edit text. Long content is clipped inside the card. Enlarge it or open the history record. **Unpin** closes the card. With focus on the card, Esc closes a temporary card and asks for confirmation on a pinned one.

### Find and reuse history

**Clipboard** and **Favorites** are separate pages. Search the current page from the fixed top bar and filter by **All** (**All saved** in Favorites), **Text**, **Image** or **File**. Choose **Add text** on either page. Text added on the Favorites page is automatically favorited.

1. On Windows or macOS, bring up the main window with the global shortcut (default `Ctrl+Shift+X`). On Clipboard or Favorites, the search box takes focus and selects your current query. Filters and checked records stay in place. Settings fields and open dialogs keep focus.
2. Type a search term. With focus in the search box, press ↑ or ↓ to highlight a result and Enter to copy it. You can also double-click the record or use its copy button.
3. With **Settings → Appearance → Main window after copying** set to **Smart** (default), a successful copy hides the window only if the global shortcut brought it up. A normal launch or opening from the Dock or tray keeps it open. Choose **Keep open** or **Always hide** to apply the same action to all three copy methods.

You can edit a text record, check rows for deletion or use **Pin** on a row. Pinning from history opens the saved item directly, without a new clipboard event. If a file has moved, copy it again from its new location.

An identical capture refreshes the existing record. If a matching card is already pinned, another popup may be suppressed. With history disabled, edits to a temporary clip stay temporary until you explicitly favorite it.

### Favorites and cleanup

A favorite appears in both history and Favorites. In **Settings → Data management**, clearing non-favorites leaves it intact. For age-based deletion, check **Keep favorites** before confirming. Turning that protection off can delete older favorites. Force clear includes all favorites. [Back up first](Data#english).

### Popup position

On Windows and macOS, drag the sample card on the position map and confirm. This sets the starting point for future cards. Moving an individual pinned card only changes that window. Linux hides the position map.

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

The shortcut fields warn on duplicates, invalid chords, and likely system conflicts. On macOS, Command+W hides the main window and cannot be edited. It does not quit ClipAnchor.

### Lite mode and the tray

Launch at startup uses `--clipanchor-startup`. Sign-in leaves the window hidden and enabled services running. Click the tray icon or choose **Show ClipAnchor**. Launching a second time activates the existing process. To stop all services before a backup, choose **Quit** in the tray.

[Settings](Settings#english) · [Data](Data#english) · [Platforms](Platforms#english) · [FAQ](FAQ#english) · [Home](Home#english)

## 简体中文

### 操作卡片

新弹窗从设置的位置附近出现。多张卡片同时打开时，每张偏移 20 像素，六个位置循环使用。鼠标移入临时卡片后，倒计时暂停并显示**钉住**和**关闭**。钉住后，这张卡片不再自动关闭。

拖动卡片主体可以移动已置顶卡片，拖动边缘可以调整大小。可用操作包括复制、收藏、取消置顶和编辑文本。卡片里的长内容会被裁切，可放大卡片或打开历史记录查看。**取消置顶**会关闭卡片。卡片获得焦点后按 Esc，临时卡片直接关闭，已置顶卡片会先请求确认。

### 查找与复用历史

**剪贴板**和**收藏夹**是两个独立页面。用顶部固定搜索框搜索当前页，按**全部、文本、图片、文件**筛选。两页都可点击**新增文本**，在收藏夹中新增的文本会自动收藏。

1. 在 Windows 或 macOS 上，用全局快捷键（默认 `Ctrl+Shift+X`）唤起主窗口。当前页为剪贴板或收藏夹时，搜索框会自动获得焦点并选中原有搜索词，筛选条件和已勾选的记录保持不变。设置输入框和已打开的对话框会保留焦点。
2. 输入关键词。焦点在搜索框时，按 ↑ 或 ↓ 定位结果，按回车复制。也可双击记录或点击记录上的复制按钮。
3. **设置 → 外观 → 复制后主窗口**默认选择**智能处理**。仅通过全局快捷键唤起主窗口并成功复制后，窗口才会收起。普通启动或从 Dock、托盘唤回时，窗口保持打开。选择**始终保持**或**始终收起**，可让三种复制方式执行同一操作。

还可编辑文本、勾选多条记录删除，或直接钉住某条记录。从历史钉住直接打开保存的内容，不会触发新的复制事件。原文件移动后，请从新位置重新复制。

再次捕获相同内容时会刷新已有记录。相同内容的卡片已置顶时，可能不会再弹出一张。历史记录服务关闭时，临时内容的编辑也只在当前卡片生效，主动收藏后才会保存。

### 收藏与清理

收藏项同时出现在历史和收藏列表中。**设置 → 数据管理 → 清空非收藏记录**会保留收藏。按天清理前请检查**保留收藏**，取消勾选可能删除较早的收藏。**强制清空全部**包含所有收藏，请[先备份](Data#简体中文)。

### 弹窗位置

在 Windows 与 macOS 上，打开弹窗位置地图，拖动模拟卡片后确认即可改变后续弹窗的起点。单独拖动已置顶卡片只会移动当前窗口。Linux 隐藏了位置地图。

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

快捷键输入会提示重复、无效组合，以及可能已被系统占用的组合。macOS 内置的 Command+W 会隐藏主窗口，不能修改，也不会退出 ClipAnchor。

### 轻量模式与托盘

自启动使用 `--clipanchor-startup`。登录时主窗口隐藏，已开启的服务继续工作。点击托盘图标或选择**显示 ClipAnchor**可恢复窗口。再次启动会唤醒同一个进程。备份前需要完全停止服务时，请在托盘中选择**退出**。

[设置详解](Settings#简体中文) · [数据管理](Data#简体中文) · [平台差异](Platforms#简体中文) · [常见问题](FAQ#简体中文) · [首页](Home#简体中文)
