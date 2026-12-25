# 橙盾 OrangeGuard 2.0

![橙盾 2.0 安全概览，演示数据](overview.png)

[查看 v2.0.0 发布页](https://github.com/chencheng666/OrangeGuard/releases/tag/v2.0.0)

适用于 **Apple 芯片 Mac，macOS 14.8 或更高版本**。两个安装包功能相同，任选一个。

| 安装包 | 体积 | 首次使用 |
| --- | ---: | --- |
| [轻量版 DMG](https://github.com/chencheng666/OrangeGuard/releases/download/v2.0.0/OrangeGuard-2.0.0-Lite-arm64.dmg) | 12.03 MB | 首次使用且没有本地库时，在应用中下载病毒库并编译索引。 |
| [完整版 DMG](https://github.com/chencheng666/OrangeGuard/releases/download/v2.0.0/OrangeGuard-2.0.0-arm64.dmg) | 187.08 MB | 内置 ClamAV 病毒库和完整索引，可直接离线扫描。 |

先退出旧版，打开 DMG，将 OrangeGuard 拖到“应用程序”。两版共享监视设置、用户病毒库和隔离区。更新时建议预留 2 GiB。随附的 `.sha256` 文件可用 `shasum -a 256 -c 文件名.dmg.sha256` 校验，请把它和 DMG 放在同一个目录下运行。

**签名说明**　应用使用本地临时签名，未使用 Apple Developer ID 签名，也未经过 Apple 公证。macOS 可能阻止启动。请核对下载来源和校验值，遵循 [Apple 的安全指引](https://support.apple.com/zh-cn/102445) 和所在组织的设备管理规定。

## 日常使用

- 本地查杀使用 ClamAV 1.5.5。可手动检查文件、目录，或在「实时防护」里选择监视目录。实时防护默认关闭，开启后等文件写入稳定再检查。明确命中后复核并隔离，启发式风险仅提示。该版本没有执行前拦截权限，不能保证拦下所有威胁。
- 节能模式下扫描助手空闲约 30 秒后退出。更新时在独立目录准备新库，重新生成索引并试扫，成功后再切换。
- 菜单栏可查看内存占用和系统状态。提供垃圾清理、软件卸载、隔离与恢复等功能，操作前请核对勾选项目。
- 橙盾 AI 默认关闭。开启后可用智能体检、对话助手、深度清理、安全分析。默认接入 DeepSeek，可修改接口和模型，需自备 API Key。密钥按接口保存在本机钥匙串中。调用前先检查发送预览，避免在提问中填写个人或敏感资料。服务商可能收费。模型不能执行命令、删除文件或代替扫描引擎判定。

## 扫描组件

安装包内的 `Contents/Resources/Licenses` 提供上游许可、来源及助手构建文件。[ClamAV 扫描组件源码归档](https://github.com/chencheng666/OrangeGuard/releases/download/v2.0.0/OrangeGuard-2.0.0-ClamAV-source.tar.gz) 附带上游源码、改动脚本和重建说明。此仓库用于分发安装包，GitHub 自动生成的 Source code 只包含本仓库的发布资料。

## 性能记录

[2.0.0 开发阶段的 85 轮计时记录](first-scan.csv) 来自 M1 Pro、32 GiB 内存和 ClamAV 每日库 28221。前 65 轮为实时防护常规组及文件类型补测，64 轮小于 500 毫秒，最长 530.244 毫秒。每轮开始前病毒库和索引均已就绪，扫描助手已退出。时间从外部写入一个小文件算到拿到完整判定，不含首次建库和整盘扫描。另一次并行编译压力测试曾超过 2 秒，实际速度随机器负载、文件大小和内容变化。

## SHA-256

| 版本 | 校验值 |
| --- | --- |
| 轻量版 | `a6ea7661fc851ff44f763866e1d0b18bebdd32c2990d7ead6421e29df30ddaa4` |
| 完整版 | `1b8c039dd3fd15d2565a32540b374af001a2c9572ac6648f9f7122c730f31df4` |
