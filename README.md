# SnakeGPT Android WebView App

这是一个极简安卓 WebView 壳 App。安装后会直接打开：

`https://share.snakegpt.vip/`

## 功能

- 直接加载指定网站
- 支持 JavaScript
- 支持 DOM Storage / Cookie
- 支持网页内文件选择上传
- 手机返回键优先返回网页上一页
- 非 http/https 链接会尝试交给系统应用打开

## 方式一：用 Android Studio 打包 APK

1. 解压本项目。
2. 用 Android Studio 打开项目文件夹 `SnakeGPTWebView`。
3. 等待 Gradle Sync 完成。
4. 点击菜单：`Build` -> `Build Bundle(s) / APK(s)` -> `Build APK(s)`。
5. 打包完成后，APK 通常在：

   `app/build/outputs/apk/debug/app-debug.apk`

6. 把 APK 传到安卓手机，允许“安装未知来源应用”，然后安装。

## 方式二：用 GitHub Actions 自动打包 APK

1. 在 GitHub 新建一个仓库。
2. 把这个项目里的所有文件上传到仓库。
3. 打开仓库的 `Actions` 页面。
4. 运行 `Build APK` 工作流。
5. 打包结束后，在工作流页面底部下载 `SnakeGPT-debug-apk`。
6. 解压后得到 `app-debug.apk`，传到手机安装。

## 修改网址

打开：

`app/src/main/java/vip/snakegpt/wrapper/MainActivity.java`

修改这一行：

```java
private static final String HOME_URL = "https://share.snakegpt.vip/";
```

## 注意

这个 App 只是把网站封装成安卓 App，不会绕过网站登录、风控、证书错误、地区限制或服务限制。
如果网站本身在手机浏览器里无法正常使用，这个 App 也可能同样无法正常使用。
