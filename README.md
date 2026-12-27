# PWA Dock · PWA2APP

[English](README.en.md) · 简体中文

一个 Android 网页应用容器与启动器：输入自己常用网站或 PWA 地址，保存到 Dock，并在应用内使用 Mozilla GeckoView 打开或添加桌面快捷方式。它不是把网页代码转换成独立 APK 的工具，也不保证任意网页原生兼容。

## 功能

- 保存网页地址与可选显示名称，尝试读取网页图标和主题颜色。
- 站点独立会话上下文、GeckoView 内浏览，提供打开、快捷方式、清除会话和删除入口。
- 支持网页请求的文件/权限、原生输入提示、下载与通知路径；功能取决于网站、GeckoView 及 Android 权限。
- Compose Fluent 风格界面，支持软键盘底部留白。

## 构建

Android 8.0（API 26）及以上 ARM64 设备；使用支持项目 Gradle 9.4.1 与 Android SDK API 36（minor 1）的 Android Studio 和兼容 JDK（源码目标 Java 17）。

```bash
git clone https://github.com/NornsInteractive/PWA2APP.git
cd PWA2APP
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

Windows 用 `gradlew.bat` 替代 `./gradlew`。输出 APK 在 `app/build/outputs/apk/debug/`。使用 Android Studio Run 或在自己的测试设备安装 APK；发布版需要自己的签名配置，覆盖安装需原签名。

## 使用示例

1. 打开 PWA Dock，在 **PWA URL** 输入可信网站，例如 `https://example.com`。
2. **App Name (optional)** 可写 `Example`，点击 **Save app**；保存卡片应出现。
3. 点 **Open** 进入 GeckoView；需要系统桌面入口时点 **Shortcut**，按系统提示确认。
4. 网页权限提示按实际需要同意或拒绝，不要授权不可信网站。**Clear session** 或 **Delete** 可能使登录信息/网页状态或保存条目丢失，确认后再操作。

## 常见问题与安全边界

- 域名加载失败：优先检查 HTTPS、网络、网页兼容性，而不是放宽权限。Manifest 允许 cleartext，但不应用于提交密码或私密内容。
- 网页登录、相机、麦克风、定位、通知依赖各站点及系统授权。快捷方式不是独立 APK，也不意味着后台推送、离线 Service Worker 或所有浏览器 API 都可靠可用。
- 本地网页容器并非隔离不可信站点的通用安全沙箱。未知网页可产生外部导航或下载提示。
- 此文档根据源码和 Gradle 配置完成，未新编译/真机测试。

源码：[MainActivity.kt](app/src/main/java/com/norns/pwa2app/MainActivity.kt) · [AndroidManifest.xml](app/src/main/AndroidManifest.xml) · [app Gradle](app/build.gradle.kts)。未发现单独根 LICENSE；GeckoView 等依赖按各自许可。
