# iOS 自签名安装与续签指南

[English](ios-self-signing.md)

DSH Remote 的 iOS 客户端目前以**未签名 IPA** 形式发布，不上架 App Store。本文以 [SideStore](https://sidestore.io/) 为例，说明如何在自己的 iPhone 或 iPad 上完成首次安装，以及之后如何**只用手机完成续签**。

> 首次安装需要一台电脑配合（USB + iloader）；装好 SideStore 后，安装、更新和续签都可以直接在设备上完成。也可以继续通过 [TestFlight 内测](https://github.com/liguobao/ds-harness-remote/issues/20) 使用，无需自签名。

## 你需要什么

- 一台运行 **iOS/iPadOS 16.4 或更高版本**的 iPhone 或 iPad，已设置锁屏密码。
- 一个可正常登录的 **Apple ID**（免费账户即可，支持双重认证）。付费 Apple Developer 账户不是必需；付费后可解除 3 个自签名应用的数量上限，并把签名有效期从 7 天延长到 365 天。
- 可用的 **Wi-Fi**；SideStore 安装、更新、刷新应用时还需要开启 [LocalDevVPN](https://apps.apple.com/app/localdevvpn/id6755608044)。
- **仅首次需要**：电脑（Windows、macOS 或 Linux）、USB 数据线，以及 [iloader](https://iloader.app)；Windows 需先安装 iTunes，Linux 需安装 usbmuxd。
- 从本仓库下载的未签名 IPA（见下一节）。

先了解免费 Apple ID 的几项限制，避免中途卡住：

- 同一时间最多安装 **3 个**自签名应用（包括 SideStore 自身）。
- 每 7 天最多新建 **10 个 App ID**；每次续签、覆盖安装会复用已有 App ID。
- DSH Remote 自带一个 Live Activity（实时活动）扩展（WidgetKit `.appex`），需要额外占用一个 App ID；重新签名时工具会一并处理主应用和扩展。

## 1. 下载未签名 IPA

从 [GitHub Releases](https://github.com/flytutu-susu/ds-harness-remote/releases/latest) 下载最新的 `dsh-remote-ios-<tag>-unsigned.ipa`。

- 在手机上打开 Release 页面，点击 IPA 附件即可下载到「文件」App 的「下载」目录；在电脑上下载则可以隔空投送（AirDrop）或经 iCloud Drive 传到手机。
- 不需要解压 IPA，SideStore 可以直接选择 `.ipa` 文件。
- 如果最新 Release 暂时没有 IPA，可以在 [Actions → iOS unsigned IPA](https://github.com/flytutu-susu/ds-harness-remote/actions/workflows/ios-unsigned-ipa.yml) 找到最近一次成功运行，下载 `ios-unsigned-ipa-<sha>` 构建产物（保留 14 天，需登录 GitHub 账号）；解压后里面的 `dsh-remote-ios-<version>-<build>-unsigned.ipa` 就是要安装的文件。
- 请只使用本仓库 Release 或 Actions 提供的文件；第三方转发的 IPA 可能被重新打包。

## 2. 首次准备：安装 SideStore 并安装 DSH Remote

### 2.1 安装并连接 LocalDevVPN

从 App Store 安装 [LocalDevVPN](https://apps.apple.com/app/localdevvpn/id6755608044)。打开后点击 **Connect**（首次会请求添加 VPN 配置，选择允许并输入锁屏密码）。

SideStore 依靠这个本机 VPN 与设备内部服务通信。**每次在 SideStore 中安装、更新或刷新应用之前，都要先确认 LocalDevVPN 已连接并保持 Wi-Fi 连接。**

### 2.2 用电脑安装 SideStore

以下步骤只需做一次（SideStore 自身过期且无法打开时也需要重做）：

1. 在电脑上从 [iloader.app](https://iloader.app) 下载并安装 iloader。
2. 用 USB 连接 iPhone 与电脑；在手机上点「信任此电脑」并输入锁屏密码。
3. 打开 iloader，用你的 Apple ID 登录（不必与 iCloud 账户相同，但之后在手机上要用同一个），选择你的设备（未显示时点 **Refresh Devices** /「刷新设备」），然后在 **Installers** /「快捷安装」下点击 **SideStore（稳定版）**（英文界面为 **SideStore (Stable)**）。
4. 在手机上打开 **设置 → 通用 → VPN 与设备管理 → 开发者应用**，选择以你的 Apple 账户命名的项目，点「信任 …」，再点「允许并重新启动」并输入锁屏密码。
5. 打开 **设置 → 隐私与安全性 → 开发者模式**，开启后按提示重启设备。
6. 打开 LocalDevVPN 并点 **Connect**；然后打开 SideStore，用刚才的 Apple ID 登录。
7. 进入 SideStore 的 **My Apps**，点击 SideStore 这一行右侧的 **7 DAYS** 倒计时，手动刷新一次以完成初始化。若提示撤销或创建签名证书，选择 **Yes** 或 **Refresh Now**。

完成后 SideStore 会回到主屏幕。如果 iloader 或设备信任环节出错，请参看 SideStore 官方的[前置条件](https://docs.sidestore.io/zh/docs/installation/prerequisites)和[安装步骤](https://docs.sidestore.io/zh/docs/installation/install)；iloader 本身的问题可向其 [GitHub 仓库](https://github.com/nab138/iloader/issues)反馈。

### 2.3 在 SideStore 中安装 DSH Remote

确保 IPA 已保存到「文件」App「下载」目录，Wi-Fi 已连接，LocalDevVPN 处于连接状态：

1. 打开 SideStore，进入 **My Apps**，点击左上角的 **+**。
2. 在 **Install App** 窗口中选择 **Choose from Files**，选中下载好的 `.ipa` 文件。
3. 等待签名与安装完成。期间保持 SideStore 在前台、网络不要切换；如果弹出 Apple ID 验证或撤销/创建证书的提示，按屏幕提示继续。
4. 回到主屏幕，打开新出现的 **DSH Remote**。如果首次启动提示「未受信任的开发者」，前往 **设置 → 通用 → VPN 与设备管理**，信任对应的开发者证书后重试。
5. 用与 Host 端相同的账号登录 DSH Remote 即可连接你的 Host。

## 3. 后续续签：只在手机上完成

免费 Apple ID 签出的开发证书有效期是 **7 天**。到期后应用会无法打开，需要在 SideStore 中重新签名；付费开发者账户则为 365 天。续签只是用同一 Apple ID 重签，**不会清除 DSH Remote 的本地数据**，Host 端的会话也不受影响。

每次续签按以下步骤操作：

1. 连接 Wi-Fi，打开 **LocalDevVPN** 并点 **Connect**。
2. 打开 **SideStore**；如果提示登录，使用与首次安装相同的 Apple ID。
3. 进入 **My Apps**，点击顶部的 **Refresh All**；或者点击 DSH Remote 这一行右侧的剩余天数倒计时（例如 `6 DAYS`），只刷新这一个应用。
4. 等待刷新完成。进度结束后倒计时会重置，应用恢复可用。如有撤销/创建证书提示，选择 **Yes** / **Refresh Now**。
5. 如刷新时 DSH Remote 正在运行，建议先上滑关闭它再重试，以免 SideStore 跳过正在运行的应用。

建议在倒计时归零前一两天的空闲时间操作，不要等到过期才处理。

> SideStore 自身也会过期，它同样会显示在 **My Apps** 中。使用 **Refresh All** 可以一并续签 SideStore；如果 SideStore 已经过期到无法打开，则需要按 2.2 节用电脑通过 iloader 重新安装 SideStore，再进入本文流程刷新 DSH Remote。

### 自动续签（可选）

SideStore 支持后台刷新，但需要满足条件，不能完全替代手动检查：

1. 打开 SideStore 的 **Settings**，找到 **Refreshing Apps** 分组。
2. 开启 **Background Refresh**，让 SideStore 在已连接 Wi-Fi 时尝试后台刷新应用。可同时开启 **Disable Idle Timeout**，避免刷新或安装过程中设备自动锁屏休眠。
3. 保持 LocalDevVPN 在需要自动续签的时间段内连接，并保持 Wi-Fi 连接。

iOS 会自行决定后台刷新的执行时机，且 SideStore 官方要求安装、更新、刷新时开启 LocalDevVPN。因此请把自动续签当作辅助：每周（或至少每次看到剩余天数不多时）打开 SideStore 检查一次，必要时手动点 **Refresh All**。

## 4. 更新到新版本

1. 从 [Releases](https://github.com/flytutu-susu/ds-harness-remote/releases/latest) 下载新版未签名 IPA。
2. 确保 LocalDevVPN 已连接且 Wi-Fi 可用，在 SideStore 的 **My Apps** 点 **+ → Choose from Files**，选择新版 IPA 安装。
3. **不要先删除旧版 DSH Remote**：用相同 Apple ID 覆盖安装会原地更新并保留应用数据。删除应用会清空其本地数据。
4. 打开新版确认可以正常连接 Host。

续签和更新都建议沿用首次安装时的 Apple ID，以免签名身份变化导致无法覆盖安装。

## 5. 常见问题

| 现象 | 处理 |
| --- | --- |
| 过几天后图标变暗、提示「无法验证 App」或应用无法打开 | 免费签名到期。连接 LocalDevVPN 和 Wi-Fi 后到 SideStore → My Apps 刷新 DSH Remote；如果 SideStore 自身也已过期，先用电脑重装 SideStore。 |
| 安装或刷新失败，提示 `AFC` 连接失败、无 Wi-Fi/VPN 连接 | 确认 LocalDevVPN 与 Wi-Fi 已连接，关闭冲突的 VPN 或 DNS 过滤；重试并重启 SideStore 与 LocalDevVPN。仍失败时用 iloader 更新[配对文件](https://docs.sidestore.io/zh/docs/advanced/pairing-file)。 |
| 系统更新或重置后无法刷新 | 配对文件可能过期，按官方[配对文件](https://docs.sidestore.io/zh/docs/advanced/pairing-file)指南用 iloader 替换。 |
| SideStore 登录失败、卡在安装或提示 Anisette 错误 | 在 SideStore 的 Settings 中更换 Anisette URL 为官方服务器，或参考官方[常见问题](https://docs.sidestore.io/zh/docs/faq)与[故障排查](https://docs.sidestore.io/zh/docs/troubleshooting/common-issues)。避免使用来路不明的旧 Anisette 服务器，以免账户被锁。 |
| 提示应用数量或 App ID 达到上限 | 免费账户最多 3 个自签名应用（含 SideStore），每 7 天最多 10 个新 App ID；删除不用的自签名应用或等待重置；付费开发者账户可解除 3 个应用上限并把有效期延长到 365 天。 |
| 应用装上了但 Live Activity 不显示或应用无法启动 | 签名工具必须同时重签 `.appex` 与内嵌框架；请使用 SideStore 或下文列出的成熟工具，不要只签外层 App。 |
| 提示「未受信任的开发者」 | 到 **设置 → 通用 → VPN 与设备管理** 信任对应开发者证书。 |

更完整的账号、安装和错误代码说明见 SideStore 官方的[常见问题](https://docs.sidestore.io/zh/docs/faq)、[故障排查](https://docs.sidestore.io/zh/docs/troubleshooting/common-issues)和[错误代码](https://docs.sidestore.io/zh/docs/troubleshooting/error-codes)。

## 6. 其他签名工具

SideStore 是本文推荐方案，因为首次安装后即可脱离电脑续签。其他工具也能处理这份未签名 IPA，区别主要在续签方式：

| 工具 | 首次安装 | 后续续签 | 说明 |
| --- | --- | --- | --- |
| SideStore | 电脑 + iloader | 手机连接 LocalDevVPN 和 Wi-Fi 后刷新，可开启后台刷新 | 本文步骤 |
| [AltStore Classic](https://altstore.io) | 电脑安装 AltServer 并侧载 | 需要同一网络中的 AltServer 保持运行，通过 AltStore 刷新 | 适合习惯 AltStore 的用户，仍依赖电脑 |
| [Sideloadly](https://sideloadly.io) | 电脑 + USB（配对后可用 Wi-Fi 连接） | 电脑端 Sideloadly Daemon 在设备经 Wi-Fi 或 USB 连接时自动续签；也可手动重签 | 仍依赖电脑，自动续签需守护进程可用 |
| Xcode | macOS + 源码构建真机安装 | 通过 Xcode 重新安装 | 面向开发者，构建方法见 [iOS 构建与发布](ios-build-and-release.md) |
| ESign、爱思助手等第三方工具 | 视工具而定 | 视工具而定 | 证书来源与数据处理方式需自行确认；不建议使用共享企业证书或他人提供的描述文件 |

## 7. 关于未签名 IPA 与安全

- 未签名 IPA 不包含任何签名证书或描述文件，因此无法直接安装；签名完全由你和你的签名工具用**自己的 Apple ID** 完成。
- 安装包包含主应用、Live Activity 扩展（`<bundleIdentifier>.attention`）以及内嵌框架，签名工具会一并重签。项目没有开启需要付费开发者账户的推送等 entitlements，个人免费 Apple ID 即可运行，包括本地的 Live Activity。
- 本项目不收集、也不需要你的 Apple ID 或密码。只在 SideStore、iloader 等可信工具的界面中登录 Apple ID；不要向任何人提供验证码。
- 建议仅从本仓库 Release/Actions 下载 IPA，并优先使用个人 Apple ID 签名；共享企业证书随时可能被吊销，也可能带来隐私风险。

## 相关链接

- SideStore 文档：[前置条件](https://docs.sidestore.io/zh/docs/installation/prerequisites) · [安装](https://docs.sidestore.io/zh/docs/installation/install) · [常见问题](https://docs.sidestore.io/zh/docs/faq) · [故障排查](https://docs.sidestore.io/zh/docs/troubleshooting/common-issues) · [配对文件](https://docs.sidestore.io/zh/docs/advanced/pairing-file)
- [iloader](https://iloader.app) · [LocalDevVPN（App Store）](https://apps.apple.com/app/localdevvpn/id6755608044)
- [DSH Remote Releases（未签名 IPA）](https://github.com/flytutu-susu/ds-harness-remote/releases/latest) · [未签名 IPA 工作流](https://github.com/flytutu-susu/ds-harness-remote/actions/workflows/ios-unsigned-ipa.yml)
- [iOS 构建与发布](ios-build-and-release.md) · [iOS 未签名 IPA 说明](ios-build-and-release.md#unsigned-ipa-for-self-signing)
- [TestFlight 内测入口（issue #20）](https://github.com/liguobao/ds-harness-remote/issues/20)
