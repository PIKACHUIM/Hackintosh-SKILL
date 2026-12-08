---
name: hackintosh-skill
description: 黑苹果（Hackintosh）装机、驱动、配置与排错的口径库（单文件版）。当用户咨询或操作在非苹果硬件（台式机、笔记本、VMware/PVE/ESXi 虚拟机）上安装 macOS 时使用，覆盖硬件兼容性与版本上限判定、BIOS 设置、OpenCore/EFI 构建与 config.plist 逐项配置、kext 与 SSDT 定制、Intel 核显/AMD/NVIDIA/Xe 显卡驱动、博通/Intel/联发科网卡与蓝牙、AppleALC/SimpleHDA 声卡、USBToolBox 定制 USB、OCLP-Mod 根补丁、笔记本电池亮度触摸板独显屏蔽合盖睡眠，以及卡代码（EndRandomSeed、apfs_module_start、OCB/OCABC/OCS 报错、内核 Panic）的排查。
agent_created: true
standalone: true
---

# 黑苹果装机、驱动与排错（单文件版）

这是 `hackintosh-skill` 的单文件形态：把主工作流与 12 个参考资料分册压缩进一个 Markdown，供**无法读取外部目录**的场景使用——API system prompt、单文件注入、离线问答、纯文本语料。在能读目录的宿主里请用 `SKILL.md` + `references/`，那一版粒度更细。

核心价值不是背步骤，而是三件事：**动手前判掉不可行的组合**、**给出该改哪个键改成什么值**、**把报错文本直接映射到原因**。

**体量与注入建议**：全文约 4.3 万汉字（≈3 万 token）。上下文充裕时整篇注入即可；上下文紧张时按需裁剪，优先级从高到低为 **§11 红线 → §2 兼容性 → §0 三条事实 → §9 报错速查 → §5 显卡 → §4 config**，§12 出处与 §10 优化可整段省略（不影响技术判断）。

## 目录

- §0 三条底层事实
- §1 工作流（阶段 0~6）
- §2 兼容性判定与版本选择
- §3 准备与安装
- §4 config.plist 逐项参考
- §5 显卡驱动
- §6 网卡、蓝牙、声卡与根补丁
- §7 USB 定制与 SSDT
- §8 笔记本专项
- §9 报错速查
- §10 验收、优化、升级与虚拟机
- §11 硬性红线
- §12 出处、许可与资源

---

## §0 三条底层事实

这三条决定了后面所有判断，回答任何问题前先在心里过一遍。

1. **苹果早已停止为新硬件写驱动。** Intel 核显停在 UHD 630（8~10 代），N 卡停在 Kepler，AMD 停在 RDNA2 的部分型号。此后所有「新硬件能用了」都是**第三方驱动**，稳定性与官方驱动不在一个量级。
2. **macOS 26 Tahoe 是最后一个支持 Intel 的版本。** 之后只支持 Apple 芯片，黑果在这条线上走到终点。所有「未来会更好」的预期都不成立。
3. **根补丁是最后手段，不是首选。** 能靠独立 kext 注入解决的，就不要动系统卷——根补丁每次系统更新都要重打，且要求关闭 SIP/AMFI/Secure Boot。

三条配套的使用纪律：

- 先判死，再给步骤。不可行的组合给替代件，不给安装流程。
- 一次改一项、重启一次、看一个现象。
- 术语保留原文：`ig-platform-id`、`layout-id`、`csr-active-config`、`MinKernel` 不翻译。

---

## §1 工作流（阶段 0~6）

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

读 §2，输出三档结论之一：

- **可行**：全部关键件免驱或有成熟方案 → 直接给推荐版本 + kext 清单 + 关键参数。
- **有条件可行**：需要 OCLP-Mod 根补丁、仿冒 ID、第三方驱动（NullMoth / WhateverXe / SimpleBCM / SimpleHDA）→ 必须同时列出「能用到什么程度」和「要付什么代价」。
- **不可行**：系统级屏蔽且无第三方方案 → 说明原因、给替代件，不给安装步骤。

**版本选择规则：按最弱那一环倒推，取交集而不是取最新。**
GTX 1080 原生只到 10.13.6，走 OCLP 可上新版但无 Metal；BCM94360 在 Sonoma 之后必须 SimpleBCM 或根补丁。多个短板同时存在时，先问「最贵的那个能不能换」。

### 阶段 1：准备

1. **BIOS**：通用 8 项 + 平台专用项 + 六大品牌路径对照（§3.1）。给可勾选的清单。
2. **镜像**：离线 DMG / 在线 / ISO（虚拟机）/ VM 懒人包 / 恢复版。
3. **EFI 三条路**：RapidEFI 生成、抄同型号现成 EFI、按 Sample.plist 手工构建（§3.4）。

走「抄作业」路线时强制三个动作：核对**三对**（CPU 架构代数 / 显卡组合 / 网卡声卡型号）、重生成**三码**、重做 **USB 定制**。RapidEFI 生成的只是骨架，三码公共、USB 未定制、`alcid` 是猜的，装完必须逐项完善。

### 阶段 2：安装

- 安装是**多阶段**的：第一阶段进度条跑完会自动重启，此时在 OC 菜单选新出现的 `macOS Installer`，**不要再选 U 盘**。
- 进安装器先抹盘：APFS / GUID 分区图，不改格式。
- 安装中不要动电脑，避免内存压力导致卡死。
- 「进度条卡最后 1 分钟很久」「重启后又回到安装界面」多数是假故障，先查 §3.8 的表再动手。

### 阶段 3：配置

改 `config.plist` 前必须遵守五条：

1. **改一项、重启一次、看一个现象。** 一次改十项，出问题定位不到。
2. **改前备份**，U 盘里永远留一份「已知能启动」的 EFI。
3. **Data 类型不是字符串。** `ig-platform-id`、`layout-id`、`csr-active-config` 全是 Data，用 OCAT/ProperTree 图形界面填。
4. **改了 `NVRAM → Add` 必须在 `Delete` 里加同名项**，否则旧值不覆盖。
5. **改完跑 `ocvalidate`**，必须无报错。

### 阶段 4：驱动（按顺序，不要并行）

| 顺序 | 项目 | 位置 |
|---|---|---|
| 1 | 显卡（核显 / AMD / NVIDIA / Xe） | §5 |
| 2 | 网卡与蓝牙 | §6.1~§6.4 |
| 3 | 声卡（AppleALC / SimpleHDA） | §6.5 |
| 4 | USB 定制（USBToolBox） | §7.1 |
| 5 | SSDT | §7.2 |
| 6 | 根补丁（仅旧硬件或功能解锁） | §6.6 |

三条铁律：`Lilu` 永远第一；`WhateverGreen` / `WhateverXe` / `NootRX` / `NootedRed` **四选一**；主插件在卫星插件之前。

### 阶段 5：排错

1. 先要**准确报错文本**（`-v` 跑码最后几行、禁止符号前的内容、OC 菜单提示），不要接受「卡住了」。
2. 在 §9 按报错关键字检索，用报错里的**稳定片段**（`EndRandomSeed`、`apfs_module_start`、`StartImage failed`），不要用含地址与时间戳的整行。
3. 方案按「最可能 → 次可能」排序，每条写清改哪个键、改成什么值。
4. 内核崩溃先用最小集（`Lilu` + `VirtualSMC` + 显卡驱动）验证，再逐个加回。
5. 方法论见 §10.5 的「排错八条」：一次只改一项、用 Git 管 EFI、先看日志再搜索。

### 阶段 6：验收

- 台式机：电源管理（变频）、VDA/Metal 硬解、声音、网络、睡眠五项。
- 笔记本：另加 §8.10 的 12 项验收清单，电池/亮度/触摸板/键盘/独显/合盖睡眠缺一不可。

---

## §2 兼容性判定与版本选择

### 2.1 整体底线

四条同时满足才值得动手：

- CPU：Intel 或 AMD，**必须支持 AVX2**（macOS 12+ 硬性要求，可补丁绕过但代价大）。
- 显卡：Intel 2~10 代核显 / AMD 免驱卡 / NVIDIA Kepler。11 代以后的 Xe 核显与 Turing 以后的 N 卡需要第三方驱动。
- 主板：Intel Core/Xeon 的 X79~X299，或 AMD Ryzen 之后的主板。
- 硬盘：**不是**三星 PM9x1、海力士 PC711 这类已知不可用盘。

### 2.2 主板

优先品牌：微星、技嘉、华硕、华擎。核心判据不是品牌，而是 **BIOS 里有没有 CFG Lock 选项**——它关联 MSR 0xE2 是否可读写，也就是 NVRAM 读写支持。

| 情况 | 处理 |
|---|---|
| BIOS 有 CFG Lock 选项 | 关掉即可，最省事 |
| 没有该选项 | `Kernel → Quirks` 开 `AppleCpuPmCfgLock` + `AppleXcpmCfgLock`，或用工具解锁 |
| BIOS 质量差、选项残缺 | 直接换板，不要硬扛 |

**知名「老大难」平台**：`X79`、`X99`、`X299`、`C422`、`C612`、`C621`。多数**没有或不支持 NVRAM 读写**，即使解锁 CFG Lock 也大概率卡在 CFG 阶段。遇到这些平台先降低预期。

### 2.3 CPU

指令集门槛：

| macOS 版本 | 要求 |
|---|---|
| 10.11 及更早 | SSE3 |
| 10.12+ | SSE4 |
| 10.14+ | SSE4.2 |
| 12+ | AVX2（可补丁绕过，性能与稳定性打折） |

架构：32 位 CPU 只到 10.6.8；64 位可到最新（含 macOS 26）。线程上限：10.10 及更早 24 线程；10.11+ 64 线程（含双路）。

品牌与仿冒：

- **AMD**：需内核补丁（Ryzen/Threadripper 17h；Bulldozer/Jaguar 15h/16h），用 AMD_Vanilla 补丁集。
- **Intel 11 代起**：需仿冒 10 代 CPU ID，核显不可用。
- **奔腾/赛扬**：需仿冒 CPU，常需 `AppleXcpmExtraMsrs`。
- **12 代及更新**：大小核需要 `CpuTopologyRebuild.kext` + `ProvideCurrentCpuInfo`（或 `SSDT-PLUG-ALT`）。

Intel 平台：

| 代际 | 结论 | 备注 |
|---|---|---|
| Core 2 / Pentium D | 不可装 | 无 SSE4.2 |
| 1 代 Clarkdale/Arrandale、Nehalem/Westmere | 可装 | 需 CPU 仿冒 + 核显补丁，核显基本无解 |
| 2~3 代 Sandy/Ivy Bridge | 可装 | 需核显补丁 |
| **4~10 代 Haswell~Comet Lake** | **最优区间** | 核显可用（UHD 630 最成熟） |
| HEDT/服务器 Sandy-E~Cascade Lake | 可装且稳定 | 无核显，必须配独显 |
| 11 代 Rocket Lake | 可装 | 需仿冒，核显需 WhateverXe |
| 12~14 代 Alder/Raptor Lake | 可装 | 需仿冒，核显需 WhateverXe + 大小核处理 |
| Core Ultra 1/2 代（Meteor/Arrow Lake） | 可装 | 需仿冒，核显无解（Xe-LPG/Xe2） |

AMD 平台：

| 架构 | 结论 | 备注 |
|---|---|---|
| Zen/Zen+/Zen2/Zen3（Ryzen 1000~5000、TR 1000~3000） | **原生最佳** | 完美兼容，配免驱 A 卡 |
| Zen4 桌面 Raphael（7000） | 可装 | 需 CPUID 仿冒，核显不可用 |
| Zen4 移动 Dragon Range（7000HX） | 可装 | 需仿冒，无核显 |
| Zen4 APU Phoenix/Hawk Point（7000/8000G） | 可装 | 需仿冒，核显不可用 |
| Zen5 Strix Point/Granite Ridge（9000） | 可装 | 需仿冒，无核显 |
| Bristol Ridge（A6~A12-9000） | 可装 | 无核显驱动，需独显 |

### 2.4 NVIDIA

| 架构 | 系列 | 原生最高 | 方案 | 结论 |
|---|---|---|---|---|
| Tesla/Fermi | 8800GT、GTX 480 | 10.13 | 无实际方案 | 放弃 |
| Kepler | GTX 650~780、GT 710~740 | 12 Monterey | 原生 + OCLP-Mod | 较成熟，**无 HEVC 硬解** |
| Maxwell/Pascal | GTX 750~1080、Quadro M/P | 10.13.6（WebDriver） | OCLP-Mod | **无 Metal**，仅当亮机卡 |
| Turing~Blackwell | GTX 16xx、RTX 20/30/40/50、TITAN RTX、Quadro RTX | 无 | **NullMoth**（15.5+/26） | 第三方 Metal 驱动，实验性，禁商用 |
| 笔记本 Optimus | MX250 等 | 无 | 无实用方案 | 直接屏蔽独显 |

> Kepler 已知缺陷：无 HEVC 硬解；部分 OEM（GT 640/645）花屏；SLI 只认一张。
> Maxwell/Pascal 走 OCLP 能亮屏但无 Metal，窗口合成、视频、部分 App 明显卡顿。
> 「Turing 之后永久无法驱动」这个旧结论已被 NullMoth 推翻，但它不是苹果签名驱动，不要当生产力主卡。

### 2.5 AMD 独显（兼容性最好）

| 架构 | 型号 | 结论 |
|---|---|---|
| Polaris (GCN4) | RX 460/470/480/570/580/590 | **最稳**，免驱 |
| Vega (GCN5) | Vega 56/64/FE、Radeon VII | 免驱 |
| RDNA1 (Navi 10) | RX 5500/5600/5700 | 免驱，需 `agdpmod=pikera` |
| RDNA2 (Navi 21) | RX 6800/6800XT/6900XT（6950XT 需仿冒 6900XT 或用 `NootRX`） | 免驱，Big Sur 11.4+ |
| RDNA2 (Navi 23) | RX 6600/6600XT（6650XT 需仿冒 6600XT） | 免驱，Monterey 12.1+ |
| RDNA2 (Navi 22) | RX 6700/6700XT/6750/6750XT | 非原生，需 `NootRX` |
| GCN 1.0~3.0 | HD 7000、R9 200 | 需刷 BIOS 或仿冒 ID |
| **Navi 24** | **RX 6400/6500XT** | **无解**，系统级核心屏蔽 |
| **RDNA3** | **RX 7600/7700XT/7800XT/7900** | **无解**，苹果未开发驱动 |

Metal 3 从 RX Vega 起步，RX 4x0/5x0 不支持 Metal 3，但可正常用 Metal 2。

### 2.6 Intel 核显

| 代际 | 型号 | 原生最高 | 结论 |
|---|---|---|---|
| Westmere / Sandy Bridge | HD 1000/2000/3000 | 10.13.6 | 需修改，无 Metal |
| Ivy Bridge | HD 2500/4000 | 10.15.7 | 需第三方补丁 |
| Haswell | HD/Iris/Iris Pro | 11.7.x | HD4400 需仿冒 HD4600 |
| Broadwell | Iris Pro 6200 | 12.0 | 性能接近 GT740 |
| Skylake | HD 510~580 | 12.0 | — |
| Kaby Lake | HD 615~650、Iris Plus | 13.0 | **HD610 不支持** |
| Coffee Lake (8/9) | UHD 630 | 13.0 | F 后缀无核显；部分 i3 需仿冒 |
| Comet Lake (10 桌面) | UHD 630 | 最新 | 需 Lilu 1.4.5+ / WEG 1.4.0+ |
| Ice Lake (10 移动) | Iris Plus | 最新 | 需特殊启动参数 |
| **Xe-LP（11~14 代、ADL-N、Twin Lake）** | **UHD 730/750/770、Iris Xe** | **苹果无原生** | **需 WhateverXe** |
| Xe-LPG（Meteor Lake）、Xe2+、Arc 独显 | — | 无 | 无方案 |

**想省事，核显选 8~10 代 UHD 630。**

### 2.7 AMD 核显（APU）

| 架构 | APU | 状态 |
|---|---|---|
| Raven Ridge / Picasso / Renoir / Dali / Pollock | Ryzen 2xxxG~5xxxG、Athlon 3xxxG | 可驱动，**需 NootedRed** |
| Barcelo-R | Ryzen 7330U/7530U/7730U | 可驱动，唯一支持的 7000 系核显 |
| Rembrandt / Phoenix / Raphael / Dragon Range / Mendocino / Van Gogh | 6xxxH、7xxxHS、7000 桌面、7020、Steam Deck | **无解** |

NootedRed 强制要求：**移除 `WhateverGreen`**、BIOS 显存 ≥1GB、不支持同时启用 A 卡独显、笔记本需 `SSDT-PNLF`、部分用 `iMac20,1`。

### 2.8 网卡

| 场景 | 推荐 | 理由 |
|---|---|---|
| 追求完美（AirDrop/Handoff/随航） | BCM94360CS/CS2/CD 拆机卡 | 苹果原装，免驱 |
| 黑果主力装机 | BCM94360NG/Z3/Z4 | 免驱，即插即用 |
| 黑果 + Windows 双系统 | BCM94360NG | 兼顾两端 |
| 预算有限 / 已焊死 Intel 卡 | Intel AX200 / AX210 | 驱动成熟，用 itlwm 分支 |
| 联发科 MT7921/7922 | SimpleMtkWlan | **实验阶段，不建议** |
| 追求稳定不想折腾 | 换免驱博通卡 | 联发科的关联/认证链路还在调试 |

博通分类：

| 分类 | 型号 | 结论 |
|---|---|---|
| 原生免驱 | BCM94360CD/CS/CS2/CSAX、BCM943602CD/CDP/CS | 10.11~13 免驱；**Sonoma+ 需 SimpleBCM 或根补丁** |
| 需驱动 | BCM94352Z（DW1560）、BCM94350ZAE（DW1820A）、BCM943224、BCM94352HMB | `AirportBrcmFixup` + `BrcmPatchRAM` |
| 古董 | BCM94322/943225/94321mc、Atheros AR9280 等 | 不建议 |

> **关键分水岭：macOS Sonoma (14) 起苹果移除 `IO80211FamilyLegacy`**。旧方案是 OCLP-Mod 根补丁（关 SIP/AMFI/Secure Boot，每次更新重打）；新方案是 **SimpleBCM**（纯注入、免根补丁）。两套不能同时用。

Intel 网卡覆盖型号：BE200（Wi-Fi 7）、AX210/AX211/AX411（6E）、AX200/AX201/AX101（6）、AC 9560/9461/9462/9260/8265/8260/7265/7260/4165/3168/3165/3160（5）。注意 AX211/AX201 走 CNVio2 接口。

### 2.9 硬盘

**最容易翻车的一项，务必核对型号前缀。**

| 品牌 | 型号/前缀 | 结论 |
|---|---|---|
| 三星 | PM981/PM981A/PM991/PM9A1/983ZET（MZVLQ/MZVLB） | **不可安装** |
| 三星 | 970 EVO Plus（2019-05 前出厂） | 需先升级固件 |
| 三星 | 970 EVO/Pro/Plus、980/980 Pro | 可装，TRIM 差，需 `SetApfsTrimTimeout=0` |
| 三星 | 850/870 EVO（SATA） | 可用，TRIM 正常 |
| 海力士 | BC711/PC711/PC601/P31（HFS/HFM） | **多数不可安装** |
| 镁光 | 2200/S2200/2200S/2200V（MTFDHBA） | **不可安装** |
| Intel | 傲腾 Optane Memory | 不支持，**必须物理拆除** |
| 金士顿 | A2000（S5Z42105） | 需 NVMeFix 1.0.8+，仍可能失败 |
| 雷克沙 | NM620 | 完全不能用，需 SSDT 屏蔽 |
| 致钛 | 英韧主控系列 | 能装但写入 <200MB/s |
| 京造 | J.ZAO 5 SERIES | 写入即死机 |
| 大华 | C900 PLUS（IG5216） | 速度仅 20MB/s |
| Intel | 600P/660P/760P | 兼容性不佳，可能无故卡住 |
| **西数** | **SN550/570/730/750/850** | **完美兼容，首选** |
| 海盗船 | MP400/MP600 | 可装 |

口诀：**西数 SN 系列最稳，三星 SATA 其次，避开三星 PM 系、海力士、镁光、傲腾。**

### 2.10 版本选择决策树

