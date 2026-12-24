# UNUC Sky

UNUC 的 Windows、Android 和 iOS 客户端。登录 UNUC 账户后可以同步套餐、节点和规则，查看用量与公告。

[iOS 自签版](https://github.com/echo00023/unuc-sky-releases/releases/tag/v0.7.0-ios.1) · [下载最新正式版](https://github.com/echo00023/unuc-sky-releases/releases/latest) · [历史版本和对应源码](https://github.com/echo00023/unuc-sky-releases/releases)

## 下载 0.7.0

[Windows 单文件 EXE](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.0/UNUC-Sky-0.7.0-win-x64.exe) · [Android APK](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.0/UNUC-Sky-0.7.0-android-arm64.apk) · [Windows 和 Android 对应源码](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.0/UNUC-Sky-0.7.0-source.tar.gz) · [版本说明与 SHA-256](https://github.com/echo00023/unuc-sky-releases/releases/tag/v0.7.0)

[iOS 自签 IPA](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.0-ios.1/UNUC-Sky-0.7.0-ios-arm64.ipa) · [重签脚本](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.0-ios.1/resign.py) · [iOS 安装说明](iOS.md) · [iOS 对应源码](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.7.0-ios.1/UNUC-Sky-0.7.0-ios-source.tar.gz) · [iOS 版本说明与校验文件](https://github.com/echo00023/unuc-sky-releases/releases/tag/v0.7.0-ios.1)

Windows 和 Android 旧版用户请手动安装一次 0.7.0。后续版本可在应用内更新。[签名更新清单](latest.json) 由应用读取。

## 安装

- **Windows 10/11 x64**　下载单文件 EXE，放在个人可写的本地目录。请确保已安装 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。从旧版迁移时先右击托盘图标，选择「退出」。关闭窗口会让客户端留在托盘。
- **Android 8.0+ ARM64**　下载 APK 后按系统提示安装。使用同一发行签名的旧版可以覆盖安装。首次连接时需允许系统 VPN 请求。
- **iOS / iPadOS 17+ ARM64 自签测试版**　安装前请用同一团队的两份描述文件签署主应用与 VPN 扩展，两者都需要 Packet Tunnel 权限。普通免费 Apple ID 个人团队不支持。详见 [Apple 能力表](https://developer.apple.com/help/account/reference/supported-capabilities-ios/)和[本地重签指南](iOS.md)。

## 更新

从 0.7.0 起，应用启动时会检查 GitHub 上的签名清单。可在登录页或「我的 → 检查更新」查看版本说明，Windows 和 Android 的下载和安装分别确认。下载可取消。安装会中断连接，请先保存工作。

Windows 保留原文件名，安装后重新打开。同目录的 `.bak` 是旧版本备份。Android 首次更新时，系统可能要求允许此来源安装应用。授权后回到客户端继续安装，安装完成后重新打开应用。Android 更新请求使用设备自身网络，需能访问 GitHub。

iOS 通过同一份签名清单检查更新。在应用中打开官方发布页，下载新的 IPA，保持原团队和 Bundle ID 重新签名后安装。此次 iOS 测试版单独补发，后续三个平台共用版本号和发布页。

## 文件校验

各版本提供同名的 `.sha256` 校验文件和签名公钥证书。Windows 可以用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 核对文件。Windows 版本使用自签名证书，系统可能提示未知发布者。无需将证书导入系统根证书库。

| 签名身份 | 证书 SHA-256 |
| --- | --- |
| Windows 和更新清单 | `708ead87bbe47469766dc87a8f9065cd87fd60100c67d07a6b8c8501c961ca79` |
| Android | `2765bace19c76a76aa26702c180b37c8a865fff93e5a724d3e2284e6e603e913` |

## 源码与许可

在[对应版本的附件](https://github.com/echo00023/unuc-sky-releases/releases)中选择 `UNUC-Sky-版本号-source.tar.gz`。解压后请先阅读其中的 README，内含客户端源码、构建说明、依赖版本、Mihomo 及相关许可证。GitHub 自动生成的 “Source code (zip)” 和 “Source code (tar.gz)” 只包含本分发仓库的说明和更新信息。

[GPL-3.0](LICENSE) · [第三方组件](THIRD_PARTY_NOTICES.md)
