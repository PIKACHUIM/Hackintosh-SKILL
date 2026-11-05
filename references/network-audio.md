# 网卡、蓝牙与声卡

## 一、网卡与蓝牙

### 1.1 博通

**Ventura (13) 及以下**

- 免驱卡（BCM94360 / 943602 系）：插上即可。
- 非免驱卡：`AirportBrcmFixup` + `BrcmPatchRAM` 系列。

**Sonoma (14) / Sequoia (15) / Tahoe (26)**

苹果移除了 `IO80211FamilyLegacy`，旧博通卡有两条路，**不能同时用**：

| 方案 | 做法 | 代价 | 建议 |
|---|---|---|---|
| **SimpleBCM** | OpenCore 注入，复用系统原生 `IOSkywalkFamily` | 不改系统卷 | **首选**，见 §1.3 |
| OCLP-Mod 根补丁 | 打根补丁把旧驱动塞回系统卷 | 关 SIP/AMFI/Secure Boot，每次更新重打 | 兼容老方案 |

根补丁方案细节（供理解对比）：

1. kext：`IOSkywalkFamily`、`IO80211FamilyLegacy`、`AirPortBrcmNIC`（在上者 PlugIns 内）、`AMFIPass`（替代 `amfi=0x80`）。
2. `Kernel → Block` 屏蔽 `com.apple.iokit.IOSkywalkFamily`，`MinKernel 23.0.0`，`Strategy Exclude`。
3. `csr-active-config = 03080000`，`SecureBootModel = Disabled`。
4. `boot-args` 加 `ipc_control_port_options=0`（修 Electron 崩溃）。
5. 进系统后 OCLP → Post-Install Root Patch → Start Root Patching → 重启。

> Big Sur 特例：用 `AirportBrcmFixup` 时**不能**加载 `AirPortBrcm4360_Injector.kext`（或限制 `MaxKernel 19.9.9`）。免驱卡（如奋威 T919）根本不需要 `AirportBrcmFixup`。

### 1.2 Intel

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

**Sequoia 15.2+ / Tahoe 26：必须换 laobamac 分支**

上游 itlwm 已跟不上新系统节奏，分支按系统拆成两个 target：

| 系统 | kext | Darwin |
|---|---|---|
| Sequoia 15.2+ | `AirportItlwm-Sequoia` | 24.2.0 - 24.99.99 |
| Tahoe 26.x | `AirportItlwm-Tahoe` | 25.x |

Tahoe 分支限制：Wi-Fi 6 默认关闭（需 `itlwm_he=1`）；支持 WPA2-Personal 与 WPA2/WPA3 过渡（可选 PMF）；**不支持** WPA3-only、强制 PMF、AWDL/AirDrop、MLO。硬件范围按上游表，Tahoe 上每张卡仍需实测。

两个系统共用一份配置时，**必须**用 `MinKernel`/`MaxKernel` 隔开，否则互相顶掉。

### 1.3 SimpleBCM（博通免根补丁方案）

解决根补丁的两个痛点：不破解系统卷、系统更新不用重打。

原理：注入 `SimpleBCM.kext`，在 Sonoma/Sequoia/Tahoe 上复用**系统原生 `IOSkywalkFamily`**，只补回 Broadcom 驱动这一层。

**安装**

1. `SimpleBCM.kext` 放进 `EFI/OC/Kexts`（替换旧版）。
2. `Kernel → Add` 里**禁用**这三个独立条目（已由 SimpleBCM 内部处理）：
   - `IOSkywalkFamily.kext`
   - `IO80211FamilyLegacy.kext`
   - `AirPortBrcmNIC.kext`
3. 合入包内 `config.fragment.plist`，`ocvalidate` 检查后重启。
4. **删除或禁用** `com.apple.iokit.IOSkywalkFamily` 的 `Kernel → Block` 规则——这是与旧 OCLP 方案最大的冲突点；保持系统原生 `IOSkywalkFamily`、`IO80211Family` 启用。

**范围**：Sonoma 14 / Sequoia 15 / Tahoe 26，不限小版本，配置用 `MinKernel=23.0.0`、`MaxKernel=25.99.99`。

**需要 `AirportBrcmFixup` 的卡**（DW1560 / DW1830）：另加 `Lilu` + `AirportBrcmFixup` + `AirPortBrcmNIC_Injector`，参照包内 `Extra/config.AirportBrcmFixup.fragment.plist`。

**排错**：DEBUG 包的 `bcmprobe`、`collect.py` 抓日志。

### 1.4 联发科（实验，不建议）

| 项目 | 作用 | 覆盖硬件 |
|---|---|---|
| SimpleMtkWlan | PCIe 无线 kext | MT7921 (`14c3:7961`)、MT7921K/RZ608 (`14c3:0608`)、MT7922 (`14c3:7922`) |
| SimpleMtkBtFw | USB 蓝牙固件 | MT7921/MT7922 系列 |
| SimpleMTKClient | 菜单栏连接客户端 | 配合 SimpleMtkWlan |

