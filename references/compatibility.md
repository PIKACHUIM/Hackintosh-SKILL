# 硬件兼容性与版本选择

判定顺序：**显卡 → 主板 → 硬盘 → 网卡 → CPU**。显卡决定版本上限，主板决定能否顺利引导，硬盘决定能不能装上，网卡决定无线功能能不能用。

## 1. 整体兼容底线

四条同时满足才值得动手：

- CPU：Intel 或 AMD，**必须支持 AVX2**（macOS 12+ 硬性要求，可补丁绕过但代价大）。
- 显卡：Intel 2~10 代核显 / AMD 免驱卡 / NVIDIA Kepler。11 代以后的 Xe 核显与 Turing 以后的 N 卡需要第三方驱动。
- 主板：Intel Core/Xeon 的 X79~X299，或 AMD Ryzen 之后的主板。
- 硬盘：**不是**三星 PM9x1、海力士 PC711 这类已知不可用盘。

## 2. 主板

优先品牌：微星、技嘉、华硕、华擎。核心判据不是品牌，而是 **BIOS 里有没有 CFG Lock 选项**——它关联 MSR 0xE2 是否可读写，也就是 NVRAM 读写支持。

| 情况 | 处理 |
|---|---|
| BIOS 有 CFG Lock 选项 | 关掉即可，最省事 |
| 没有该选项 | `Kernel → Quirks` 开 `AppleCpuPmCfgLock` + `AppleXcpmCfgLock`，或用工具解锁 |
| BIOS 质量差、选项残缺 | 直接换板，不要硬扛 |

**知名「老大难」平台**：`X79`、`X99`、`X299`、`C422`、`C612`、`C621`。多数**没有或不支持 NVRAM 读写**，即使解锁 CFG Lock 也大概率卡在 CFG 阶段。遇到这些平台先降低预期。

## 3. CPU

### 3.1 指令集门槛

| macOS 版本 | 要求 |
|---|---|
| 10.11 及更早 | SSE3 |
| 10.12+ | SSE4 |
| 10.14+ | SSE4.2 |
| 12+ | AVX2（可补丁绕过，性能与稳定性打折） |

架构：32 位 CPU 只到 10.6.8；64 位可到最新（含 macOS 26）。线程上限：10.10 及更早 24 线程；10.11+ 64 线程（含双路）。

### 3.2 品牌与仿冒

- **AMD**：需内核补丁（Ryzen/Threadripper 17h；Bulldozer/Jaguar 15h/16h），用 AMD_Vanilla 补丁集。
- **Intel 11 代起**：需仿冒 10 代 CPU ID，核显不可用。
- **奔腾/赛扬**：需仿冒 CPU，常需 `AppleXcpmExtraMsrs`。
- **12 代及更新**：大小核需要 `CpuTopologyRebuild.kext` + `ProvideCurrentCpuInfo`（或 `SSDT-PLUG-ALT`）。

### 3.3 Intel 平台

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

### 3.4 AMD 平台

| 架构 | 结论 | 备注 |
|---|---|---|
| Zen/Zen+/Zen2/Zen3（Ryzen 1000~5000、TR 1000~3000） | **原生最佳** | 完美兼容，配免驱 A 卡 |
| Zen4 桌面 Raphael（7000） | 可装 | 需 CPUID 仿冒，核显不可用 |
| Zen4 移动 Dragon Range（7000HX） | 可装 | 需仿冒，无核显 |
| Zen4 APU Phoenix/Hawk Point（7000/8000G） | 可装 | 需仿冒，核显不可用 |
| Zen5 Strix Point/Granite Ridge（9000） | 可装 | 需仿冒，无核显 |
| Bristol Ridge（A6~A12-9000） | 可装 | 无核显驱动，需独显 |

## 4. 显卡

### 4.1 三类定性

| 类型 | 含义 |
|---|---|
| **免驱** | macOS 内置驱动，装完就能用 |
| **可打驱动** | 需额外 kext（WebDriver / NootRX / NootedRed）或根补丁 |
| **第三方新驱动** | 苹果从未支持，社区补上（NullMoth / WhateverXe），实验性 |
| **无解** | 系统级屏蔽且无第三方方案 |

### 4.2 NVIDIA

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

### 4.3 AMD 独显（兼容性最好）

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

### 4.4 Intel 核显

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

### 4.5 AMD 核显（APU）

