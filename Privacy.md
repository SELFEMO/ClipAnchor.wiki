# Privacy · 隐私保护

[English](#english) | [简体中文](#简体中文)

## English

### Before copying a secret

ClipAnchor processes clipboard content locally. In **Settings → Privacy**, turn on **Pause clipboard listening** before copying a password or private screenshot. You can also use the tray or `Ctrl+Shift+S` on Windows and macOS. On resume, ClipAnchor starts from the current clipboard and waits for the next change. Copies made during the pause are skipped. Pausing leaves existing history and the system clipboard intact.

### Sensitive filter

| Mode | What it does |
|---|---|
| Off (default) | Enabled capture types can reach both services. |
| Light | Skip likely secrets before creating cards or saving records. Existing history stays intact. |

Light checks copied text and file paths, including directory names, for private keys, explicit credential assignments, tokens, passwords, card or phone numbers, Chinese identity numbers and verification codes. Long text uses narrower checks to avoid rejecting entire articles or logs. The rules can miss secrets or flag innocent text. Images receive no text recognition. Disable image capture or pause for sensitive screenshots. A legacy `smart` setting maps to Light.

In v2.1.0, pausing capture and using the Light filter affect automatic capture. Snippets you save manually remain available. Confirming a [Quick Entry](Usage#quick-entry) selection writes the full text to the system clipboard and leaves it there after pasting. See [Mac permissions](Platforms#quick-entry-permissions).

### Network use and credentials

Update checks contact GitHub. Generating or updating a language pack sends English interface strings to the chosen translation provider. Built-in languages and manually installed packs can be used offline. An entered API key is sent to its provider. Only enter it in the translation service controls.

| System | Credential storage |
|---|---|
| Windows | DPAPI protects the local `translation-keys.dpapi` file. |
| macOS | Keychain |
| Linux | Secret Service via `secret-tool` |

If protected storage is unavailable, a warning indicates session-only use. Unlock the service or restore access and save the key again. A data-folder backup alone cannot guarantee credential recovery on another machine.

### Logs and sharing

Rotating logs cover startup, tray actions, shortcuts, popup events, imports, exports, cleanup and errors. They can include record IDs, types, sizes and hash prefixes. Clipboard body text is excluded. Filtered items are logged as skipped without a content fingerprint. The default retention is seven days, also subject to the archive count limit.

Before filing an issue, redact paths, identifiers and visible cards. Keep history exports, the entire data directory, settings recovery files, credentials and signing material private. Back up important records and resources before clearing local data.

[Settings](Settings#english) · [Data](Data#english) · [Language packs](Language-packs#english) · [FAQ](FAQ#english) · [Home](Home#english)

## 简体中文

### 复制机密前

ClipAnchor 在本机处理剪贴板内容。复制密码或私人截图前，请打开**设置 → 隐私 → 暂停剪贴板监听**。也可使用托盘，Windows 和 macOS 还可以按 `Ctrl+Shift+S`。恢复时以当前剪贴板为起点，只处理后续变化。暂停期间的内容不会补录。暂停不会清空已有历史或系统剪贴板。

### 敏感过滤

| 模式 | 行为 |
|---|---|
| 关闭（默认） | 已允许的内容类型可以进入已开启的两项服务。 |
| 轻量 | 在创建卡片或写入历史前跳过疑似机密，不改写已有历史。 |

轻量过滤检查复制的文本和文件路径（含目录名），识别私钥、明确的凭据赋值、令牌、密码、卡号、电话号码、中国居民身份证号和验证码等。长文本采用更窄的判断条件，减少对整篇文章或日志的误判。规则可能漏判或误判。图片不会进行文字识别，处理敏感截图时请关闭图片捕获或暂停监听。旧配置的 `smart` 会转为轻量过滤。

在 v2.1.0 中，暂停监听和轻量过滤作用于自动捕获，手动保存的片段仍可使用。确认[快捷键入](Usage#快捷键入)选项会主动将全文写入系统剪贴板，粘贴后仍会保留。另见 [Mac 授权](Platforms#快捷键入授权)。

### 联网与凭据

检查更新会访问 GitHub。生成或更新扩展语言包时，程序会把英文界面文案发给选定的翻译服务商。内置语言和手动安装的语言包可离线使用。填写的密钥会随请求发送给对应服务商，请只在翻译服务设置中输入。

| 系统 | 凭据存储 |
|---|---|
| Windows | 使用 DPAPI 保护本地 `translation-keys.dpapi` 文件。 |
| macOS | 系统钥匙串（Keychain） |
| Linux | 通过 `secret-tool` 使用 Secret Service |

安全存储不可用时，界面会提示密钥仅在本次会话有效。解锁服务或恢复访问后重新保存。只复制数据目录，无法保证在另一台电脑上恢复凭据。

### 日志与分享

轮转日志记录启动、托盘操作、快捷键、弹窗、导入导出、清理和错误。日志可能包含记录 ID、类型、大小和哈希前缀，不写入剪贴板正文。敏感过滤命中时只记跳过事件，不记录内容指纹。归档默认保留七天，也受最大归档数量限制。

提交问题前请遮住路径、标识和可见卡片。历史导出、整个数据目录、设置恢复文件、凭据和签名材料均应妥善保管。清空本地数据前，请先备份重要记录和关联资源。

[设置详解](Settings#简体中文) · [数据管理](Data#简体中文) · [扩展语言包](Language-packs#简体中文) · [常见问题](FAQ#简体中文) · [首页](Home#简体中文)
