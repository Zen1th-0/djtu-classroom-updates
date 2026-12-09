# 大连交大教室查询 · 发布通道

本仓库是 **App 的公开发布通道**，只包含版本清单与 APK 安装包，**不含源码**。
源码在私有仓库 `Zen1th-0/djtu-classroom`。

## 为什么单独建这个仓库

App 内「检查更新」需要匿名访问版本信息。源码仓库是私有的，
应用里不能内置访问令牌，因此把版本清单与安装包放在这个公开仓库。

## 文件

| 文件 | 用途 |
|---|---|
| `version.json` | 最新版本清单，App 读取后与本机版本号对比 |
| Releases | 各版本 APK，公开直链下载，无需登录 |

## version.json 字段

```json
{
  "versionName": "1.7.0",
  "versionCode": 10,
  "apkUrl": "https://github.com/Zen1th-0/djtu-classroom-updates/releases/download/v1.7.0/djtu-classroom-v1.7.0.apk",
  "releaseNotes": "更新说明",
  "publishedAt": "2026-12-09"
}
```

App 判定规则：`versionCode` 递增 **或** `versionName` 语义化比较更新，任一成立即提示更新。

## App 内读取地址

```
https://raw.githubusercontent.com/Zen1th-0/djtu-classroom-updates/main/version.json
```

## 发布方式（维护者）

在源码仓库执行：`node scripts/publish-release.mjs <apk路径> "更新说明"`