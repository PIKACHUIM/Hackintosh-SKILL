# 显卡驱动

## 0. 先归类，再动手

分类错了后面全部白做。

| 类别 | 典型型号 | 需要的驱动 | 章节 |
|---|---|---|---|
| Intel 核显 1~10 代 | HD 4600 / UHD 630 / Iris Plus | `WhateverGreen` + `ig-platform-id` | 本文件 §1 |
| Intel Xe-LP 核显 | Iris Xe / UHD 730/750/770 | `WhateverXe` + Graphics pkg | §4 |
| AMD 核显 / 独显 | Vega APU / RX 460~6900 | `NootedRed` / `WhateverGreen` / `NootRX` | §2 |
| NVIDIA | Kepler / Maxwell / Pascal / Turing+ | OCLP-Mod 或 NullMoth | §3 |

**通用铁律**：`Lilu.kext` 永远在所有依赖它的 kext 之前；`WhateverGreen`、`NootedRed`、`NootRX`、`WhateverXe` **四者互斥**，同一份 config 只能启用一个，否则直接卡代码或黑屏。

## 1. Intel 1~10 代核显（原生驱动）

### 1.1 抄作业（找现成 EFI）

新手最快，但**绝不能直接拿来用**。

**找法**：GitHub 搜 `笔记本/主板型号 + Hackintosh`，或追 `hackintosh` topic；优先选最近 6 个月内更新的仓库。国内论坛：黑果小兵、远景 pcbeta；国外：InsanelyMac、tonymacx86（工具闭源，只参考结构）。

**抄前核对「三对」**：

| 核对项 | 标准 |
|---|---|
| CPU 架构与代数 | 必须完全一致。i5-8250U (Kaby Lake R) 不能套 i7-10510U (Comet Lake) |
| 独显/核显组合 | 笔记本确认对方是否屏蔽独显；台式机确认显卡类型一致 |
| 网卡与声卡 | 对方博通你 Intel → 换 `AirportItlwm`；声卡型号不同 → 改 `alcid` |

**抄完必做四项清洗**：

1. **重生成三码**：GenSMBIOS 或 OCAT 的 Generate，改写 `SystemSerialNumber`、`SystemUUID`、`MLB`。公开 EFI 的序列号可能已被上千人使用，登录 iCloud 极易封号。
2. **精简 kext**：删掉用不到的（对方的 `USBInjectAll`、`BrcmPatchRAM` 等）。
3. **检查 `boot-args`**：移除对方显示器专用参数；`-v` 安装期保留，稳定后去掉。
4. **重做 USB 定制**：别人的 `USBMap.kext` 几乎必然不适用。

**工具**：OCAT（配置 + 升级）、Hackintool（查 PCI 路径 / 显存 / USB）、ProperTree（轻量 plist 编辑，救急）。

### 1.2 手动注入核显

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

