# XHarvest

原生 **Kotlin + Jetpack Compose** 打造的极速、轻量 Android X (Twitter) 媒体下载器。纯黑 OLED 极简界面、系统默认字体、R8 极致瘦身（Release APK 仅 **1.34 MB**）。

## 核心特性

- **极速多线程并发下载**：OkHttp 独立调度池，支持 **1–80 线程**自定义并发（`maxRequestsPerHost=80`、`ConnectionPool(80, 5m)`），直接拉取原图（`name=orig`）保存至 `/Pictures/twitter`，最高码率 MP4 视频与 GIF 保存至 `/Movies/twitter`（Android MediaStore）。
- **单张自选 & 批量收割**：支持多图推文单张精准下载（`下P1 / P2…`）、多选模式批量下载、自动跳过已下载（SQLite 下载与浏览记录去重）。
- **完整浏览与采集入口**：支持首页时间线（为你推荐 / 正在关注）、书签、喜欢、关键词搜索、作者主页媒体瀑布流，以及系统分享菜单（`ACTION_SEND`）直达解析。
- **多通道登录与 Token 自动补全**：
  - 内置 WebView 网页登录（支持移动/桌面 UA 切换、Client Hints 伪装与清缓存重试）。
  - **剪贴板自动识别**：支持标准 `Cookie`、Cookie-Editor `JSON`、Netscape `cookies.txt`、`cURL` 或单独 40 位 `auth_token`，留空 `ct0` 时自动向 `x.com` 换取最新 `ct0` 与账号信息。
- **轻量与视觉规范**：纯黑 OLED `#000000` 主题、零自定义字体包（系统 `SansSerif`）、零系统 `Toast` 弹窗干扰、R8 代码压缩与资源裁剪。

## 下载与安装

前往本仓库的 [Releases](https://github.com/vrelann01/XHarvest/releases) 页面下载最新 `XHarvest-v1.0.3.apk`（支持 Android 8.0+ / API 26+）。

## 如何获取登录 Token（推荐方式）

若内嵌 WebView 受 X 服务端风控拦截，可直接复用已登录浏览器的 `auth_token`：
1. 在已登录 `https://x.com` 的浏览器中打开开发者工具（`F12` → `Application/存储` → `Cookies` → `https://x.com`）或使用 Cookie-Editor 扩展。
2. 复制 `auth_token` 的值（或整段 Cookie / JSON）。
3. 打开 XHarvest → **账号页** → 点击 **「剪贴板自动识别」**，软件会自动补全 `ct0` 并同步账号信息。

## 本地编译

```bash
./gradlew assembleRelease
```

要求：JDK 17、Android SDK 35、Gradle 8.9+。

## 开源致谢与协议

本项目基于 **MIT License** 开源，仅供个人学习与媒体备份使用，请遵守目标平台服务条款及当地法律法规。

感谢以下开源项目与组件：
- [mikf/gallery-dl](https://github.com/mikf/gallery-dl) — X GraphQL API 结构参考
- [Jetpack Compose & AndroidX](https://developer.android.com/jetpack/compose) — Apache-2.0
- [OkHttp](https://square.github.io/okhttp/) — Apache-2.0
- [Coil](https://coil-kt.github.io/coil/) — Apache-2.0
- [Kotlin Coroutines](https://github.com/Kotlin/kotlinx.coroutines) — Apache-2.0
