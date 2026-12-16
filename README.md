# Y Player · 正式版更新通道

这个仓库只做两件事：

1. 存放 **正式版** APK（Releases）
2. 提供正式版应用内更新用的 `update.json`

- 正式版包名：`com.yplayer.app`
- 原包版（`com.YellowGoose.BaiPiao`）有独立仓库：[Y-Player-Original-Releases](https://github.com/lalaladsy/Y-Player-Original-Releases)
- 测试版不在此发布，应用内更新通道不会拉取

## update.json

```json
{
  "stable": {
    "version": "1.0.265",
    "versionCode": 742,
    "apkUrl": "…/Y-PLAYER-1.0.265.apk",
    "sha256": "…",
    "notes": "更新说明",
    "editions": [
      { "id": "standard", "name": "正式版", "packageName": "com.yplayer.app", "…": "…" }
    ]
  },
  "beta": { "…": "内部测试版，客户端不读取" }
}
```

- `versionCode` 必须大于用户当前安装版本才会提示更新
- `sha256` 可选；填了会在安装前校验，包不完整直接拒绝
- 客户端固定读 `stable`，测试版永远不会被推送
