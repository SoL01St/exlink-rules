# ExLink 规则仓库

[ExLink](https://github.com/SoL01St/exlindev)（LSPosed 模块：复制 / 点击链接直接进对应 App）的**分发规则**仓库。

复制一条网盘、电商或视频分享链接，ExLink 按这里的规则直接拉起目标 App 的原生分享页 / 详情页，而不是先进内置浏览器再跳一次。

## 内容

整个仓库只有一份规则文件 `rules.json`，不分类。想只导入其中几条，在 App 的预览列表里取消勾选即可。

## 在 App 里使用

1. 打开 ExLink → 底部「规则」页
2. 右上角 `⋮` →「从云端仓库恢复」
3. 打开对话框时自动拉取官方仓库，列表里逐条预览（名称、匹配内容、打开方式）
4. 默认全选，需要哪几条就取消哪几条（顶部有「全选」开关）
5. 点「导入选中 N 条」

导入是**合并**：同一目标 + 同一匹配（`target` + `match`）覆盖本地那条，其余追加。仓库里删掉的规则不会从你手机上消失，需要手动删。

## 地址

| 用途 | 地址 |
| --- | --- |
| 主源 | `https://raw.githubusercontent.com/SoL01St/exlink-rules/main/rules.json` |
| 镜像 | `https://cdn.jsdelivr.net/gh/SoL01St/exlink-rules@main/rules.json` |

`raw.githubusercontent.com` 在国内偶尔连不上，App 里主源失败会自动切镜像；也可以自己把镜像地址填进「其他地址」。

## 文件格式

```json
{
  "dispatch": [
    {
      "name": "百度网盘",
      "match": "pan.baidu.com",
      "matchMode": "host",
      "target": "com.baidu.netdisk",
      "action": "scheme",
      "scheme": "bdnetdisk://n/action.SHARE_LINK?surl={1}",
      "extract": "pan\\.baidu\\.com/s/1([a-zA-Z0-9_-]+)",
      "source": "copy",
      "clearClipboardBeforeJump": false,
      "enabled": true
    }
  ]
}
```

| 字段 | 说明 |
| --- | --- |
| `name` | 规则名，只用于显示 |
| `match` | 匹配内容。`matchMode` 不是 `regex` 时，换行 / 逗号 / 空格 / 顿号都算分隔符，一行可写多个 |
| `matchMode` | `host` 域名（相等或以 `.匹配值` 结尾）、`exact` 整串相等、`regex` 正则、`text` 纯文本特征 |
| `target` | 目标应用包名 |
| `action` | `view` 普通打开、`send` 分享（`ACTION_SEND`）、`scheme` 自定义 URL Scheme、`copy` 只复制 |
| `scheme` / `template` | `scheme` 动作要展开的模板，支持 `{url}` `{url_enc}` `{scheme}` `{host}` `{path}` `{query}` `{1}`…`{9}` `{text_enc}` |
| `extract` | 正则以捕获组取占位符；配合 `scheme` 里的 `{1}` `{2}` |
| `resolve302` | 短链先跟 302 拿到真实地址再匹配 |
| `source` | `both` 复制与点击都生效、`copy` 只在复制时、`click` 只在点击时 |
| `clearClipboardBeforeJump` | 从复制直达气泡跳转前是否清空系统剪贴板，仅复制来源生效；默认 `false`。清空失败会取消跳转 |
| `enabled` | 是否启用。导入时还会按「目标应用是否安装」自动关掉未安装的 |

## 三条约定（重要）

- **列表顺序就是优先级**，先匹配到的生效。具体域名要排在泛域名前面：`waimai.meituan.com` 在 `meituan.com` 前、`pan.quark.cn`（夸克网盘）在 `quark.cn`（夸克浏览器）前。
- 仓库里的 `enabled` 一律写 `true`：导入时 App 会按「目标应用装没装」自动开关，装了的就是启用的，没装的自动关掉。已经在你手机上的同一条规则只会被跳过、不会覆盖，所以你手动关掉的规则不会被重新打开。
- 只依赖目标 App **真实注册**的入口。闲鱼不认 `https://h5.m.goofish.com/...`（系统只会弹选择器），所以走自家 scheme `fleamarket://item?id={1}`，`itemId` 用 `extract` 取。
- 短链（`m.tb.cn`、`e.tb.cn` 这类）要开 `resolve302` + `redistribute`：它们回的是 200 + 页面里 JS 跳转，不是 302；先展开拿到真实地址，再按真实域名匹配一次，才能正确分给闲鱼 / 淘宝。
- `clearClipboardBeforeJump` 仅在复制直达气泡跳转时生效，点击链接胶囊不受影响；云规则默认 `false`，只有确实需要避免目标应用读取剪贴板并重复弹窗时才设为 `true`。

## 投稿

规则有误、想加新站点，直接开 issue 或 PR 改 `rules.json`。PR 请附一条能复现的链接，以及目标 App 能不能真的接收这个链接（可以先用 `cmd package resolve-activity -a android.intent.action.VIEW -d <链接> -p <包名>` 验一下）。

## 许可

规则数据以 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) 公有领域贡献；ExLink 本体是 MIT。
