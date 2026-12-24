# UNUC Sky · iOS 自签测试版

适用于运行 iOS 或 iPadOS 17 及以上的 ARM64 设备。下载 [UNUC Sky 发行页](https://github.com/echo00023/unuc-sky-releases/releases) 的 `ios-arm64.ipa` 和同名 `.sha256`，在 macOS 上执行 `shasum -a 256 -c 文件名.ipa.sha256`。原包只带构建校验用的临时签名，不能直接在普通 iPhone 上安装。

## 签名前准备

- 本机 Mac 需要 Xcode 命令行工具、Python 3.9+ 和钥匙串中可用的 Apple 开发或分发签名身份。证书私钥、描述文件、设备 UDID 均留在本机。请勿将重签后的包上传到公共仓库。
- 在同一开发团队下，为主应用和扩展各创建一个显式 App ID。示例为 `com.example.sky` 和 `com.example.sky.Tunnel`。两者都需启用 **Network Extensions** 并允许 **Packet Tunnel**，扩展 ID 必须以主应用 ID 加点号开头。
- 为这两个 ID 分别生成 iOS Development 或 Ad Hoc 描述文件。两份文件必须包含同一个有效证书和目标设备。普通免费 Apple ID 的 Personal Team 缺少这项能力，只签主应用、剥离扩展或缺少权限都会导致 VPN 无法使用。
- 参阅 Apple 的 [iOS 能力对照表](https://developer.apple.com/help/account/reference/supported-capabilities-ios/)、[Packet Tunnel 权限](https://developer.apple.com/documentation/networkextension/nepackettunnelprovider)和[描述文件说明](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)。

## 在 Mac 上重签

下载同一版本的 `resign.py`，或取源码包中的 `ios/resign.py`。与 IPA 放入同一目录后运行以下命令，按实际文件名替换。

```bash
python3 resign.py UNUC-Sky-0.7.0-ios-arm64.ipa \
  --app-profile App.mobileprovision \
  --tunnel-profile Tunnel.mobileprovision \
  --output Sky-Signed.ipa
```

脚本从本机描述文件读取 Bundle ID，先签 VPN 扩展，再签主应用，最后验证两份签名。可用 `--udid` 在本地核对目标设备。若存在多个可用身份，用 `security find-identity -v -p codesigning` 查找并通过 `--identity` 指定证书指纹。输出路径不能覆盖已有文件。

将已注册的 iPhone 或 iPad 连接至 Mac，在 Xcode 的 Devices and Simulators 窗口选择设备并添加重签后的 IPA。按设备提示启用开发者模式或信任开发者。请从 UNUC Sky 登录并首次连接，批准添加 VPN 配置。应用在连接时向扩展传递临时会话，不能在未启动应用的情况下直接从系统设置建立新连接。

## 使用与排错

- 「自动登录」只在勾选后将会话放入本机钥匙串。启用 VPN 后，流量由独立的 Packet Tunnel 扩展处理。保持连接时重新打开应用会接回当前会话。
- 为减轻扩展内存压力，首次使用默认启用基础分流。局域网、.cn 和一组常用大陆服务域名直连，其他流量交给主策略组。基础分流不使用完整大陆 IP 库。要用订阅规则，请断开后在「线路 → 策略组」切换。大型规则集可能使扩展超出系统内存限制。切换套餐、编辑配置和更新订阅也需先断开。
- 自签版会验证更新清单并提醒新版本。请重新下载 IPA，保持相同团队、主应用及扩展 ID 后重新签名安装。若权限或描述文件到期，重新生成两份文件。安装、升级和网络切换请先在测试设备上验证。
- 需要反馈问题时，请提供系统版本、错误文字及失败阶段，不要发送证书私钥、描述文件、账户令牌或完整订阅。

## 从源码构建

使用 Apple Silicon Mac、带 iPhoneOS SDK 的 Xcode、Node 24、Go 1.27.5 和 Python 3.9+。在源码根目录执行以下命令。

```bash
bash ios/build.sh
python3 -m unittest discover -s ios -p 'test_*.py'
(cd core && go test -timeout 30s -tags with_gvisor,with_low_memory -run '^TestDarwinPacketTunnel$' ./engine)
```

构建产物位于 `artifacts/ios/`，仅含可重签的 IPA 及 SHA-256 文件。构建时不读取个人签名材料。仅在有独立测试模拟器的环境下运行 `bash ios/simulator.sh`，该命令会安装测试包并截取登录页。iOS 模拟器无法代替实际的签名、VPN 授权和蜂窝网络测试。