| 架构 | APU | 状态 |
|---|---|---|
| Raven Ridge / Picasso / Renoir / Dali / Pollock | Ryzen 2xxxG~5xxxG、Athlon 3xxxG | 可驱动，**需 NootedRed** |
| Barcelo-R | Ryzen 7330U/7530U/7730U | 可驱动，唯一支持的 7000 系核显 |
| Rembrandt / Phoenix / Raphael / Dragon Range / Mendocino / Van Gogh | 6xxxH、7xxxHS、7000 桌面、7020、Steam Deck | **无解** |

NootedRed 强制要求：**移除 `WhateverGreen`**、BIOS 显存 ≥1GB、不支持同时启用 A 卡独显、笔记本需 `SSDT-PNLF`、部分用 `iMac20,1`。

## 5. 网卡

### 5.1 选购结论

| 场景 | 推荐 | 理由 |
|---|---|---|
| 追求完美（AirDrop/Handoff/随航） | BCM94360CS/CS2/CD 拆机卡 | 苹果原装，免驱 |
| 黑果主力装机 | BCM94360NG/Z3/Z4 | 免驱，即插即用 |
| 黑果 + Windows 双系统 | BCM94360NG | 兼顾两端 |
| 预算有限 / 已焊死 Intel 卡 | Intel AX200 / AX210 | 驱动成熟，用 itlwm 分支 |
| 联发科 MT7921/7922 | SimpleMtkWlan | **实验阶段，不建议** |
| 追求稳定不想折腾 | 换免驱博通卡 | 联发科的关联/认证链路还在调试 |

### 5.2 Intel 网卡

`AirportItlwm`（推荐，模拟原生 AirPort，**不支持 AirDrop**）或 `itlwm + HeliPort`（模拟以太网卡，兼容性更好）二选一。

**Sequoia 15.2+ 与 Tahoe 26 必须用 laobamac 分支**，上游已跟不上节奏：

| 系统 | kext | Darwin |
|---|---|---|
| Sequoia 15.2+ | `AirportItlwm-Sequoia` | 24.2.0 - 24.99.99 |
| Tahoe 26.x | `AirportItlwm-Tahoe` | 25.x |

Tahoe 分支限制：Wi-Fi 6 默认关闭（需 `itlwm_he=1`）；支持 WPA2-Personal 与 WPA2/WPA3 过渡；**不支持** WPA3-only、强制 PMF、AWDL/AirDrop、MLO。两个系统的 kext 必须用 `MinKernel`/`MaxKernel` 隔开。

覆盖型号：BE200（Wi-Fi 7）、AX210/AX211/AX411（6E）、AX200/AX201/AX101（6）、AC 9560/9461/9462/9260/8265/8260/7265/7260/4165/3168/3165/3160（5）。注意 AX211/AX201 走 CNVio2 接口。

### 5.3 博通网卡

| 分类 | 型号 | 结论 |
|---|---|---|
| 原生免驱 | BCM94360CD/CS/CS2/CSAX、BCM943602CD/CDP/CS | 10.11~13 免驱；**Sonoma+ 需 SimpleBCM 或根补丁** |
| 需驱动 | BCM94352Z（DW1560）、BCM94350ZAE（DW1820A）、BCM943224、BCM94352HMB | `AirportBrcmFixup` + `BrcmPatchRAM` |
| 古董 | BCM94322/943225/94321mc、Atheros AR9280 等 | 不建议 |

> **关键分水岭：macOS Sonoma (14) 起苹果移除 `IO80211FamilyLegacy`**。旧方案是 OCLP-Mod 根补丁（关 SIP/AMFI/Secure Boot，每次更新重打）；新方案是 **SimpleBCM**（纯注入、免根补丁）。两套不能同时用。

## 6. 硬盘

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

## 7. 版本选择决策树

```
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
   ├─ Intel Xe-LP（11~14 代） → WhateverXe（实验性，见 gpu-drivers.md）
   ├─ Intel Meteor Lake / Xe2 → 无解，加免驱独显
   └─ AMD APU Vega → NootedRed，最高随 OCLP 走
```

补充约束：

- 无线是博通旧卡且目标 ≥ Sonoma → 接受 SimpleBCM 注入，或根补丁 + 关 SIP。
- 硬盘在「不可安装」名单里 → 先换盘，其他都不用谈。
- 主板是 X79/X99/X299 → 优先考虑 10.13~10.15，新版本对 NVRAM 要求更高。
- 笔记本 Turing 独显 → 没有实用方案（Optimus 走不了），直接屏蔽。
