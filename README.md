# UNUC Sky

登录 UNUC 账户即可同步套餐、节点与分流配置，查看用量和公告。

## 下载 0.7.1

| 平台 | 安装包 | 升级方式 |
| --- | --- | --- |
| iOS / iPadOS 17+ ARM64 | [自签 IPA](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.1/UNUC-Sky-0.7.1-ios-arm64.ipa) | 先断开旧版 VPN，再按[安装指南](iOS.md)重签主应用和扩展 |
| Windows 10/11 x64 | [单文件 EXE](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.1/UNUC-Sky-0.7.1-win-x64.exe) | 从 0.7.0 起可在应用内更新 |
| Android 8.0+ ARM64 | [APK](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.1/UNUC-Sky-0.7.1-android-arm64.apk) | 从 0.7.0 起可在应用内更新 |

[版本说明与 SHA-256](https://github.com/echo00023/unuc-sky-releases/releases/tag/v0.7.1) · [三端对应源码](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.1/UNUC-Sky-0.7.1-source.tar.gz) · [iOS 重签脚本](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.1/resign.py) · [签名更新清单](latest.json) · [历史版本](https://github.com/echo00023/unuc-sky-releases/releases)

### 用 iPhone 自签

已有合适证书、描述文件和能同时签署主应用与扩展的手机工具时，可直接在 iPhone 上重签。请保留 Tunnel.appex，关闭移除插件和随机修改 ID 的选项。安装后可在「我的」或登录恢复页点「检查 VPN 扩展」，查看本机扩展、描述文件、系统 VPN 和通信状态。详见[手机重签步骤](https://github.com/echo00023/unuc-sky-releases/blob/main/iOS.md)。

### iOS 连接恢复

重新打开应用时，如果系统 VPN 仍在运行，客户端会尝试恢复原来的连接。扩展暂时无法响应时可点「重试同步」。登录恢复页还可单独断开 VPN 并重试，保留自动登录记录。

「我的 → 尝试隐藏 VPN 图标」默认关闭。开启后重新连接会排除 IPv4 路由 `0.0.0.0/31`。图标是否显示取决于系统。遇到网络异常请关闭此项并重连。

## 安装

- **Windows 10/11 x64**　下载单文件 EXE，放在个人可写的本地目录。请确保已安装 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。从旧版迁移时先右击托盘图标，选择「退出」。关闭窗口会让客户端留在托盘。
- **Android 8.0+ ARM64**　下载 APK 后按系统提示安装。使用同一发行签名的旧版可以覆盖安装。首次连接时需允许系统 VPN 请求。
- **iOS / iPadOS 17+ ARM64 自签测试版**　安装前请用同一团队的两份描述文件签署主应用与 VPN 扩展，两者都需要 Packet Tunnel 权限。普通免费 Apple ID 个人团队不支持。详见 [Apple 能力表](https://developer.apple.com/help/account/reference/supported-capabilities-ios/)和[本地重签指南](iOS.md)。

## 更新

从 0.7.0 起，应用启动时会检查 GitHub 上的签名清单。可在登录页或「我的 → 检查更新」查看版本说明，Windows 和 Android 的下载和安装分别确认。下载可取消。安装会中断连接，请先保存工作。

Windows 保留原文件名，安装后重新打开。同目录的 `.bak` 是旧版本备份。Android 首次更新时，系统可能要求允许此来源安装应用。授权后回到客户端继续安装，安装完成后重新打开应用。Android 更新请求使用设备自身网络，需能访问 GitHub。

iOS 通过同一份签名清单检查更新。在应用中打开官方发布页，下载新的 IPA，保持原团队和 Bundle ID 重新签名后安装。

## 文件校验

各版本提供同名的 `.sha256` 校验文件和签名公钥证书。Windows 可以用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 核对文件。Windows 版本使用自签名证书，系统可能提示未知发布者。无需将证书导入系统根证书库。

| 签名身份 | 证书 SHA-256 |
| --- | --- |
| Windows 和更新清单 | `708ead87bbe47469766dc87a8f9065cd87fd60100c67d07a6b8c8501c961ca79` |
| Android | `2765bace19c76a76aa26702c180b37c8a865fff93e5a724d3e2284e6e603e913` |

## 源码与许可

在[对应版本的附件](https://github.com/echo00023/unuc-sky-releases/releases)中选择 `UNUC-Sky-版本号-source.tar.gz`。解压后请先阅读其中的 README，内含客户端源码、构建说明、依赖版本、Mihomo 及相关许可证。GitHub 自动生成的 “Source code (zip)” 和 “Source code (tar.gz)” 只包含本分发仓库的说明和更新信息。

[GPL-3.0](LICENSE) · [第三方组件](THIRD_PARTY_NOTICES.md)
