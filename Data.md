# Data · 数据管理

[English](#english) | [简体中文](#简体中文)

## English

Open **Settings → Data management** and find the database path. The parent folder of `clipanchor.db` is the active data directory. Quit from the tray before copying it.

### Where the directory is

| Platform | Location | Why |
|---|---|---|
| Windows v2.0.1, installed | `%LOCALAPPDATA%\ClipAnchor\data` | Used when there is no `ClipAnchor.portable` marker beside `clipanchor.exe`. A nearby `data\` folder alone does not enable portable mode. |
| Windows v2.0.1, portable | `data\` beside `clipanchor.exe` | The empty marker file `ClipAnchor.portable` must be in the same folder as the executable. |
| macOS | `~/Library/Application Support/ClipAnchor` | Replacing `ClipAnchor.app` must not delete the database. On first launch, an older `data` folder inside the bundle is copied here when Application Support does not already have settings or a database. |
| Linux, writable install folder | `data/` beside the executable | Development checkouts and unpacked archives stay portable. |
| Linux, system package | `$XDG_DATA_HOME/ClipAnchor/data`, or `~/.local/share/ClipAnchor/data` | `/usr/bin` is not writable. |
| Linux, Homebrew | The directory in `CLIPANCHOR_DATA_DIR` | Defaults to `${XDG_DATA_HOME:-$HOME/.local/share}/ClipAnchor/data`. The launcher preserves an explicit value across upgrades. |
| Linux, portable request | `data/` beside the executable | `--portable`, or `CLIPANCHOR_PORTABLE` set to `1`, `true`, or `yes`. If that folder cannot be written, startup fails with the real permission error instead of silently switching directories. |

On Windows, v2.0.1 does not scan, migrate or delete old data directories. Before upgrading, check the database path in the old version, quit ClipAnchor and back up that entire directory.

### What is inside

```text
<active directory>/
├── clipanchor.db
├── settings.json
├── locales/
├── resources/
├── exports/
├── updates/
├── logs/
│   ├── clipanchor.log
│   └── clipanchor-*.log
└── webview2/          # Windows WebView2 profile
```


### Export records or back up everything?

**[Quick Entry](Usage#quick-entry) in v2.1.0.** The local database stores snippets and their order separately from history. Clearing history, including favorites, leaves these snippets in place. JSON and CSV exports omit them, and importing history leaves them unchanged. To move snippets with their order and preferences, quit ClipAnchor and back up the entire active directory.

| Goal | What to keep |
|---|---|
| Inspect or exchange records | In **Data management** choose Export JSON or Export CSV and select the destination in the save dialog. Both preserve record attributes and paths. |
| Recover history, images, settings and languages | Save the whole active folder, including `resources/` and `locales/`. Keep original files and folders separately. |
| Look at an update problem | Downloaded installers are in `updates/`. See [Updates](Updates#english). |

> [!IMPORTANT]
> Exports reference image files by path. Back up the images separately. Keep exports private because they can include clipboard text and personal paths. The save dialog determines the destination even if an `exports/` folder exists.

### Import JSON or CSV

1. Back up the destination. Make the referenced images readable at the paths stored in the export. A copied file entry points to its original location.
2. Choose the matching **Import JSON** or **Import CSV** action and select the file.
3. Read the total, added and merged counts. ClipAnchor validates the batch and copies accepted images into managed storage. Identical content can merge with existing records. If an entry fails, use the reported row to fix the format or missing image before retrying.

### Move and recover

- **Windows installed** — With ClipAnchor closed, back up any existing destination data and restore the saved folder to `%LOCALAPPDATA%\ClipAnchor\data` for the destination user.
- **Windows portable** — Back up and move the entire program folder. Keep `clipanchor.exe`, the empty `ClipAnchor.portable` file and `data\` together.
- **Linux portable** — Move the application with its sibling data folder.
- **macOS, Linux system packages and Homebrew** — Keep user data separate from the application.

On another computer, check resource paths and re-enter credentials as needed. Keep the original backup until you have reopened a text clip, viewed an image and checked favorites and language packs.

If `settings.json` cannot be read, capture starts paused with Light filtering. Preserve the original and check folder permissions. When saving over invalid JSON, ClipAnchor keeps a `settings-recovery-*.json` copy. Restore a known-good settings file while the app is closed, or review and save the settings again. Confirm privacy options before resuming.

### Windows WebView cache

Before creating a WebView, ClipAnchor sets the WebView2 profile to the `webview2\` subfolder of the active data directory. Installed copies use `%LOCALAPPDATA%\ClipAnchor\data\webview2\`. Portable copies use `data\webview2\` beside the executable. The `f_*` files are Chromium cache blocks. Upgrading leaves the old `%LOCALAPPDATA%\com.clipanchor.desktop\EBWebView` folder in place. Check which profile is active before clearing old cache files.

[Privacy](Privacy#english) · [Settings](Settings#english) · [FAQ](FAQ#english) · [Home](Home#english)

## 简体中文

打开**设置 → 数据管理**查看数据库路径。`clipanchor.db` 的上级目录就是当前使用的数据目录。复制前请先从托盘退出程序。

### 数据目录在哪里

| 平台 | 路径 | 说明 |
|---|---|---|
| Windows v2.0.1 安装版 | `%LOCALAPPDATA%\ClipAnchor\data` | `clipanchor.exe` 同级没有 `ClipAnchor.portable` 标记文件时使用。仅有同级 `data\` 目录不会启用便携模式。 |
| Windows v2.0.1 便携版 | `clipanchor.exe` 同级的 `data\` | 必须在可执行文件同级保留空文件 `ClipAnchor.portable`。 |
| macOS | `~/Library/Application Support/ClipAnchor` | 当目标目录中没有设置和数据库时，程序可从旧应用包内部的 `data` 复制历史数据。 |
| Linux 可写目录 | 可执行文件旁的 `data/` | 开发和解压版通常使用这个目录。 |
| Linux 系统包 | `$XDG_DATA_HOME/ClipAnchor/data` 或 `~/.local/share/ClipAnchor/data` | 适用于程序同级目录不可写的情况。 |
| Linux Homebrew | `CLIPANCHOR_DATA_DIR` | 默认为 `${XDG_DATA_HOME:-$HOME/.local/share}/ClipAnchor/data`，启动脚本保留显式指定的路径。 |
| Linux 显式便携 | 可执行文件旁的 `data/` | `--portable` 或将 `CLIPANCHOR_PORTABLE` 设为 `1`、`true`、`yes` 时优先使用，目录不可写会报错。 |

Windows v2.0.1 不会扫描、迁移或删除旧数据目录。升级前请先在旧版中查看数据库路径，退出程序后完整备份该数据库所在的目录。

### 目录内容

```text
<当前数据目录>/
├── clipanchor.db
├── settings.json
├── locales/
├── resources/
├── exports/
├── updates/
├── logs/
│   ├── clipanchor.log
│   └── clipanchor-*.log
└── webview2/          # Windows 的 WebView2 配置目录
```

### 导出记录还是完整备份

**v2.1.0 的[快捷键入](Usage#快捷键入)。** 本地数据库独立保存片段及其顺序。即使清空包括收藏在内的全部历史，片段也会保留。JSON 和 CSV 历史导出不包含片段及顺序，导入历史也不会改动片段。要连同排序和偏好一起迁移，请完全退出 ClipAnchor 后备份整个活动目录。

| 目的 | 应保存的内容 |
|---|---|
| 查阅或交换记录 | 在**数据管理**中选择导出 JSON 或 CSV，用系统保存对话框选择目的地。两种格式都保留记录属性和路径。 |
| 恢复历史、图片、设置和语言 | 备份整个活动目录，包含 `resources/` 和 `locales/`。原始文件和文件夹另行保留。 |
| 排查更新问题 | 下载的安装包位于 `updates/`，详见[软件更新](Updates#简体中文)。 |

> [!IMPORTANT]
> 导出文件只记录图片路径，请另行备份图片。导出内容可能包含剪贴板正文和私人路径，请妥善保管。即使存在 `exports/` 目录，保存位置仍由系统对话框决定。

### 导入 JSON 或 CSV

1. 先备份目标端。确保导出记录中的图片路径仍能读取。文件类记录引用原始位置。
2. 选择对应的**导入 JSON** 或 **导入 CSV**，选中导出文件。
3. 查看总数、新增和合并数量。程序会校验整批数据，并将通过校验的图片复制到受管理的资源目录。内容相同的记录可以合并。若某条记录出错，请按报错中的序号修正格式或补回缺失图片，再重新导入。

### 迁移与恢复

- **Windows 安装版** — 退出程序，先备份目标端已有数据，再将备份的数据目录恢复到目标用户的 `%LOCALAPPDATA%\ClipAnchor\data`。
- **Windows 便携版** — 备份和移动整个程序目录，保留同级的 `clipanchor.exe`、空文件 `ClipAnchor.portable` 和 `data\` 目录。
- **Linux 便携版** — 将程序和同级数据目录一起移动。
- **macOS、Linux 系统包和 Homebrew** — 单独保存用户数据。

换机后请检查资源路径，必要时重新输入凭据。重新打开文字、查看图片、核对收藏和语言包，确认无误后再处理旧备份。

如果 `settings.json` 无法读取，程序会暂停捕获并开启轻量过滤。先保留原文件并检查目录权限。覆盖保存无效配置时，程序会留下 `settings-recovery-*.json` 副本。可在退出应用后恢复已知可用的配置，也可复核设置后重新保存。恢复监听前请确认隐私选项。

### Windows 的 WebView 缓存

程序创建 WebView 前会将 WebView2 的用户数据目录设为当前数据目录下的 `webview2\`。安装版使用 `%LOCALAPPDATA%\ClipAnchor\data\webview2\`，便携版使用可执行文件同级的 `data\webview2\`。`f_*` 文件属于 Chromium 缓存。升级不会删除旧的 `%LOCALAPPDATA%\com.clipanchor.desktop\EBWebView` 目录，清理旧缓存前请先核对当前使用的配置目录。

[隐私保护](Privacy#简体中文) · [设置详解](Settings#简体中文) · [常见问题](FAQ#简体中文) · [首页](Home#简体中文)