```text
目标 macOS 版本
├─ 有独显？
│  ├─ NVIDIA Kepler → 原生最高 Monterey，更新版本走 OCLP-Mod
│  ├─ NVIDIA Maxwell/Pascal → 停 10.13.6 + WebDriver，或 OCLP 但无 Metal
│  ├─ NVIDIA Turing+ → 换 A 卡，或 NullMoth（15.5+/26，关 SIP/AMFI，禁商用）
│  ├─ AMD Polaris/Vega/RDNA1/RDNA2(21/23) → 最新版，免驱
│  ├─ AMD Navi22(6700/6750) → 仿冒 ID 或 NootRX
│  └─ AMD Navi24 / RDNA3 → 换卡
└─ 只有核显？
   ├─ Intel UHD630（8~10 代） → 最新版，最稳
   ├─ Intel Xe-LP（11~14 代） → WhateverXe（实验性，见 §5.5）
   ├─ Intel Meteor Lake / Xe2 → 无解，加免驱独显
   └─ AMD APU Vega → NootedRed，最高随 OCLP 走
```

补充约束：

- 无线是博通旧卡且目标 ≥ Sonoma → 接受 SimpleBCM 注入，或根补丁 + 关 SIP。
- 硬盘在「不可安装」名单里 → 先换盘，其他都不用谈。
- 主板是 X79/X99/X299 → 优先考虑 10.13~10.15，新版本对 NVRAM 要求更高。
- 笔记本 Turing 独显 → 没有实用方案（Optimus 走不了），直接屏蔽。

---
## §3 准备与安装

### 3.1 BIOS 设置

BIOS 配错会直接导致无法启动、性能异常或功能缺失。按「通用 → 平台 → 品牌路径」三层检查。

**通用（所有主板必查）**

| 设置项 | 推荐值 | 原因 |
|---|---|---|
| Secure Boot | **Disabled** | 安全启动会拦非苹果签名引导器，不禁用 OC 起不来 |
| OS Type / Boot Mode | **UEFI only** | 现代黑果必需，不支持 Legacy |
| CSM | **Disabled** | 老主板可能必须开才能启动，一般建议禁用 |
| SATA Mode | **AHCI** | macOS 必需；IDE/RAID 认不到盘 |
| Above 4G Decoding | **Enabled** | 大内存/多显卡必须开 |
| VT-d / AMD IOMMU | **Disabled** | 关不掉则在 config 开 `DisableIoMapper`（Tahoe 有线网卡例外，见 §9.7） |
| VT-x / SVM | 新手 **Disabled**，装好可开 | 先排除虚拟化干扰 |
| Fast Boot | **Disabled** | 避免跳过设备检测 |
| **CFG Lock / MSR 0xE2** | **Disabled** | **最关键**。无此项则在 `Kernel → Quirks` 开 `AppleCpuPmCfgLock` + `AppleXcpmCfgLock` |

**Intel 平台补充**

| 项 | 值 |
|---|---|
| Intel PTT | Disabled |
| SGX | Disabled |
| Power Technology | Custom |
| Intel Speed Shift | Disabled（某些情况需关，避免卡顿） |
| Hyper-Threading | Enabled（可选） |
| Execute Disable Bit | Enabled |
| Intel Virtualization Technology | Disabled |

**AMD 平台补充**

| 项 | 值 |
|---|---|
| AMD IOMMU | Disabled |
| SVM Mode | Disabled |
| CPPC | Disabled |
| Global C-State Control | Auto/Enabled |
| Package C-State | Auto/Enabled |
| C6 State | Enabled（可选） |

**品牌 BIOS 路径**

| 品牌 | 项 | 路径 | 值 |
|---|---|---|---|
| **华硕** | Secure Boot | Boot → Secure Boot → OS Type | Other OS |
| | CSM | Boot → CSM | Disabled |
| | SATA | Advanced → SATA Configuration → SATA Mode Selection | AHCI |
| | Above 4G | Advanced → System Agent Configuration | Enabled |
| | VT-d | Advanced → System Agent Configuration → VT-d | Disabled |
| | CFG Lock | AI Tweaker → Internal CPU Power Management | Disabled |
| **微星** | Secure Boot | Settings → Windows OS Configuration → Secure Boot | Disabled |
| | Boot Mode | Boot → Boot Mode Select | UEFI |
| | SATA | Settings → Integrated Peripherals → SATA Mode | AHCI |
| | Above 4G | Settings → Integrated Peripherals → Above 4G Decoding | Enabled |
| | VT-d | OC → CPU Features → Intel Virtualization Tech | Disabled |
| | CFG Lock | OC → CPU Features → CFG Lock | Disabled |
| **技嘉** | Secure Boot | BIOS Features → Secure Boot | Disabled |
| | CSM | BIOS Features → CSM Support | Disabled |
| | SATA | Peripherals → SATA Mode Selection | AHCI |
| | Above 4G | Peripherals → Above 4G Decoding | Enabled |
| | VT-d | M.I.T → Advanced Frequency Settings → Advanced CPU Settings → Intel Virtualization Tech | Disabled |
| | CFG Lock | 同上路径 → CFG Lock | Disabled |
| **华擎** | Secure Boot | Boot → Secure Boot | Disabled |
| | UEFI Boot | Boot → UEFI Boot | Enabled |
| | SATA | Advanced → Storage Configuration → SATA Mode | AHCI |
| | Above 4G | Advanced → Chipset Configuration → Above 4G Decoding | Enabled |
| | VT-d | Advanced → CPU Configuration → Intel Virtualization Technology | Disabled |
| | CFG Lock | Advanced → CPU Configuration → CFG Lock | Disabled |
| **联想笔记本** | Secure Boot | Security → Secure Boot | Disabled |
| | Boot Mode | Startup → Boot Mode | UEFI |
| | SATA | Config → SATA | AHCI |
| | VT-d | Config → CPU → Intel Virtualization Technology (VT-d) | Disabled |
| | CFG Lock | Config → CPU → Config TDP Mode | Disabled（如可用） |
| **戴尔笔记本** | Secure Boot | Boot → Secure Boot | Disabled |
| | Boot List Option | Boot → Boot List Option | UEFI |
| | SATA Operation | System Configuration → SATA Operation | AHCI |
| | VT-d | Processor Settings → Virtualization Technology | Disabled |

**四种特殊情况**

① 找不到 CFG Lock（X79/X99/X299 常见）

```text
Kernel → Quirks:
  AppleCpuPmCfgLock = Yes
  AppleXcpmCfgLock  = Yes
```

② VT-d 关不掉 → `Kernel → Quirks → DisableIoMapper = Yes`

③ 主板必须开 CSM 才能启动：`OS Type` 设 `Other OS`；`UEFI → Drivers` 加 `OpenCanopy.efi`；显示异常时开 `ProvideConsoleGop`。

④ 睡眠唤醒黑屏 / 秒醒：`S3 Sleep State` 选 S3（不要 S1 / Modern Standby）；试禁用 Wake on LAN；通常需要启用 Wake on USB。

**开装前 BIOS 检查清单**

- [ ] Secure Boot 已禁用
- [ ] 启动模式为 UEFI
- [ ] SATA = AHCI
- [ ] Above 4G Decoding 已启用
- [ ] VT-d/IOMMU 已禁用（或已开 `DisableIoMapper`）
- [ ] CFG Lock 已禁用（或已开两个 CfgLock quirk）
- [ ] 快速启动已禁用
- [ ] 保存并重启

### 3.2 镜像类型

| 类型 | 说明 | 适用 |
|---|---|---|
| 离线安装 DMG | 无需网络 | 常规实机，推荐 |
| 在线安装版 | 安装时联网下载 | 想省下载带宽（但无网卡驱动时会卡住） |
| ISO 离线版 | 给虚拟机用 | VMware/PVE/ESXi |
| VM / PVE 懒人包 | 已装好或一键启动 | 只想快速跑起来 |
| RDR / PHD 恢复版 | R-Drive Image / Paragon 恢复 | 快速部署多台 |

### 3.3 写入 U 盘

1. balenaEtcher → 「从文件烧录」→ 选 DMG/ISO/CDR/IMG。
2. 选目标 USB → 现在烧录 → 自动校验。
3. `.rar` 需先解压；文件名含 `part*` 时必须下载全部 part。
4. **提示「校验失败」通常是正常的**——Etcher 无法自动拔插读取导致误报，镜像多半已写好。

### 3.4 EFI 从哪来（三条路）

**方式一：RapidEFI（最快）** —— 按平台与设备选择后一键生成，把生成的 `EFI` 文件夹覆盖到 U 盘 ESP 分区。
> 生成的是通用骨架，不能当成品用：三码是公共的、USB 未定制、声卡 `layout-id` 是猜的。装完必须逐项完善。

**方式二：抄现成 EFI** —— 按主板/笔记本型号去 GitHub 搜 `型号 + Hackintosh`，优先选最近 6 个月内更新的仓库。国内论坛：黑果小兵、远景 pcbeta；国外：InsanelyMac、tonymacx86（工具闭源，只参考结构）。

抄前核对「三对」：

| 核对项 | 标准 |
|---|---|
| CPU 架构与代数 | 必须完全一致。i5-8250U (Kaby Lake R) 不能套 i7-10510U (Comet Lake) |
| 独显/核显组合 | 笔记本确认对方是否屏蔽独显；台式机确认显卡类型一致 |
| 网卡与声卡 | 对方博通你 Intel → 换 `AirportItlwm`；声卡型号不同 → 改 `alcid` |

抄完必做四项清洗：**重生成三码**（GenSMBIOS 或 OCAT 的 Generate，公开序列号可能已被上千人使用，登录 iCloud 极易封号）、**精简 kext**、**检查 `boot-args`**、**重做 USB 定制**。

**方式三：手工构建（最可控）**

| 步骤 | 做什么 |
|---|---|
| ① 下载 OpenCore | OpenCorePkg Releases 的 `OpenCore-1.0.x-RELEASE.zip` |
| ② 取骨架 | 解压得到 `BOOT/BOOTx64.efi`、`OC/OpenCore.efi`、`OC/Drivers/`、`OC/Kexts/`、`OC/ACPI/`、`OC/Resources/` |
| ③ 放驱动 | `Drivers/` 至少要有 `OpenRuntime.efi` + `HfsPlus.efi`（或 `OpenHfsPlus.efi`，二选一） |
| ④ 放 kext | 必装 `Lilu`、`VirtualSMC`（笔记本加 `SMCBatteryManager`/`SMCProcessor`/`SMCSuperIO`） |
| ⑤ 放 SSDT | 用 SSDTTime 生成 `SSDT-PLUG`、`SSDT-EC-USBX`、`SSDT-AWAC` 等放进 `ACPI/` |
| ⑥ 改 config | 用 `Docs/Sample.plist` 做底，按 §4 逐节改 |
| ⑦ 校验 | `ocvalidate config.plist` 必须无报错 |

> Sample.plist 的占位值（机型为空、kext 列表为空）直接用必然卡代码，第 ⑥ 步不能跳。

### 3.5 把 EFI 放进 ESP 分区

```text
U盘（ESP，FAT32，约 200MB~1GB）/
└── EFI/
    ├── BOOT/
    │   └── BOOTx64.efi
    └── OC/
        ├── OpenCore.efi
        ├── config.plist
        ├── ACPI/      (SSDT-*.aml)
        ├── Drivers/   (OpenRuntime.efi, HfsPlus.efi ...)
        ├── Kexts/     (Lilu.kext, VirtualSMC.kext ...)
        └── Resources/ (启用 OpenCanopy 时才需要)
```

Windows 下用 DiskGenius 或 `diskpart` 给 ESP 分配盘符再复制；macOS 下：

```bash
diskutil list              # 找到 EFI 分区，如 disk4s1
sudo diskutil mount disk4s1
# 复制完成后
diskutil unmount disk4s1
```

| 现象 | 原因 |
|---|---|
| 目录变成 `EFI/EFI/OC` | 多套了一层，OC 找不到 `OC/config.plist` |
| 复制到一半空间不足 | ESP 太小，删掉没用的 `Resources`（几百 MB） |
| 复制后仍进不去 OC | `BOOTx64.efi` 没放，或 BIOS 里选了 Legacy 启动项 |
| 「EFI 上的可用空间不足」 | `cd /Volumes/EFI && rm -rf .Trashes` |

### 3.6 开装前检查清单

- [ ] BIOS：Secure Boot 关、CSM 关、AHCI、Above 4G 开、CFG Lock 关（或已加 quirk）、VT-d 关（或 `DisableIoMapper`）
- [ ] U 盘：镜像已写入，`EFI/OC/config.plist` 与 `EFI/BOOT/BOOTx64.efi` 都在
- [ ] config：`ocvalidate` 无报错；`ScanPolicy = 0`；`SecureBootModel = Disabled`；`boot-args` 带 `-v`
- [ ] kext：`Lilu` 在第一，显卡方案只启用一个
- [ ] 机型与三码：`SystemProductName` 已填，序列号本机生成
- [ ] 备份：目标盘数据已备份，装双系统时 **Windows 盘数据线已物理拔掉**
- [ ] U 盘里另存一份「能启动的 EFI」备份

### 3.7 安装

**从 U 盘启动**

1. 插 U 盘，**优先主板后置 USB 2.0 接口**（前面板与部分 3.x 接口在引导阶段会掉盘）。
2. 启动热键：华硕 `F8`、微星 `F11`、技嘉 `F12`、华擎 `F11`、联想 `F12`、戴尔 `F12`、惠普 `F9`。
3. 选带 **UEFI** 前缀的 U 盘项，不要选 Legacy。
4. 进 OC 界面选 **Install macOS xxx**（在线版是 `macOS Base System`）。

| 现象 | 说明 |
|---|---|
| 黑底白字一堆条目 | 正常，这是 OC 选择器 |
| 只有 `OpenShell` / `Reset NVRAM` | 没扫到安装盘 → 查 `ScanPolicy=0`、`HFSPlus.efi` 是否加载 |
| 直接进 Windows | 启动顺序没改，或选了非 UEFI 项 |

**进安装器**：进度条走完 → 选「简体中文」→ 进入「macOS 实用工具」→ 磁盘工具 → 继续。
进不去图形界面（黑屏/花屏）：核显 `ig-platform-id` 不对（显存 7MB 或黑屏）、AMD 缺 `agdpmod=pikera`、笔记本没屏蔽独显（先用 `-wegnoegpu` 跑起来）。

**抹盘**：选中目标磁盘 → 「抹除」→ 输入英文名称，**格式 APFS、方案 GUID 分区图，不要改** → 抹掉 → 完成 → 关闭磁盘工具。

**安装 macOS**

1. 实用工具窗口选 **安装 macOS xxx** → 继续 → 再继续。
2. 同意许可协议。
3. **先选中刚抹好的磁盘**（不选中「继续」不亮）。
4. 拷贝文件，显示的时间是估算，U 盘慢时一两个小时也正常。
5. **安装器会自动重启，这是正常的**。重启后 OC 菜单多出 `macOS Installer`，**必须选它**继续第二阶段；选回 U 盘安装项会从头再来。
6. 第二阶段同样跑码 → 进度条 → 可能再重启 1~2 次，每次选新出现的安装项或硬盘上的 macOS 条目。
7. 若最后重启后进度条卡 1/3 超过 20 分钟且硬盘灯不闪：先在 OC 菜单 `Reset NVRAM`，然后**直接选硬盘上的 macOS 卷**，不要选剩下的安装项。

**首次进入系统**：原则是尽量少开服务。国家/地区 → 语言输入法 → 辅助功能（以后）→ 数据与隐私（继续）→ 迁移助理（以后）→ Apple 账户（稍后设置 → 跳过）→ 创建本地账户（**用户名纯英文字符**）→ 服务定位（不使用）→ 时区 → 分析（取消共享）→ 屏幕使用时间（稍后）→ 外观。
刚进桌面会明显卡顿；核显显存小时动态壁纸可能永远加载不出来（一直白屏），直接换静态壁纸即可。

### 3.8 安装阶段的「假故障」

| 现象 | 真实原因 | 处理 |
|---|---|---|
| 提示「应用程序副本已损坏」 | 证书过期（多为旧镜像） | 断网装，或把系统时间改到镜像发布年份 |
| 提示需要联网才能安装 | 在线版镜像但没网卡驱动 | 换离线版，或先解决网卡驱动 |
| 进度条卡最后 1 分钟很久 | 正常，在写系统卷 | 等，别断电 |
| 重启后又是安装界面 | 选错启动项 | 选 `macOS Installer` 或硬盘条目 |
| 装完进系统黑屏只有鼠标 | 显卡加速未生效 | 查 §5，核显先用 `-igfxvesa` 验证 |
| 装完没有 Wi-Fi | 网卡未驱动 | 查 §6，注意 kext 与系统版本对应 |
| 装完能进但一睡就醒 | USB 未定制 | 查 §7.1，先做端口映射 |

---

## §4 config.plist 逐项参考（OpenCore 1.0.x）

先看「这一节是干什么的、哪些项必须改、改错了什么症状」，再去 §9 找对应报错。

> OC 每次大版本都会增删字段。用 OCAT 打开提示 `No schema for xxx`，说明 plist 与 OC 版本不匹配，先对齐版本再改。

**三条铁律**

1. **改一项、重启一次、看一个现象。**
2. **改前备份 `config.plist`**，U 盘里永远留一份「已知能启动」的 EFI。
3. **Data 类型是 Base64/十六进制字节流，不是字符串。** 用 OCAT/ProperTree 图形界面填，不要手写 XML。

### 4.1 顶层结构

| 节点 | 作用 | 常见改动 |
|---|---|---|
| `ACPI` | 加载/修补 SSDT | 加 `SSDT-PLUG`、`SSDT-EC-USBX` |
| `Booter` | 引导阶段内存补丁 | `AvoidRuntimeDefrag`、`ResizeAppleGpuBars` |
| `DeviceProperties` | 注入设备属性 | 核显 `ig-platform-id`、声卡 `layout-id` |
| `Kernel` | kext、内核补丁、内核 quirk | kext 顺序、`AppleXcpmCfgLock` |
| `Misc` | 启动界面、安全、调试 | `SecureBootModel`、`PickerMode`、`ScanPolicy` |
| `NVRAM` | 写/删 NVRAM 变量 | `boot-args`、`csr-active-config` |
| `PlatformInfo` | 机型与三码 | `SystemProductName`、序列号、`ROM` |
| `UEFI` | UEFI 驱动与协议 | `Drivers`、`APFS`、`Quirks` |

### 4.2 ACPI

| 子项 | 说明 |
|---|---|
| `Add` | 要加载的 SSDT，每项含 `Path`（如 `SSDT-PLUG.aml`）、`Enabled`、`Comment` |
| `Delete` | 删除固件原始表，常用于 `Drop CpuPm` / `Drop Cpu0Ist`（老平台） |
| `Patch` | 表内二进制替换：`_OSI → XOSI`、`EC0 → EC`、`HDAS → HDEF`、`_PRW → XPRW` |
| `Quirks` | ACPI 层开关 |

`ACPI → Quirks`：

| 项 | 典型值 | 什么时候开 |
|---|---|---|
| `FadtEnableReset` | false | 关机变重启 / 重启变关机时试 true |
| `NormalizeHeaders` | false | 某些主板 ACPI 表头不规范 |
| `RebaseRegions` | false | 用了自定义 DSDT |
| `ResetLogoStatus` | true | 开机 Logo 花屏、双 Logo |
| `SyncTableIds` | false | 部分老平台 |

需不需要 SSDT、要哪几个，用 SSDTTime 针对本机 ACPI dump 生成，**不要抄别人的**。

### 4.3 Booter → Quirks

| 项 | 默认 | 作用与调整 |
|---|---|---|
| `AvoidRuntimeDefrag` | true | 防固件打乱内存布局，**几乎必须开** |
| `DevirtualiseMmio` | false | 卡 `PCI configuration` 或 MMIO 冲突时开，配合 `MmioWhitelist` |
| `EnableWriteUnprotector` | false | 新版一般交给下面两项 |
| `RebuildAppleMemoryMap` | true | 修内存映射，与 `EnableWriteUnprotector` 二选一 |
| `SyncRuntimePermissions` | true | 新固件修正内存权限 |
| `SetupVirtualMap` | true | 老固件（尤其 X79/X99）卡 `VirtualSMC` 时调整 |
| `ProtectMemoryRegions` | false | 固件内存区域报错时开 |
| `ProvideCustomSlide` | true | 解决 `Couldn't allocate runtime area` |
| `ResizeAppleGpuBars` | -1 | ReBAR；安装器建议 `0`，装好后按显卡方案要求设置 |

