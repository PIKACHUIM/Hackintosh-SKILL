# config.plist 逐项参考（对应 OpenCore 1.0.x）

先查这里看「这一节是干什么的、哪些项必须改、改错了什么症状」，再去 `troubleshooting.md` 找对应报错。

> OC 每次大版本都会增删字段。用 OCAT 打开时提示 `No schema for xxx`，说明 plist 与 OC 版本不匹配，先对齐版本再改。

## 0. 三条铁律

1. **改一项、重启一次、看一个现象。** 一次改十项，出问题定位不到。
2. **改前备份 `config.plist`**，U 盘里永远留一份「已知能启动」的 EFI。
3. **Data 类型是 Base64/十六进制字节流，不是字符串。** 用 OCAT/ProperTree 图形界面填，不要手写 XML。

## 1. 顶层结构与常见改动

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

## 2. ACPI

| 子项 | 说明 |
|---|---|
| `Add` | 要加载的 SSDT，每项含 `Path`（如 `SSDT-PLUG.aml`）、`Enabled`、`Comment` |
| `Delete` | 删除固件原始表，常用于 `Drop CpuPm` / `Drop Cpu0Ist`（老平台） |
| `Patch` | 表内二进制替换：`_OSI → XOSI`、`EC0 → EC`、`HDAS → HDEF`、`_PRW → XPRW` |
| `Quirks` | ACPI 层开关（见下表） |

`ACPI → Quirks`：

| 项 | 典型值 | 什么时候开 |
|---|---|---|
| `FadtEnableReset` | false | 关机变重启 / 重启变关机时试 true |
| `NormalizeHeaders` | false | 某些主板 ACPI 表头不规范 |
| `RebaseRegions` | false | 用了自定义 DSDT |
| `ResetLogoStatus` | true | 开机 Logo 花屏、双 Logo |
| `SyncTableIds` | false | 部分老平台 |

需不需要 SSDT、要哪几个，用 SSDTTime 针对本机 ACPI dump 生成，**不要抄别人的**。

## 3. Booter → Quirks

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

## 4. DeviceProperties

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

## 5. Kernel

### 5.1 Kernel → Add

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

### 5.2 Block / Emulate / Patch / Force

| 子项 | 用途 |
|---|---|
| `Block` | 屏蔽系统自带 kext，如 `IOSkywalkFamily`（旧博通方案）、`IONDRVSupport`（NullMoth） |
| `Emulate` | CPUID 仿冒，11 代后 Intel / Ryzen 7000 常用 |
| `Patch` | 内核二进制补丁，AMD 用 AMD_Vanilla 补丁集 |
| `Force` | 强制按路径加载 kext（很少用） |

### 5.3 Kernel → Quirks 高频项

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

## 6. Misc

### 6.1 Misc → Boot

| 项 | 典型值 | 说明 |
|---|---|---|
| `Timeout` | 5 | 选择界面停留秒数，0 = 不停留 |
| `PickerMode` | `Builtin` / `External` | `External` 才是图形化（需 OpenCanopy） |
| `PickerAttributes` | 17 / 145 | 145 带鼠标 |
| `PickerVariant` | `Acidanthera\GoldenGate` | 主题名 |
| `HideAuxiliary` | true | 隐藏 Recovery/Reset NVRAM（按空格显示） |
| `TakeoffDelay` | 0 | 选择器出现前延迟，某些键盘需要 |
| `LauncherOption` | `Disabled` / `Full` | 写启动项；双系统 Linux 用 `Full` |

### 6.2 Misc → Security

| 项 | 推荐值 | 原因 |
|---|---|---|
| `SecureBootModel` | `Disabled` | 黑果必须关，否则未签名 kext 与补丁全失效 |
| `DmgLoading` | `Signed`（装 Recovery 时改 `Any`） | 对应 `OCB: DMG has been altered` |
| `ScanPolicy` | `0` | 0 才扫描所有设备（含 NTFS/USB） |
| `Vault` | `Optional` | `Secure` 需额外签名文件，新手别碰 |
| `AllowNvramReset` | true | 方便清 NVRAM |
| `ExposeSensitiveData` | 6 | 日志显示路径信息 |
| `BlacklistAppleUpdate` | true | 阻止 App Store 更新误改引导 |

### 6.3 Misc → Debug

调试期：`AppleDebug = true`、`ApplePanic = true`、`Target = 3`（写文件 + 屏幕）。日志在 `EFI/OC/opencore-YYYY-MM-DD.log`。

| Target | 行为 |
|---|---|
| 0 | 关闭 |
| 3 | 屏幕输出 |
| 19 | UEFI 变量日志 |
| 65 | 生成日志文件但不显示 |
| 67 | 完整日志（排 Booter 问题用） |

## 7. NVRAM

只改 `Add` 下的 `7C436110-AB2A-4BBB-A880-FE41995C9F82`：

| 键 | 类型 | 常用值 |
|---|---|---|
| `boot-args` | String | 见下节 |
| `csr-active-config` | Data | `00000000`（全开）/ `03080000`（放宽）/ `FF0F0000`（全关）/ `430A0000`（NullMoth） |
| `prev-lang:kbd` | String | `zh-Hans:252` |
| `SystemAudioVolume` | Data | `46` |

> **改完 `Add` 里的键，必须在 `Delete` 里同名加一条**，否则旧值不覆盖（尤其 `boot-args` 和 `csr-active-config`）。

## 8. 常用 boot-args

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

## 9. PlatformInfo

| 项 | 说明 |
|---|---|
| `Generic → SystemProductName` | 机型，如 `iMac20,1`、`iMacPro1,1`、`MacPro7,1` |
| `SystemSerialNumber` / `MLB` / `SystemUUID` | 三码，GenSMBIOS 生成，**不要抄** |
| `ROM` | 网卡 MAC 的 6 字节，建议与真实网卡一致 |
| `ProcessorType` | 0 = 自动 |
| `Automatic` | true（黑果一般让它自动生成） |
| `UpdateSMBIOSMode` | `Create` 默认；`Custom` 避免改固件 SMBIOS |
| `UpdateDataHub` / `UpdateNVRAM` | 一般 true |

**机型选择**

| 平台 | 推荐 |
|---|---|
| 8~10 代桌面 + 核显 | `iMac19,1` / `iMac20,1` |
| 带独显的桌面（含 N 卡新驱动） | `iMacPro1,1` / `MacPro7,1` |
| 笔记本 8~10 代 | `MacBookPro16,x` |
| AMD Ryzen 桌面 | `iMacPro1,1` / `MacPro7,1` |

> Tahoe 只对应四款 Intel Mac（`iMac20,1`/`20,2`、`MacPro7,1`、`MacBookPro16,x`），机型不匹配会装完进不去。
> 反复换机型测试时，每次换完要**重置 NVRAM**，否则旧的 `boot-args`、`prev-lang` 会串。

## 10. UEFI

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

## 11. 改完必做的校验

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

## 12. 最容易改错的 10 个地方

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