```
0x3E9B0007 → 3E9B0007 → 3E 9B 00 07 → 07 00 9B 3E → 0700 9B3E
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
<key>hda-gfx</key>                 <string>onboard-1</string>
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

## 2. AMD

### 2.1 独显三条路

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

### 2.2 APU 核显

用 `NootedRed.kext`，支持 Ryzen 1xxx~5xxx 的 Vega 核显与 7x30 系列。

强制要求：**移除 `WhateverGreen`**、BIOS 显存 ≥512MB（推荐 1GB+）、不支持同时启用 A 卡独显、笔记本需 `SSDT-PNLF`、部分平台用 `iMac20,1`。

## 3. NVIDIA

三条路线，**不要混用**。

| 架构 | 典型型号 | 原生 | 方案 | 成熟度 |
|---|---|---|---|---|
| Tesla/Fermi | 8800GT、GTX 480 | 10.13 | 无实际方案 | 放弃 |
| Kepler | GTX 650~780、GT 710~740 | 12 Monterey | 原生 + OCLP-Mod | 较成熟，**无 HEVC 硬解** |
| Maxwell/Pascal | GTX 750~1080、Quadro M/P | 10.13.6 WebDriver | OCLP-Mod | **无 Metal**，仅亮机卡 |
| Turing~Blackwell | GTX 16xx、RTX 20/30/40/50 | 无 | **NullMoth** | 新方案，见 §3.4 |
| 笔记本 Optimus | MX250 等 | 无 | 无实用方案 | 屏蔽独显 |

### 3.1 Kepler：原生 + OCLP-Mod

GTX 680/770/780、GT 710/730/740 原生到 12 Monterey；13+ 需 OCLP-Mod 的 `Graphics: Nvidia Kepler` 根补丁。

已知缺陷：无 HEVC 硬解；部分 OEM（GT 640/645）花屏；SLI 只认一张。

### 3.2 Maxwell / Pascal：只建议当亮机卡

原生只到 10.13.6 的 Web Driver；OCLP-Mod 能点亮但**无 Metal 加速**，透明效果、视频、部分 App 明显卡顿。适合「先装起来，回头换 A 卡」的过渡。

### 3.3 三条路线的边界

- Kepler 走原生或 OCLP，**不要装 NullMoth**（它管 Turing 之后）。
- Maxwell/Pascal 走 OCLP，**不要装 WebDriver 到新系统**（最高只到 10.13.6）。
- Turing+ 只能走 NullMoth。

### 3.4 NullMoth NVIDIA 驱动（Turing 及更新）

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

驱动装在 `/Library`，走 **Auxiliary Kernel Collection**。所以 **不要**再把 kext 塞进 `EFI/OC/Kexts`（会重复加载）；OpenCore 只负责改 SIP、改 boot-args、屏蔽 `IONDRVSupport`。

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

### 3.5 NVIDIA 四个常见误区

- 「装了 Web Driver 就能上 Sequoia」——不行，止步 10.13.6。
- 「加 `nv_disable=1` 会更快」——这是**禁用** N 卡，装了新驱动必须删。
- 「新驱动塞进 EFI 更保险」——会与 AuxKC 里的副本冲突。
- 「OCLP 能驱动 RTX 3060」——不能，OCLP 只处理 Kepler/Maxwell/Pascal。

## 4. Intel Xe 核显：WhateverXe

Iris Xe（Tiger Lake）、UHD 730/750/770（Alder/Raptor Lake）长期是空白，现由 WhateverXe 补上。

| 项 | 说明 |
|---|---|
| 架构 | **Xe-LP**：Tiger Lake、Alder Lake、Raptor Lake、Twin Lake、Alder Lake-N |
| 已验证 | TGL-U（48/80EU）、ADL-N（16/24EU）、Twin Lake（32EU）、ADL-H（96EU，含单通道）、ADL-S（UHD 770） |
| 系统 | Big Sur 11.7.11 / Monterey 12.7.6 / Ventura 13.7.8 / Sonoma 14.8.9 / Sequoia 15.8.x / Tahoe 26.7+ |
| **不支持** | **Xe-LPG（Meteor Lake）**、**Xe2 及更新**、Rocket Lake-S 显示控制、Raptor Lake-U 独立显示时钟 |
| 组成 | `WhateverXe.kext`（Lilu 插件）+ `WhateverXe Graphics`（pkg，装 `/Library`） |

**安装步骤**

1. 准备 `Lilu.kext`、`WhateverXe.kext`（**RELEASE** 包，DEBUG 只排错）、配套 **AMFIPass 1.4.1 Mod**（在 WhateverXe-Graphics 仓库 `extras`）。
   - 必须用 Mod 版，不要用上游版，也不要两个都装。
2. 顺序：`Lilu` → `WhateverXe`。
3. `csr-active-config = 03080000`（`0x803`）。
4. `boot-args` 加 `-allow3d -disablegfxfirmware`。
   - 这套**不需要** `amfi=0x80` 和 `ipc_control_port_options=0`。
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

## 5. 驱动方案速查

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
