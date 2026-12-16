# Y Player · 更新通道

这个仓库只做两件事：

1. 存放 **正式版** 与 **原包版** 的 APK（Releases）
2. 提供应用内更新用的 `update.json`

Y Player 的「设置 → 检查更新」读取本仓库 `update.json`，会列出正式版与原包版两个发行版。

## 发行版

| 发行版 | 包名 | APK | 说明 |
|---|---|---|---|
| 正式版 | `com.yplayer.app` | `Y-PLAYER-<版本>.apk` | 推荐；以 Y Player 命名的独立包名 |
| 原包版 | `com.YellowGoose.BaiPiao` | `Y-PLAYER-<版本>-original.apk` | 沿用原分支包名，功能与正式版一致，可同时安装 |
| 测试版 | `com.YellowGoose.BaiPiao.beta` | 不在此仓库发布 | 内部测试用，应用内更新通道不会拉取 |

## update.json

```json
{
  "stable": {
    "version": "1.0.261",
    "versionCode": 738,
    "apkUrl": "…/Y-PLAYER-1.0.261.apk",
    "sha256": "…",
    "notes": "更新说明",
    "editions": [
      { "id": "standard", "name": "正式版", "packageName": "com.yplayer.app", "…": "…" },
      { "id": "original", "name": "原包版", "packageName": "com.YellowGoose.BaiPiao", "…": "…" }
    ]
  },
  "beta": { "…": "内部测试版，客户端不读取" }
}
```

- `versionCode` 必须大于用户当前安装版本才会提示更新
- `sha256` 可选；填了会在安装前校验，包不完整直接拒绝
- 客户端固定读 `stable`，测试版永远不会被推送
