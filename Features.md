# Features

ClipAnchor is a desktop utility for the clipboard loop: capture, pin, recall, and protect. It is not a cloud clipboard.

ClipAnchor 是面向复制流程的桌面工具：捕获、置顶、找回、保护。它不是云剪贴板。

## English

### Independent popups

Each copy can create its own desktop card. Cards stack with a 20px offset, do not steal focus, and can auto-destroy. An unpinned card offers Pin and Close. Pin keeps the card above other windows and reveals Copy, Unpin, favorite, and text edit. Pinned cards can be dragged and resized. Long text inside a card is clipped instead of showing a scrollbar; resize a pinned card when you need more of the text on screen.

### History back to the desktop

Non-sensitive clips are stored in a local SQLite database. The Clipboard page can search, filter by type, edit text, delete one record or a batch, and pin a record again. Pinning from history reads the stored item and opens an already-pinned card. It does not write the clipboard, so it does not create a duplicate history row.

### Favorites stay protected

A favorite remains in normal history and also appears in the favorites view. Regular cleanup keeps favorites. Removing them takes an explicit unfavorite, or a force-clear that warns before it deletes everything.

### Quiet Lite mode

Launch at startup does not open the main window. The tray icon, clipboard monitor, and database service keep running. Restore the window from the tray. On Windows and macOS the main-window shortcut can do the same.

### One running instance

Starting ClipAnchor again activates the existing main window. A second long-running process is not left behind, so two monitors do not write the same database.

### Portable-minded data

History, settings, resources, exports, language packs, update packages, and rotated logs stay in a local data directory. Windows portable builds keep that directory beside the executable. macOS and installed Linux packages use a user data directory so an app update does not wipe the database. See [Data](Data).

### Appearance and language

Dark, light, and system themes apply to the main window and popup cards. Settings also cover UI scale, popup scale, transient scrollbars, and animation. English and Simplified Chinese are built in. Other languages load from local JSON packs. See [Language packs](Language-packs).

### What the modules cover

| Area | Capability |
|---|---|
| Pinned popups | Independent cards with Pin, Copy, Unpin, auto-destroy, drag, stacking, and resize after pin |
| Clipboard types | Text, images, files, folders, and mixed file selections |
| Lite mode | Startup launch stays in the tray; restore from the tray or, on Windows and macOS, a shortcut |
| Single instance | A later launch foregrounds the existing window |
| History | Search, type filters, text edit, single and batch delete, pin-from-history |
| Favorites | Own view, still listed in normal history, kept by regular cleanup |
| Sensitive filter | Off, or Light local rules. A stored `smart` value is treated as Light |
| Shortcuts | Pin service, history service, main window, Lite mode, theme, and clipboard pause on Windows and macOS. Hidden on Linux |
| Data tools | JSON or metadata-complete CSV import/export, cleanup by age, database location, rotated logs |
| Localization | Built-in English and Simplified Chinese, plus incremental local packs |

## 简体中文

### 独立弹窗

每次复制都可以生成自己的桌面卡片。卡片按 20px 偏移堆叠，不抢焦点，并可自动销毁。未置顶时提供 Pin 和关闭。Pin 让卡片保持在其他窗口之上，并显示复制、取消置顶、收藏，以及文本编辑。已置顶卡片可以拖动和调节大小。卡片里的长文本会被裁切，不放滚动条；需要看更多内容时，把已置顶卡片拉大。

### 从历史回到桌面

非敏感内容写入本地 SQLite。剪贴板页可以搜索、按类型筛选、编辑文本、单条或批量删除，以及把一条记录重新置顶。从历史置顶会读取已保存的内容并直接打开已置顶卡片，不改写系统剪贴板，因此不会再记一条重复历史。

### 收藏默认保留

收藏项仍留在普通历史里，同时出现在收藏视图。常规清理会跳过收藏。要删掉它们，需要先取消收藏，或使用会事先警告的强制清空。

### 安静的轻量模式

开机自启动不打开主窗口。托盘、剪贴板监听和数据库服务继续运行。从托盘恢复主窗口；Windows 和 macOS 也可以用主窗口快捷键。

### 只跑一个实例

再次启动会唤醒已有主窗口，不会留下第二个长期进程，避免两套监听同时写同一个数据库。

### 以便携为起点的数据

历史、设置、资源、导出、语言包、更新包和轮转日志都在本机数据目录。Windows 便携布局把目录放在可执行文件旁边。macOS 和已安装的 Linux 包改用用户数据目录，避免应用升级把数据库一起换掉。详见 [数据](Data)。

### 外观与语言

深色、浅色和跟随系统会作用到主窗口和弹窗。设置里还可以调界面缩放、弹窗缩放、瞬态滚动条和动画。内置英文与简体中文，其他语言用本地 JSON 包加载。详见 [语言包](Language-packs)。

### 模块一览

| 模块 | 能力 |
|---|---|
| 置顶弹窗 | 独立卡片，支持 Pin、Copy、Unpin、自动销毁、拖动、堆叠，以及置顶后调节大小 |
| 剪贴板类型 | 文本、图片、文件、文件夹和多文件选择 |
| 轻量模式 | 开机只留托盘；可从托盘恢复，Windows 与 macOS 也可用快捷键 |
| 单实例 | 再次启动只把已有窗口调到前台 |
| 历史记录 | 搜索、类型筛选、文本编辑、单条与批量删除、从历史置顶 |
| 收藏 | 独立视图，同时保留在普通历史中；常规清理默认保留 |
| 敏感过滤 | 关闭，或轻量本地规则。已保存的 `smart` 会按轻量处理 |
| 快捷键 | Windows 与 macOS：置顶服务、历史服务、主窗口、轻量模式、主题、暂停监听。Linux 隐藏该项 |
| 数据工具 | 导入/导出 JSON 或带完整属性的 CSV、按天数清理、查看数据库位置、轮转日志 |
| 多语言 | 内置英文与简体中文，以及可增量更新的本地语言包 |
