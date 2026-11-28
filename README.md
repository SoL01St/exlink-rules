# ExLink 规则仓库

[ExLink](https://github.com/SoL01St/exlindev)（LSPosed 模块：复制/点击链接直接进对应 App）的**分发规则**集合。

复制一条网盘、电商或视频分享链接，ExLink 按这里的规则直接拉起目标 App 的原生分享页 / 详情页，而不是先进内置浏览器再跳一次。

## 在 App 里使用

1. 打开 ExLink → 底部「规则」页
2. 右上角 `⋮` →「从云端导入」
3. 点「使用官方仓库」里的规则包（`全部规则` / `网盘` / `电商` / `内容` / `工具`）
4. 看一眼远端条数与「新增 X · 覆盖 Y」，点「导入 N 条」

导入是**合并**：同一目标 + 同一匹配（`target` + `match`）覆盖本地那条，其余追加。仓库里删掉的规则不会从你手机上消失，需要手动删。

## 地址

| 规则包 | 地址 |
| --- | --- |
| 全部 rules.json | `https://raw.githubusercontent.com/SoL01St/exlink-rules/main/rules.json` |
| packs/netdisk.json 网盘 | `https://raw.githubusercontent.com/SoL01St/exlink-rules/main/packs/netdisk.json` |
| packs/shopping.json 电商 | `https://raw.githubusercontent.com/SoL01St/exlink-rules/main/packs/shopping.json` |
| packs/content.json 内容 | `https://raw.githubusercontent.com/SoL01St/exlink-rules/main/packs/content.json` |
| packs/tools.json 工具 | `https://raw.githubusercontent.com/SoL01St/exlink-rules/main/packs/tools.json` |

`raw.githubusercontent.com` 在国内偶尔连不上，可把 `https://raw.githubusercontent.com/SoL01St/exlink-rules/main/` 换成
`https://cdn.jsdelivr.net/gh/SoL01St/exlink-rules@main/` 再填进 App 的自定义地址框。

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
| `enabled` | 导入时会按「目标应用是否安装」自动关掉未安装的规则，所以仓库里可以全给 `true` |

## 两条约定（重要）

- **列表顺序就是优先级**，先匹配到的生效。所以具体域名要排在泛域名前面：`waimai.meituan.com` 在 `meituan.com` 前、`pan.quark.cn`（夸克网盘）在 `quark.cn`（夸克浏览器）前。
- 仓库里的 `enabled` 全部写 `true`，装没装由 App 自己判断。这样同一个文件在所有人都能用。

## 投稿

规则有误、想加新站点，直接开 issue 或 PR 改 `rules.json` 与对应 `packs/*.json`（两边保持一致）。PR 请附一条能复现的链接。

## 许可

规则数据以 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) 公有领域贡献；ExLink 本体是 MIT。