**MAT 支持判定**：Debug 版 OC 设 `Misc → Debug → Target = 67`，日志搜 `OCABC: MAT support is 1`。

- 支持：`EnableWriteUnprotector=False`、`RebuildAppleMemoryMap=True`、`SyncRuntimePermissions=True`
- 不支持：`EnableWriteUnprotector=True`、`RebuildAppleMemoryMap=False`、`SyncRuntimePermissions=False`

**MmioWhitelist 换算**（从日志 `MMIO devirt 0x...` 取地址，转十进制填 `Base`）：

| 十六进制 | 十进制 |
|---|---|
| 0x60000000 | 1610612736 |
| 0xFE000000 | 4261412864 |
| 0xFEC00000 | 4273995776 |
| 0xFED00000 | 4275044352 |
| 0xFEE00000 | 4276092928 |
| 0xFF000000 | 4278190080 |

### 4.4 DeviceProperties

路径一般 `PciRoot(0x0)/Pci(0x2,0x0)`（核显）或 `PciRoot(0x0)/Pci(0x1f,0x3)`（声卡）。Hackintool 的 PCI 页签可直接复制。

| 设备 | 属性 | 类型 |
|---|---|---|
| Intel 核显 | `AAPL,ig-platform-id` | Data（倒序） |
| Intel 核显 | `framebuffer-patch-enable` / `framebuffer-stolenmem` / `framebuffer-unifiedmem` | Data |
| Intel 核显 | `enable-hdmi20`、`hda-gfx` | Data / String |
| 声卡 | `layout-id` | Data（4 字节小端，`01000000` = 1） |
| 网卡 | `built-in` | Data `01000000` |
| 万兆网卡 | `pci-aspm-default` | Data |

> **NullMoth 的 N 卡不需要任何 DeviceProperties**，反而要清掉旧的 N 卡属性。

### 4.5 Kernel

`Kernel → Add` 字段：

| 字段 | 说明 |
|---|---|
| `BundlePath` | 相对 `EFI/OC/Kexts`，如 `Lilu.kext` |
| `ExecutablePath` | 如 `Contents/MacOS/Lilu`；纯 plist kext 留空 |
| `PlistPath` | 一般 `Contents/Info.plist` |
| `MinKernel` / `MaxKernel` | 限定内核版本，如 `MaxKernel = 24.99.99` 只在 Sequoia 及以下加载 |
| `Arch` | 一般 `Any` |
| `Enabled` | 开关 |

**加载顺序**

```text
Lilu → VirtualSMC → SMCProcessor / SMCSuperIO / SMCBatteryManager
     → WhateverGreen / WhateverXe / NootRX / NootedRed（四选一）
     → AppleALC →（Tahoe）SimpleHDA
     → USBMap / UTBMap → USBToolBox
     → IntelBluetoothFirmware → IntelBTPatcher → BlueToolFixup
     → AirportItlwm / AirportBrcmFixup / SimpleBCM → BrcmPatchRAM 系列
```

**Darwin 版本对照**：21 = Monterey，22 = Ventura，23 = Sonoma，24 = Sequoia，25 = Tahoe 26。

其他子项：

| 子项 | 用途 |
|---|---|
| `Block` | 屏蔽系统自带 kext，如 `IOSkywalkFamily`（旧博通方案）、`IONDRVSupport`（NullMoth） |
| `Emulate` | CPUID 仿冒，11 代后 Intel / Ryzen 7000 常用 |
| `Patch` | 内核二进制补丁，AMD 用 AMD_Vanilla 补丁集 |
| `Force` | 强制按路径加载 kext（很少用） |

`Kernel → Quirks` 高频项：

| 项 | 何时开 |
|---|---|
| `AppleCpuPmCfgLock` | BIOS 无 CFG Lock，且是 Sandy/Ivy 等老平台 |
| `AppleXcpmCfgLock` | BIOS 无 CFG Lock，Haswell 及以后 |
| `AppleXcpmExtraMsrs` | Haswell-E/Broadwell-E 等 X99；**AMD 不要开** |
| `DisableIoMapper` | BIOS 关不掉 VT-d |
| `DisableLinkeditJettison` | **SimpleHDA 及部分补丁必需**，否则符号解析失败 |
| `DummyPowerManagement` | 替代 `NullCPUPowerManagement`，AMD 需要 |
| `PanicNoKextDump` | 建议开，panic 输出更干净 |
| `PowerTimeoutKernelPanic` | 建议开，避免睡眠超时直接 panic |
| `SetApfsTrimTimeout` | 三星 970/980 等 TRIM 慢的盘设 `0` |
| `XhciPortLimit` | 仅 macOS 11 以前需要；定制 USB 后必须关 |
| `ProvideCurrentCpuInfo` | 12 代以后大小核 / 部分 AMD 需要 |
| `CustomSMBIOSGuid` | 黑果一般 false |
| `ThirdPartyDrives` | 让第三方 SSD 支持 TRIM |
| `IncreasePciBarSize` | 4G 解码相关，谨慎 |

### 4.6 Misc

`Misc → Boot`：

| 项 | 典型值 | 说明 |
|---|---|---|
| `Timeout` | 5 | 选择界面停留秒数，0 = 不停留 |
| `PickerMode` | `Builtin` / `External` | `External` 才是图形化（需 OpenCanopy） |
| `PickerAttributes` | 17 / 145 | 145 带鼠标 |
| `PickerVariant` | `Acidanthera\GoldenGate` | 主题名 |
| `HideAuxiliary` | true | 隐藏 Recovery/Reset NVRAM（按空格显示） |
| `TakeoffDelay` | 0 | 选择器出现前延迟，某些键盘需要 |
| `LauncherOption` | `Disabled` / `Full` | 写启动项；双系统 Linux 用 `Full` |

`Misc → Security`：

| 项 | 推荐值 | 原因 |
|---|---|---|
| `SecureBootModel` | `Disabled` | 黑果必须关，否则未签名 kext 与补丁全失效 |
| `DmgLoading` | `Signed`（装 Recovery 时改 `Any`） | 对应 `OCB: DMG has been altered` |
| `ScanPolicy` | `0` | 0 才扫描所有设备（含 NTFS/USB） |
| `Vault` | `Optional` | `Secure` 需额外签名文件，新手别碰 |
| `AllowNvramReset` | true | 方便清 NVRAM |
| `ExposeSensitiveData` | 6 | 日志显示路径信息 |
| `BlacklistAppleUpdate` | true | 阻止 App Store 更新误改引导 |

`Misc → Debug`：调试期 `AppleDebug = true`、`ApplePanic = true`、`Target = 3`。日志在 `EFI/OC/opencore-YYYY-MM-DD.log`。

| Target | 行为 |
|---|---|
| 0 | 关闭 |
| 3 | 屏幕输出 |
| 19 | UEFI 变量日志 |
| 65 | 生成日志文件但不显示 |
| 67 | 完整日志（排 Booter 问题用） |

### 4.7 NVRAM

只改 `Add` 下的 `7C436110-AB2A-4BBB-A880-FE41995C9F82`：

| 键 | 类型 | 常用值 |
|---|---|---|
| `boot-args` | String | 见 §4.8 |
| `csr-active-config` | Data | `00000000`（全开）/ `03080000`（放宽）/ `FF0F0000`（全关）/ `430A0000`（NullMoth） |
| `prev-lang:kbd` | String | `zh-Hans:252` |
| `SystemAudioVolume` | Data | `46` |

> **改完 `Add` 里的键，必须在 `Delete` 里同名加一条**，否则旧值不覆盖（尤其 `boot-args` 和 `csr-active-config`）。

### 4.8 常用 boot-args

| 参数 | 作用 |
|---|---|
| `-v` | 跑码，排错必开 |
| `debug=0x100` | panic 不停机 |
| `keepsyms=1` | panic 保留符号 |
| `-wegnoegpu` | 屏蔽独显（笔记本临时） |
| `agdpmod=pikera` | Navi 系 A 卡防黑屏 |
| `igfxonln=1` | 强制核显显示器在线（唤醒黑屏） |
| `igfxfw=2` | 强制加载 GuC 固件 |
| `-igfxvesa` | 核显走 VESA（调试） |
| `-igfxdvmt` | DVMT 不足时启用 stolenmem 补丁 |
| `-igfxblr` | 修最低亮度黑屏 |
| `nvfb=1 nvaccel=1 nvfbheads=4` | NullMoth N 卡必需 |
| `amfi=0x80` | 放宽 AMFI（OCLP / 博通根补丁） |
| `ipc_control_port_options=0` | 修 Electron 类 App 崩溃 |
| `-allow3d -disablegfxfirmware` | WhateverXe 必需 |
| `-shdaoff` / `-shdahaloff` | 停用 SimpleHDA / 仅停 HAL |
| `slide=0` / `slide=N` | 修内存分配失败 |
| `npci=0x2000` | X79/X99 无 Above4G 时替代 |
| `smcgen=1` | 修 `Couldn't alloc class "AppleIntelPchSeriesAHCI"` |
| `revpatch=sbvmm` | 配合 RestrictEvents 修 OTA |

**组合冲突**：`nv_disable=1` 与 N 卡新驱动冲突；`-wegnoegpu` 会把 N 卡藏起来，新驱动同样不生效。

### 4.9 PlatformInfo

| 项 | 说明 |
|---|---|
| `Generic → SystemProductName` | 机型，如 `iMac20,1`、`iMacPro1,1`、`MacPro7,1` |
| `SystemSerialNumber` / `MLB` / `SystemUUID` | 三码，GenSMBIOS 生成，**不要抄** |
| `ROM` | 网卡 MAC 的 6 字节，建议与真实网卡一致 |
| `ProcessorType` | 0 = 自动 |
| `Automatic` | true（黑果一般让它自动生成） |
| `UpdateSMBIOSMode` | `Create` 默认；`Custom` 避免改固件 SMBIOS |
| `UpdateDataHub` / `UpdateNVRAM` | 一般 true |

机型选择：

| 平台 | 推荐 |
|---|---|
| 8~10 代桌面 + 核显 | `iMac19,1` / `iMac20,1` |
| 带独显的桌面（含 N 卡新驱动） | `iMacPro1,1` / `MacPro7,1` |
| 笔记本 8~10 代 | `MacBookPro16,x` |
| AMD Ryzen 桌面 | `iMacPro1,1` / `MacPro7,1` |

> Tahoe 只对应四款 Intel Mac（`iMac20,1`/`20,2`、`MacPro7,1`、`MacBookPro16,x`），机型不匹配会装完进不去。
> 反复换机型测试时，每次换完要**重置 NVRAM**，否则旧的 `boot-args`、`prev-lang` 会串。

### 4.10 UEFI

| 子项 | 说明 |
|---|---|
| `Drivers` | `/EFI/OC/Drivers` 下的驱动：`HfsPlus.efi`（或 `OpenHfsPlus.efi`）、`OpenRuntime.efi`（必需）、`OpenCanopy.efi`、`ResetNvramEntry.efi`、`OpenLinuxBoot.efi` |
| `APFS` | `MinVersion` / `MinDate` 一般留 `-1`；`EnableJumpStart` 需 true |
| `ConnectDrivers` | true，否则不加载文件系统驱动 |
| `Input` | `KeySupport`、`PointerSupport`（华硕主板常需） |
| `Output` | 分辨率、文本模式、`ProvideConsoleGop` |
| `ProtocolOverrides` | 老平台兼容（AppleEvent、AppleSmbios） |
| `Quirks` | `RequestBootVarRouting`、`ResizeGpuBars`、`ReleaseUsbOwnership` |

> `HfsPlus.efi` 与 `OpenHfsPlus.efi` **只能启用一个**，同时开会互相顶掉，表现为看不到安装盘。

### 4.11 改完必做的校验

```bash
# 1. 结构校验（必做）
ocvalidate /path/to/EFI/OC/config.plist

# 2. plist 语法
plutil -lint config.plist

# 3. kext 是否真的加载
kmutil showloaded --list-only | grep -i -E "lilu|whatevergreen|applealc"

# 4. NVRAM 是否生效
nvram boot-args
nvram csr-active-config
```

`ocvalidate` 报 `No schema for xxx` = 字段名与 OC 版本不匹配；报 `Missing xxx` = 缺必填项。两者都要清零再重启。

### 4.12 最容易改错的 10 个地方

1. 把 `Data` 填成 `String`（核显 ID、`layout-id`、`csr-active-config` 全是 Data）。
2. 改了 `NVRAM → Add` 没在 `Delete` 加同名项，重启后值没变。
3. kext 顺序颠倒，插件跑到主驱动前面。
4. 同时启用 `WhateverGreen` 和 `NootRX`/`NootedRed`/`WhateverXe`。
5. `SecureBootModel` 没设 `Disabled`，所有补丁「装了等于没装」。
6. `XhciPortLimit` 在定制 USB 后还开着。
7. `ScanPolicy` 不是 0，安装盘根本不显示。
8. 抄别人的三码，iCloud 直接封号。
9. 换机型后没重置 NVRAM。
10. 改完没跑 `ocvalidate` 就重启，卡在 `OCS: No schema for ...`。

---

## §5 显卡驱动

### 5.1 先归类，再动手

分类错了后面全部白做。

| 类别 | 典型型号 | 需要的驱动 | 章节 |
|---|---|---|---|
| Intel 核显 1~10 代 | HD 4600 / UHD 630 / Iris Plus | `WhateverGreen` + `ig-platform-id` | §5.2 |
| Intel Xe-LP 核显 | Iris Xe / UHD 730/750/770 | `WhateverXe` + Graphics pkg | §5.5 |
| AMD 核显 / 独显 | Vega APU / RX 460~6900 | `NootedRed` / `WhateverGreen` / `NootRX` | §5.3 |
| NVIDIA | Kepler / Maxwell / Pascal / Turing+ | OCLP-Mod 或 NullMoth | §5.4 |

**通用铁律**：`Lilu.kext` 永远在所有依赖它的 kext 之前；`WhateverGreen`、`NootedRed`、`NootRX`、`WhateverXe` **四者互斥**，同一份 config 只能启用一个，否则直接卡代码或黑屏。

### 5.2 Intel 1~10 代核显（原生驱动）

**前提**

| 项 | 要求 |
|---|---|
| kext | `Lilu.kext`（第一位）+ `WhateverGreen.kext` |
| 设备路径 | 固定 `PciRoot(0x0)/Pci(0x2,0x0)`（`gfxutil -f IGPU` 可确认） |
| BIOS | `Internal Graphics` = Enabled；`DVMT Pre-Allocated` ≥ 64MB（推荐 128MB）；`DVMT Total Gfx Mem` = MAX 或 ≥256MB |
| 双显卡 | `Primary Display` = iGPU 或 Auto；`iGPU Multi-Monitor` = Enabled |

**ig-platform-id 速查**

| CPU 代际 | 核显 | 台式机 | 笔记本 | 备注 |
|---|---|---|---|---|
| Haswell (4) | HD 4600 | `0x0D220003` | `0x0A260006` | 需仿冒 |
| Broadwell (5) | HD 5500/6000 | `0x16220007` | `0x16260006` | — |
| Skylake (6) | HD 530 | `0x19120000` | `0x19160000` | — |
| Kaby Lake (7) | HD 630 | `0x59120000` | `0x591B0000` | — |
| **Coffee Lake (8/9)** | **UHD 630** | **`0x3E9B0007`** | **`0x3E9B0000`** | 推荐，最成熟 |
| Comet Lake (10) | UHD 630 | `0x9BC80003` | `0x9BC50003` | 需 WEG 1.4.0+ |
| Ice Lake (10 移动) | Iris Plus | — | `0x8A520000` | 仅移动端 |

**ID 格式转换（必错点）**——plist 里要**两两倒序**：

```text
0x3E9B0007 → 3E9B0007 → 3E 9B 00 07 → 07 00 9B 3E → 07009B3E
Base64: BwCbPg==
```

**基础模板**

```xml
<key>PciRoot(0x0)/Pci(0x2,0x0)</key>
<dict>
    <key>AAPL,ig-platform-id</key><data>BwCbPg==</data>
    <key>device-id</key><data>mz4AAA==</data>
</dict>
```

**进阶（显存与接口）**

```xml
<key>framebuffer-unifiedmem</key>   <data>AAAAgA==</data>   <!-- 2048MB -->
<key>framebuffer-stolenmem</key>    <data>AAAwAQ==</data>
<key>framebuffer-fbmem</key>        <data>AACQAA==</data>
<key>framebuffer-patch-enable</key> <data>AQAAAA==</data>
<key>enable-hdmi20</key>            <data>AQAAAA==</data>
<key>hda-gfx</key>                  <string>onboard-1</string>
<key>disable-external-gpu</key>     <data>AQAAAA==</data>
```

**多屏接口补丁**

```xml
<key>framebuffer-con1-enable</key> <data>AQAAAA==</data>
<key>framebuffer-con1-type</key>   <data>AAgAAA==</data>
<key>framebuffer-con1-busid</key>  <data>BAAAAA==</data>
<key>framebuffer-con1-pipe</key>   <data>EgAAAA==</data>
<key>framebuffer-con1-index</key>  <data>AQAAAA==</data>
```

| 接口 | 十六进制 | Base64 |
|---|---|---|
| DP | 00040000 | BAAAAA== |
| HDMI | 00080000 | AAgAAA== |
| DVI | 00020000 | AgAAAA== |
| VGA | 00000002 | AgAAAA== |

> 所有核显参数必须是 **DATA 类型**，写成 String 一律不生效。
> 新手可用 Hackintool 的 Patch 页：选代际 → 选 ID → 配接口 → Generate Patch → 复制到 `DeviceProperties`。

**验证**

| 检查点 | 正常 | 异常 |
|---|---|---|
| 关于本机 → 显示器 | 正确型号与显存（如 1536MB） | 显存 7MB = ID 错 |
| Hackintool → System | 显示核显信息，VRAM 正常 | 无信息 = 未驱动 |
| VideoProc | H.264 / HEVC 均 Available | 仅 CPU = 无硬解 |

**核显问题速查**

| 现象 | 原因 | 修法 |
|---|---|---|
| 显存只有 7MB | ID 错 | 换正确 `ig-platform-id` |
| 黑屏无输出 | 接口配置错 | 查 `framebuffer-conX-*` |
| 花屏闪烁 | 显存不足 | 增大 `framebuffer-unifiedmem` |
| 无法唤醒 | 电源管理 | 加 `igfxonln=1` |
| HDMI 无声音 | 音频未启用 | 加 `hda-gfx=onboard-1` |
| HEVC 不能解码、频率卡 0.35GHz | 属性注入错误 | 删掉 `AAPL,slot-name` |
| 7 代用 9 代 Framebuffer → panic | Framebuffer 不匹配 | 换对应代际 ID，或先清空核显属性 |

### 5.3 AMD

**独显三条路**

| 情况 | 方案 |
|---|---|
| 原生免驱（Polaris / Vega / RDNA1 / RDNA2 Navi21/23） | 只用 `WhateverGreen` |
| RX 6700/6750 系列（Navi22） | `NootRX`，**必须移除 WhateverGreen** |
| RX 6650XT（Navi23） | 仿冒 `6600 XT`，或 `NootRX` |
| RX 6950XT（Navi21） | 仿冒 `6900 XT`，或 `NootRX` |
| RX 6400/6500XT（Navi24）、RDNA3 | 无解，换卡 |
| 老 GCN 或需仿冒 | `SSDT-GPU-SPOOF` / 仿冒 device-id |

Navi 系（RX 5500/5600/5700/6600/6800/6900）必须加 `agdpmod=pikera`，否则进系统黑屏。微星 Navi 卡若仍黑屏，加 `Kernel → Patch` 的 Navi VBIOS bug 补丁：

```text
Comment    : Navi VBIOS Bug Patch
Identifier : com.apple.kext.AMDRadeonX6000Framebuffer
Find       : 4154592C526F6D2300
Replace    : 414D442C526F6D2300
MinKernel  : 19.00.00
MaxKernel  : 19.99.99
Count      : 1
Enabled    : YES
```

**APU 核显**：用 `NootedRed.kext`，支持 Ryzen 1xxx~5xxx 的 Vega 核显与 7x30 系列。
强制要求：**移除 `WhateverGreen`**、BIOS 显存 ≥512MB（推荐 1GB+）、不支持同时启用 A 卡独显、笔记本需 `SSDT-PNLF`、部分平台用 `iMac20,1`。

