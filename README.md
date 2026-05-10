# MiCode Notes — 桌面小组件模块（App Widget）

本仓库收录 **MiCode 便签** 中与 **桌面小组件（2×2 / 4×4）** 相关的源码与资源片段，便于小组分工集成或个人作业提交。上游项目为 MiCode 社区开源的 Notes（Apache License 2.0），详见根目录 [`NOTICE`](NOTICE)。

## 作者信息

| 项目 | 内容 |
|------|------|
| 姓名 | 彭咨琪 |
| 学号 | 202205134208 |
| GitHub | [Zero1223first/widget-module-upload](https://github.com/Zero1223first/widget-module-upload) · `git clone https://github.com/Zero1223first/widget-module-upload.git` |
| 说明 | 课程小组作业中，本人负责桌面小组件（App Widget）模块的材料整理与本仓库提交；源码著作权与许可以上游 MiCode Notes 及 [`NOTICE`](NOTICE) 为准。 |

---

## 模块职责

- 在桌面提供 **2×2** 与 **4×4** 两种尺寸的便签小组件。
- 通过 `ContentResolver` 查询 `NotesProvider` 暴露的笔记数据，展示摘要与背景样式。
- 点击小组件：进入 **`NoteEditActivity`**（查看/新建关联笔记）或 **`NotesListActivity`**（访客/隐私模式下的兜底跳转）。
- 删除小组件时，在数据库中清理对应 `widget_id` 绑定。

---

## 目录结构（合入主工程时请保持包名与路径）

```
src/net/micode/notes/widget/
├── NoteWidgetProvider.java      # 抽象基类：更新 RemoteViews、PendingIntent、删除清理
├── NoteWidgetProvider_2x.java   # 2×2 尺寸
└── NoteWidgetProvider_4x.java   # 4×4 尺寸

res/layout/
├── widget_2x.xml
└── widget_4x.xml

res/xml/
├── widget_2x_info.xml           # AppWidgetProviderInfo
└── widget_4x_info.xml
```

---

## 集成步骤

### 1. 拷贝文件

将上述 `src` 与 `res` 中的文件合并到主工程 **相同相对路径**（包名 `net.micode.notes` 需与主工程一致）。

### 2. 注册组件（AndroidManifest）

在 `<application>...</application>` **内部**加入 `docs/AndroidManifest-widget-snippet.xml` 中的两段 `<receiver>`（勿单独作为合法 Manifest 直接编译，仅作粘贴片段）。

### 3. 字符串资源

主工程 `res/values/strings.xml`（及 `values-zh-rCN`、`values-zh-rTW` 若需要）需包含至少：

| 资源名 | 用途 |
|--------|------|
| `app_widget2x2` | 2×2 小组件在选取器中的名称 |
| `app_widget4x4` | 4×4 小组件在选取器中的名称 |
| `widget_havenot_content` | 尚未关联笔记时的提示文案 |
| `widget_under_visit_mode` | 访客模式下占位文案 |

（可从上游 MiCode Notes 对应 `strings.xml` 中复制同名条目。）

### 4. 运行时依赖（由主工程提供，本仓库不包含）

小组件代码依赖主工程中的类型与资源，集成前请确认主工程已包含例如：

- `net.micode.notes.data.Notes`（含 `CONTENT_NOTE_URI`、`NoteColumns`、`INTENT_EXTRA_*` 等）
- `net.micode.notes.tool.ResourceParser`（小组件背景图资源映射）
- `net.micode.notes.ui.NoteEditActivity`、`net.micode.notes.ui.NotesListActivity`
- `R.layout.widget_2x` / `R.layout.widget_4x` 及布局内 `@id/widget_bg_image`、`@id/widget_text` 等与现有代码一致

---

## 广播与隐私模式

`receiver` 中监听 `android.intent.action.PRIVACY_MODE_CHANGED`：在访客模式下小组件可切换为占位文案并跳转列表页；行为与上游实现一致。

---

## 许可证

软件本体著作权及许可证条款以 MiCode 社区与 **Apache License 2.0** 为准，见 [`NOTICE`](NOTICE)。

---

## English summary

This repo contains the **desktop App Widget** slice (2×2 and 4×4) extracted from **MiCode Notes**. Copy `src/` and `res/` into the main app preserving packages, merge the `<receiver>` blocks from `docs/AndroidManifest-widget-snippet.xml` into your `AndroidManifest.xml` inside `<application>`, and ensure the string resources and runtime dependencies listed above exist in the host project. Licensed under **Apache 2.0**; see `NOTICE`.

**Course submission:** Peng Ziqi (彭咨琪), student ID **202205134208** — individual widget-module packaging for a group software-engineering assignment. Repository: [github.com/Zero1223first/widget-module-upload](https://github.com/Zero1223first/widget-module-upload).
