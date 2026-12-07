# Y Player · 正式版通道

这个仓库只做两件事：

1. 存放 **正式版** APK（Releases）
2. 提供应用内更新用的 `update.json`

Y Player 的「设置 → 检查更新」只读取本仓库 `update.json` 里的 `stable` 字段。

## update.json

```json
{
  "stable": {
    "version": "1.0.0",
    "versionCode": 572,
    "apkUrl": "…/Y-PLAYER-1.0.0.apk",
    "sha256": "…",
    "notes": "更新说明"
  },
  "beta": { "…": "内部测试版，客户端不读取" }
}
```

- `versionCode` 必须大于用户当前安装版本才会提示更新
- `sha256` 可选；填了会在安装前校验，包不完整直接拒绝
- 客户端固定读 `stable`，测试版永远不会被推送