### 5.4 NVIDIA

三条路线，**不要混用**。

**Kepler**：GTX 680/770/780、GT 710/730/740 原生到 12 Monterey；13+ 需 OCLP-Mod 的 `Graphics: Nvidia Kepler` 根补丁。已知缺陷：无 HEVC 硬解；部分 OEM（GT 640/645）花屏；SLI 只认一张。

**Maxwell / Pascal**：原生只到 10.13.6 的 Web Driver；OCLP-Mod 能点亮但**无 Metal 加速**，适合「先装起来，回头换 A 卡」的过渡。

路线边界：

- Kepler 走原生或 OCLP，**不要装 NullMoth**（它管 Turing 之后）。
- Maxwell/Pascal 走 OCLP，**不要装 WebDriver 到新系统**（最高只到 10.13.6）。
- Turing+ 只能走 NullMoth。

#### NullMoth NVIDIA 驱动（Turing 及更新）

| 项 | 内容 |
|---|---|
| 仓库 | https://github.com/nullmoth/nvidia-macos-driver |
| 安装器 | https://github.com/nullmoth/1401 |
| 架构 | Turing 及更新：GTX 16xx、RTX 20/30/40/50、TITAN RTX、Quadro RTX、T 系列，仅 x86_64 |
| 系统 | **macOS 15.5 Sequoia 及以上**（实测 15.7.x / 15.8.1）、macOS 26 Tahoe |
| 能力 | Metal 3（argument buffer tier 2、光追、mesh shader、MPS、MetalFX）、OpenGL（GL-on-Metal）、OpenCL、Core Image、Core ML |
| 成熟度 | 实验性，**主要在 RTX 5060 上测试**，其他型号先看 `docs/CARD-SUPPORT.md` |

**原理**（理解这个才不会乱改配置）

```text
Metal App → NVMTLDriver.bundle → AIR→SPIR-V 翻译 → NVK(Mesa Vulkan) → kext → GPU
```

驱动装在 `/Library`，走 **Auxiliary Kernel Collection**。所以**不要**再把 kext 塞进 `EFI/OC/Kexts`（会重复加载）；OpenCore 只负责改 SIP、改 boot-args、屏蔽 `IONDRVSupport`。

**前置条件**

| 项 | 要求 |
|---|---|
| 引导 | OpenCore 已能正常引导 macOS 15.5+ |
| BIOS | Above 4G Decoding 开，CSM 关 |
| SMBIOS | 带独显机型（作者用 `iMacPro1,1`） |
| BAR | `ResizeGpuBars` 保持原值（`-1`），`ResizeAppleGpuBars` = `0` |
| 必须移除 | `nv_disable=1`、`-wegnoegpu`、WhateverGreen 的 N 卡补丁、`agdpmod=pikera` |
| 同装 WhateverGreen 时 | 额外加 `gfxrst=4`，否则 NVIDIA 显示初始化时可能读已释放内存直接 panic |

**OpenCore 配置**

| 位置 | 值 |
|---|---|
| `NVRAM → Add → ... → csr-active-config` | `430A0000`（Data，即 `0x0A43`） |
| `NVRAM → Add → ... → boot-args` | `nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0` |
| `Kernel → Block` | `com.apple.iokit.IONDRVSupport`，Strategy `Exclude` |
| `Misc → Security → SecureBootModel` | `Disabled` |
| `Kernel → Add` | `Lilu.kext`、`AMFIPass.kext` 已启用 |
| DeviceProperties | **不需要**，反而要清掉旧 N 卡属性 |

改过的 NVRAM 键记得在 `Delete` 里同步加一遍。

**安装（推荐 1401）**

1. 下载 `1401-Mac-<版本>.dmg`，运行 1401。
2. 它会找到引导本机的 OpenCore，**逐条展示改动**，改前备份 config。
3. 装完重启；首次会在 `PCI configuration end` 停最多一分钟等 GPU 起来。
4. 首次加载扩展时去「隐私与安全性」允许，再重启一次。
5. **引导用的 U 盘/磁盘全程插着**——它只改那个分区上的 config。

**手工安装**

```bash
tar -xzf nullmoth-nvidia-*.tar.gz && cd pkgroot
shasum -a 256 -c SHA256SUMS   # 每行都必须 OK
sudo ./install.sh
sudo shutdown -r now
```

`install.sh` 只装文件并重建 AuxKC，**不会**改 OpenCore。

**验证**

```bash
kmutil showloaded --list-only | grep nullmoth   # 应有 4 行
system_profiler SPDisplaysDataType | head -20   # 应显示 GeForce，Metal: supported
```

**排错参数**

| 参数 | 作用 |
|---|---|
| `-nvrmnoflip` | 强制拷贝路径，桌面闪烁/撕裂先试 |
| `-nvrmnogo` | 驱动待机，等 `nvrmctl go <pass>` |
| `-nvrmnobootscreen` | 不快照开机画面 |
| `-nvrmnopm` | 关闭睡眠支持（睡醒显卡消失时用） |

**卸载**：OC 菜单选 `1401: Remove NVIDIA driver`，或 `sudo ./uninstall.sh && sudo shutdown -r now`。

**必须知道的限制**

- **PolyForm Noncommercial 1.0.0，禁止商用。**
- 非苹果签名：不能开 FileVault、不能开安全启动、`csr-active-config` 必须放宽。
- 睡眠唤醒、DP 热插拔、部分 DRM 播放仍有问题。
- 迭代很快，升级 macOS 小版本前先看兼容说明。

**四个常见误区**

- 「装了 Web Driver 就能上 Sequoia」——不行，止步 10.13.6。
- 「加 `nv_disable=1` 会更快」——这是**禁用** N 卡，装了新驱动必须删。
- 「新驱动塞进 EFI 更保险」——会与 AuxKC 里的副本冲突。
- 「OCLP 能驱动 RTX 3060」——不能，OCLP 只处理 Kepler/Maxwell/Pascal。

### 5.5 Intel Xe 核显：WhateverXe

Iris Xe（Tiger Lake）、UHD 730/750/770（Alder/Raptor Lake）长期是空白，现由 WhateverXe 补上。

| 项 | 说明 |
|---|---|
| 架构 | **Xe-LP**：Tiger Lake、Alder Lake、Raptor Lake、Twin Lake、Alder Lake-N |
| 已验证 | TGL-U（48/80EU）、ADL-N（16/24EU）、Twin Lake（32EU）、ADL-H（96EU，含单通道）、ADL-S（UHD 770） |
| 系统 | Big Sur 11.7.11 / Monterey 12.7.6 / Ventura 13.7.8 / Sonoma 14.8.9 / Sequoia 15.8.x / Tahoe 26.7+ |
| **不支持** | **Xe-LPG（Meteor Lake）**、**Xe2 及更新**、Rocket Lake-S 显示控制、Raptor Lake-U 独立显示时钟 |
| 组成 | `WhateverXe.kext`（Lilu 插件）+ `WhateverXe Graphics`（pkg，装 `/Library`） |
| 仓库 | https://github.com/b00t0x/WhateverXe 、https://github.com/b00t0x/WhateverXe-Graphics |

**安装步骤**

1. 准备 `Lilu.kext`、`WhateverXe.kext`（**RELEASE** 包，DEBUG 只排错）、配套 **AMFIPass 1.4.1 Mod**（在 WhateverXe-Graphics 仓库 `extras`）。必须用 Mod 版，不要用上游版，也不要两个都装。
2. 顺序：`Lilu` → `WhateverXe`。
3. `csr-active-config = 03080000`（`0x803`）。
4. `boot-args` 加 `-allow3d -disablegfxfirmware`。这套**不需要** `amfi=0x80` 和 `ipc_control_port_options=0`。
5. DVMT：BIOS 设 **96MB**。若锁死 60MB，加 `-igfxdvmt` 并在 `DeviceProperties → Add → PciRoot(0x0)/Pci(0x2,0x0)` 加：

   | 属性 | 类型 | 值 |
   |---|---|---|
   | `framebuffer-patch-enable` | Data | `01000000` |
   | `framebuffer-stolenmem` | Data | `0000C003` |

6. 进目标 macOS，安装最新 `WhateverXe Graphics` pkg，重启（装 `/Library`，重建 AuxKC，不改系统卷）。
7. 亮度：内屏需 `SSDT-PNLF`。
8. **`WhateverGreen` 与 `WhateverXe` 不能同时启用。**
9. 之前用系统补丁改过 Xe 驱动的，先还原再装。若还需 OCLP 其他根补丁，要用作者定制的 OCLP 构建（签名链要匹配 Mod 版 AMFIPass）。

**已知问题**

- DP 重连可能黑屏或卡死；TGL 的 USB-C 重连不稳；ADL-S 的 DP 输出偏慢。
- 部分图像转换让 App 崩溃；Sequoia 上 App Store 视频可能卡死 GPU。
- Safari 视频偶发掉帧；**不支持 FairPlay 加密播放**。
- 最多三屏；超出已验证配置的分辨率、完整睡眠唤醒未验证。
- 部分接口布局、背光方案、MST、雷电输出不支持。
- 内屏 eDP/MIPI DSI 只在小范围机型验证（GPD MicroPC 2、CHUWI MiniBook X N100）。

> Xe 核显现在「能亮、能加速、能解码」，但离完美还有距离。台式机上「Xe 核显 + 免驱 A 卡独显」依然比单靠 Xe 稳。

### 5.6 驱动方案速查

| 你的显卡 | 用哪个驱动 | 系统上限 | 关键参数 |
|---|---|---|---|
| UHD 630（8~10 代） | WhateverGreen + `ig-platform-id` | 最新 | `igfxfw=2` / `igfxonln=1` |
| Iris Xe / UHD 770 | WhateverXe + Graphics pkg | 最新 | `-allow3d -disablegfxfirmware` |
| RX 580 / 5700XT / 6600~6900 | WhateverGreen | 最新 | `agdpmod=pikera`（Navi 系） |
| RX 6700/6750（Navi22） | NootRX | 最新 | 移除 WhateverGreen |
| RX 6650XT（Navi23） | 仿冒 6600 XT 或 NootRX | 最新 | — |
| RX 6950XT（Navi21） | 仿冒 6900 XT 或 NootRX | 最新 | — |
| Vega APU 核显 | NootedRed | 最新 | 移除 WhateverGreen、VRAM≥1GB |
| GTX 680/780 / GT 740 | 原生 + OCLP-Mod | 26 以内 | SIP 放宽 |
| GTX 1060/1080 | OCLP-Mod（无 Metal） | 26 以内 | 仅亮机 |
| RTX 20/30/40/50、GTX 16xx | NullMoth + 1401 | 15.5+ / 26 | `nvfb=1 nvaccel=1 ...` |

> 新驱动都在快速迭代，装之前以仓库 Release 说明与兼容表为准。

---
## §6 网卡、蓝牙、声卡与根补丁

### 6.1 博通

**Ventura (13) 及以下**：免驱卡（BCM94360 / 943602 系）插上即可；非免驱卡用 `AirportBrcmFixup` + `BrcmPatchRAM` 系列。

**Sonoma (14) / Sequoia (15) / Tahoe (26)**

苹果移除了 `IO80211FamilyLegacy`，旧博通卡有两条路，**不能同时用**：

| 方案 | 做法 | 代价 | 建议 |
|---|---|---|---|
| **SimpleBCM** | OpenCore 注入，复用系统原生 `IOSkywalkFamily` | 不改系统卷 | **首选**，见 §6.2 |
| OCLP-Mod 根补丁 | 打根补丁把旧驱动塞回系统卷 | 关 SIP/AMFI/Secure Boot，每次更新重打 | 兼容老方案 |

根补丁方案细节（供理解对比）：

1. kext：`IOSkywalkFamily`、`IO80211FamilyLegacy`、`AirPortBrcmNIC`（在上者 PlugIns 内）、`AMFIPass`（替代 `amfi=0x80`）。
2. `Kernel → Block` 屏蔽 `com.apple.iokit.IOSkywalkFamily`，`MinKernel 23.0.0`，`Strategy Exclude`。
3. `csr-active-config = 03080000`，`SecureBootModel = Disabled`。
4. `boot-args` 加 `ipc_control_port_options=0`（修 Electron 崩溃）。
5. 进系统后 OCLP → Post-Install Root Patch → Start Root Patching → 重启。

> Big Sur 特例：用 `AirportBrcmFixup` 时**不能**加载 `AirPortBrcm4360_Injector.kext`（或限制 `MaxKernel 19.9.9`）。免驱卡（如奋威 T919）根本不需要 `AirportBrcmFixup`。

### 6.2 SimpleBCM（博通免根补丁方案）

解决根补丁的两个痛点：不破解系统卷、系统更新不用重打。
原理：注入 `SimpleBCM.kext`，在 Sonoma/Sequoia/Tahoe 上复用**系统原生 `IOSkywalkFamily`**，只补回 Broadcom 驱动这一层。

**安装**

1. `SimpleBCM.kext` 放进 `EFI/OC/Kexts`（替换旧版）。
2. `Kernel → Add` 里**禁用**这三个独立条目（已由 SimpleBCM 内部处理）：`IOSkywalkFamily.kext`、`IO80211FamilyLegacy.kext`、`AirPortBrcmNIC.kext`。
3. 合入包内 `config.fragment.plist`，`ocvalidate` 检查后重启。
4. **删除或禁用** `com.apple.iokit.IOSkywalkFamily` 的 `Kernel → Block` 规则——这是与旧 OCLP 方案最大的冲突点；保持系统原生 `IOSkywalkFamily`、`IO80211Family` 启用。

**范围**：Sonoma 14 / Sequoia 15 / Tahoe 26，不限小版本，配置用 `MinKernel=23.0.0`、`MaxKernel=25.99.99`。

**需要 `AirportBrcmFixup` 的卡**（DW1560 / DW1830）：另加 `Lilu` + `AirportBrcmFixup` + `AirPortBrcmNIC_Injector`，参照包内 `Extra/config.AirportBrcmFixup.fragment.plist`。

**排错**：DEBUG 包的 `bcmprobe`、`collect.py` 抓日志。

### 6.3 Intel 无线与蓝牙

**Wi-Fi（二选一）**

| 方案 | 特点 | 限制 |
|---|---|---|
| `AirportItlwm` | 模拟原生 AirPort，系统原生 Wi-Fi 菜单、支持定位 | **不支持 AirDrop**；必须下对应系统版本 |
| `itlwm` + HeliPort | 模拟以太网卡，不依赖系统 Wi-Fi 栈，兼容性更好 | 需装 HeliPort 才能连网 |

**蓝牙（三个都要，按序）**

```text
IntelBluetoothFirmware  → 上传固件，必须
IntelBTPatcher          → macOS 12+ 修 bug
BlueToolFixup           → macOS 12+ 修蓝牙栈（来自 BrcmPatchRAM 包）
```

Monterey 12.0+ 注意：`BrcmBluetoothInjector.kext` **不能启用**（删或 `MaxKernel 20.99.99`）；Intel 卡不要用 `IntelBluetoothInjector`。

**Sequoia 15.2+ / Tahoe 26：必须换 laobamac 分支**（上游已跟不上节奏）

| 系统 | kext | Darwin |
|---|---|---|
| Sequoia 15.2+ | `AirportItlwm-Sequoia` | 24.2.0 - 24.99.99 |
| Tahoe 26.x | `AirportItlwm-Tahoe` | 25.x |

Tahoe 分支限制：Wi-Fi 6 默认关闭（需 `itlwm_he=1`）；支持 WPA2-Personal 与 WPA2/WPA3 过渡（可选 PMF）；**不支持** WPA3-only、强制 PMF、AWDL/AirDrop、MLO。两个系统的 kext 必须用 `MinKernel`/`MaxKernel` 隔开，否则互相顶掉。

### 6.4 联发科（实验，不建议）

| 项目 | 作用 | 覆盖硬件 |
|---|---|---|
| SimpleMtkWlan | PCIe 无线 kext | MT7921 (`14c3:7961`)、MT7921K/RZ608 (`14c3:0608`)、MT7922 (`14c3:7922`) |
| SimpleMtkBtFw | USB 蓝牙固件 | MT7921/MT7922 系列 |
| SimpleMTKClient | 菜单栏连接客户端 | 配合 SimpleMtkWlan |

现状：硬件 bring-up 阶段，能探测、加载固件、扫到热点，**关联/认证链路仍在调试，没有稳定版**。想稳定用请换免驱博通或 Intel 卡。

**有线网卡**

| 芯片 | 驱动 | 说明 |
|---|---|---|
| Intel 82574/82579/I21x/I219 | `IntelMausi` | 大多数 Intel 千兆首选 |
| Intel 老型号 | SimpleGBE（已归档） | 覆盖部分冷门 PHY |
| Realtek RTL8111/8168 | `RealtekRTL8111` | 老牌驱动 |
| Realtek RTL8125 2.5G | SimpleRTLHV（已归档，Lilu 插件） | 与 LucyRTL8125 二选一 |
| Realtek RTL8126 5G | SimpleRTK5（已归档） | — |

> **Tahoe 冲突**：苹果自带了 `AppleEthernetRL`，会和第三方 RTL8125 驱动抢设备，**必须二选一**，否则 panic。

**网卡方案速查**

| 你的网卡 | 推荐 | 上限定 | 改系统卷？ |
|---|---|---|---|
| BCM94360 系列免驱卡 | Ventura 及以下免驱；Sonoma+ 用 SimpleBCM | 最新 | 否 |
| BCM94352Z / DW1560 | AirportBrcmFixup + BrcmPatchRAM，新系统叠加 SimpleBCM | 最新 | 否 |
| Intel AX200/AX210/9560 | AirportItlwm（15.2+/26 用分支） | 最新 | 否 |
| Intel 老卡（7260/3160） | itlwm + HeliPort | 最新 | 否 |
| MT7921/MT7922 | SimpleMtkWlan（实验） | — | 否 |
| Intel 有线 | IntelMausi | 最新 | 否 |
| Realtek 2.5G/5G | SimpleRTLHV / SimpleRTK5 | 最新 | 否 |

> Wi-Fi 和蓝牙常在同一张卡上但是两颗芯片，**驱动顺序要分开处理**：Wi-Fi 排在 `AirportItlwm/AirportBrcmFixup/SimpleBCM`，蓝牙排在 `IntelBluetoothFirmware → IntelBTPatcher → BlueToolFixup` 或 `BrcmPatchRAM`。

### 6.5 声卡

**AppleALC（首选）**

1. 确认 `Lilu.kext` 已加载，放入 `AppleALC.kext`。
2. 查型号：AIDA64（Windows）或 Hackintool → 如 Realtek ALC892 / ALC1220。
3. 查 `layout-id`：AppleALC 的 Supported codecs 列表中找该型号支持的 ID。
4. 注入：`boot-args` 加 `alcid=1`，或在 `DeviceProperties` 注入 `layout-id`（16 进制，4 字节小端）。
5. **每次换 ID 后重置 NVRAM**，再试听。

判断：无声、爆音、插口不对，都是 ID 不对，继续换。

| 现象 | 原因 | 处理 |
|---|---|---|
| 声音图标灰、设备列表无输出 | `layout-id` 不对 | 换 ID，一次只改一个 |
| 有设备但没声音 | 节点映射不对 | 换 ID，优先社区推荐值 |
| 只有耳机 / 只有外放 | 节点定义差异 | 换 ID 或加 `alctsel` 类参数 |
| 爆音、断电后无声 | 电源管理 / Codec 复位 | 加 `alcdelay=1000`，检查 `SSDT-PLUG` |
| 全部 ID 无效 | ACPI 缺 `HDEF`/`HDAS` | 加 `SSDT-HPET`、修 `HDAS→HDEF` 重命名 |
| 升级系统后突然无声 | 系统补丁失效 | 见 §6.6 或重跑 OCLP-Mod |

建议流程：Windows 下 AIDA64 确认 Codec → 查 wiki 拿候选 ID → 逐个试 → **把能用的 ID 写进注释**。

**VoodooHDA（备选）**：仅当 AppleALC 所有 ID 都试过仍不行。音质通常不如 AppleALC，可能底噪；需屏蔽原生 `AppleHDA`（一般自带 `AppleHDADisabler`）；装 `VoodooHDA.prefPane` 调音量与增益。

### 6.6 Tahoe 专项：SimpleHDA

macOS 26 把 `AppleHDA` 从系统里移走了，AppleALC 失去挂载对象，表现为「驱动都装了但音频设备不出现」。两条补法：

