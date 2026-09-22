# Privacy

Local first, with maintenance controls. ClipAnchor processes clipboard content on this machine. It does not upload clips to a cloud clipboard.

本地优先，也便于维护。ClipAnchor 在本机处理剪贴板内容，不会把剪贴内容上传到云端。

## English

### Sensitive filter

Settings exposes two modes:

| Mode | Behavior |
|---|---|
| Off | Clips are eligible for popups and history, subject to the other services you enabled. |
| Light | Local rules skip likely secrets from both the popup and history. Existing history is left as it is. |

Light mode looks at text and file names. It is aimed at private-key blocks, explicit secret assignments, tokens, passwords, card numbers, phone numbers, China identity numbers, and one-time codes. Long prose, code, and logs are not discarded as a whole; only lines that look like an explicit secret assignment are treated as sensitive. Images are not classified as sensitive text. A previously stored `smart` value is normalized to Light. There is no separate Smart control in the current settings UI.

You can also pause clipboard listening from the tray or the pause shortcut on Windows and macOS. Pause is for a short sensitive copy. The filter is for ongoing protection while listening stays on.

### What logs contain

Runtime events go to the log directory described in [Data](Data): startup, autostart, tray, shortcuts, popup create/close, import/export, cleanup, and errors. Logs record content type, record id, size, a hash prefix, and the result. They do not store clipboard body text.

The active file rotates after it reaches the configured size. Archived files are removed by age and by a maximum archive count. The default archive retention is 7 days. Settings → Log management shows disk use, retention, the log folder, refresh, and cleanup.

### One database writer

A second launch activates the existing instance instead of opening another monitor against the same database.

### Before you share a machine or a bug report

- Do not keep sensitive clips on a shared computer.
- Set the filter, content-type filters, and cleanup rules for the way you actually work.
- Sanitize logs and screenshots before filing an issue.
- Do not commit `data/`, `.env` files, API keys, signing certificates, or private keys.
- Export or otherwise back up records you must keep before clearing local data.

## 简体中文

### 敏感过滤

设置里有两种模式：

| 模式 | 行为 |
|---|---|
| 关闭 | 在你开启的其他服务允许时，剪贴内容可以进入弹窗和历史。 |
| 轻量 | 本地规则会让疑似机密既不弹窗也不入库。已经存在的历史不会被改写。 |

轻量模式检查文本和文件名。它针对私钥块、明确的机密赋值、令牌、密码、卡号、电话号码、中国居民身份证号和一次性验证码。长文章、代码和日志不会被整段丢掉，只有看起来像明确机密赋值的行才会被当成敏感内容。图片不会按敏感文本来分类。以前保存的 `smart` 会规范成轻量。当前设置界面没有单独的“智能”开关。

也可以从托盘暂停监听；Windows 和 macOS 还有暂停快捷键。暂停适合短暂复制敏感内容。过滤适合监听保持开启时的持续保护。

### 日志里有什么

运行事件写入 [数据](Data) 中的日志目录：启动、自启动、托盘、快捷键、弹窗创建与关闭、导入导出、清理和错误。日志记录内容类型、记录 ID、大小、哈希前缀和结果，不记录剪贴板正文。

当前日志达到设定大小后会轮转。归档按保留天数和最大归档数量清理，默认保留 7 天。设置 → 日志管理可以查看占用、调整保留、打开目录、刷新和清理。

### 只有一个写入者

再次启动会激活已有实例，而不是再开一套监听去写同一个数据库。

### 共用电脑或提交问题时

- 不要在共用电脑上长期留下敏感剪贴内容。
- 按真实用法设置过滤、内容类型和清理规则。
- 提交 Issue 前对日志和截图脱敏。
- 不要把 `data/`、`.env`、API Key、签名证书或私钥提交到 Git。
- 清理本地数据前，先导出或备份必须保留的记录。
