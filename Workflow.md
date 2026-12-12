# Workflow · 首次使用

[English](#english) | [简体中文](#简体中文)

```mermaid
flowchart LR
    A["Copy · 复制"] --> B{"Listening? · 监听中？"}
    B -->|Yes| C["Type and privacy filters · 类型与隐私过滤"]
    C -->|Allowed| D{"Pin service · 置顶服务"}
    C -->|Allowed| E{"History service · 历史记录服务"}
    D -->|On| F["Popup · 临时卡片"]
    E -->|On| H["SQLite · 本地历史"]
    H --> I["Find or favorite · 查找或收藏"]
    F -->|Pin| G["Pinned card · 置顶卡片"]
    I -->|Pin| G
```

## English

### Try one clip

1. Open **Settings → Basic**. Leave **Pin service** and **History service** on. Under **Privacy**, check that listening is active and text capture is enabled.
2. Copy a harmless line such as `Room 302 · 14:30`. A card appears without taking focus. Move the pointer over it to reveal the buttons. The default dismissal delay is three seconds.
3. Select **Pin**. Drag the card beside your notes, then switch windows. The card stays visible. Favorite it and close it with **Unpin**.
4. Open **Clipboard**, search for `302`, and look in Favorites. Pin the result to see it again without changing the system clipboard. Double-click the row if you want to paste it elsewhere.

### Try a quieter setup

Turn off only **Pin service** and copy a different line. It should appear in history without a card. To avoid recording the next copy, pause listening **before** copying. Resume when ready.

If no card or record appears, check [the two services](Features#english) and [troubleshooting](FAQ#english).

[Usage](Usage#english) · [Settings](Settings#english) · [Privacy](Privacy#english) · [Home](Home#english)

## 简体中文

### 用一条记录试一遍

1. 打开**设置 → 基础设置**，保持**置顶服务**和**历史记录服务**开启。在**隐私**里确认监听未暂停，允许捕获文本。
2. 复制一行不含隐私的内容，例如 `302 会议室 · 14:30`。卡片出现时不会抢走焦点。默认三秒后自动关闭，移入鼠标即可看到操作按钮。
3. 点击**钉住**，把卡片拖到笔记旁，再切换窗口。卡片仍然可见。点击**加入收藏**，然后用**取消置顶**关闭卡片。
4. 打开**剪贴板**，搜索 `302`，查看收藏列表。从记录重新钉住可以再次对照，系统剪贴板不会改变。如果需要在别处粘贴，双击记录即可复制。

### 试试安静记录

只关闭**置顶服务**，再复制另一段文字。历史里会出现新记录，桌面不弹窗。如果下一次复制不希望留下记录，请在**复制前**暂停监听，用完再恢复。

如果卡片和历史都没出现，请查看[两个服务的组合](Features#简体中文)和[常见问题](FAQ#简体中文)。

[使用指南](Usage#简体中文) · [设置详解](Settings#简体中文) · [隐私保护](Privacy#简体中文) · [首页](Home#简体中文)
