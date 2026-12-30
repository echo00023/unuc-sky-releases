# UNUC Sky · iOS 自签测试版

适用于 iOS / iPadOS 17 及以上 ARM64 设备。下载[本版 IPA](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.8.0/UNUC-Sky-0.8.0-ios-arm64.ipa) 和[校验文件](https://github.com/echo00023/unuc-sky-releases/releases/download/v0.8.0/UNUC-Sky-0.8.0-ios-arm64.ipa.sha256)。IPA 已包含主应用和 VPN 扩展。若已有合适的签名材料和支持扩展的本机重签工具，可以只用手机操作，无需运行脚本或连接 Mac。原包的临时签名仅用于构建校验。

## 在 iPhone 上重签

1. 保持代理连接，在「检查更新」中选择「下载 IPA」。应用会核对签名清单、文件大小和 SHA-256。校验通过后，点「保存或分享 IPA」并存到「文件」或发送给重签工具。首次安装或旧版本没有下载按钮时，使用 Safari 从官方发布页下载 IPA，按同名校验文件核对 SHA-256。完成下载后，再从系统设置断开旧版 UNUC Sky。
2. 将原始 IPA 导入手机上的签名工具（如轻松签）。在本机选择有 Packet Tunnel 权限的签名身份。不要把证书私钥、密码、描述文件或重签后的 IPA 发送给他人或上传到网页。
3. 请保留 `PlugIns/Tunnel.appex`，关闭「移除插件」「移除扩展」及随机修改 ID 等选项。不同工具的选项名称可能有差异。更新时沿用上次的团队、主应用 ID 和扩展 ID。
4. 确认工具会先签扩展，再签主应用，并给两者使用匹配的描述文件。若工具自动处理，点一次签名即可。签好后安装，按 iOS 提示完成设备授权。若当前工具只能处理主应用，或证书缺少权限，请换用支持扩展和相应描述文件的签名方式。客户端无法补授权限。
5. 从 UNUC Sky 内发起首次连接，允许添加 VPN 配置。在「我的 → 检查 VPN 扩展」检查本机安装。自动登录失败页也有同一入口。

### 怎么判断是否漏签

- **未找到扩展** 或 **标识符不匹配** 时，请重新导入原始 IPA，核对是否移除了插件或只改了主应用 ID。
- **未找到扩展描述文件** 时，请检查重签工具的日志和两个目标的配置。文件存在只代表能找到文件，无法证明签名有效或权限足够。
- **UNUC Sky 已连接，当前扩展已响应** 表示此时应用能和该 VPN 扩展通信。若系统显示已连接且网页能打开，但检查时没有回复，先点「重试同步」。仅凭通信失败无法判定漏签。请确认系统 VPN 选中的是 UNUC Sky。

## 证书和描述文件要求

- 在同一开发团队下，为主应用和扩展各创建一个显式 App ID。示例为 `com.example.sky` 和 `com.example.sky.Tunnel`。两者都需启用 **Network Extensions** 并允许 **Packet Tunnel**，扩展 ID 必须以主应用 ID 加点号开头。
- 为这两个 ID 分别生成 iOS Development 或 Ad Hoc 描述文件。两份文件必须包含同一个有效证书和目标设备。普通免费 Apple ID 的 Personal Team 缺少这项能力，只签主应用、剥离扩展或缺少权限都会导致 VPN 无法使用。
- 参阅 Apple 的 [iOS 能力对照表](https://developer.apple.com/help/account/reference/supported-capabilities-ios/)、[Packet Tunnel 权限](https://developer.apple.com/documentation/networkextension/nepackettunnelprovider)和[描述文件说明](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)。

## 可选方式 · 在 Mac 上重签

准备 Xcode 命令行工具、Python 3.9+ 和钥匙串中可用的 Apple 签名身份。先运行 `shasum -a 256 -c 文件名.ipa.sha256` 核对原包。

下载同一版本的 `resign.py`，或取源码包中的 `ios/resign.py`。与 IPA 放入同一目录后运行以下命令，按实际文件名替换。

```bash
python3 resign.py UNUC-Sky-0.8.0-ios-arm64.ipa \
  --app-profile App.mobileprovision \
  --tunnel-profile Tunnel.mobileprovision \
  --output Sky-Signed.ipa
```

脚本从本机描述文件读取 Bundle ID，先签 VPN 扩展，再签主应用，最后验证两份签名。可用 `--udid` 在本地核对目标设备。若存在多个可用身份，用 `security find-identity -v -p codesigning` 查找并通过 `--identity` 指定证书指纹。输出路径不能覆盖已有文件。

将已注册的 iPhone 或 iPad 连接至 Mac，在 Xcode 的 Devices and Simulators 窗口选择设备并添加重签后的 IPA。按设备提示启用开发者模式或信任开发者。请从 UNUC Sky 登录并首次连接，批准添加 VPN 配置。应用在连接时向扩展传递临时会话，不能在未启动应用的情况下直接从系统设置建立新连接。

## 使用与排错

- 即使提示状态同步中，也可以直接选择节点、策略组成员或模式。客户端会向当前 VPN 扩展发送一次请求并核对账号与套餐。扩展未回复时，请查看「检查 VPN 扩展」的通信提示。
- 若扩展持续无法回应，选择线路或模式后可确认「重连并应用选择」。这会短暂断开 VPN，期间流量可能直连。取消会保留当前连接。重连成功但扩展仍无回复时，实时速率和测速仍可能不可用。

- 「自动登录」只在勾选后将会话放入本机钥匙串。启用 VPN 后，流量由独立的 Packet Tunnel 扩展处理。保持连接时重新打开应用会尝试接回当前会话。
- 系统 VPN 已连接、网页也能正常打开时，先点「重试同步」。扩展通信中断期间会保留 VPN，并暂停显示未确认的速率。若无法恢复登录，可点「断开 VPN 并重试」，确认后会中断网络隧道，保留自动登录记录。也可以在系统设置中断开后重新进应用。
- 「我的 → 尝试隐藏 VPN 图标」默认关闭。开启后重新连接会将 `0.0.0.0/31` 排除在 IPv4 VPN 路由之外，IPv6 配置不变。此实验功能可能影响网络连接，系统仍可能显示图标。出现异常时请关闭并重连。实际连接状态以系统 VPN 设置为准。
- 为减轻扩展内存压力，首次使用默认启用基础分流。局域网、.cn 和一组常用大陆服务域名直连，其他流量交给主策略组。基础分流不使用完整大陆 IP 库。要用订阅规则，请断开后在「线路 → 策略组」切换。大型规则集可能使扩展超出系统内存限制。切换套餐、编辑配置和更新订阅也需先断开。
- 「网络中心」仅统计经过内核的流量。实时连接和速率从当前 VPN 扩展按需读取。应用和扩展使用独立沙箱，主应用在查看统计时和主动断开前同步每日与累计字节数，不同步浏览明细到磁盘。从系统直接断开时，离线历史显示上次同步的数值，重新连接后可读取扩展内的记录。
- 自签版可在应用内下载更新。下载时请保持应用运行，校验通过后及时保存，系统可能清理临时文件。更新前请先断开旧版 VPN，保持相同团队、主应用及扩展 ID 后重新签名安装。若权限或描述文件到期，重新生成两份文件。安装、升级和网络切换请先在测试设备上验证。
- 需要反馈问题时，请提供系统版本、错误文字及失败阶段，不要发送证书私钥、描述文件、账户令牌或完整订阅。

## 从源码构建

使用 Apple Silicon Mac、带 iPhoneOS SDK 的 Xcode、Node 24、Go 1.27.5 和 Python 3.9+。在源码根目录执行以下命令。

```bash
swiftc ios/App/Installation.swift ios/Tests/InstallationTests.swift -o /tmp/sky-install && /tmp/sky-install
swiftc ios/Shared/PacketRPC.swift ios/Tests/PacketRPCTests.swift -o /tmp/sky-rpc && /tmp/sky-rpc
swiftc ios/Shared/PacketRPC.swift ios/App/Session.swift ios/Tests/RecoveryTests.swift -o /tmp/sky-recovery && /tmp/sky-recovery
bash ios/build.sh
python3 -m unittest discover -s ios -p 'test_*.py'
(cd core && go test -timeout 30s -tags with_gvisor,with_low_memory -run '^TestDarwinPacketTunnel$' ./engine)
```

构建产物位于 `artifacts/ios/`，仅含可重签的 IPA 及 SHA-256 文件。构建时不读取个人签名材料。仅在有独立测试模拟器的环境下运行 `bash ios/simulator.sh`，该命令会安装测试包并截取登录页。iOS 模拟器无法代替实际的签名、VPN 授权和蜂窝网络测试。
