# Settings · 设置详解

[English](#english) | [简体中文](#简体中文)

## English

Open **Settings** in the main window. These defaults apply to a new **v2.1.0 development** profile. Existing settings and the operating system’s login preferences can change what you see.

Dropdown menus open above or below the control according to available space. A check marks the saved choice. Up to six options fit at once. Scroll within the menu or press ↑ and ↓ to move, Enter to confirm and Esc to keep the previous choice.

### Basic and privacy

| Control | Default | What changes |
|---|---|---|
| Pin service | On | Show a desktop card for eligible copies. |
| History service | On | Save eligible content in local SQLite history. |
| Auto-hide popup actions | On | Hover to reveal the controls. |
| Launch at startup | Off | Open in Lite mode at sign-in. |
| Pause clipboard listening | Off | Pause both services without changing their switches. |
| Sensitive filter | Off | **Light** checks copied text and file paths locally, including directory names. It does not read text in images. |
| Capture types | Text, Images and Files on | Disable a type to exclude it from both services. |

If settings cannot be read, ClipAnchor pauses capture for recovery. Review [the recovery steps](Data#english) before resuming.

### Appearance, sizing and timing

| Control | Default | How to adjust it |
|---|---|---|
| Language | Follow system | Choose English, Simplified Chinese or a [local language pack](Language-packs#english). |
| Translation service | UAPI, no saved key | For online generation choose UAPI or MyMemory. A key can be entered for UAPI. |
| Theme | System | Switch the main window and cards to light or dark. |
| Animation | Elegant | Choose Performance for simpler animation. |
| Dock icon (macOS) | Always show | **Hide when the main window closes** keeps the icon when you minimize. **Always hide** also hides the app menu. |
| Main window after copying | Smart | After a successful copy, **Smart** hides the window only if you opened it with the global shortcut. A normal launch or opening from the Dock or tray keeps it open. Choose **Keep open** or **Always hide** to apply the same behavior every time. |
| UI and popup scale | 100% each | Adjust independently from 50% to 200% in 5% steps. Reset either to 100%. |
| Auto-destroy delay | 3 seconds | Choose 2–60 seconds. Pin a card to keep it visible. |
| Enter Lite automatically | Off | Under **Sizing and timing**, set how long the main window must stay out of focus. The default is 5 minutes, adjustable from 1 to 180 minutes. |

Refocusing or closing the main window cancels the timer. ClipAnchor will not enter Lite automatically while you are editing text or have unsaved settings. Enabled services keep running in Lite. **Launch at startup** works independently and enters Lite immediately at sign-in, even with the timer disabled.

On macOS, Lite temporarily hides the Dock icon. Reopening the main window restores your **Dock icon** preference. When the icon is hidden, use the menu bar icon or global shortcut to reopen the window.

**Main window after copying** applies when you press Enter on a search result, double-click a record or use its copy button. Both window controls are under **Appearance**.

### Shortcuts and popup position

On Windows and macOS, click the shortcut at the top of [Quick Entry](Usage#quick-entry) to jump to its setting. The defaults are `Ctrl+Alt+J` on Windows and `Control+Option+J` on macOS. Mac users can also [open the permission guide](Platforms#quick-entry-permissions) here.

**Default panel selection** has 11 choices. Pick **Most recently copied text** or one of the ten frequent snippet positions. The initial setting is **Frequent snippet 1**. The position follows your current order. For example, if you choose position 5 but have only three snippets, the panel selects the first snippet until you have five again. If your preferred group is empty, the first item in the other group is selected. Your saved preference stays the same.

On Windows and macOS, focus a shortcut field and press a combination. Resolve any conflict warning. To change where new cards appear, drag the sample card on the screen map and confirm. Linux hides both sections. Use the tray and move pinned cards manually. See the [default shortcuts](Usage#shortcuts).

### Data, logs and updates

- **Data management** shows disk usage and the database path. The history limit starts at `0` (unlimited). The control goes up to 10,000 in steps of 100. Manual age cleanup starts at 30 days with **Keep favorites** selected. It runs when you request it. See [imports, exports and backup](Data#english).
- **Log management** retains logs for seven days by default. You can change retention, refresh usage, open the folder or clear logs.
- **Version and updates** shows the installed version. Auto update starts enabled. Manual checks remain available when you turn off startup checks. [Check your installation channel](Updates#english) before installing.

### Three useful setups

| Goal | Change these controls |
|---|---|
| Compare figures while writing | Enable both services. Pin the reference and favorite it if needed later. |
| Keep a quiet history | Disable Pin service, leave History service on. |
| Work with sensitive data | Enable Light filtering, exclude unneeded types and pause before copying secrets. |

[Features](Features#english) · [Usage](Usage#english) · [Privacy](Privacy#english) · [Data](Data#english) · [Home](Home#english)

## 简体中文

在主窗口打开**设置**。以下默认值适用于 **v2.1.0 开发版**的新建配置。已有配置和系统登录项状态会影响实际显示。

下拉菜单会根据可用空间向上或向下展开，当前选项旁有勾选标记。同屏最多显示六项，可在菜单内滚动，也可按 ↑ 或 ↓ 移动、回车确认、Esc 取消并保留原选择。

### 基础设置与隐私

| 控件 | 默认值 | 作用 |
|---|---|---|
| 置顶服务 | 开启 | 符合条件的复制内容会显示为桌面卡片。 |
| 历史记录服务 | 开启 | 将符合条件的内容保存到本地 SQLite 历史库。 |
| 弹窗按钮自动隐藏 | 开启 | 鼠标移入卡片时显示操作按钮。 |
| 开机自启动 | 关闭 | 开启后登录时进入轻量模式。 |
| 暂停剪贴板监听 | 关闭 | 同时暂停两项服务，保留原有开关状态。 |
| 敏感过滤 | 关闭 | 选择**轻量**后，在本地检查复制的文本和文件路径（含目录名），不识别图片中的文字。 |
| 捕获类型 | 文本、图片、文件均开启 | 关闭某一类型后，两项服务都会跳过这类内容。 |

设置文件无法读取时，程序会暂停捕获。恢复监听前请先查看[设置恢复步骤](Data#简体中文)。

### 外观、尺寸与时间

| 控件 | 默认值 | 如何调整 |
|---|---|---|
| 语言 | 跟随系统 | 可选英文、简体中文或[本地扩展语言](Language-packs#简体中文)。 |
| 翻译服务 | UAPI，未保存密钥 | 在线生成可选 UAPI 或 MyMemory。UAPI 支持填写密钥。 |
| 主题 | 跟随系统 | 可把主窗口和弹窗切换为浅色或深色。 |
| 动画模式 | 优美模式 | 想简化动画时选择性能模式。 |
| Dock 图标（仅 macOS） | 始终显示 | 选择**关闭主窗口后隐藏**时，最小化仍会保留图标。选择**始终隐藏**还会隐藏应用菜单。 |
| 复制后主窗口 | 智能处理 | **智能处理**仅在通过全局快捷键唤起主窗口并成功复制后收起窗口。普通启动或从 Dock、托盘唤回时保持打开。也可选择**始终保持**或**始终收起**，让每次成功复制后的行为一致。 |
| 界面与弹窗缩放 | 各 100% | 两者可分别在 50% 到 200% 之间按 5% 调整，均可重置到 100%。 |
| 弹窗自动销毁延时 | 3 秒 | 范围为 2–60 秒。钉住后卡片会持续显示。 |
| 自动进入 Lite | 关闭 | 在**尺寸与时间**中设置主窗口连续失去焦点多久后进入轻量模式。默认 5 分钟，可调范围为 1–180 分钟。 |

主窗口重新获得焦点或关闭时会取消计时。编辑文本或有未保存的设置时，不会自动进入 Lite。进入后，已开启的服务继续在后台运行。**开机自启动**独立生效，即使关闭了自动计时，开启自启动后登录系统也会直接进入 Lite。

在 macOS 上，进入 Lite 会暂时隐藏 Dock 图标。重新打开主窗口后，会恢复之前的 **Dock 图标**设置。图标隐藏时，可通过菜单栏图标或全局快捷键唤回主窗口。

在搜索结果上按回车、双击记录或点击记录的复制按钮，都受**复制后主窗口**设置控制。两项窗口设置都在**外观**中。

### 快捷键与弹窗位置

在 Windows 和 macOS 上，点[快捷键入](Usage#快捷键入)页顶部的组合键即可跳到对应设置。Windows 默认为 `Ctrl+Alt+J`，macOS 默认为 `Control+Option+J`。Mac 用户还可以在这里[打开授权引导](Platforms#快捷键入授权)。

**浮窗默认选中**有 11 个选项，可选「最近复制的文本」或常用片段第 1 至 10 位，初始为「常用片段第 1 位」。排序后，默认选中跟随位置。例如设为第 5 位但目前只有 3 条片段时，浮窗暂选第 1 条，补足 5 条后恢复选中第 5 位。所选分组为空时改选另一组的第 1 条，已保存的偏好保持不变。

在 Windows 和 macOS 上，选中快捷键输入框后按下组合键，遇到冲突提示时换一组。要改变新卡片的出现位置，在屏幕地图上拖动模拟卡片并确认。Linux 隐藏这两组设置，可使用托盘并手动拖动已置顶卡片。详见[默认快捷键](Usage#快捷键)。

### 数据、日志与更新

- **数据管理**显示占用空间与数据库路径。历史记录上限默认为 `0`（不限），可按 100 条调整至 10,000 条。按天清理初始为 30 天，默认勾选**保留收藏**，需手动执行。另见[导入、导出与备份](Data#简体中文)。
- **日志管理**默认保留 7 天。可调整保留时间、刷新占用、打开目录或清理日志。
- **版本与更新**显示当前版本。自动更新默认开启，关闭启动检查后仍可手动检查。安装前请先[确认安装渠道](Updates#简体中文)。

### 三种常用组合

| 使用场景 | 建议设置 |
|---|---|
| 写作时对照资料 | 同时开启两项服务，钉住参考内容，之后还要用时加入收藏。 |
| 安静记录 | 关闭置顶服务，保留历史记录服务。 |
| 处理敏感资料 | 开启轻量过滤，关闭不需要的捕获类型，复制机密前先暂停监听。 |

[功能特性](Features#简体中文) · [使用指南](Usage#简体中文) · [隐私保护](Privacy#简体中文) · [数据管理](Data#简体中文) · [首页](Home#简体中文)
