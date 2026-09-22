# Language packs

English and Simplified Chinese are built in. Any other language is a local JSON file. Keys come from the English messages. Only the values are translated.

内置英文和简体中文。其他语言是本地 JSON 文件。键名以英文文案为准，只翻译值。

## English

### References

In the source repository:

- Authoritative keys: `src/locales/en.js`, inside `messages`
- Template: `docs/i18n/language-pack.template.json`
- Short guide: `docs/i18n/README.md`

Do not translate, delete, or rename keys.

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

Rules:

- UTF-8 JSON. No comments, no trailing commas.
- `messages` is an object of string keys and string values.
- Keep placeholders such as `{language}`, `{count}`, `{error}`, `{days}`, and `{size}`. You may move a placeholder inside the sentence. The spelling stays the same.
- Keep JSON escapes such as `\n` and `\"`.
- Do not put API keys, clipboard text, or other private data in a pack.
- `message_status` may be empty on a pack you wrote by hand.

### Filenames

Use an IETF BCP 47-style tag. Hyphens, not underscores.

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

Reserved for built-in or automatic handling: `auto`, `en`, `en-*`, `zh`, `zh-CN`, and `zh-Hans*`.

### Install

Copy the file into the active `locales/` directory. That directory is inside the data folder for your platform. See [Data](Data).

Return to Settings and click **Reload language packs** beside **Open language folder**. The scan is immediate. The tray process does not need a restart.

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

Policy:

1. Translate only missing entries and entries whose English source changed.
2. Reuse unchanged translations.
3. Remove retired keys locally.
4. Do not overwrite a detected human edit.
5. When English later changes under a human-edited entry, review that entry by hand.

**Update available** means the pack still loads, with missing, changed, or retired keys. **File error/corrupt** means it cannot be loaded safely. English fallback usually means a key is missing. A broken `{...}` token usually means a placeholder was edited or removed.

## 简体中文

### 参考文件

在源码仓库中：

- 权威键名：`src/locales/en.js` 的 `messages`
- 模板：`docs/i18n/language-pack.template.json`
- 简短说明：`docs/i18n/README.md`

不要翻译、删除或重命名键名。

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

使用 IETF BCP 47 风格的标签。用连字符，不用下划线。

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

留给内置或自动处理的名称：`auto`、`en`、`en-*`、`zh`、`zh-CN`、`zh-Hans*`。

### 安装

把文件复制到当前生效的 `locales/`。它位于你这个平台的数据目录里。见 [数据](Data)。

回到设置，点击“打开语言目录”旁边的**刷新语言包**。扫描立即进行，不用重启托盘进程。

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

原则：

1. 只翻译缺失项和英文原文变了的项。
2. 未变化的译文直接复用。
3. 英文源已删除的键只在本地清掉。
4. 检测到人工修改时不自动覆盖。
5. 人工修改项对应的英文后来又变了，需要人工再看一遍语义。

**有可用更新**表示语言包仍能加载，但有缺失、变化或已删除的键。**文件错误/损坏**表示不能安全加载。界面回退成英文通常是缺键。`{...}` 显示异常通常是占位符被改掉或删掉了。