| 方案 | 做法 | 代价 |
|---|---|---|
| OCLP-Mod 根补丁 | 把旧 AppleHDA 塞回系统卷 | 放宽 SIP、每次更新重打 |
| **SimpleHDA** | OpenCore 注入，恢复原版 AppleHDA 可用性 | 不改系统卷、不重建内核集合 |

SimpleHDA 是 **Lilu 插件**，通过注入恢复 AppleHDA 的加载路径，**继续复用现有的 AppleALC 配置与 `layout-id`**。

| 项 | 要求 |
|---|---|
| 系统 | macOS Tahoe 26（Darwin 25.x） |
| 架构 | Intel / AMD x86_64 |
| 引导 | OpenCore，且 `Kernel → Quirks → DisableLinkeditJettison = true` |
| 依赖 | `Lilu ≥ 1.7.1`，以及一份原本有效的 AppleALC 配置 |

**安装**

1. 下载 **RELEASE** 包，`SimpleHDA.kext` 放进 `EFI/OC/Kexts`。
2. `Kernel → Add` 按 **Lilu → AppleALC → SimpleHDA** 顺序添加（包内附 `OpenCore-Kernel-Add.plist` 示例）。
3. 确认 `DisableLinkeditJettison = true`——不生效则运行期符号解析失败，等于没装。
4. **保留**原先能用的 AppleALC、`layout-id`、ACPI 配置，不要重装。
5. 可选：装 `SimpleHDA-HAL-1.0.1.pkg`，给 CoreAudio 提供 AppleHDA 专用属性/控制接口。
6. 重启。

> 装之前先**卸载其他 AppleHDA 恢复方案或音频根补丁**，避免重复加载打架。卸载 HAL：`sudo zsh Tools/uninstall_hal.zsh`。

| 参数 | 用途 |
|---|---|
| `-shdaoff` | 完全停用驱动 |
| `-shdahaloff` | 仅停用 HAL（故障对照） |
| `shda-lang=zh_CN` | 指定设备名称语言，优先级最高 |
| `-shdadbg` | 打开 DEBUG 日志 |

- 不需要 `keepsyms=1`（符号表由 `DisableLinkeditJettison` 保留）。
- `shda-lang` 默认读 NVRAM `prev-lang:kbd`，优先级：有效 `shda-lang` → NVRAM → `zh_CN`；`-` 与 `_` 等价。

**声卡方案速查**

| 系统 | 方案 |
|---|---|
| 13 Ventura 及以下 | AppleALC + `alcid` |
| 14 Sonoma / 15 Sequoia | AppleALC（必要时 OCLP-Mod 音频补丁） |
| **26 Tahoe** | **Lilu → AppleALC → SimpleHDA**（推荐）或根补丁 |
| 极度冷门/古董 Codec | VoodooHDA（音质妥协） |

### 6.7 laobamac 生态与「独立驱动 vs 根补丁」

国内黑果圈现在一半的「新硬件可用性」由 laobamac 在做。项目命名规律：**`Simple*` 前缀 = 纯 OpenCore 注入、不改系统卷的驱动**；`*-Mod` = 工具类。记住这条就不会把一堆 kext 乱塞。

| 项目 | 作用 | 支持系统 | 性质 |
|---|---|---|---|
| **OCLP-Mod** | OCLP 改良版（中文界面、大陆节点、Intel 无线补丁）；**Tahoe 26 只有它支持** | 11 ~ 26 | 根补丁工具（改系统卷） |
| **SimpleBCM** | 恢复博通 Wi-Fi，复用原生 `IOSkywalkFamily`，免根补丁 | 14 / 15 / 26 | OpenCore 注入 |
| **SimpleHDA** | Tahoe 上恢复原版 AppleHDA | 26 | Lilu 插件，纯注入 |
| **itlwm（分支）** | Intel 网卡，拆出 Sequoia 15.2+ 与 Tahoe 两套 target | 15.2+ / 26 | kext |
| SimpleMtkWlan / SimpleMtkBtFw / SimpleMTKClient | 联发科（实验） | 开发中 | kext / app |
| NootedRed（分支） | AMD Vega APU 核显补丁 | Catalina ~ 最新 | kext |
| AMD_Vanilla（分支） | AMD CPU 内核补丁集 | 视版本 | Kernel Patch |
| SimpleGBE / SimpleRTLHV / SimpleRTK5 | 有线网卡补充 | — | 已归档（可用，不再更新） |
| SimpleKaruzi | 一键生成 OpenCore EFI | — | **已归档**，新装机请用 RapidEFI 或手工构建 |

**与黑果无关、不要误装**：MirageWallpaper / OpenMetalWallpaper / SceneWallpaperUnpackingTest（动态壁纸引擎）、OpenSteamTool（Steam 工具）、`nvidia-macos-driver` 的 fork（镜像，以原作者仓库为准）。

**通用注意事项**

1. **SIP 要放宽**：`csr-active-config` 常用 `03080000`；完全禁用 `FF0F0000`。太严注入类驱动不生效，太松影响系统更新与安全。
2. **`SecureBootModel` 必须 `Disabled`**，否则未签名 kext 一个都加载不了。
3. **不要混用同类方案**：旧三件套与 SimpleBCM 只能留一套；`AppleHDADisabler`/音频根补丁与 SimpleHDA 也只能留一套。
4. **系统更新后要重来一遍**：注入类驱动大多能撑住小版本更新，但根补丁每次更新必须重打；装 pkg 的（WhateverXe Graphics、SimpleHDA HAL）大版本更新后建议重装。
5. **先备份 EFI 再装**，并以 Release 说明为准。

**用独立驱动还是根补丁？**

| 场景 | 建议 | 理由 |
|---|---|---|
| Tahoe 上要博通 Wi-Fi | **SimpleBCM** | 不改系统卷，更新后不易失效 |
| Tahoe 上要板载声卡 | **SimpleHDA** | 同上，不用反复重打 |
| Kepler / Maxwell / Pascal 显卡 | **只有 OCLP-Mod** | 图形补丁没有独立驱动替代 |
| 非 Metal 老卡、Sidecar/AirPlay 解锁 | **只有 OCLP-Mod** | 功能解锁必须动系统 |
| 需要 OTA 系统更新 | 尽量少用根补丁 | 必须用时配 `RestrictEvents` + `revpatch=sbvmm` |
| 追求「装完就忘」 | 独立驱动 + 免驱硬件 | 黑果最稳的状态就是「不折腾」 |

**OCLP-Mod 打补丁流程**

前置（缺一不可）：`csr-active-config = 03080000`（或 `FF0F0000`）、`SecureBootModel = Disabled`、`boot-args` 加 `amfi=0x80`（或用 `AMFIPass.kext`）、博通旧方案注入 `IOSkywalkFamily` + `IO80211FamilyLegacy` 并 Block 原生驱动。

1. 下载 OCLP-Mod（Tahoe 只认它）。
2. 打开 → **Post-Install Root Patch**。
3. 它自动识别可用补丁（`Networking: Broadcom`、`Graphics: Nvidia Kepler` 等）。
4. **Start Root Patching** → 输入密码 → 等完成 → 重启。

**回滚**：再次运行 → Post-Install Root Patch → **Revert Root Patches**。

注意：**每次 macOS 小版本升级后根补丁都会被清除，需要重打。** 升级前先确认 OCLP 已支持新版本；提示无法写入时检查「隐私与安全性 → 完全磁盘访问权限」是否已授权 OCLP 与终端。

---

## §7 USB 定制与 SSDT

### 7.1 USB 定制（必做）

不做会导致：睡眠秒醒、蓝牙失效、USB 掉线、部分接口不工作。**推荐在 Windows 下用 USBToolBox 做。**

准备：USBToolBox 工具（Windows `.exe`）、`USBToolBox.kext`、一个 USB 2.0 设备（鼠标/旧 U 盘）+ 一个 USB 3.0 设备（U 盘）。

步骤：

1. Windows 下运行 `Windows.exe`。
2. 输入 `D` 回车，进入端口探测。
3. USB 2.0 设备依次插**所有**物理接口（含 Type-C），每口停 5 秒。
4. USB 3.0 设备依次插所有 3.0/Type-C 接口，每口停 5 秒；**Type-C 正反各插一次**。
5. `B` 返回 → `S` 查看已识别端口 → `K` 导出 `UTBMap.kext`。
6. `UTBMap.kext` + `USBToolBox.kext` 放进 `EFI/OC/Kexts`，`Kernel → Add` 添加两个。
7. **`Kernel → Quirks → XhciPortLimit = False`**（端口已固定，必须关闭）。
8. 重启，用 Hackintool 的 USB 页验证：USB2 显示 `HSxx`，USB3 显示 `SSxx`，多余端口消失。

| 现象 | 处理 |
|---|---|
| 定制后卡 APFS 进不去 | 某接口（常见 ASMedia ASM1142）兼容问题 → 定制时对该口选「I 忽略」 |
| USB3.1 一体接口不工作 | 用 `SSDT-USB3-1-XHC2.aml` |
| 400 系主板 USB3 异常 | 加 `XHCI-unsupported.kext` |
| 蓝牙时好时坏 | 蓝牙走 USB，先确认对应端口已正确映射 |
| Big Sur 11.3+ 定制后仍失效 | `XhciPortLimit` 在该版本后失效，必须在 Windows 下重新定制 |
| 键鼠在安装器里失效 | PS/2 键鼠加 `VoodooPS2Controller`；USB 键鼠查端口映射 |

### 7.2 SSDT：三个前提概念

**ACPI 表的分层**

| 表 | 数量 | 作用 |
|---|---|---|
| `DSDT` | 1 | 主板硬件完整描述：CPU、PCI、EC、电池、背光、`_PTS`/`_WAK` |
| `SSDT` | 多个 | 固件自带的补充表，也可由我们注入 |
| 其他 | 多个 | `FACP`、`APIC`、`DMAR`、`HPET`、`MCFG`，一般不改 |

固件里的表是给 Windows 写的，所以常出现「设备名不一样、缺方法、路径不同」——这就是要打 SSDT 的原因。

**热补丁（Hot Patch）**：老做法是改 DSDT 整体替换（Clover 时代），升级 BIOS 就全废，还会影响 Windows。现在统一用热补丁，DSDT 一个字节都不动：

1. **重命名（Rename）**：`ACPI → Patch` 把名字改掉，如 `_OSI → XOSI`、`EC0 → EC`、`_PRW → XPRW`。
2. **注入（Add）**：加自己的 SSDT，定义新名字对应的设备/方法，接管原逻辑。

好处：可逆、升级 BIOS 不失效、不影响双系统。

**什么时候不需要 SSDT**：台式机 + 原生 CPU + 免驱显卡，很多时候一个都不需要。只有出现症状才针对性加：

| 症状 | 需要 |
|---|---|
| CPU 频率锁死、跑分偏低 | `SSDT-PLUG` |
| 睡眠秒醒 | `SSDT-GPRW`/`UPRW`、`SSDT-PTSWAK` |
| 300 系装完变自检循环 | `SSDT-AWAC`/`SSDT-RTC0` |
| NVRAM 存不住（`boot-args` 每次回默认） | `SSDT-PMC` |
| 笔记本没电池图标 / 亮度不能调 / 触摸板不动 | 见 §8 |
| USB 端口异常、X79/X99 的 IRQ 冲突 | `SSDT-EC-USBX`、`SSDT-HPET` |

**不要一次性全塞进去**，每加一个都要能说清「它解决什么」。

**工具**：SSDTTime（自动生成常用 SSDT，首选，需 Python 3）、MaciASL（查看/编辑/编译 ASL）、`iasl`（编译/反编译）、ProperTree（`OC Snapshot` 自动扫描 ACPI 目录）、Hackintool、OC-little（中文补丁合集与模板）。

### 7.3 提取本机 ACPI（四种方法）

**① OpenCore SysReport（当前推荐）** —— 必须用 **DEBUG 版 OpenCore**（RELEASE 没有此功能）：

1. 下载 `OpenCore-x.x.x-DEBUG.zip`。
2. 替换四个文件：`EFI/BOOT/BOOTx64.efi`、`EFI/OC/Bootstrap/Bootstrap.efi`、`EFI/OC/Drivers/OpenRuntime.efi`、`EFI/OC/OpenCore.efi`。
3. `Misc → Debug → SysReport = true`。
4. 用它启动，**停在选择器不要选系统**，直接关机。
5. 挂载 EFI，`EFI/SysReport/` 下有 `ACPI/`（`DSDT.aml`、`SSDT-*.aml`）、`Audio/`（需 AudioDxe.efi）、`CPU/`、`PCI/`。
6. 用完换回 RELEASE，`SysReport = false`。

> SysReport 导出的是**经过 OpenCore 补丁后**的 ACPI。要手写 SSDT（比如改 `_OFF` 路径）时，更推荐 `acpidump.efi` 或 Linux 的原始固件表——否则会被重命名后的名字误导（`GFX0` 已变 `IGPU`）。

**② SSDTTime Dump DSDT** —— Windows：装 Python 3 → 双击 `SSDTTime.bat` → `P` → `Results/DSDT.aml`。macOS：`python3 SSDTTime.py` → `P`。Linux 可直接拷：

```bash
mkdir -p ~/acpi && sudo cp -R /sys/firmware/acpi/tables/* ~/acpi/
sudo chmod -R 755 ~/acpi
cd ~/acpi && for f in DSDT SSDT*; do mv "$f" "$f.aml" 2>/dev/null; done
```

**③ Clover F4（仅兜底）**：Clover 界面按 F4，落在 `EFI/Clover/ACPI/origin`。不推荐——Clover 会注入 Fix，导出的表可能已被改过。

**④ acpidump.efi**：UEFI 层原始表，适合要对比/手写时用。

**反编译**

```bash
iasl -da -dl *.aml
# -da 反编译所有表，-dl 生成混合 ASL/AML 列表
```

批量反编译能自动处理表间依赖，比逐个用 MaciASL 打开错误更少。

### 7.4 按平台选 SSDT

**Intel 台式机（8~10 代，最典型）**

| SSDT | 必要性 | 说明 |
|---|---|---|
| `SSDT-PLUG` | 必需 | CPU 电源管理，路径通常 `\_PR.CPU0` |
| `SSDT-EC-USBX` | 必需 | 虚拟 EC + USB 供电属性 |
| `SSDT-AWAC` / `SSDT-RTC0` | 300/400 系必需 | 修 AWAC 时钟 |
| `SSDT-PMC` | 300 系必需 | 启用原生 NVRAM |
| `SSDT-HPET` | 少数主板 | 修 IRQ 冲突（配合 Rename） |
| `SSDT-RHUB` | 400 系部分主板 | USB 端口重建 |

**Intel 11 代及更新 / 大小核**：`SSDT-PLUG` 换成适配新 `Processor` 路径的版本（SSDTTime 按 DSDT 生成）；12~14 代加 `CpuTopologyRebuild.kext`（是 kext，不是 SSDT）+ `ProvideCurrentCpuInfo`。`SSDT-CPUR` 是 AMD B550/A520 用的，**Intel 不要混用**。

**笔记本**：另需 `SSDT-PNLF`（CFL 平台用 `-CFL` 版）、`SSDT-GPI0`、`SSDT-XOSI`、`SSDT-dGPU-Off`、`SSDT-PTSWAK`/`GPRW`、`SSDT-BAT`/`BATX`、`SSDT-ALS0`、`SSDT-Thinkpad_Clickpad`。详见 §8。

**AMD / HEDT**：Ryzen B550/A520 用 `SSDT-CPUR`（X570 及更老不要用）；电源管理用 Ryzen 专用 `SSDT-PLUG`；X79/X99/X299 用 `SSDT-UNC`、`SSDT-HPET`、可能需要 `SSDT-RTC0-RANGE`。

### 7.5 ACPI Patch（重命名）速查

每条需要 `Find`、`Replace`、`TableSignature`（一般 `DSDT`）、`OemTableId`（可空）、`Count`、`Limit`、`Enabled`。

| 目的 | Find | Replace | 配套 |
|---|---|---|---|
| `_OSI → XOSI` | `5F4F5349` | `584F5349` | `SSDT-XOSI` |
| `EC0 → EC` | `4543305F` | `45435F5F` | `SSDT-EC` |
| `H_EC → EC` | `485F4543` | `45435F5F` | `SSDT-EC` |
| `HDAS → HDEF` | `48444153` | `48444546` | 声卡 `layout-id` |
| `_PRW → XPRW` | `5F505257` | `58505257` | `SSDT-GPRW` |
| `_PTS → ZPTS` | `5F505453` | `5A505453` | `SSDT-PTSWAK` |
| `_WAK → ZWAK` | `5F57414B` | `5A57414B` | `SSDT-PTSWAK` |
| `XHCI → XHC` | `58484349` | `5848435F` | USB 端口重命名 |
| `XHC1 → XHC` | `58484331` | `5848435F` | USB 端口重命名 |

> 字节序是 ASCII 十六进制，**不是倒序**。改完务必 `ocvalidate` 并先备份——重命名错了会直接卡开机。

### 7.6 安装与验证

1. `.aml` 复制到 `EFI/OC/ACPI/`。
2. `ACPI → Add` 逐条添加（ProperTree 的 `OC Snapshot` 可自动扫描目录生成）。
3. 推荐顺序：`PLUG → EC/USBX → AWAC/RTC → PMC → HPET → PNLF/XOSI → 其他`。
4. 有 Rename 的补丁，必须在 `ACPI → Patch` 里同步启用。
5. `ocvalidate EFI/OC/config.plist`。

```bash
# 1. 系统识别到的 ACPI 表（看有没有你注入的 SSDT）
ioreg -lw0 | grep -i "ACPI" | head -30

# 2. 电源管理是否生效（plugin-type = 1）
ioreg -l | grep plugin-type

# 3. CPU 频率/功耗
sudo powermetrics --samplers cpu_power -i 1000 -n 3

# 4. 睡眠日志
pmset -g log | grep -E "Sleep|Wake" | tail -30

# 5. 电池信息（笔记本）
ioreg -rn AppleSmartBattery | grep -E "CycleCount|DesignCapacity|MaxCapacity"
```

### 7.7 SSDT 排错与五个误区

| 现象 | 原因 | 处理 |
|---|---|---|
| SSDT「加了但没反应」 | 只放了 `.aml`，漏了配套 Rename | 检查 `ACPI → Patch` 是否启用 |
| 加 SSDT 后开机卡代码 | 设备路径错 / 语法错 | 移除最近加的；MaciASL 编译看 0 Errors |
| `ACPI Error: AE_NOT_FOUND` | `External` 引用的对象不存在 | 核对 DSDT 真实路径 |
| CPU 频率仍锁死 | `SSDT-PLUG` 路径不对，或 CFG Lock 未解 | SSDTTime 重新生成；检查 `AppleXcpmCfgLock` |
| 电池不显示 | 缺 `SMCBatteryManager` 或电池补丁 | 见 §8.2 |
| 睡眠秒醒 | 缺 `GPRW/UPRW` 或 USB 未定制 | 先做 USB 定制，再看唤醒源 |
| 双系统 Windows 异常 | 重命名补丁作用到 Windows | 确认没有改 DSDT 本体（热补丁默认只对 macOS 生效） |
| 升级 BIOS 后失效 | 用了整体替换 DSDT 的老方案 | 改用热补丁 |

**回滚**：把该条 `Enabled` 改 false 即可，不用删文件。

五个误区：

1. **「SSDT 越多越完美」**——错，每多一个就多一个冲突点。
2. **「抄别人的 SSDT 就能用」**——路径、`Processor` 名、`_OFF` 位置都不同，抄了大概率无效甚至开不了机。
3. **「只放 aml 不加重命名」**——HPET、XOSI、PRW 都是成对的，缺一半等于没做。
4. **「改 DSDT 一起替换」**——老方案，升级 BIOS 就废，还影响 Windows。
5. **「装完不验证」**——`ioreg`、`pmset`、`powermetrics` 三条能验证 90%。

**常见 SSDT 用途速查**

