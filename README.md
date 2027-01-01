# 3岁儿童益智游戏（iOS 工程）

三合一益智游戏：颜色形状配对、数数小动物、磁力片搭城堡。
游戏本体是 `KidsGame/index.html`（完全离线、无外部请求），SwiftUI + WKWebView 全屏壳，带 App 图标，支持 iPhone / iPad，最低 iOS 16。

## 用 Xcode 编译签名（Mac）

1. 双击打开 `KidsGame.xcodeproj`。
2. 左侧选中 KidsGame 工程 → TARGETS 里选 KidsGame → `Signing & Capabilities` 页签。
3. 勾选 `Automatically manage signing`，`Team` 选你自己的 Apple ID / 开发者账号。
   - 如果提示 Bundle Identifier 已被占用，把 `com.silva.kidsgame` 改成你自己的，比如 `com.你的名字.kidsgame`。
4. 手机用数据线连 Mac，顶部设备选你的 iPhone，点 ▶ Run 就能装到手机上。
   - 免费 Apple ID 签名：装好后到手机「设置 → 通用 → VPN与设备管理」里信任开发者，7 天后需要重新 Run 一次续签。
   - 付费开发者账号：可以 Product → Archive 导出 IPA，或走 TestFlight，有效期长得多。

## 导出 IPA

Product → Archive → Distribute App → 按你的签名方式选 Ad Hoc / Development / App Store Connect，导出 `.ipa` 后再用你的工具签名/安装。

## 说明

- 语音读题用的是网页 speechSynthesis，在 WKWebView 里走系统语音；音效是 WebAudio 合成，右上角可静音。
- 改游戏内容只改 `KidsGame/index.html` 一个文件即可，不用动 Swift 代码。