**现状**：硬件 bring-up 阶段，能探测、加载固件、扫到热点，**关联/认证链路仍在调试，没有稳定版**。想稳定用请换免驱博通或 Intel 卡。

### 1.5 有线网卡

| 芯片 | 驱动 | 说明 |
|---|---|---|
| Intel 82574/82579/I21x/I219 | `IntelMausi` | 大多数 Intel 千兆首选 |
| Intel 老型号 | SimpleGBE（已归档） | 覆盖部分冷门 PHY |
| Realtek RTL8111/8168 | `RealtekRTL8111` | 老牌驱动 |
| Realtek RTL8125 2.5G | SimpleRTLHV（已归档，Lilu 插件） | 与 LucyRTL8125 二选一 |
| Realtek RTL8126 5G | SimpleRTK5（已归档） | — |

> **Tahoe 冲突**：苹果自带了 `AppleEthernetRL`，会和第三方 RTL8125 驱动抢设备，**必须二选一**，否则 panic。

### 1.6 网卡方案速查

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

## 二、声卡

### 2.1 AppleALC（首选）

1. 确认 `Lilu.kext` 已加载，放入 `AppleALC.kext`。
2. 查型号：AIDA64（Windows）或 Hackintool → 如 Realtek ALC892 / ALC1220。
3. 查 `layout-id`：AppleALC 的 Supported codecs 列表中找该型号支持的 ID。
4. 注入：`boot-args` 加 `alcid=1`，或在 `DeviceProperties` 注入 `layout-id`（16 进制，4 字节小端）。
5. **每次换 ID 后重置 NVRAM**，再试听。

判断：无声、爆音、插口不对，都是 ID 不对，继续换。

### 2.2 排错速查

| 现象 | 原因 | 处理 |
|---|---|---|
| 声音图标灰、设备列表无输出 | `layout-id` 不对 | 换 ID，一次只改一个 |
| 有设备但没声音 | 节点映射不对 | 换 ID，优先社区推荐值 |
| 只有耳机 / 只有外放 | 节点定义差异 | 换 ID 或加 `alctsel` 类参数 |
| 爆音、断电后无声 | 电源管理 / Codec 复位 | 加 `alcdelay=1000`，检查 `SSDT-PLUG` |
| 全部 ID 无效 | ACPI 缺 `HDEF`/`HDAS` | 加 `SSDT-HPET`、修 `HDAS→HDEF` 重命名 |
| 升级系统后突然无声 | 系统补丁失效 | 见 §2.4 或重跑 OCLP-Mod |

建议流程：Windows 下 AIDA64 确认 Codec → 查 wiki 拿候选 ID → 逐个试 → **把能用的 ID 写进注释**，方便以后重装。

### 2.3 VoodooHDA（备选）

仅当 AppleALC 所有 ID 都试过仍不行（太老或太冷门）：

- 音质通常不如 AppleALC，可能底噪
- 需屏蔽原生 `AppleHDA`（VoodooHDA 一般自带 `AppleHDADisabler`）
- 装 `VoodooHDA.prefPane` 调音量与增益

### 2.4 Tahoe (26) 专项：SimpleHDA

macOS 26 把 `AppleHDA` 从系统里移走了，AppleALC 失去挂载对象，表现为「驱动都装了但音频设备不出现」。两条补法：

| 方案 | 做法 | 代价 |
|---|---|---|
| OCLP-Mod 根补丁 | 把旧 AppleHDA 塞回系统卷 | 放宽 SIP、每次更新重打 |
| **SimpleHDA** | OpenCore 注入，恢复原版 AppleHDA 可用性 | 不改系统卷、不重建内核集合 |

**原理与要求**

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
5. 可选：装 `SimpleHDA-HAL-1.0.1.pkg`，给 CoreAudio 提供 AppleHDA 专用属性/控制接口（自动启用，不装走普通 IOAudio 路径）。
6. 重启。

> 装之前先**卸载其他 AppleHDA 恢复方案或音频根补丁**，避免重复加载打架。卸载 HAL：`sudo zsh Tools/uninstall_hal.zsh`。

**启动参数**

| 参数 | 用途 |
|---|---|
| `-shdaoff` | 完全停用驱动 |
| `-shdahaloff` | 仅停用 HAL（故障对照） |
| `shda-lang=zh_CN` | 指定设备名称语言，优先级最高 |
| `-shdadbg` | 打开 DEBUG 日志 |

- 不需要 `keepsyms=1`（符号表由 `DisableLinkeditJettison` 保留）。
- `shda-lang` 默认读 NVRAM `prev-lang:kbd`，优先级：有效 `shda-lang` → NVRAM → `zh_CN`。
- 语言值不区分大小写，`-` 与 `_` 等价。

### 2.5 声卡方案速查

| 系统 | 方案 |
|---|---|
| 13 Ventura 及以下 | AppleALC + `alcid` |
| 14 Sonoma / 15 Sequoia | AppleALC（必要时 OCLP-Mod 音频补丁） |
| **26 Tahoe** | **Lilu → AppleALC → SimpleHDA**（推荐）或根补丁 |
| 极度冷门/古董 Codec | VoodooHDA（音质妥协） |
