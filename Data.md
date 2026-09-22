# Data

ClipAnchor keeps runtime files in one local directory. The directory is not the same path on every operating system. An update must not throw away history just because the application files moved.

ClipAnchor 把运行文件放在一个本机目录里。各系统的路径不一样。应用文件换了位置，历史记录也不该跟着被丢掉。

## English

### Where the directory is

| Platform | Location | Why |
|---|---|---|
| Windows | `data\` beside the executable | Portable folders and the NSIS layout keep history next to the program. |
| macOS | `~/Library/Application Support/ClipAnchor` | Replacing `ClipAnchor.app` must not delete the database. On first launch, an older `data` folder inside the bundle is copied here when Application Support does not already have settings or a database. Language packs in a legacy `data/locales` folder are copied even when the database already exists. |
| Linux, writable install folder | `data/` beside the executable | Development checkouts and unpacked archives stay portable. |
| Linux, system package | `$XDG_DATA_HOME/ClipAnchor/data`, or `~/.local/share/ClipAnchor/data` | `/usr/bin` is not writable. |
| Linux, Homebrew | The directory in `CLIPANCHOR_DATA_DIR` | The launcher sets this so a Cellar upgrade does not delete the database. |
| Linux, portable request | `data/` beside the executable | `--portable`, or `CLIPANCHOR_PORTABLE` set to `1`, `true`, or `yes`. If that folder cannot be written, startup fails with the real permission error instead of silently switching directories. |

### What is inside

```text
data/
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

`exports/` holds JSON and CSV history exports. CSV includes record metadata: type, paths, timestamps, size, hash, and favorite state. `updates/` holds downloaded installers. See [Updates](Updates).

### Windows WebView cache

Before any WebView is created, ClipAnchor points the WebView2 user-data folder at `data/webview2/`. New Chromium cache files, including the `f_*` blocks, should appear there rather than under `AppData\Local\com.clipanchor.desktop\EBWebView`. Those `f_*` files are browser cache, not database shards. An older `EBWebView` directory is not deleted on upgrade. Quit every ClipAnchor process, then remove it by hand if you want the disk space back.

### Move and back up

- Windows: copy the whole install folder, including `data\`.
- macOS: back up `~/Library/Application Support/ClipAnchor` separately from the `.app`.
- Linux portable: copy the folder that contains `data/`.
- Linux system or Homebrew install: back up the user data directory from the table above, not the package files under `/usr` or the Cellar.

Do not commit `data/`. Delete or replace it only after you have exported what you need to keep.

## 简体中文

### 目录在哪里

| 平台 | 位置 | 原因 |
|---|---|---|
| Windows | 可执行文件旁边的 `data\` | 便携目录和 NSIS 布局把历史留在程序旁边。 |
| macOS | `~/Library/Application Support/ClipAnchor` | 替换 `ClipAnchor.app` 时不能删掉数据库。首次启动时，如果 Application Support 里还没有设置或数据库，会把应用包内旧的 `data` 复制过去。数据库已经存在时，旧 `data/locales` 里的语言包仍会单独复制。 |
| Linux，安装目录可写 | 可执行文件旁边的 `data/` | 开发目录和解压包保持便携。 |
| Linux，系统包 | `$XDG_DATA_HOME/ClipAnchor/data`，否则 `~/.local/share/ClipAnchor/data` | `/usr/bin` 不可写。 |
| Linux，Homebrew | `CLIPANCHOR_DATA_DIR` 指向的目录 | 启动脚本会设置它，避免 Cellar 升级删掉数据库。 |
| Linux，明确便携 | 可执行文件旁边的 `data/` | `--portable`，或把 `CLIPANCHOR_PORTABLE` 设为 `1`、`true`、`yes`。该目录不可写时，启动会暴露真实的权限错误，而不是悄悄换目录。 |

### 里面有什么

```text
data/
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

`exports/` 存放 JSON 和 CSV 历史导出。CSV 包含记录属性：类型、路径、时间、大小、哈希和收藏状态。`updates/` 存放下载好的安装包。见 [更新](Updates)。

### Windows 的 WebView 缓存

创建任何 WebView 之前，ClipAnchor 会把 WebView2 用户数据目录指到 `data/webview2/`。新的 Chromium 缓存，包括 `f_*` 数据块，应出现在这里，而不是 `AppData\Local\com.clipanchor.desktop\EBWebView`。这些 `f_*` 文件是浏览器缓存，不是数据库分片。升级不会自动删除旧的 `EBWebView`。先完全退出所有 ClipAnchor 进程，再手动删除，磁盘空间才会回来。

### 迁移与备份

- Windows：复制整个安装目录，包括 `data\`。
- macOS：把 `~/Library/Application Support/ClipAnchor` 和 `.app` 分开备份。
- Linux 便携：复制包含 `data/` 的那个目录。
- Linux 系统包或 Homebrew：备份上表中的用户数据目录，不要只备份 `/usr` 或 Cellar 里的程序文件。

不要把 `data/` 提交到 Git。删除或替换之前，先导出需要保留的内容。
