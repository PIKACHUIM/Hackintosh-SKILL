# 实战经验（2026）

FAQ 解决「报错了怎么办」，这一章解决「**怎么少出错**」。

## 经验-01 升级系统前的六件事

1. **备份能启动的 EFI**：整个 `EFI` 文件夹复制到 U 盘，命名带日期和「可用」。
2. **记录当前状态**：OpenCore 版本、各 kext 版本、macOS 版本号，写进备忘录。
3. **先升引导、再升系统**：OC、Lilu、VirtualSMC、显卡驱动先更新到支持目标系统的版本。顺序反了大概率变砖。
4. **关掉 FileVault**：开了之后 EFI 出问题基本没法救，等内部 EFI 验证通过再考虑。
5. **核对机型**：Tahoe 只对应四款 Intel Mac（`iMac20,1`/`20,2`、`MacPro7,1`、`MacBookPro16,x`），机型不匹配会装完进不去。
6. **准备救援盘**：一个 U 盘装 Windows PE 或 Linux Live，用来在紧急情况下改 EFI 分区里的文件。

## 经验-02 macOS Tahoe (26) 专项避坑

Tahoe 是**最后一个支持 Intel 的 macOS**，也是黑果的终点站。它删改了不少东西：

| 变化 | 影响 | 对策 |
|---|---|---|
| 移除 `AppleHDA` | 板载模拟音频全哑，AppleALC 失去挂载对象 | SimpleHDA 或 OCLP-Mod 音频补丁 |
| 博通 Wi-Fi 仍不原生 | BCM94360 等用不了 | SimpleBCM |
| WhateverGreen 在 26 上不稳 | A 卡可能 panic / 黑屏 | 必要时去 WEG，手工 `agdpmod=pikera` |
| 自带 `AppleEthernetRL` | 与 RTL8125 第三方驱动冲突 | 只留一个 |
| 对 VT-d 要求变严 | 部分有线网卡不工作 | 开 VT-d 或 `DisableIoMapper` |
| 液态玻璃 UI 更吃 GPU | 没有硬件加速基本没法用 | 先把显卡搞定再升级 |
| OTA 需要额外配置 | 收不到更新 / 更新后起不来 | `RestrictEvents` + `revpatch=sbvmm` |
| AMD 需要新版内核补丁 | 直接 Kernel Panic | 更新 AMD_Vanilla 补丁集 |

## 经验-03 iServices（iMessage / FaceTime / App Store）

按顺序检查，能解决 90% 的「无法登录 / 无法激活」：

1. **三码是新的**：GenSMBIOS 生成，`SystemSerialNumber`、`MLB`、`SystemUUID` 一套对应，别用网上示例值。
2. **机型与硬件匹配**：8~10 代核显用 `iMac20,x`，带独显用 `MacPro7,1`，笔记本用 `MacBookPro16,x`。
3. **`ROM` 填有线网卡 MAC**（去掉冒号）——这是苹果校验的一环。
4. **`en0` 必须是有线网卡**：`networksetup -listallhardwareports` 确认，无线不能抢 `en0`。
5. **时间与时区正确**：差 8 小时会让证书校验直接失败。
6. **别反复换机型登录**：短时间多次换机型登同一账号容易被风控，宁可从备份 EFI 回滚。
7. 已经登不上：退出 iCloud → 重置 NVRAM → 换一套三码 → 重启再登。别在同一套码上反复试。

## 经验-04 睡眠唤醒排查标准流程

1. 先看是谁把机器叫醒的：

```bash
log show --predicate 'eventMessage contains "Wake reason"' --last 24h
```

2. 对照唤醒源处理：