| SSDT | 用途 |
|---|---|
| `SSDT-PLUG` / `-PLUG_RYZEN` / `-PLUG-ALT` | CPU 电源管理（Intel / AMD / 12 代大小核） |
| `SSDT-EC` / `SSDT-EC-USBX`（DESKTOP/LAPTOP） | 嵌入式控制器 + USB 供电 |
| `SSDT-AWAC` / `SSDT-RTC0` / `SSDT-RTC0-RANGE` | 系统时钟（300/400 系、HEDT） |
| `SSDT-PMC` | 300 系原生 NVRAM |
| `SSDT-HPET` / `SSDT-IRQ` | IRQ 冲突 |
| `SSDT-PNLF` / `SSDT-PNLF-CFL` | 笔记本背光 |
| `SSDT-XOSI` | 模拟 Windows（触控板/热键），需 Rename |
| `SSDT-GPI0` | I2C 触摸板中断 |
| `SSDT-SSCN` | I2C 轮询失败 |
| `SSDT-dGPU-Off` / `SSDT-NoHybGfx` / `SSDT-NDGP` | 屏蔽独显 |
| `SSDT-GPRW` / `SSDT-UPRW` / `SSDT-PTSWAK` | 睡眠秒醒 / 关机睡眠 |
| `SSDT-BAT` / `SSDT-BATX` | 电池信息 |
| `SSDT-ALS0` | 保存亮度 |
| `SSDT-UNC` | 禁用未用 ACPI 设备防 panic |
| `SSDT-SBUS-MCHC` | 温度/风扇读数 |
| `SSDT-RHUB` | 400 系 USB 端口重建 |
| `SSDT-FixShutdown-USB` | 修关机/睡眠自动重启 |
| `SSDT-GPU-SPOOF` | AMD 显卡仿冒 |

> 反面清单：`SSDT-ALS0`、`SSDT-RTC0`、`SMCLightSensor.kext` 在没有明确需求时**不要加**，会引发 `Generation from SMC report as 2`、`AppleLMUController::smcGetKey Info Error` 一类报错。

---

## §8 笔记本专项

台式机装完能进系统就算成功一半，笔记本不算。**笔记本有一半的功夫在装完之后**：电池、亮度、触摸板、键盘热键、独显屏蔽、合盖睡眠，任何一项没做，日常用起来都别扭。

### 8.1 与台式机的六个差别

| 项目 | 台式机 | 笔记本 |
|---|---|---|
| 电池 | 无 | 需 `SMCBatteryManager` + 电池补丁 |
| 屏幕 | 外接，亮度由显示器控制 | 内屏需 `SSDT-PNLF` 才能调亮度 |
| 输入 | USB 键鼠免驱 | PS/2 或 I2C，需 `VoodooPS2` / `VoodooI2C` |
| 显卡 | 一张卡 | 核显 + 独显（Optimus），独显通常要屏蔽 |
| 睡眠 | 手动 | 合盖即睡，唤醒源更多（USB/网卡/蓝牙/盖子） |
| 功耗 | 插电不在意 | 续航直接决定能不能用 |

**必备 kext**

| kext | 作用 | 必需性 |
|---|---|---|
| `Lilu` | 插件底座 | 必需 |
| `VirtualSMC` + `SMCProcessor` + `SMCSuperIO` | 传感器与 SMC | 必需 |
| `SMCBatteryManager` | 电池电量/充电状态 | 必需（电池图标） |
| `SMCLightSensor` | 环境光传感器 | 有 ALS 的机型（多数不需要） |
| `WhateverGreen` | 核显/背光/接口 | 必需（Xe 机器换成 WhateverXe） |
| `VoodooPS2Controller` | PS/2 键盘、TrackPoint、老触摸板 | PS/2 机型必需 |
| `VoodooI2C` + `VoodooI2CHID` | I2C 触摸板 | I2C 机型必需 |
| `VoodooRMI` | Synaptics RMI4（走 SMBus） | 部分机型 |
| `AppleALC` | 声卡 | 必需 |
| `itlwm`/`AirportItlwm` 或 `SimpleBCM` | 无线 | 视网卡 |
| `IntelBluetoothFirmware` + `BlueToolFixup` 或 `BrcmPatchRAM` | 蓝牙 | 视网卡 |
| `NoTouchID` | 屏蔽指纹，避免登录卡死 | 有指纹的机型（常见） |
| `CPUFriend` + `CPUFriendDataProvider` | 自定义变频曲线省电 | 可选 |

顺序仍是 `Lilu` → `VirtualSMC` → 显卡 → 声卡 → 输入 → 网络，每加一组重启一次。

### 8.2 电池电量

症状：没有电池图标、一直「正在计算剩余时间」、显示 0%、插拔电源无反应。

1. 确认 `SMCBatteryManager.kext` 已加载——它在 `VirtualSMC.kext/Contents/PlugIns/` 里，**用 PlugIns 下那份**，不要单独下载旧版。
2. 真 EC 存在但名字不是 `EC` 的，加重命名 `EC0 → EC` / `H_EC → EC`，再配 `SSDT-EC`（笔记本版保留真 EC）。
3. 仍不显示 → 需要**机型专属电池补丁**（`SSDT-BAT` / `SSDT-BATX`）：把厂商自定义的 `_BST`/`_BIF` 字段翻译成苹果认识的格式。ThinkPad、小米、华为、机械革命都有现成模板，按自己 DSDT 路径改。
4. 验证：

```bash
ioreg -rn AppleSmartBattery | grep -E "CycleCount|DesignCapacity|MaxCapacity|ExternalConnected"
```

> 常见坑：电池补丁和 `SMCBatteryManager` 缺一不可。只装 kext 不打补丁，通常只能看到「电池 0%」。

### 8.3 亮度调节

症状：亮度条拖动无效、快捷键没反应、重启后亮度不保存、最低亮度直接黑屏。

1. 加 `SSDT-PNLF`（Coffee Lake 及更新用 `SSDT-PNLF-CFL`），前提是显卡已驱动、`WhateverGreen` 已加载。
2. 快捷键不生效：在 `VoodooPS2Keyboard` 里映射亮度键，或「系统设置 → 键盘 → 快捷键 → 显示器」手动绑定。
3. 重启后亮度不保存：加 `SSDT-ALS0`。
4. 拖到最低就黑屏：核显 DeviceProperties 加 `enable-backlight-registers-fix`，或 boot-args `-igfxblr`。
5. 验证：`ioreg -l | grep -i "AppleBacklightDisplay"`。

> 用 WhateverXe 的 Xe 机器，背光同样需要 `SSDT-PNLF`，但不能再加载 WhateverGreen。

### 8.4 I2C 触摸板

最容易卡住的一项。

| ACPI / 设备管理器里 | 用哪个 |
|---|---|
| `PS2` | `VoodooPS2Controller`（简单，手势少） |
| `I2C HID` / `Microsoft HID-compliant touch pad` | `VoodooI2C` 系列 |
| Synaptics 走 SMBus | `VoodooRMI` |

配置顺序：

1. kext：`VoodooI2C` + `VoodooI2CHID`（或厂商插件 `VoodooI2CSynaptics` / `VoodooI2CELAN` / `VoodooI2CAtmelMXT`）。
2. ACPI：`SSDT-GPI0`（提供中断引脚）+ `SSDT-XOSI`，并启用 `_OSI → XOSI` 重命名。
3. `VoodooI2C` 需要知道 GPIO 引脚，属性形如 `gpio-pin = 0x00000023`；不填就走轮询（能用但费电、手势少）。
4. 触摸板不响应但键盘正常：先试 `force-polling`（属性或 `ForcePolling`），能用了再回头修中断。
5. 部分机型需要 `SSDT-SSCN` 修轮询失败（如 Dell Latitude 3400，IRQ 0x33 大于 2F 且 `i2cAddress 0x2c` 缺 SSCN）。
6. 验证：`ioreg -l | grep -i VoodooI2C`、`log show --last 2m | grep -i voodooi2c`。

> 经验：**先把键盘搞定再搞触摸板**。触摸板调不通时至少保证键盘 + 外接鼠标能用。

### 8.5 键盘与热键

| 问题 | 处理 |
|---|---|
| 键盘完全无反应 | 确认 PS/2 还是 I2C；PS/2 用 `VoodooPS2Controller` 并启用 `VoodooPS2Keyboard` |
| 键位错乱（`\` 与 `` ` `` 互换） | 系统设置改键盘类型，或 `VoodooPS2Keyboard` 换布局 |
| 亮度/音量快捷键无效 | `SSDT-PNLF` + 快捷键绑定；音量键需要 AppleALC 正常 |
| Fn 键全部失效 | 部分机型需厂商专属 SSDT，或在 BIOS 切换 Fn Lock |
| ThinkPad 小红点/三键 | `VoodooPS2` + `SSDT-Thinkpad_Clickpad`，TrackPoint 需单独启用 |
| 指纹导致登录卡死 | 加 `NoTouchID.kext` |

### 8.6 屏蔽独显（Optimus）

绝大多数笔记本的 NVIDIA 独显在 macOS 下**既不能输出也不能加速**，还会带来持续耗电、睡醒黑屏、发热。

| 方式 | 效果 | 建议 |
|---|---|---|
| `-wegnoegpu` | 系统忽略独显，ACPI 层没断电 | 临时方案，装系统阶段够用 |
| `DeviceProperties` 加 `disable-external-gpu` | 同上 | 临时方案 |
| **`SSDT-dGPU-Off`（调用 `_OFF`）** | ACPI 层真正断电，唤醒后不易复活 | **推荐** |
| BIOS 关闭独显 / MUX 切核显 | 最彻底 | 有选项优先用 |

写 `SSDT-dGPU-Off` 的关键：把 DSDT 里现成的 `_OFF` 方法挪到独显真实路径（如 `_SB.PCI0.PEG0.PEGP`）下。OC-little 有模板，改路径即可。

验证：`system_profiler SPDisplaysDataType`、`ioreg -l | grep -i "PEGP"`。独显不应出现在 PCI 列表里，或显示为未供电。

### 8.7 合盖与睡眠

笔记本睡眠比台式机多三个变量：盖子、电池、外接显示。

1. **先完成 USB 定制**——**80% 的睡眠秒醒都是 USB 引起的**。
2. 合盖不睡 / 合盖就醒：加 `SSDT-LIDpatch`，确认 `_LID` 返回正确。
3. 睡下立刻醒：查唤醒源（§10.5 经验-04），常见是 `XHC`（USB）、`GLAN`（网卡）、蓝牙。
4. 睡醒黑屏：核显加 `igfxonln=1`；独显没屏蔽的加 `SSDT-dGPU-Off`。
5. 统一设置：

```bash
sudo pmset -a hibernatemode 0     # 不用休眠镜像，避免唤醒失败
sudo pmset -a standby 0
sudo pmset -a autopoweroff 0
sudo pmset -a powernap 0
sudo pmset -a womp 0              # 关闭网络唤醒
```

6. 系统设置里关掉「唤醒以供网络访问」「电源小憩」。

### 8.8 续航与功耗

1. 确认 `SSDT-PLUG` 生效（`ioreg -l | grep plugin-type` 为 1），否则 CPU 一直跑高频。
2. 确认 BIOS 的 CFG Lock 已关，或 `AppleXcpmCfgLock` 已启用。
3. 看空闲功耗：`sudo powermetrics --samplers cpu_power,gpu_power -i 2000 -n 3`。空闲应降到个位数瓦；一直 15W 以上说明变频没生效。
4. 想进一步省电：`CPUFriend` + 用 `CPUFriendFriend` 生成 `CPUFriendDataProvider`，按机型调频点。
5. 关掉不用的后台：Spotlight 索引（对机械盘可排除）、`tcpkeepalive`、iCloud 同步大文件。

### 8.9 机型系列经验

| 系列 | 常见坑 | 备注 |
|---|---|---|
| ThinkPad（T/X/P） | 电池补丁、ClickPad、TrackPoint、指纹 | 社区 EFI 最全，优先找同型号 |
| 小米 Air/Pro | 触摸板 I2C、键盘背光、Wi-Fi 白名单 | 需按型号找 DSDT |
| 华为 MateBook | 触摸板、指纹、电源键 | 部分机型核显 ID 需特殊配置 |
| 戴尔 XPS | 4K 屏缩放、雷电、睡眠 | **雷电基本无解**，别指望 |
| 联想小新/拯救者 | 独显屏蔽、混合输出 | 优先屏蔽独显走核显 |
| 神舟/机械革命（同方模具） | 电池、音效、Fn 键 | 模具通用，可跨型号参考 |

### 8.10 验收清单

- [ ] 电池图标正常，插拔电源有反应
- [ ] 亮度可调，重启后保持
- [ ] 键盘全键正常，亮度/音量快捷键可用
- [ ] 触摸板能移动、能点击、能双指滚动
- [ ] 独显已屏蔽（或用不到）
- [ ] 合盖能睡，开盖能醒
- [ ] 睡眠后 USB、蓝牙、Wi-Fi 都正常
- [ ] 休眠/唤醒不黑屏
- [ ] 外接 HDMI/Type-C 显示正常（核显输出的那个口）
- [ ] 空闲功耗正常，续航接近 Windows 的 70% 以上
- [ ] 内置摄像头、麦克风可用
- [ ] 指纹不会导致登录卡死（必要时 `NoTouchID`）

> 笔记本黑果的终点不是「完美」，是「够用」。12 项能过 10 项，就比大多数人的折腾结果好。

---
## §9 报错速查

### 9.0 使用方法

1. 要**准确报错文本**（`-v` 跑码最后几行、禁止符号前的内容、OC 菜单提示）。信息不足时让用户加 `-v debug=0x100 keepsyms=1` 复现。
2. 用报错里的**稳定片段**检索，不要用整行（含内存地址、时间戳）。
3. 方案按「最可能 → 次可能」给出，每条写明改哪个键、改成什么值。

### 9.1 卡代码 / 卡进度条 / 黑屏

**`End RandomSeed` / `++++++ End RandomSeed`**

原因：Booter/BIOS 内存设置与 MAT（Memory Attribute Table）支持不匹配。

1. Debug 版 OC（`Misc → Debug → Target = 67`），日志搜 `OCABC: MAT support is 1`。
2. 支持（1）：`EnableWriteUnprotector=False`、`RebuildAppleMemoryMap=True`、`SyncRuntimePermissions=True`；不支持（0）则全反过来。
3. `SetupVirtualMap`：GA 主板、4 代酷睿需开；**Ice Lake、Comet Lake、AMD B550/A520（及新 BIOS X570）、TRx40、华硕 X299 v3006+ 不能开**。
4. `DevirtualiseMmio`：Z390/X99/X299 不适配；TRX40 19H、10300H 需配 `MmioWhitelist`。
5. Kernel：AMD 需内核补丁；Intel 无 CFG Lock 选项时开 `AppleXcpmCfgLock` + `AppleCpuPmCfgLock`。
6. UEFI：`IgnoreInvalidFlexRatio=True`（**仅 4 代及更老**）、`ProvideConsoleGop=True`。

