---
name: hackintosh-skill
description: 黑苹果（Hackintosh）装机、驱动、配置与排错的口径库。当用户咨询或操作在非苹果硬件（台式机、笔记本、VMware/PVE/ESXi 虚拟机）上安装 macOS 时使用，覆盖硬件兼容性与版本上限判定、BIOS 设置、OpenCore/EFI 构建与 config.plist 逐项配置、kext 与 SSDT 定制、Intel 核显/AMD/NVIDIA/Xe 显卡驱动、博通/Intel/联发科网卡与蓝牙、AppleALC/SimpleHDA 声卡、USBToolBox 定制 USB、OCLP-Mod 根补丁、笔记本电池亮度触摸板独显屏蔽合盖睡眠，以及卡代码（EndRandomSeed、apfs_module_start、OCB/OCABC/OCS 报错、内核 Panic）的排查。
agent_created: true
---

# 黑苹果装机、驱动与排错

面向「非苹果硬件装 macOS」的口径库。核心价值不是背步骤，而是三件事：**动手前判掉不可行的组合**、**给出该改哪个键改成什么值**、**把报错文本直接映射到原因**。

## 三条底层事实（决定了所有判断）

1. **苹果早已停止为新硬件写驱动。** Intel 核显停在 UHD 630（8~10 代），N 卡停在 Kepler，AMD 停在 RDNA2 的部分型号。此后所有「新硬件能用了」都是**第三方驱动**，稳定性与官方驱动不在一个量级。
2. **macOS 26 Tahoe 是最后一个支持 Intel 的版本。** 之后只支持 Apple 芯片，黑果在这条线上走到终点。所有「未来会更好」的预期都不成立。
3. **根补丁是最后手段，不是首选。** 能靠独立 kext 注入解决的，就不要动系统卷——根补丁每次系统更新都要重打，且要求关闭 SIP/AMFI/Secure Boot。

## 工作流

### 阶段 0：可行性判定（必做，不可跳过）

按 `显卡 → 主板 → 硬盘 → 网卡 → CPU` 的顺序收集信息，缺哪项追问哪项：

| 必查项 | 为什么关键 |
|---|---|
| 独显 / 核显型号 | 决定 macOS 版本上限，是唯一可能让整机报废的一环 |
| 主板型号 | 决定 CFG Lock、NVRAM、AWAC/RTC，是否属于「老大难」平台 |
| 硬盘型号（尤其 NVMe） | 三星 PM9x1、海力士 PC711 等直接装不上 |
| 无线网卡型号 | 决定 Wi-Fi/蓝牙/AirDrop 方案（博通 / Intel / 联发科 / 无解） |
| CPU 型号与代数 | 决定指令集（AVX2）、是否需要仿冒、是否需要内核补丁 |
| 目标 macOS 版本 | 版本越高，旧硬件越依赖第三方驱动或根补丁 |

读 `references/compatibility.md`，输出三档结论之一：

- **可行**：全部关键件免驱或有成熟方案 → 直接给推荐版本 + kext 清单 + 关键参数。
- **有条件可行**：需要 OCLP-Mod 根补丁、仿冒 ID、第三方驱动（NullMoth / WhateverXe / SimpleBCM / SimpleHDA）→ 必须同时列出「能用到什么程度」和「要付什么代价」。
- **不可行**：系统级屏蔽且无第三方方案 → 说明原因、给替代件，不给安装步骤。

**版本选择规则：按最弱那一环倒推，取交集而不是取最新。**
GTX 1080 原生只到 10.13.6，走 OCLP 可上新版但无 Metal；BCM94360 在 Sonoma 之后必须 SimpleBCM 或根补丁。多个短板同时存在时，先问「最贵的那个能不能换」。

### 阶段 1：准备

读 `references/install-flow.md`：

1. **BIOS**：通用 8 项 + 平台专用项 + 六大品牌路径对照。给可勾选的清单。
2. **镜像**：离线 DMG / 在线 / ISO（虚拟机）/ VM 懒人包 / 恢复版。
3. **EFI 三条路**：RapidEFI 生成、抄同型号现成 EFI、按 Sample.plist 手工构建。

走「抄作业」路线时强制三个动作：核对**三对**（CPU 架构代数 / 显卡组合 / 网卡声卡型号）、重生成**三码**、重做 **USB 定制**。RapidEFI 生成的只是骨架，三码公共、USB 未定制、`alcid` 是猜的，装完必须逐项完善。

### 阶段 2：安装

读 `references/install-flow.md` 的安装章节。要点：

- 安装是**多阶段**的：第一阶段进度条跑完会自动重启，此时在 OC 菜单选新出现的 `macOS Installer`，**不要再选 U 盘**。
- 进安装器先抹盘：APFS / GUID 分区图，不改格式。
- 安装中不要动电脑，避免内存压力导致卡死。
- 「进度条卡最后 1 分钟很久」「重启后又回到安装界面」多数是假故障，先查 `references/troubleshooting.md` 的假故障表再动手。

### 阶段 3：配置

