# Language packs · 扩展语言包

[English](#english) | [简体中文](#简体中文)

## English

### Choose a language

Open **Settings → Appearance** and select Follow system, English or Simplified Chinese. The two built-in languages need no network connection. To use a local pack, follow [Install](#install). To generate one, use the online steps below.

### Generate a pack

1. Open the language generator. Select **UAPI** (default, optional API key) or **MyMemory** (free interface with the key field disabled). See [credential storage](Privacy#english).
2. Enter a language tag such as `ja` or `zh-TW`, or leave it blank to use the system language. Choose **Generate language**. Only the interface strings being translated are sent to the selected service along with the required request information.
3. Watch the progress indicator. A successful generation saves and activates the pack. Check important wording against a built-in language. If rate-limited, wait before retrying or change providers.

### Install

Place the JSON file in the active `locales/` folder using **Open language folder**. Choose **Reload language files**, then select the new language. No restart is required. If the file is corrupt, keep a copy of any manual work and repair the JSON or regenerate it.

### References

For pack authors, the [English messages](https://github.com/SELFEMO/ClipAnchor/blob/main/src/locales/en.js) define the keys. Start with the [JSON template](https://github.com/SELFEMO/ClipAnchor/blob/main/docs/i18n/language-pack.template.json) and [format guide](https://github.com/SELFEMO/ClipAnchor/blob/main/docs/i18n/README.md). Translate only the values.

### Minimum shape

```json
{
  "format": "clipanchor-language-pack",
  "code": "fr",
  "label": "French",
  "native_name": "Français",
  "source": "manual",
  "source_locale": "en",
  "messages": {
    "settings": "Paramètres",
    "cancel": "Annuler",
    "ok": "OK"
  },
  "message_status": {}
}
```

A pack you distribute should contain every current UI key from `src/locales/en.js`. The sample above only shows the shape.

#### File requirements

- UTF-8 JSON. No comments, no trailing commas.
- `messages` is an object of string keys and string values.
- Keep placeholders such as `{language}`, `{count}`, `{error}`, `{days}`, and `{size}`. You may move a placeholder inside the sentence. The spelling stays the same.
- Keep JSON escapes such as `\n` and `\"`.
- Do not put API keys, clipboard text, or other private data in a pack.
- `message_status` may be empty on a pack you wrote by hand.

### Filenames

Use hyphens between the parts of a BCP 47 language tag.

| Language | Filename |
|---|---|
| Japanese | `ja.json` |
| French | `fr.json` |
| German | `de.json` |
| Spanish | `es.json` |
| Brazilian Portuguese | `pt-BR.json` |
| Traditional Chinese, Taiwan | `zh-TW.json` |
| Serbian, Latin script | `sr-Latn.json` |

Primary language subtags are lowercase (`fr`, `ja`). Script subtags use title case (`Latn`, `Hant`). Region subtags are uppercase (`BR`, `TW`). The JSON `code` matches the filename without `.json`. Do not use display names such as `French.json`.

The following names are reserved for built-in or automatic selection. `auto`, `en`, `en-*`, `zh`, `zh-CN`, and `zh-Hans*`.

### Incremental updates

ClipAnchor compares the pack with the current English messages.

| State | Detection | Result |
|---|---|---|
| Missing entry | The English key is absent from `messages` | Added to the update set |
| Changed source | Current English text does not match `source_hash` | Marked outdated |
| Removed entry | The pack has a key English no longer has | Removed locally, no translation API |
| Manual edit | Current translation does not match `translation_hash` | `modified: true`, human text kept |
| Damaged file | JSON or structure is unusable, or there are no usable messages | Marked corrupt |

`source_hash` and `translation_hash` are change fingerprints, not security hashes.

#### Updating a pack

1. Translate only missing entries and entries whose English source changed.
2. Reuse unchanged translations.
3. Remove retired keys locally.
4. Do not overwrite a detected human edit.
5. When English later changes under a human-edited entry, review that entry by hand.

**Update available** means the pack still loads, with missing, changed, or retired keys. **File error/corrupt** means it cannot be loaded safely. English fallback usually means a key is missing. A broken `{...}` token usually means a placeholder was edited or removed.

[Settings](Settings#english) · [Privacy](Privacy#english) · [FAQ](FAQ#english) · [Home](Home#english)

## 简体中文

### 选择语言

打开**设置 → 外观**，选择跟随系统、英文或简体中文。两种内置语言均可离线使用。已有本地文件时可直接[安装](#安装)，也可以按下面的步骤在线生成。

### 生成语言包

1. 打开语言包生成区域。可选默认的 **UAPI**（密钥选填）或 **MyMemory**（免费接口，密钥输入框禁用）。密钥保存方式见[凭据存储](Privacy#简体中文)。
2. 输入 `ja`、`zh-TW` 等语言代号，留空则使用系统语言。点击**生成语言**。程序会将待翻译的界面文案及必要的请求信息发送给所选服务商。
3. 查看进度。生成成功后会保存并启用对应语言包。涉及重要操作时，请对照内置语言确认措辞。若接口限流，稍后重试或切换服务商。

### 安装

使用**打开语言目录**进入当前生效的 `locales/`，放入 JSON 文件，点击**刷新语言文件**后选择新语言，无需重启。文件损坏时先保留手工修改的副本，再修正 JSON 或重新生成。

### 参考文件

制作语言包时，键名以[英文文案](https://github.com/SELFEMO/ClipAnchor/blob/main/src/locales/en.js)为准。可从 [JSON 模板](https://github.com/SELFEMO/ClipAnchor/blob/main/docs/i18n/language-pack.template.json) 和[格式说明](https://github.com/SELFEMO/ClipAnchor/blob/main/docs/i18n/README.md)开始，只翻译值，保留原有键名。

### 最小结构

```json
{
  "format": "clipanchor-language-pack",
  "code": "fr",
  "label": "French",
  "native_name": "Français",
  "source": "manual",
  "source_locale": "en",
  "messages": {
    "settings": "Paramètres",
    "cancel": "Annuler",
    "ok": "OK"
  },
  "message_status": {}
}
```

对外发布的语言包应包含 `src/locales/en.js` 里当前全部界面键。上面的例子只展示结构。

要求：

- UTF-8 JSON。不要注释，不要行尾逗号。
- `messages` 的键和值都是字符串。
- 保留 `{language}`、`{count}`、`{error}`、`{days}`、`{size}` 等占位符。句子里可以挪动位置，拼写必须一致。
- 保留 `\n`、`\"` 等转义。
- 不要在语言包里放 API Key、剪贴板内容或其他私密数据。
- 手工编写时 `message_status` 可以留空。

### 文件名

使用 BCP 47 语言标签，以连字符分隔各部分。

| 语言 | 文件名 |
|---|---|
| 日语 | `ja.json` |
| 法语 | `fr.json` |
| 德语 | `de.json` |
| 西班牙语 | `es.json` |
| 巴西葡萄牙语 | `pt-BR.json` |
| 繁体中文（台湾） | `zh-TW.json` |
| 塞尔维亚语（拉丁字母） | `sr-Latn.json` |

主语言小写（`fr`、`ja`）。书写系统首字母大写（`Latn`、`Hant`）。地区大写（`BR`、`TW`）。JSON 里的 `code` 与去掉 `.json` 的文件名一致。不要用 `French.json` 这类显示名。

以下名称保留给内置语言或自动选择。`auto`、`en`、`en-*`、`zh`、`zh-CN`、`zh-Hans*`。

### 增量更新

ClipAnchor 会把语言包和当前英文文案比较。

| 状态 | 判断 | 结果 |
|---|---|---|
| 缺失项 | `messages` 里没有这个英文键 | 加入更新集合 |
| 原文已变化 | 当前英文与 `source_hash` 不一致 | 标为过期 |
| 已删除项 | 语言包有这个键，英文源已经没有 | 本地删除，不调用翻译接口 |
| 人工修改 | 当前译文与 `translation_hash` 不一致 | `modified: true`，保留人工译文 |
| 文件损坏 | JSON 或结构不可用，或没有可用文案 | 标为损坏 |

`source_hash` 和 `translation_hash` 是变更指纹，不是安全哈希。

#### 更新规则

1. 只翻译缺失项和英文原文变了的项。
2. 未变化的译文直接复用。
3. 英文源已删除的键只在本地清掉。
4. 检测到人工修改时不自动覆盖。
5. 人工修改项对应的英文后来又变了，需要人工再看一遍语义。

**有可用更新**表示语言包仍能加载，但有缺失、变化或已删除的键。**文件错误/损坏**表示不能安全加载。界面回退成英文通常是缺键。`{...}` 显示异常通常是占位符被改掉或删掉了。

[设置详解](Settings#简体中文) · [隐私保护](Privacy#简体中文) · [常见问题](FAQ#简体中文) · [首页](Home#简体中文)
