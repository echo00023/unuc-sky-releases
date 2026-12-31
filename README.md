# UNUC Sky

登录 UNUC 账户即可同步套餐、节点与分流配置，查看用量和公告。

## 智能调度和自定义出口

在「线路 → 策略组」点亮测速旁的「智能」按钮。连接后，Sky 按最近 8 次 HTTPS 探测的延迟、波动和请求失败率优选组内节点。手动选择成员将关闭该组调度。

在「网络中心 → 代理」可以在线添加、批量导入、编辑和删除 SOCKS5、HTTP、SSH 代理。选择检测入口，点「检测」查看出口 IP 和延迟，再点「绑定」选择节点。检测不改变当前绑定，删除前请先解除绑定。

绑定、换绑、解绑和修改出口都无需重连。新建 TCP 连接使用新配置，已建立的连接保持原路径。实时连接可查看各条连接的实际出口。绑定线路不支持 UDP，节点改名后需重新绑定。

代理配置由本机密钥加密保存。SSH 支持密码认证，建议填写核对过的主机公钥。手动检测会通过所选路径访问 ipwho.is 或 api.ipify.org 查询公网 IP。

## 网络中心

打开「网络中心」即可查看流量概览、实时连接、网络拓扑和流量地图。统计限于本机经 Sky 内核的流量，套餐用量以服务端记录为准。连接明细按需读取，目标默认隐藏。地图以已识别地区为参考，未知位置单独显示。

首页支持 HTTPS 出口验证，可手动重试。使用完整分流时请更新订阅。若曾手动编辑配置，请先备份本地修改，再按需还原订阅默认配置。

断开后可在「代理模式」的高级设置中开启广告过滤、直连 DNS 优选或 Windows 局域网旁路，默认全部关闭。

## 下载 0.8.2

三端使用 [Mihomo 1.19.36](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.36)。升级后请在「线路」页更新订阅，获取各条 REALITY 线路的兼容设置。

| 平台 | 安装包 | 升级方式 |
| --- | --- | --- |
| iOS / iPadOS 17+ ARM64 | [自签 IPA](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.8.2/UNUC-Sky-0.8.2-ios-arm64.ipa) | 保持代理下载，完成后断开旧版 VPN，再按[安装指南](iOS.md)重签主应用和扩展 |
| Windows 10/11 x64 | [单文件 EXE](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.8.2/UNUC-Sky-0.8.2-win-x64.exe) | 先保持连接下载，旧版升级失败可手动安装 |
| Android 8.0+ ARM64 | [APK](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.8.2/UNUC-Sky-0.8.2-android-arm64.apk) | 先保持连接下载，旧版升级失败可手动安装 |

[版本说明与 SHA-256](https://github.com/echo00023/unuc-sky-releases/releases/tag/v0.8.2) · [三端对应源码](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.8.2/UNUC-Sky-0.8.2-source.tar.gz) · [iOS 重签脚本](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.8.2/resign.py) · [签名更新清单](latest.json) · [历史版本](https://github.com/echo00023/unuc-sky-releases/releases)

### 用 iPhone 自签

已有合适证书、描述文件和能同时签署主应用与扩展的手机工具时，可直接在 iPhone 上重签。请保留 Tunnel.appex，关闭移除插件和随机修改 ID 的选项。安装后可在「我的」或登录恢复页点「检查 VPN 扩展」，查看本机扩展、描述文件、系统 VPN 和通信状态。详见[手机重签步骤](https://github.com/echo00023/unuc-sky-releases/blob/main/iOS.md)。

### iOS 策略切换

VPN 已连上但状态尚未同步时，可以直接选择节点、策略组和模式。若扩展没有回应，可确认重连并应用刚才的选择。重连会短暂中断 VPN，期间流量可能直连。取消会保留当前连接。扩展持续无响应时，实时速率和测速可能无法显示。

## 安装

- **Windows 10/11 x64**　下载单文件 EXE，放在个人可写的本地目录。请确保已安装 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。从旧版迁移时先右击托盘图标，选择「退出」。关闭窗口会让客户端留在托盘。
- **Android 8.0+ ARM64**　下载 APK 后按系统提示安装。使用同一发行签名的旧版可以覆盖安装。首次连接时需允许系统 VPN 请求。
- **iOS / iPadOS 17+ ARM64 自签测试版**　安装前请用同一团队的两份描述文件签署主应用与 VPN 扩展，两者都需要 Packet Tunnel 权限。普通免费 Apple ID 个人团队不支持。详见 [Apple 能力表](https://developer.apple.com/help/account/reference/supported-capabilities-ios/)和[本地重签指南](iOS.md)。

## 更新

从 0.7.0 起，应用启动时会检查 GitHub 上的签名清单。可在登录页或「我的 → 检查更新」查看版本说明，Windows 和 Android 的下载和安装分别确认。下载可取消。安装会中断连接，请先保存工作。

Windows 保留原文件名，安装后重新打开。同目录的 `.bak` 是旧版本备份。Android 首次更新时，系统可能要求允许此来源安装应用。授权后回到客户端继续安装，安装完成后重新打开应用。从 0.7.2 起，连接状态下 Windows 检查和下载更新会使用本机内核端口，Android 会使用当前主策略组或全局组。直连模式仍按直连处理。请保持代理到下载和校验完成，旧版更新失败时，可用浏览器先下载完整安装包，再退出托盘或覆盖安装。

iOS 通过同一份签名清单检查更新。从 0.8.0 起可在应用内下载、校验并分享 IPA。更早版本通过官方发布页下载。安装前仍需保持原团队和 Bundle ID，重新签署主应用和扩展。

## 文件校验

各版本提供同名的 `.sha256` 校验文件和签名公钥证书。Windows 可以用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 核对文件。Windows 版本使用自签名证书，系统可能提示未知发布者。无需将证书导入系统根证书库。

| 签名身份 | 证书 SHA-256 |
| --- | --- |
| Windows 和更新清单 | `708ead87bbe47469766dc87a8f9065cd87fd60100c67d07a6b8c8501c961ca79` |
| Android | `2765bace19c76a76aa26702c180b37c8a865fff93e5a724d3e2284e6e603e913` |

## 源码与许可

在[对应版本的附件](https://github.com/echo00023/unuc-sky-releases/releases)中选择 `UNUC-Sky-版本号-source.tar.gz`。解压后请先阅读其中的 README，内含客户端源码、构建说明、依赖版本、Mihomo 及相关许可证。GitHub 自动生成的 “Source code (zip)” 和 “Source code (tar.gz)” 只包含本分发仓库的说明和更新信息。

[GPL-3.0](LICENSE) · [第三方组件](THIRD_PARTY_NOTICES.md)