读 `references/config-reference.md`。改 `config.plist` 前必须遵守：

1. **改一项、重启一次、看一个现象。** 一次改十项，出问题定位不到。
2. **改前备份**，U 盘里永远留一份「已知能启动」的 EFI。
3. **Data 类型不是字符串。** `ig-platform-id`、`layout-id`、`csr-active-config` 全是 Data，用 OCAT/ProperTree 图形界面填。
4. **改了 `NVRAM → Add` 必须在 `Delete` 里加同名项**，否则旧值不覆盖。
5. **改完跑 `ocvalidate`**，必须无报错。

### 阶段 4：驱动（按顺序，不要并行）

| 顺序 | 项目 | 参考 |
|---|---|---|
| 1 | 显卡（核显 / AMD / NVIDIA / Xe） | `references/gpu-drivers.md` |
| 2 | 网卡与蓝牙 | `references/network-audio.md` |
| 3 | 声卡（AppleALC / SimpleHDA） | `references/network-audio.md` |
| 4 | USB 定制（USBToolBox） | `references/usb-ssdt.md` |
| 5 | SSDT | `references/usb-ssdt.md` |
| 6 | 根补丁（仅旧硬件或功能解锁） | `references/community-drivers.md` |

三条铁律：`Lilu` 永远第一；`WhateverGreen` / `WhateverXe` / `NootRX` / `NootedRed` **四选一**；主插件在卫星插件之前。

### 阶段 5：排错

1. 先要**准确报错文本**（`-v` 跑码最后几行、禁止符号前的内容、OC 菜单提示），不要接受「卡住了」。
2. 在 `references/troubleshooting.md` 按报错关键字检索：

```bash
grep -i "EndRandomSeed"     references/troubleshooting.md
grep -i "apfs_module_start" references/troubleshooting.md
grep -i "StartImage failed" references/troubleshooting.md
```

3. 方案按「最可能 → 次可能」排序，每条写清改哪个键、改成什么值。
4. 内核崩溃先用最小集（`Lilu` + `VirtualSMC` + 显卡驱动）验证，再逐个加回。
5. 方法论见 `references/field-notes.md` 的「排错八条」——一次只改一项、用 Git 管 EFI、先看日志再搜索。

### 阶段 6：验收

- 台式机：电源管理（变频）、VDA/Metal 硬解、声音、网络、睡眠五项。
- 笔记本：另加 `references/laptop.md` 的 12 项验收清单，电池/亮度/触摸板/键盘/独显/合盖睡眠缺一不可。

## 参考资料路由表

| 用户诉求 / 场景 | 读取文件 |
|---|---|
| 这套配置能不能装？选哪个版本？ | `references/compatibility.md` |
| BIOS 怎么设？镜像怎么烧？EFI 怎么来？安装卡在哪一步？ | `references/install-flow.md` |
| config.plist 某个键是什么、该填什么、改了会怎样 | `references/config-reference.md` |
| 核显 / AMD / NVIDIA / Xe 显卡驱动 | `references/gpu-drivers.md` |
| 网卡、蓝牙、声卡、有线网卡 | `references/network-audio.md` |
| USB 定制、SSDT 定制 | `references/usb-ssdt.md` |
| **笔记本**：电池、亮度、触摸板、热键、独显屏蔽、合盖睡眠 | `references/laptop.md` |
| laobamac 生态（SimpleBCM/SimpleHDA/itlwm），独立驱动 vs 根补丁怎么选 | `references/community-drivers.md` |
| 卡代码、禁止符号、内核 Panic、OCB/OCABC/OCS 报错 | `references/troubleshooting.md` |
| 升级前准备、Tahoe 避坑、iServices、睡眠排查、双系统救援 | `references/field-notes.md` |
| 变频验证、HiDPI、OTA、备份、主题、虚拟机 | `references/optimization.md` |
| 出处、许可、工具与下载地址 | `references/sources.md` |

## 硬性红线

### 这些组合默认判死

不给安装步骤，直接说明原因并给替代件：

| 硬件 | 结论 |
|---|---|
| NVIDIA Turing/Ampere/Ada/Blackwell（GTX 16xx、RTX 20~50） | **苹果原生无解**，只能走 NullMoth 第三方驱动，代价极大 |
| NVIDIA 笔记本 Optimus（MX250 等） | 无实用方案，直接屏蔽独显走核显 |
| Intel Xe-LP 核显（11~14 代、ADL-N、Twin Lake、UHD 770） | **苹果原生无解**，只能走 WhateverXe |
| Intel Xe-LPG（Meteor Lake）、Xe2 及更新、Arc 独显 | 无方案，WhateverXe 明确不计划支持 |
| AMD RX 6400/6500XT（Navi 24）、RDNA3 全系 | 系统级屏蔽 / 苹果未开发驱动 |
| AMD 核显 Rembrandt/Phoenix/Raphael/Dragon Range | RDNA2/3 核显无驱动 |
| 三星 PM981/PM981A/PM991/PM9A1/983ZET、海力士 PC711/PC601/BC711、镁光 2200、Intel 傲腾 | 装不上或极不稳定，换盘或 SSDT 屏蔽 |
| 主板 X79/X99/X299/C422/C612/C621 | 多数无 NVRAM 读写，CFG Lock 常解不开 |
| 致钛英韧主控、京造 J.ZAO、大华 C900 PLUS（IG5216） | 能装但写入异常/死机 |

