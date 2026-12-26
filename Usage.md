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

### Quick Entry

**v2.1.0 development builds on Windows and macOS.** If you have a recent text record in history, you can try Quick Entry before saving a snippet. On Mac, follow the [permission guide](Platforms#quick-entry-permissions) first.

1. Click an editable text field outside a password box. Press `Ctrl+Alt+J` on Windows or `Control+Option+J` on macOS. You can change the shortcut in [Settings](Settings#shortcuts-and-popup-position).
2. The panel lists up to two recent text records above the first ten saved snippets. It shows up to four rows at once. Use ↑ or ↓ to move through the list and check the preview, especially when two snippets start with the same line.
3. Click an item or press Enter to paste the full text. Esc, the same shortcut or switching to another window cancels the selection and leaves the clipboard unchanged.

The selected text stays on the clipboard. ClipAnchor skips its own write, so it creates no extra history record or popup. If the panel says **Copied**, paste manually with `Ctrl+V` or `⌘V`. If it reports a lost target, click the intended field and open the panel again.

**Manage snippets.** Choose **Quick Entry → New snippet**, or choose **Save as snippet** on a text favorite, edit the draft and save it. The original favorite stays unchanged. Search by text to find, edit or delete a snippet. Clear the search to reorder snippets by dragging a handle or pressing ↑ or ↓ with the handle focused.

The first ten positions are **Panel snippets**. Once full, each new snippet goes to position 11 at the top of **More snippets**. **Move to panel** puts it in position 10 and keeps the previous tenth snippet in **More snippets**.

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
| Windows `Ctrl+Alt+J` · macOS `Control+Option+J` | Open Quick Entry or cancel the open panel (v2.1.0 development builds) |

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

### 快捷键入

**适用于 Windows 和 macOS 的 v2.1.0 开发版。** 历史中有最近的文本记录时，无需先新建片段就能试用。Mac 用户请先按[授权引导](Platforms#快捷键入授权)操作。

1. 将光标放入可编辑的非密码文本框。Windows 按 `Ctrl+Alt+J`，macOS 按 `Control+Option+J`。可在[设置](Settings#快捷键与弹窗位置)中修改组合键。
2. 浮窗上方列出最近两条文本历史，下方列出前十条常用片段，同屏最多四行。按 ↑ 或 ↓ 移动选择。遇到首行相同的多行片段，可通过预览区确认正文。
3. 单击一项或按回车粘贴全文。按 Esc、再次按同一快捷键或切换到其他窗口即可取消，剪贴板保持不变。

粘贴后，所选文本保留在剪贴板中。ClipAnchor 会跳过这次写入，避免重复入库或弹出卡片。若提示**已复制**，可按 `Ctrl+V` 或 `⌘V` 手动粘贴。若提示原输入框失去焦点，请点回目标输入框，再次唤起浮窗。

**整理片段。** 选择「快捷键入 → 新建片段」，或在收藏夹对文本选择「存为片段」，编辑草稿后保存。原收藏保持不变。可按正文搜索、编辑或删除片段。清空搜索后，可拖动手柄排序，也可在手柄获得焦点时按 ↑ 或 ↓ 调整顺序。

前十位是「浮窗片段」。满十条后，新片段排在第 11 位，位于「更多片段」顶部。点「移入面板」可将该片段放到第 10 位，原第 10 条会移到「更多片段」中保留。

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
| Windows `Ctrl+Alt+J` · macOS `Control+Option+J` | 打开快捷键入浮窗，或取消当前选择（v2.1.0 开发版） |

快捷键输入会提示重复、无效组合，以及可能已被系统占用的组合。macOS 内置的 Command+W 会隐藏主窗口，不能修改，也不会退出 ClipAnchor。

### 轻量模式与托盘

自启动使用 `--clipanchor-startup`。登录时主窗口隐藏，已开启的服务继续工作。点击托盘图标或选择**显示 ClipAnchor**可恢复窗口。再次启动会唤醒同一个进程。备份前需要完全停止服务时，请在托盘中选择**退出**。

[设置详解](Settings#简体中文) · [数据管理](Data#简体中文) · [平台差异](Platforms#简体中文) · [常见问题](FAQ#简体中文) · [首页](Home#简体中文)