**``[EB|`B:WFDW] Err(0xE), 0 @ LocHB``** —— CFG Lock / FlexRatio / VT-d，三级处理：

1. 移动端：`IgnoreInvalidFlexRatio=True`、`ReleaseUsbOwnership=True`、`RebuildAppleMemoryMap=False`、`SetupVirtualMap=True`。
2. CFG 解不开：`AppleXcpmCfgLock=True`、`AppleCpuPmCfgLock=True`、`IgnoreInvalidFlexRatio=True`；VT-d 关不掉则 `DisableIoMapper=True`。
3. 仍卡：进 BIOS 关 CFG Lock，或试禁用 `SetupVirtualMap`。奔腾/赛扬需仿冒 CPU，AMD 需正确内核补丁。

**`[EB|#LOG:EXITBS:START]`** —— 同 `End RandomSeed`。

**`IOConsoleUsers: time(0) 0->0, lin 0, llk1` / `gIOScreenLockState 3, hs 0, bs 0, now 0, sm 0x0`** —— GPU 初始化前卡住。检查：GPU 是否支持 UEFI（GT 600/700 及更早常不支持）、BIOS 关 CSM、强制 PCIe 3.0、核显 `ig-platform-id` 与 `device-id`（桌面 UHD630 试 `00009B3E`）、试 `-gfxmlr`、10.15.4+ 的 8/9 代加 `igfxonln=1`。

**选择启动项后黑屏 / 无信号 / 回到引导界面** —— `UEFI → Output → ProvideConsoleGop = True`；`Booter → Quirks → RebuildAppleMemoryMap = True`；BIOS 关 Serial Port（AMD 常见）。

**`Forcing CS_RUNTIME for entitlement: com.apple.rootless.restricted-block-devices`** —— **不是错误**，Big Sur 安装的正常过程。等 3~5 分钟（慢机可能半小时以上），看硬盘灯。`SetMulticastList() ===>` / `SetMylticastList() <===` 同属此类。

**`apfs_module_start`**

- Z390：ACPI 补丁 `Fix RTC _STA bug`，`Find A00A9353 54415301` / `Replace A00A910A FF0BFFFF`
- 300 系：AWAC 时钟问题，需 `SSDT-AWAC`
- 确认 EC SSDT 已启用且适配平台
- `apfs_module_start:2487: load: com.apple.filesystems.apfs` → 缺必要 SSDT，逐个试

**``[EB|`LD:OFS] Err(0xE) @ OPEN (System\Library\PrelinkedKernels\prelinkedkernel)``** —— Preboot 未正确更新：

1. `UEFI → APFS → JumpstartHotplug = True`
2. 进 Recovery：`diskutil list` 找到 Preboot（如 `disk5s2`）→ `diskutil mount disk5s2`
3. `diskutil apfs updatePreboot /volume/disk5s2`
4. 重启后可关掉 JumpstartHotplug

变体 ``[EB|`WL:PWLFRTC] ! @ RTC:R``：升级 OC；`DisplayLevel` 由 `2147483650` 改 `0`；查三个 CFG 相关项。kext 缺失（`is missing for kext XXXX`）→ `EFI/OC/Kexts` 与 `Kernel → Add` 不一致。

**`AppleUSBXHCI::interruptOccurred` / `persistent enumeration failures`（伴随禁止符号、乱码）**

- XHCI 重命名：`XHCI → XHC`（`58484349` → `5848435F`）、`XHC1 → XHC`（`58484331` → `5848435F`）
- 换 USB 2.0 接口；临时开 `XhciPortLimit`（长期靠定制）
- AMD 15h/16h 加 `XLNCUSBFix.kext`，仍不行试 `AMD StopSign-fixv5`

**`Waiting for Root Device` / 禁止符号** —— USB 所有权移交失败：临时开 `XhciPortLimit`；开 `UEFI → Quirks → ReleaseUsbOwnership = True`；长期靠 USB 定制。

**禁止符号 + 屏幕字符花屏/乱码** —— 多半是 USB 端口 kext 与当前端口状态冲突（`USBMap.kext`/`UTBMap.kext` 抄自他机，或没关 `XhciPortLimit`）：临时禁用该 kext 或改 `USBInjectAll` 先跑起来；确认 `XhciPortLimit` 已关闭；进系统后重新定制。

**其他卡点**

| 报错 | 修法 |
|---|---|
| `OCB: System has no boot entries` / `no boot device found` | `Misc → Security → ScanPolicy = 0` |
| `OCB: StartImage failed - Aborted` | 安装阶段删掉多余 kext，只留 `Lilu` + `VirtualSMC` + `WhateverGreen` |
| `ACPI Error: ...` 后禁止图标 | SSDT 冲突（常见于套用别人 OC）：删掉不必要的 SSDT 与多余 `ACPI → Patch` |
| 卡 `End SetConsoleMode` | `SecureBootModel` 改 `Disabled`；等 5~10 分钟可能自动继续 |
| `oc grabbed zero systm-id for sb. this is not allowed` | 同上，`SecureBootModel = Disabled` |
| 安装进度条卡 1/3 很久 | 看硬盘灯，闪就继续等；超 20 分钟且无活动 → `Reset NVRAM` 后直接选硬盘的 macOS 卷；AMD APU 安装阶段先禁用 `NootedRed` |
| 安装器选完语言点「继续」没反应 | `prev-lang:kbd` 类型不对（Tahoe 要求 `Data`）→ 删掉或改 Data 重写；更新 OC/Lilu/VirtualSMC/WEG；确认有可用网络（有线优先） |

### 9.2 内核崩溃（Panic）

| 报错 | 原因与修法 |
|---|---|
| `** In Memory Panic Stackshot Succeeded ** ... MACH Reboot` | OC 0.5.7 起部分 .efi 改名（`FWRuntimeService → OpenRuntime`、`AppleUsbKbDxe → OpenUsbKbDxe`、`BootLiquor → OpenCanopy`）→ 更新 .efi 并同步 config；开两个 CfgLock quirk；12 代+ 检查大小核；删非必备 kext |
| `Cannot perform kext summary` / `Invalid frame pointer` | kext 顺序或预链接问题：`Lilu` 最先；主插件在卫星插件之前；注意无可执行文件的 kext（`USBPort.kext`、`XHCI-unsupported.kext`）；检查重复添加（`VoodooPS2Controller` 已含 `VoodooInput`）。`Invalid frame pointer` 另查 Booter 内存三项 |
| `IOPCIFamily ... AppleIntelCFLGraphicsFramebuffer` | Framebuffer 设错（如 7 代用了 9 代）：换对应代际 `ig-platform-id`；先清空核显属性验证；更新 Lilu/WEG |
| `AppleIntelCPUPowerManagement` panic / 30 秒后冻结 | 删掉 `NullCPUPowerManagement`（`Kernel → Add` 和 `EFI/OC/Kexts` 两处），改开 `DummyPowerManagement` |
| `AppleIntelMCEReporter` panic | 加 `AppleMCEReporterDisabler.kext`；或 `Kernel → Block` 屏蔽 `com.apple.driver.AppleTyMCEDriver` |
| `IOPCIFamily(2.9) ... AppleACPIPlatform(6.1)`（X79/X99） | 加 `npci=0x2000` 或 `0x3000`；试 `SSDT-RTC0-RANGE.aml` / `SSDT-UNC.aml` |
| `Generation from SMC report as 2` / `AppleLMUController::smcGetKey Info Error` / `SMCLightSensor alsd: @ No iterator` / `AppleIntelLpssI2CController ... timed out` | 多余 SSDT 或 I2C 驱动不匹配：删掉 `SSDT-ALS0`、`SSDT-RTC0`、`SSDT-SBUS-MCHC`；关闭 `SMCLightSensor.kext`；`Kernel → Block` 屏蔽 `com.apple.driver.AppleIntelLpssI2C` 与 `...I2CController`，改用 `VoodooI2C` |
| `Couldn't alloc class "AppleKeyStoreTest"` / `"AppleIntelPchSeriesAHCI"` | 升级 `Lilu`/`VirtualSMC`；`boot-args` 加 `smcgen=1` |
| 登录输入密码后立即冻结 / 登录界面出现 ⊘ | TSC 不同步：加 `CpuTscSync.kext`（或 `VoodooTSCSync`）；Skylake-X 用 `TSCAdjustReset`（改 `IOCPUNumber` 为线程数 -1，i9-7980XE 18 核填 35） |
| A 卡开 WhateverGreen 就 panic / 安装器黑屏 | macOS 26 上 WEG 的连接器补丁与新 AMD 驱动不兼容 → 禁用 WEG，改用 `agdpmod=pikera` 单独解决黑屏；需要 framebuffer 定制就手工注入 `DeviceProperties`；**用 Intel 核显的机器仍依赖 WEG，不要一刀切** |
| Tahoe 装 Intel 蓝牙后直接 panic | 先禁用 `IntelBTPatcher` 与其余蓝牙 kext，把系统装完；再逐个加回（`IntelBluetoothFirmware` → `IntelBTPatcher` → `BlueToolFixup`），每加一个重启；部分机型需 `-ibtcompatbeta`；仍 panic 先用 USB 蓝牙适配器过渡 |

### 9.3 引导器自身报错

| 报错 | 原因 | 修法 |
|---|---|---|
| `OcScanForBootEntries failure - Not Found` / `failed to match a default boot option` | 扫描策略 | `ScanPolicy = 0`；确认 `HFSPlus.efi`；`EnableJumpStart = True`；`MinDate/MinVersion = -1` |
| `LoadImage failed - Unsupported` / `Not Found` | 缺 HFS 驱动 | 加 `HFSPlus.efi`（勿用 `VBoxHfs.efi`）；用 `OpenHfsPlus.efi` 时必须取消其加载 |
| `DMG has been altered` | DMG 校验 | `DmgLoading = Any`，`SecureBootModel = Disabled` |
| `StartImage failed - Already started` | 误选 EFI 分区 | 选系统分区；开 `HideSelf` + `ShowPicker`，`Timeout 10~30` |
| `Apple Secure Boot prohibits this boot entry` / `Security Violation` | 过时 manifests（macOS bug） | `SecureBootModel = Default` 或 `Disabled`；装最新系统；拷 manifests 到 Preboot |
| `Incompatible OpenRuntime r10, require r11` | 文件版本不一致 | `OpenCore.efi`/`OpenRuntime.efi`/`BOOTx64.efi`/`OpenCanopy.efi` 必须同版本 |
| `Memory pool allocation failure` | BIOS 或 Booter | 开 Above 4G、关 CSM、升级 BIOS |
| `OCS: No schema for xxx at n index` | config 与 OC 版本不匹配 | 用同版本 `Sample.plist` 重建 |
| `configuration requires vault` | Vault 未设或大小写错 | `Misc → Security → Vault = Optional` |
| `Driver xxx.efi at n cannot be found` | `UEFI → Drivers` 与实际不符 | 两者对齐 |
| `Driver xxx.efi ... Already started!` | 重复/冲突 .efi | 删除该 .efi |
| `OCUI: Failed to load images` | 开了图形界面缺资源 | OcBinaryData 的 `Resources` 复制到 `EFI/OC/` |
| `failed to locate apple event protocol` | 输入协议 | `UEFI → AppleInput → AppleEvent = Auto` |
| 选择器无法操作 | 键盘驱动冲突 | 禁 `PollAppleHotKeys` 开 `KeySupport` 删 `OpenUsbKbDxe`；或反过来 |
| `Error loading kernel cache (0x9)` | `Drivers` 混入 Clover 的 .efi | 只留 `HFSPlus.efi`、`OpenRuntime.efi`、`OpenCanopy.efi` |
| `OsxAptioFix3Drv ... Error loading kernel cache` | 内存修复驱动选错 | OC 不要用 `OsxAptioFix3Drv.efi` |
| `Couldn't allocate runtime area` | slide | `ProvideCustomSlide = True` 并固定 slide |
| `Buffer Too Small` | 内存分配 | `UEFI → Quirks → AvoidHighAlloc = True`；开 Above4G |
| `Start Image failed - Aborted`（另一情形） | 多余 ACPI 删除补丁 | `ACPI → Delete` 全部取消 |
| 开机进 OC 要密码/有小锁 | 启用了密码保护 | 取消对应两项 |

### 9.4 安装器与系统类

| 现象 | 修法 |
|---|---|
| `An Internet connection is required` | 插网线 |
| `安装器已损坏` / `应用程序副本已损坏` | 换镜像；或改系统时间到镜像发布年份（离线装旧系统可 `date 0901000019`） |
| `准备软件更新时出错` | 部分 Dell 笔记本 BIOS 勾选「Enable Custom Mode」 |
| `未能安装所需的固件更新` | `PlatformInfo → Generic → AdviseFeatures = True`；无效则升级 OC（12.0.1 建议 0.7.4+） |
| `This version of Mac OS X is not supported on this platform!` | 机型与系统不匹配 → 换对应年份机型 + 正确三码。可用机型：iMac13,x+、iMacPro1,1、MacPro6,1+、MacBook8,1+、MacBookAir5,x+、MacBookPro9,x+ |
| `POSTed in safe mode`（华硕） | `Kernel → DisableRtcChecksum = True` |
| 检测不到系统更新 | `SecureBootModel = Default` |
| 发现不了已安装的 macOS 分区 | ACPI 打 `Fix RTC _STA bug`；或 `APFS → MinVersion = -1` |
| 磁盘工具看不到硬盘（SATA 平台） | 苹果从 Ventura 起移除了部分 SATA 控制器驱动 → 加 `CtlnaAHCIPort.kext`；确认 AHCI；确认没走第三方阵列卡 |
| 拷贝 EFI 空间不足 | `cd /Volumes/EFI && rm -rf .Trashes` |
| 挂不上 EFI | 格式化时漏了 ESP；用 DiskGenius 或命令行格为 FAT32 |
| 安装界面是俄语 | `prev-lang:kbd` 设 `7A682D48 616E7732 3532` 或 `zh-Hans:252`；必要时重置 NVRAM |
| `BIError Domain 3` | SMBIOS 改 2018 年及以后机型 |
| 卡 `VM Swap Subsystem is ON` | `Kernel → Quirks → ThirdPartyDrives` 取消勾选 |
| `Failed to parse real field of type 1` | `<real>2147483648</real>` 应为 `<integer>` |
| 主题失效、光标打滑 | 主题包与 OC 版本不匹配，`Resources` 覆盖到 `EFI/OC/` |
| 看不到 U 盘（惠普常见） | `UEFI → Quirks → UnblockFsConnect = True` |
| 双硬盘干扰安装 | 物理拔掉非目标盘 |
| 系统收不到更新 / 更新后卡 Apple Logo | `RestrictEvents.kext` + `revpatch=sbvmm` + `SecureBootModel=Disabled`；更新前先升级 OC/Lilu/VirtualSMC/显卡驱动；更新后开不了机先 `Reset NVRAM` 再选硬盘卷 |

### 9.5 显卡与显示

| 现象 | 修法 |
|---|---|
| 唤醒黑屏 / 要插拔线才亮 | `igfxonln=1`，或 `gfxrst=1` |
| A 卡免驱但进系统黑屏 | `agdpmod=pikera`（RX 5500/5600/5700/6600/6800/6900） |
| 睡眠唤醒花屏 | 增大 `framebuffer-unifiedmem`（2048MB，Data） |
| 首装进灰屏、鼠标可动无内容 | 实际是 Recovery 第二屏 → 重新插拔显示器线，或接第二台显示设备 |
| 笔记本 Type-C 无视频输出 | 确认核显 ID；16 寸机型可试改 13 寸 |
| 设置都对但一直黑屏（AMD） | BIOS 关 Serial Port |
| 输出接口选择 | 首选 DP 1.2+，其次 HDMI（4K 需 2.0+）；避免 VGA 与转接头 |

### 9.6 USB 与输入设备

| 现象 | 修法 |
|---|---|
| 跑完代码出现妙控板/鼠标画面 | USB 未定制 / 缺键鼠驱动 / Big Sur 11.3+ 使 `XhciPortLimit` 失效 → Windows 下重新定制；笔记本加 `VoodooPS2Controller` |
| 定制后卡 APFS | 某接口（ASMedia ASM1142）→ 定制时选「I 忽略」 |
| 定制完 USB3 仍不正常 | 400 系加 `XHCI-unsupported.kext` |
| 跑码禁止符号后乱码 | BIOS 开 XHCI Handoff / Legacy USB，SATA = AHCI；U 盘插纯 2.0 口 |
| I2C 触控板不工作 | 打 `SSDT-SSCN`；或 `SSDT-GPI0` + `SSDT-XOSI` |
| 键鼠失效 | PS/2 加 `VoodooPS2Controller`；USB 查端口映射 |

### 9.7 网络、蓝牙与声卡

| 现象 | 修法 |
|---|---|
| 进系统几分钟死机重启（I225-V） | 核对网卡路径与驱动；12.3 起参数由 `dk.e1000=0` 改为 `e1000=0` |
| `ifnet_attach ... kernelmanagerd stall[0] (240s) 'PXSX'` | Big Sur 删了 AirPortBrcm4360 → 用 `AirportBrcmFixup` 时不加载 `AirPortBrcm4360_Injector`；免驱卡不需要 `AirportBrcmFixup` |
| Monterey 12+ 无线/蓝牙不通 | 用 `BlueToolFixup`；`BrcmBluetoothInjector` 在 12.0 不能启用；Intel 升级 `IntelBluetoothFirmware` 且不用 `IntelBluetoothInjector` |
| Sonoma+ 博通 Wi-Fi 失效 | 改用 `SimpleBCM`，禁用独立的三件套条目，**删除 `IOSkywalkFamily` 的 Block 规则**，`MinKernel 23.0.0` / `MaxKernel 25.99.99`；DW1560/DW1830 另加 `AirportBrcmFixup` 组合 |
| Sequoia 15.2+/Tahoe Intel 网卡失效 | 换 `laobamac/itlwm` 分支（Sequoia 限 24.2.0-24.99.99，Tahoe 限 25.x）；用 `Min/MaxKernel` 隔开；Wi-Fi 6 需 `itlwm_he=1`；不支持 WPA3-only/PMF/AirDrop/MLO |
| Intel 千兆显示已连接但上不了网 | Tahoe 对 VT-d 要求变严 → BIOS 开 VT-d（与装机时相反），或 `DisableIoMapper=true` + `DisableIoMapperMapping`；老平台修补 DMAR；都不行换 PCIe/USB 网卡 |
| RTL8125 驱动导致 panic 或网卡消失 | Tahoe 自带 `AppleEthernetRL` 抢设备 → 第三方驱动与系统驱动**只能留一个** |
| Tahoe 声卡装了 kext 但无输出设备 | macOS 26 删了 AppleHDA → 装 `SimpleHDA`（`Lilu → AppleALC → SimpleHDA`），必须开 `DisableLinkeditJettison`，保留原 `alcid`；先卸载其他音频恢复方案；仍不行退回 OCLP 音频根补丁 |
| 声卡试遍 ID 都不行 | IRQ 冲突 → `SSDT-HPET`；或 `HDAS→HDEF` 重命名 |

### 9.8 睡眠与电源

| 现象 | 修法 |
|---|---|
| 笔记本睡眠唤醒黑屏 | 可能未屏蔽独显 → `SSDT-dGPU-Off`（推荐）或 `-wegnoegpu` |
| 睡眠秒醒 | 90% 是 USB → 先做定制；再看唤醒源（§10.5）；`SSDT-GPRW/UPRW` |
| 唤醒后花屏 | 增大显存 |
| CPU 一直满频 | `SSDT-PLUG` 未生效；`ioreg -l \| grep plugin-type` 应为 1 |
| 12~14 代只用小核 / 分数偏低 | 加 `CpuTopologyRebuild.kext` + `ProvideCurrentCpuInfo`；SMBIOS 选接近代际的机型（10 代 `iMac20,x`）；Geekbench 与白果差 20% 以上才算异常 |
| ThinkPad 睡眠异常 | BIOS 休眠策略改 Linux，启用 S3 |

### 9.9 新驱动专属问题

**NullMoth NVIDIA**

| 现象 | 修法 |
|---|---|
| 卡 `PCI configuration end` 很久 | **正常**，首次最多停 1 分钟；超 3 分钟检查 `boot-args` 完整性、没有 `nv_disable=1`/`-wegnoegpu`、`IONDRVSupport` 已 Exclude、Above 4G 已开 |
| 桌面闪烁/撕裂，或黑屏只有鼠标 | 闪烁加 `-nvrmnoflip`；黑屏确认 `ResizeAppleGpuBars=0`、`ResizeGpuBars=-1`；同装 WEG 加 `gfxrst=4`；确认 kext 没同时注入 `EFI/OC/Kexts`；用 `system_profiler` 确认 Metal |
| 睡眠唤醒后显卡消失/卡死 | 加 `-nvrmnopm`，或直接关闭睡眠；**不要**硬改 `hibernatemode`；看仓库 `docs/SLEEP-WAKE.md` |
| 未识别到显卡 | `kmutil showloaded --list-only \| grep nullmoth` 为空 = 未从 AuxKC 加载；重跑 `install.sh` 并重启（注销不生效） |
| 系统扩展被阻止 | 「隐私与安全性」允许后**再重启一次** |

**WhateverXe**

| 现象 | 修法 |
|---|---|
| 仍黑屏 / 显存 7MB | 按序排查：① DVMT 96MB（锁 60MB 则加 `-igfxdvmt` + stolenmem）② `-allow3d -disablegfxfirmware` ③ SIP `03080000` ④ AMFIPass 必须是 **1.4.1 Mod** ⑤ `WhateverGreen` 必须禁用 ⑥ `WhateverXe Graphics` pkg 必须真装上（只在 EFI 放 kext 不会加速） |
| 内屏亮度调不了 | 加 `SSDT-PNLF` |
| DP 重连黑屏/卡死 | 已知问题，换接口或重插；TGL 的 USB-C 重连也不可靠 |
| App Store 播视频冻结 GPU | 已知问题（Sequoia），暂无解 |
| 睡眠唤醒 | 官方未验证，属已知限制 |
| 还要用 OCLP 其他根补丁 | 必须换成签名链匹配的定制版 OCLP |

> Meteor Lake（Core Ultra 1 代）的 Xe-LPG 与 Xe2 架构，作者明确不支持，别浪费时间。

### 9.10 通用排查顺序

1. **BIOS 五项重查**：Secure Boot、CSM、AHCI、Above 4G、CFG Lock。
2. **最小化**：config 只留 `Lilu` + `VirtualSMC` + 显卡驱动，SSDT 只留必需。
3. **版本一致**：OC 本体、.efi 驱动、kext 三者配套；config 是该版本的 Sample 结构。
4. **重置**：OC 菜单按空格 → `Reset NVRAM`。
5. **换变量**：U 盘插 2.0 口；显示器换接口；拔掉多余外设。
6. **看日志**：`Target = 67`，把 `opencore-*.log` 拿到再分析。
7. **回退**：撤回最近一次改动，确认能开机后再单个加回。

---

## §10 验收、优化、升级与虚拟机

### 10.1 验收四项

**性能与功耗**

| 工具 | 用途 | 说明 |
|---|---|---|
| `powermetrics`（系统自带） | CPU/GPU 频率、功耗、温度 | 最可靠 |
| Stats | 菜单栏监控 | 免费开源，替代 iStat |
| HWMonitorSMC2 | 传感器读数 | 配合 VirtualSMC 传感器插件 |
| Intel Power Gadget | 老牌工具 | **已停止维护**，仅作参考 |

```bash
# CPU / GPU 功耗与频率（每 2 秒一次，共 3 次）
sudo powermetrics --samplers cpu_power,gpu_power -i 2000 -n 3

# 只看频率与负载
sudo powermetrics --samplers cpu_power -i 1000 -n 1 | grep -E "freq|PkgWatt"
```

判读：**正常**是空闲 0.8~1.0GHz、功耗个位数瓦、高负载能到睿频上限；**异常**是频率钉在基频或最高频（电源管理没生效，查 `SSDT-PLUG`、CFG Lock、`AppleXcpmCfgLock`），或待机 60℃+（查风扇曲线或散热）。

**硬件加速**：Hackintool → System 页，**VDA Decoder** 应为 `Fully Supported`；**Metal** 应显示显卡名而不是 `Not Supported`。

```bash
system_profiler SPDisplaysDataType | grep -E "Chipset|Metal|VRAM"
ioreg -l | grep -i "IOAccelerator" | head -5
```

**视频编解码**：VideoProc Converter（免费版够用）→ `Setting → Options`，H.264 与 HEVC 都应显示绿色 `Available`。只支持 H.264 说明核显没加速或机型不匹配（可换 `MacPro7,1` 试）。

**跑分**：Geekbench 6 与同型号白果对比，差距 **20% 以上**才算异常；Cinebench R23 看持续性能；Blackmagic Disk Speed Test 中 NVMe 应在 1500MB/s 以上（PCIe 3.0 ×4）。分数偏低常见原因：电源管理未生效、内存没开 XMP、温度墙、WEG 未加载。

### 10.2 HiDPI

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/xzhih/one-key-hidpi/master/hidpi.sh)"
```

按提示选显示器与目标分辨率，重启生效。恢复：重跑脚本选「关闭 HiDPI」，或恢复模式删 `/Library/Displays` 下的覆盖文件。**4K 屏一般不需要**，系统本身就在 2x 渲染。

### 10.3 启动速度

| 做法 | 效果 |
|---|---|
| 稳定后删掉 `-v` | 不显示跑码，体感快很多 |
| `Timeout` 设 3~5 秒 | 不用每次等选择器 |
| `HideAuxiliary` 隐藏 Recovery/NVRAM 项 | 界面干净，误选概率低 |
| 精简 kext（删不用的网卡/声卡/输入驱动） | 减少加载时间与冲突面 |
| 关闭不必要的登录项 | 系统设置 → 通用 → 登录项 |

> 别为了好看牺牲可恢复性：Recovery 和 Reset NVRAM 建议保留（隐藏即可，按空格能调出）。

### 10.4 系统更新与 OTA

顺序反了容易开不了机：

1. 备份当前可启动的 EFI 到 U 盘。
2. **先更新引导与驱动**：OpenCore、Lilu、VirtualSMC、显卡驱动、网卡驱动、`RestrictEvents`。
3. 再点系统更新。
4. 更新完收不到 OTA / 报错，检查：

```text
Kernel → Add: RestrictEvents.kext
boot-args: revpatch=sbvmm
Misc → Security → SecureBootModel: Disabled
```

`revpatch` 可选值（逗号分隔）：`memtab`、`pci`、`cpuname`、`diskread`、`asset`、`sbvmm`、`f16c`、`none`、`auto`。黑果常用 `sbvmm`，AMD CPU 常再加 `cpuname`。

5. 大版本升级（如 15 → 26）前，先确认显卡/网卡/声卡在新系统的方案是否就绪。
6. **升级后第一件事**：检查 OCLP-Mod 根补丁是否被清除（系统更新会清掉，必须重打）。

**备份与迁移**

| 场景 | 做法 |
|---|---|
| EFI 备份 | 每次改配置前把整个 `EFI` 复制到 U 盘/网盘，命名带日期 |
| 系统备份 | Time Machine 可用，但**恢复到新盘后需重新放 EFI** |
| 迁移到新硬盘 | 用「迁移助理」或 Time Machine；新盘要先建 ESP 并放 EFI |
| 换机型 / 换 SMBIOS | 改完先 `Reset NVRAM`，登录 iCloud 前确认三码 |
| 想彻底重来 | 保留 EFI，重装系统即可；黑果 90% 的问题在 EFI 而不在系统 |

> 最有用的一条：**U 盘里永远留一份「已知能启动」的 EFI**。

### 10.5 实战经验八条

**经验-01 升级系统前的六件事**

1. **备份能启动的 EFI**：整个 `EFI` 文件夹复制到 U 盘，命名带日期和「可用」。
2. **记录当前状态**：OC 版本、各 kext 版本、macOS 版本号。
3. **先升引导、再升系统**：反了大概率变砖。
4. **关掉 FileVault**：开了之后 EFI 出问题基本没法救。
5. **核对机型**：Tahoe 只对应四款 Intel Mac（`iMac20,1`/`20,2`、`MacPro7,1`、`MacBookPro16,x`）。
6. **准备救援盘**：一个 U 盘装 Windows PE 或 Linux Live，用来紧急改 EFI 分区里的文件。

**经验-02 macOS Tahoe (26) 专项避坑**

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

**经验-03 iServices（iMessage / FaceTime / App Store）**

按顺序检查，能解决 90% 的「无法登录 / 无法激活」：

1. **三码是新的**：GenSMBIOS 生成，`SystemSerialNumber`、`MLB`、`SystemUUID` 一套对应。
2. **机型与硬件匹配**：8~10 代核显 `iMac20,x`，带独显 `MacPro7,1`，笔记本 `MacBookPro16,x`。
3. **`ROM` 填有线网卡 MAC**（去掉冒号）——这是苹果校验的一环。
4. **`en0` 必须是有线网卡**：`networksetup -listallhardwareports` 确认，无线不能抢 `en0`。
5. **时间与时区正确**：差 8 小时会让证书校验直接失败。
6. **别反复换机型登录**：短时间多次换机型登同一账号容易被风控。
7. 已经登不上：退出 iCloud → 重置 NVRAM → 换一套三码 → 重启再登。

**经验-04 睡眠唤醒排查标准流程**

```bash
log show --predicate 'eventMessage contains "Wake reason"' --last 24h
```

| 唤醒源 | 含义 | 处理 |
|---|---|---|
| `XHC` / `XHC1` | USB 设备唤醒 | 做 USB 定制，关掉「允许 USB 设备唤醒」 |
| `RTC` / `RTC S3` | 定时唤醒 | `GPRW`/`UPRW` 补丁，或把 `_PRW` 返回值改 0 |
| `GLAN` / `EC` | 网络唤醒 / 嵌入式控制器 | BIOS 关 Wake on LAN |
| `PWRB` | 电源键 | 正常现象 |
| `Bluetooth` | 蓝牙设备 | 断开蓝牙外设再睡一次 |

再关掉「电源小憩」「唤醒以供网络访问」；台式机用 S3；睡醒黑屏但系统还在跑 → `igfxonln=1`。

**经验-05 网络排查顺序**

1. `networksetup -listallhardwareports` 看接口顺序，`en0` 必须是主网卡。
2. 换过网卡驱动后，**删掉旧的网络服务再重新添加**——「显示已连接但拿不到 IP」多是旧服务残留。
3. 清缓存：`sudo dscacheutil -flushcache`、`sudo ifconfig en0 down && sudo ifconfig en0 up`。
4. 有线和无线同时在用，调整服务顺序让有线优先，iServices 才稳。
5. 驱动装对了仍没信号：确认 `MinKernel/MaxKernel` 没把 kext 排除在当前系统之外。

**经验-06 双系统与救援**

- **两块盘分开装**：装 macOS 时直接拔掉 Windows 盘的数据线。
- 保留**救援 U 盘**：里面放一份已知能启动的完整 EFI。
- **Reset NVRAM 是万能第一步**，尤其换机型、换驱动、系统升级之后。
- Windows 更新有时会改启动顺序甚至覆盖 EFI 引导项，事后进 BIOS 手动调回。
- FileVault 在黑果上收益低、风险高，默认不开。

**经验-07 硬件选购**

| 类别 | 建议 | 原因 |
|---|---|---|
| 固态 | 西数 SN570/SN850、三星 SATA | TRIM 正常、无兼容黑名单 |
| 固态（避开） | 三星 PM981/PM9A1、海力士 PC601/711、镁光 2200、Intel 傲腾 | 装不上或装完不稳定 |
| 显卡 | 免驱 A 卡（RX 580 / 6600 / 6800） | 一次性解决 |
| 网卡 | BCM94360NG 或 Intel AX210 | 前者免驱，后者驱动成熟 |
| 主板 | 有 CFG Lock 开关、BIOS 质量好 | 少一半排错工作 |
| 有线网卡 | 避开 2.5G/5G 与系统驱动冲突的型号 | 否则要禁用系统驱动 |

**经验-08 排错方法论（最值钱的一条）**

1. **一次只改一项**，改完立刻重启验证。
2. **用 Git 管理 EFI 文件夹**，每次改动前提交，出问题直接回滚。
3. **最小化测试**：新建干净 config，只留 Lilu、VirtualSMC、显卡驱动和最必要 SSDT。能复现 = 基础配置问题；不能 = 后加的东有问题。
4. **先看日志再搜索**：`-v` 的卡点、`log show` 的报错、`opencore-*.log`，比凭现象猜快得多。
5. **内部 EFI 与 U 盘 EFI 必须一致**：最常见的「U 盘能启动、硬盘不能」。
6. **别抄整份 EFI**：抄结构、抄思路可以，三码、USB、声卡 ID 必须自己重做。
7. **接受「够用就好」**：显卡加速、网络、声音、睡眠四项正常，就已经比 90% 的折腾者强。

### 10.6 主题与启动项

启用 OpenCanopy 图形界面：

1. 确认 `EFI/OC/Drivers` 有 `OpenCanopy.efi`，并在 `UEFI → Drivers` 加载。
2. 下载 OcBinaryData，把 `Resources` 复制到 `EFI/OC/`（覆盖空目录）。
3. 配置：

```text
Misc → Boot
  PickerMode       = External
  PickerAttributes = 17     （145 可启用鼠标）
  PickerVariant    = Acidanthera\GoldenGate
  ShowPicker       = True
  HideAuxiliary    = True
  HideSelf         = True
  Timeout          = 10~30
```

**主题与 OC 版本强绑定**：0.6.8 / 0.7.0 / 0.8.x 各用对应主题包，错配会「主题失效 + 光标打滑」。

自定义 Windows 启动图标：准备 `.icns` 图标（如 `Windows11.icns`）→ 在 Windows 的 `EFI/Microsoft/Boot/` 下新建文本文件，内容 `Windows11:Windows`（格式 `图标文件名:原有类型`）→ 把该文件**重命名为 `.contentFlavour`**（没有 `.txt` 后缀）→ 图标也放同级目录，重启后自动读取。

隐藏 / 固定启动项：临时按 `Space` 切换辅助条目（需 `HideAuxiliary = True`）；永久调整 `ScanPolicy` 或用 `Entries` 的忽略规则；固定默认项用 `AllowSetDefault = True` + 选中后 `Ctrl + Enter`。

### 10.7 虚拟机

三条路：VMware（Windows 宿主机最省事）、PVE、ESXi。**没有硬件直通就只有软件渲染**，性能注定有限。

**VMware 所需文件**：`Install_macOS_*.iso`（约 16GB）、VMware Pro 17（17.5.2 起个人免费）、`unlocker427.zip`（让 VMware 支持引导 macOS）、`darwin12.0.5.iso`（VMware Tools）。

步骤：

1. 管理员身份装 VMware，路径避开中文。
2. 解压 unlocker → `windows` 文件夹 → 管理员运行 `unlock.exe` → 出现 `Patching Complete!` 即成功。
3. 任务管理器 → 服务，重启 `VM` 开头的服务。
4. 新建虚拟机：**典型** → **稍后安装操作系统** → `Apple macOS` / `macOS 15`。**没有 Apple macOS 选项 = unlocker 没生效。**
5. 磁盘 80G 改 100G 以上，勾选「将虚拟磁盘存储为单个文件」。
6. 自定义硬件：内存 8G 建议；CD/DVD 选安装 ISO。
7. 开机安装，流程与实机一致（抹盘 → 安装 → 多阶段重启）。
8. 装完关机，把 CD/DVD 换成 `darwin12.0.5.iso`，开机装 VMware Tools。提示「系统扩展已被阻止」→ 去隐私与安全性允许并输密码。
9. 装完显存从 3MB 提到 128MB。仍卡就关掉系统动画特效。
10. 最后取消 CD/DVD 的「启动时连接」。

**限制**：无 GPU 直通 → 无 Metal 硬件加速；显存 128MB 是上限；动态壁纸基本别想。

**PVE / ESXi**：适合有服务器、需长期跑多台 macOS 的场景，核心是**显卡直通 + OpenCore 引导**。CPU 需开启 VT-x/VT-d（与实机安装要求相反）；需隐藏虚拟化特征（`hypervisor=0` 类参数）；直通显卡需正确的 ACS 与 IOMMU 分组；ESXi 8.0 需关闭 UEFI 安全启动。

---

## §11 硬性红线

### 11.1 这些组合默认判死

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

### 11.2 这些做法必须纠正

- 直接沿用别人 EFI 的三码 → 用 GenSMBIOS 重新生成，公开序列号可能已被上千人使用，登录 iCloud 有封号风险。
- 同时启用 `WhateverGreen` 与 `WhateverXe`/`NootRX`/`NootedRed` → 四选一，否则卡代码或黑屏。
- `HfsPlus.efi` 与 `OpenHfsPlus.efi` 同时启用 → 互相顶掉，表现为看不到安装盘。
- 定制好 USB 后还开 `XhciPortLimit` → 必须关闭。
- 混用 Clover 与 OpenCore 的 config / .efi → `No schema`、`Error loading kernel cache`。
- 拿 Sample.plist 直接用 → 占位值必然卡代码，必须先改机型、三码、kext 列表。
- 把第三方驱动的 kext 塞进 `EFI/OC/Kexts` 重复注入 → NullMoth / WhateverXe Graphics 走 `/Library` + AuxKC，EFI 里再注入会冲突。

### 11.3 第三方驱动：先说代价，再给步骤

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

### 11.4 输出风格

- **结论先行**：第一段直接回答「能不能装 / 是哪里的问题」。
- **表格化**：硬件判定、BIOS 项、kext 清单、排错方案全部用表，不写散文。
- **给可复制的值**：写成 `Kernel → Quirks → AppleXcpmCfgLock = True` 或直接给 XML/命令。
- **区分必须与可选**：先让机器能开机，再谈优化。
- **术语保留原文**：`ig-platform-id`、`layout-id`、`csr-active-config`、`MinKernel` 不翻译。

### 11.5 边界

- 内容整理自公开教程，原文遵循 **CC BY-NC-SA 4.0**：不得用于商业用途，转载/演绎需保留署名与原链（见 §12）。
- 第三方驱动另有独立许可（NullMoth 为 PolyForm Noncommercial），使用前需自行确认合规。
- 不提供镜像破解、激活绕过、或他人设备序列号的生成用于欺诈；三码只用于本机登录自己的 Apple ID。
- 需提示用户：非苹果硬件安装 macOS 与 Apple 软件许可条款存在冲突，仅供学习与测试环境；涉及公司资产时先确认内部合规。
- 关闭 SIP / Secure Boot / AMFI 时必须说明代价，不建议在存有敏感数据的机器上长期保持。

---

## §12 出处、许可与资源

### 12.1 内容出处

| 项 | 内容 |
|---|---|
| 标题 | 黑果教程和资源下载和常见问题(FAQ) |
| 主线地址 | https://record.pika.net.cn/blog/hackintosh-tutorials |
| 原始发布 | https://coding.pika.net.cn/index.php/archives/531/ |
| 作者 | 皮卡丘（PIKACHUIM）、鹰击长空 |
| 引用源 | 黑果屋 imacos.top、黑果星球 heipg.cn、果里果气黑果、国光的黑果教程 apple.sqlsec.com、OpenCore Install Guide dortania.github.io |
| 内容许可 | **CC BY-NC-SA 4.0** |

**使用限制**：不得用于商业行为；共享、演绎、转载时必须保留署名与原链接。本技能是该文章的演绎作品，同受此协议约束。团队内部技术共享符合「非商业」范畴，**不得对外售卖或用于商业交付**。

### 12.2 章节索引

| 章节 | 主题 | 本文件对应小节 |
|---|---|---|
| 0x1 | 硬件兼容与版本选择 | §2 |
| 0x2 | 镜像与工具下载 | §3.2、§12.3、§12.4 |
| 0x3 | 安装准备（BIOS/写盘/EFI） | §3.1~§3.6 |
| 0x4 | 实机部署安装 | §3.7、§3.8 |
| 0x5 | OCLP-Mod 补丁 | §6.7 |
| 0x6 | 驱动显卡 | §5 |
| 0x7 | 驱动网卡蓝牙 | §6.1~§6.4 |
| 0x8 | 驱动声卡 | §6.5、§6.6 |
| 0x9 | 定制 SSDT | §7.2~§7.7 |
| 0xA | 定制 USB | §7.1 |
| 0xB | 虚拟机（VMware/PVE/ESXi） | §10.7 |
| 0xC | 实用优化 | §10.1~§10.4 |
| 0xD | 主题与启动项 | §10.6 |
| 0xE | OC 配置详情单 | §4 |
| 0xF | 常见问题与实战经验 | §9、§10.5 |
| 0xG | laobamac 驱动合集 | §6.7 |
| 0xH | 笔记本专项 | §8 |

线上地址规律：`https://record.pika.net.cn/blog/hackintosh-tutorial<章节号>`（如 `tutoriala`、`tutorial6`）。

### 12.3 核心工具

| 工具 | 用途 | 地址 |
|---|---|---|
| OpenCorePkg | 引导本体（含 DEBUG 版，SysReport 要用） | https://github.com/acidanthera/OpenCorePkg/releases |
| OCAuxiliaryTools (OCAT) | 图形化编辑配置、升级 OC 与 kext | https://github.com/ic005k/OCAuxiliaryTools |
| ProperTree | 轻量 plist 编辑器，`OC Snapshot` 很好用 | https://github.com/corpnewt/ProperTree |
| GenSMBIOS | 生成三码 | https://github.com/corpnewt/GenSMBIOS |
| SSDTTime | 自动生成常用 SSDT（需 Python 3） | https://github.com/corpnewt/SSDTTime |
| MaciASL | ACPI 编辑与编译 | https://github.com/acidanthera/MaciASL/releases |
| Hackintool | 查 PCI 路径、核显补丁、USB 验证 | https://github.com/benbaker76/Hackintool |
| balenaEtcher | 烧录镜像 | https://www.balena.io/etcher/ |
| USBToolBox | USB 端口定制（Windows 下做） | https://github.com/USBToolBox/tool/releases |
| OcBinaryData | OpenCanopy 主题资源 | https://github.com/acidanthera/OcBinaryData |
| one-key-hidpi | 一键开 HiDPI | https://github.com/xzhih/one-key-hidpi |
| Stats | 菜单栏性能监控 | https://github.com/exelban/stats |

### 12.4 kext 与驱动来源

| 组件 | 说明 | 地址 |
|---|---|---|
| Lilu | 一切插件的底座 | https://github.com/acidanthera/Lilu |
| VirtualSMC | 模拟 SMC（含 SMCBatteryManager 等插件） | https://github.com/acidanthera/VirtualSMC |
| WhateverGreen | 显卡修补（含 Intel 核显 ID 速查） | https://github.com/acidanthera/WhateverGreen |
| AppleALC | 声卡（含 layout-id 支持列表） | https://github.com/acidanthera/AppleALC |
| NVMeFix | NVMe 电源管理 | https://github.com/acidanthera/NVMeFix |
| BrcmPatchRAM | 博通蓝牙/无线补丁（含 BlueToolFixup） | https://github.com/acidanthera/BrcmPatchRAM |
| NootRX | RX 6700/6750 系列（Navi22）、6650 XT（Navi23）、6950 XT（Navi21） | https://github.com/ChefKissInc/NootRX |
| itlwm / HeliPort | Intel 无线 | https://github.com/OpenIntelWireless/itlwm |
| OC-little | SSDT 补丁合集与模板 | https://github.com/daliansky/OC-little |
| **NullMoth NVIDIA Driver** | **GTX 16 / RTX 20~50 的 Metal 驱动** | https://github.com/nullmoth/nvidia-macos-driver |
| **1401** | NullMoth 的安装/卸载 App | https://github.com/nullmoth/1401 |
| **WhateverXe** | **Intel Xe-LP 核显的 Lilu 插件** | https://github.com/b00t0x/WhateverXe |
| **WhateverXe Graphics** | WhateverXe 的图形组件与 pkg | https://github.com/b00t0x/WhateverXe-Graphics |
| OCLP-Mod | 根补丁工具（Tahoe 只认它） | https://github.com/laobamac/OCLP-Mod |
| SimpleBCM | 博通 Wi-Fi，免根补丁 | https://github.com/laobamac/SimpleBCM |
| SimpleHDA | Tahoe 板载声卡恢复 | https://github.com/laobamac/SimpleHDA |
| itlwm（分支） | Intel 网卡 15.2+/Tahoe | https://github.com/laobamac/itlwm |
| SimpleMtkWlan | 联发科 MT7921/7922（实验） | https://github.com/laobamac/SimpleMtkWlan |

### 12.5 延伸阅读

| 资料 | 链接 |
|---|---|
| OpenCore Install Guide（最权威） | https://dortania.github.io/OpenCore-Install-Guide/ |
| OpenCore Legacy Patcher 文档 | https://dortania.github.io/OpenCore-Legacy-Patcher/ |
| Getting Started With ACPI | https://dortania.github.io/Getting-Started-With-ACPI/ |
| 国光的黑果教程 | https://apple.sqlsec.com/ |
| daliansky 长期维护机型 EFI | https://github.com/daliansky/Hackintosh |
| 黑果星球 | https://heipg.cn/ |
| imacos.top | https://imacos.top/ |

### 12.6 第三方驱动的独立许可

与内容许可（CC BY-NC-SA）无关，各有自己的条款：

| 项目 | 许可 | 限制 |
|---|---|---|
| NullMoth NVIDIA Driver | PolyForm Noncommercial 1.0.0 | **禁止任何商业用途**；个人/研究/教育/非营利可用 |
| └ translator 子目录 | LGPL-3.0-or-later | 沿用 metal2vulkan |
| └ nvk 子目录 | MIT（Mesa 修改） | — |
| └ GSP 固件 | NVIDIA 可再分发固件许可 | 不得单独再分发 |
| WhateverXe | BSD-3-Clause | 允许商用，需保留版权与免责声明 |
| laobamac 系列（Simple*） | 见各仓库 | 多为开源，商用前自查 |

**实践建议**：在公司机器上装 NullMoth 驱动前先确认内部合规——这属于「商用环境使用非商用许可软件」，不是纯技术问题。

### 12.7 合规提示

在非苹果硬件上安装 macOS 与 Apple 的软件许可条款存在冲突。本技能面向**学习、测试与实验环境**，不建议用于生产或个人主力工作机；涉及公司资产时请先确认内部合规要求。
