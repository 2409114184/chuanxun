# 传讯 2.0 · 下载页

这个仓库是给两个平台分别提供下载的，**安卓和 iOS 已分开**，不会混。

## 目录

- `index.html`：下载首页（会显示两个按钮）
- `android/chuanxun-2.0.apk`：安卓安装包（给安卓手机）
- `ios/`：iPhone 用的网页版（PWA）
  - `index.html`、`manifest.json`、`sw.js` 和图标

## 怎么发布到 GitHub Pages（全程网页操作）

1. 注册/登录 [github.com](https://github.com)。
2. 右上角 `+` → **New repository**，仓库名例如 `chuanxun`，选 **Public**（免费版 Pages 需要公开仓库），点 **Create repository**。
3. 在新仓库页面点 **uploading an existing file**。
4. 把本文件夹里的**所有内容**拖进去（包括 `android`、`ios` 两个文件夹、`index.html`、`README.md`），点 **Commit changes**。
5. 仓库页 → **Settings** → 左侧 **Pages** → Source 选 **Deploy from a branch** → Branch 选 **main**，目录选 **/ (root)** → **Save**。
6. 等 1–2 分钟，刷新 Settings → Pages，会看到网址，形如：
   `https://你的用户名.github.io/chuanxun/`

## 发给别人

- 安卓用户：直接发下载首页 `https://你的用户名.github.io/chuanxun/`，点「下载安卓版」
- 苹果用户：发 `https://你的用户名.github.io/chuanxun/ios/`，让 TA 用 **Safari** 打开后「添加到主屏幕」

> 说明：iPhone 不能通过网页直接安装 App 安装包；这里提供的是可离线使用的网页版。如果需要 App Store / TestFlight 版本，仍然需要 Mac + Xcode + Apple 开发者账号，从 `ios-app/` 工程打包。