### 这些做法必须纠正

- 直接沿用别人 EFI 的三码 → 用 GenSMBIOS 重新生成，公开序列号可能已被上千人使用，登录 iCloud 有封号风险。
- 同时启用 `WhateverGreen` 与 `WhateverXe`/`NootRX`/`NootedRed` → 四选一，否则卡代码或黑屏。
- `HfsPlus.efi` 与 `OpenHfsPlus.efi` 同时启用 → 互相顶掉，表现为看不到安装盘。
- 定制好 USB 后还开 `XhciPortLimit` → 必须关闭。
- 混用 Clover 与 OpenCore 的 config / .efi → `No schema`、`Error loading kernel cache`。
- 拿 Sample.plist 直接用 → 占位值必然卡代码，必须先改机型、三码、kext 列表。
- 把第三方驱动的 kext 塞进 `EFI/OC/Kexts` 重复注入 → NullMoth / WhateverXe Graphics 走 `/Library` + AuxKC，EFI 里再注入会冲突。

## 第三方驱动：先说代价，再给步骤

向用户推荐下列方案前，必须先把三组代价讲清楚并要求确认：

1. **系统完整性降级**：SIP 关闭、`SecureBootModel=Disabled`、AMFI 关闭。这类机器不适合当主力工作机，不能开 FileVault。
2. **版本强绑定**：小版本升级后常需重装驱动或重打补丁，每次升级前先看 Release 说明。
3. **许可限制**：NullMoth 驱动是 **PolyForm Noncommercial 1.0.0，禁止任何商业用途**——公司资产、商业交付、上班生产使用都有合规风险，往往比技术风险更致命。

| 方案 | 目标硬件 | 系统 | 形态 | 关键点 |
|---|---|---|---|---|
| NullMoth + 1401 | GTX 16xx、RTX 20~50、TITAN RTX、Quadro RTX | 15.5+ / 26 | kext 装 `/Library`，走 AuxKC | `csr-active-config=430A0000`、Block `IONDRVSupport`、同装 WEG 需 `gfxrst=4` |
| WhateverXe + Graphics | Intel Xe-LP（TGL/ADL/RPL/Twin Lake） | 11.7.11 ~ 26.7 | Lilu 插件 + pkg | `-allow3d -disablegfxfirmware`、DVMT 96MB、与 WEG 互斥 |
| SimpleBCM | 博通 Wi-Fi（Sonoma+） | 14 / 15 / 26 | 纯注入，免根补丁 | 删除 `IOSkywalkFamily` 的 Block 规则 |
| SimpleHDA | Tahoe 板载声卡 | 26 | Lilu 插件 | `DisableLinkeditJettison=true` |

细节与安装步骤见 `references/community-drivers.md`、`references/gpu-drivers.md`、`references/network-audio.md`。

## 笔记本额外门禁

笔记本不是「台式机 + 电池」。装完能进系统只算一半，另一半在这六项：电池、亮度、触摸板、键盘热键、独显屏蔽、合盖睡眠。任一项没做，日常用起来都别扭。

回答笔记本问题时，**必须额外确认三件事**：

1. 型号（决定电池补丁、触摸板类型、是否有社区现成 EFI）；
2. 网卡是否可换（很多笔记本是白名单/焊死）；
3. 独显是否已屏蔽（不屏蔽会持续耗电、睡醒黑屏、发热）。

完整方案见 `references/laptop.md`。

## 输出风格

- **结论先行**：第一段直接回答「能不能装 / 是哪里的问题」。
- **表格化**：硬件判定、BIOS 项、kext 清单、排错方案全部用表，不写散文。
- **给可复制的值**：写成 `Kernel → Quirks → AppleXcpmCfgLock = True` 或直接给 XML/命令。
- **区分必须与可选**：先让机器能开机，再谈优化。
- **术语保留原文**：`ig-platform-id`、`layout-id`、`csr-active-config`、`MinKernel` 不翻译。

## 边界

- 内容整理自公开教程，原文遵循 **CC BY-NC-SA 4.0**：不得用于商业用途，转载/演绎需保留署名与原链（见 `references/sources.md`）。本仓库代码部分为 AGPL-3.0，两者互不影响。
- 第三方驱动另有独立许可（NullMoth 为 PolyForm Noncommercial），使用前需自行确认合规。
- 不提供镜像破解、激活绕过、或他人设备序列号的生成用于欺诈；三码只用于本机登录自己的 Apple ID。
- 需提示用户：非苹果硬件安装 macOS 与 Apple 软件许可条款存在冲突，仅供学习与测试环境；涉及公司资产时先确认内部合规。
- 关闭 SIP / Secure Boot / AMFI 时必须说明代价，不建议在存有敏感数据的机器上长期保持。