| 唤醒源 | 含义 | 处理 |
|---|---|---|
| `XHC` / `XHC1` | USB 设备唤醒 | 做 USB 定制，关掉「允许 USB 设备唤醒」 |
| `RTC` / `RTC S3` | 定时唤醒 | `GPRW`/`UPRW` 补丁，或把 `_PRW` 返回值改 0 |
| `GLAN` / `EC` | 网络唤醒 / 嵌入式控制器 | BIOS 关 Wake on LAN |
| `PWRB` | 电源键 | 正常现象 |
| `Bluetooth` | 蓝牙设备 | 断开蓝牙外设再睡一次 |

3. 系统设置里关掉「电源小憩（Power Nap）」和「唤醒以供网络访问」。
4. 台式机用 S3（不是 Modern Standby）；笔记本确认 `SSDT-PLUG`、`SSDT-EC` 已加载。
5. 睡醒黑屏但系统还在跑：核显加 `igfxonln=1`。

## 经验-05 网络排查顺序

1. `networksetup -listallhardwareports` 看接口顺序，`en0` 必须是主网卡。
2. 换过网卡驱动后，**删掉旧的网络服务再重新添加**——Tahoe 上经常「显示已连接但拿不到 IP」，就是旧服务残留。
3. 清缓存：`sudo dscacheutil -flushcache`、`sudo ifconfig en0 down && sudo ifconfig en0 up`。
4. 有线和无线同时在用，调整「服务顺序」让有线优先，iServices 才稳。
5. 驱动装对了仍没信号：确认 `MinKernel/MaxKernel` 没把 kext 排除在当前系统之外。

## 经验-06 双系统与救援

- **两块盘分开装**：装 macOS 时直接拔掉 Windows 盘的数据线，比在 BIOS 里小心更可靠。
- 保留**救援 U 盘**：里面放一份已知能启动的完整 EFI，EFI 出问题时用 U 盘引导进系统去修。
- **Reset NVRAM 是万能第一步**，尤其换机型、换驱动、系统升级之后。
- Windows 更新有时会改启动顺序甚至覆盖 EFI 引导项，事后进 BIOS 手动调回。
- FileVault 在黑果上收益低、风险高，除非有明确需求，默认不开。

## 经验-07 硬件选购：花钱避坑比调参省事

| 类别 | 建议 | 原因 |
|---|---|---|
| 固态 | 西数 SN570/SN850、三星 SATA | TRIM 正常、无兼容黑名单 |
| 固态（避开） | 三星 PM981/PM9A1、海力士 PC601/711、镁光 2200、Intel 傲腾 | 装不上或装完不稳定 |
| 显卡 | 免驱 A 卡（RX 580 / 6600 / 6800） | 一次性解决，不用折腾驱动 |
| 网卡 | BCM94360NG 或 Intel AX210 | 前者免驱，后者驱动成熟 |
| 主板 | 有 CFG Lock 开关、BIOS 质量好 | 少一半排错工作 |
| 有线网卡 | 避开 2.5G/5G 与系统驱动冲突的型号 | 否则要禁用系统驱动 |

## 经验-08 排错方法论（最值钱的一条）

1. **一次只改一项**，改完立刻重启验证。同时改三处，成功了你也不知道是哪处起的作用。
2. **用 Git 管理 EFI 文件夹**，每次改动前提交，出问题直接回滚，比手动备份可靠。
3. **最小化测试**：新建干净 config，只留 Lilu、VirtualSMC、显卡驱动和最必要 SSDT。能复现 = 基础配置问题；不能复现 = 后来加的东西有问题。
4. **先看日志再搜索**：`-v` 的卡点、`log show` 的报错、`opencore-*.log`，比凭现象猜快得多。
5. **内部 EFI 与 U 盘 EFI 必须一致**：最常见的「U 盘能启动、硬盘不能」，就是改了 U 盘忘了同步硬盘。
6. **别抄整份 EFI**：抄结构、抄思路可以，三码、USB、声卡 ID 必须自己重做。
7. **接受「够用就好」**：显卡加速、网络、声音、睡眠四项正常，就已经比 90% 的折腾者强。
