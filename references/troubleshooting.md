# 报错与现象速查

## 使用方法

1. 要**准确报错文本**（`-v` 跑码最后几行、禁止符号前的内容、OC 菜单提示）。信息不足时让用户加 `-v debug=0x100 keepsyms=1` 复现。
2. 用报错里的**稳定片段** grep，不要用整行（含内存地址、时间戳）：

```bash
grep -i "EndRandomSeed"        references/troubleshooting.md
grep -i "apfs_module_start"    references/troubleshooting.md
grep -i "StartImage failed"    references/troubleshooting.md
grep -i "not supported on this platform" references/troubleshooting.md
```

3. 方案按「最可能 → 次可能」给出，每条写明改哪个键、改成什么值。

> 原 FAQ 的同一问题可能有多个编号（如「This version of Mac OS X is not supported」有 QA-26/91/112），以内容最完整的那条为准。

---

## 一、卡代码 / 卡进度条 / 黑屏

### `End RandomSeed` / `++++++ End RandomSeed`

**原因**：Booter/BIOS 内存设置与 MAT（Memory Attribute Table）支持不匹配。

1. Debug 版 OC（`Misc → Debug → Target = 67`），日志搜 `OCABC: MAT support is 1`。
2. 支持（1）：`EnableWriteUnprotector=False`、`RebuildAppleMemoryMap=True`、`SyncRuntimePermissions=True`；不支持（0）则全反过来。
3. `SetupVirtualMap`：GA 主板、4 代酷睿需开；**Ice Lake、Comet Lake、AMD B550/A520（及新 BIOS X570）、TRx40、华硕 X299 v3006+ 不能开**。
4. `DevirtualiseMmio`：Z390/X99/X299 不适配；TRX40 19H、10300H 需配 `MmioWhitelist`。
5. Kernel：AMD 需内核补丁；Intel 无 CFG Lock 选项时开 `AppleXcpmCfgLock` + `AppleCpuPmCfgLock`。
6. UEFI：`IgnoreInvalidFlexRatio=True`（**仅 4 代及更老**）、`ProvideConsoleGop=True`。

### `[EB|\`B:WFDW] Err(0xE), 0 @ LocHB`

CFG Lock / FlexRatio / VT-d。三级处理：

1. 移动端：`IgnoreInvalidFlexRatio=True`、`ReleaseUsbOwnership=True`、`RebuildAppleMemoryMap=False`、`SetupVirtualMap=True`
2. CFG 解不开：`AppleXcpmCfgLock=True`、`AppleCpuPmCfgLock=True`、`IgnoreInvalidFlexRatio=True`；VT-d 关不掉则 `DisableIoMapper=True`
3. 仍卡：进 BIOS 关 CFG Lock，或试禁用 `SetupVirtualMap`。奔腾/赛扬需仿冒 CPU，AMD 需正确内核补丁。

### `[EB|#LOG:EXITBS:START]`

同 `End RandomSeed`。

### `IOConsoleUsers: time(0) 0->0, lin 0, llk1` / `gIOScreenLockState 3, hs 0, bs 0, now 0, sm 0x0`

GPU 初始化前卡住。检查：GPU 是否支持 UEFI（GT 600/700 及更早常不支持）、BIOS 关 CSM、强制 PCIe 3.0、核显 `ig-platform-id` 与 `device-id`（桌面 UHD630 试 `00009B3E`）、试 `-gfxmlr`、10.15.4+ 的 8/9 代加 `igfxonln=1`。

### 选择启动项后黑屏 / 无信号 / 回到引导界面

`UEFI → Output → ProvideConsoleGop = True`；`Booter → Quirks → RebuildAppleMemoryMap = True`；BIOS 关 Serial Port（AMD 常见）；备用法：准备两份引导互切。

### `Forcing CS_RUNTIME for entitlement: com.apple.rootless.restricted-block-devices`

**不是错误**，Big Sur 安装的正常过程。等 3~5 分钟（慢机可能半小时以上），看硬盘灯。
`SetMulticastList() ===>` / `SetMylticastList() <===` 同属此类。

### `apfs_module_start`

- Z390：ACPI 补丁 `Fix RTC _STA bug`，`Find A00A9353 54415301` / `Replace A00A910A FF0BFFFF`
- 300 系：AWAC 时钟问题，需 `SSDT-AWAC`
- 确认 EC SSDT 已启用且适配平台
- `apfs_module_start:2487: load: com.apple.filesystems.apfs` → 缺必要 SSDT，逐个试

### `[EB|\`LD:OFS] Err(0xE) @ OPEN (System\Library\PrelinkedKernels\prelinkedkernel)`

Preboot 未正确更新：

1. `UEFI → APFS → JumpstartHotplug = True`
2. 进 Recovery：`diskutil list` 找到 Preboot（如 `disk5s2`）→ `diskutil mount disk5s2`
3. `diskutil apfs updatePreboot /volume/disk5s2`
4. 重启后可关掉 JumpstartHotplug

变体 `[EB|\`WL:PWLFRTC] ! @ RTC:R`：升级 OC；`DisplayLevel` 由 `2147483650` 改 `0`；查三个 CFG 相关项。
kext 缺失（`is missing for kext XXXX`）→ `EFI/OC/Kexts` 与 `Kernel → Add` 不一致。

### `AppleUSBXHCI::interruptOccurred` / `persistent enumeration failures`（伴随禁止符号、乱码）

- XHCI 重命名：`XHCI → XHC`（`58484349` → `5848435F`）、`XHC1 → XHC`（`58484331` → `5848435F`）
- 换 USB 2.0 接口
- 临时开 `XhciPortLimit`（长期靠定制）
- AMD 15h/16h 加 `XLNCUSBFix.kext`，仍不行试 `AMD StopSign-fixv5`

### `Waiting for Root Device` / 禁止符号

USB 所有权移交失败：临时开 `XhciPortLimit`；开 `UEFI → Quirks → ReleaseUsbOwnership = True`；长期靠 USB 定制。

### 禁止符号 + 屏幕字符花屏/乱码（QA-163）

多半是 USB 端口 kext 与当前端口状态冲突（`USBMap.kext`/`UTBMap.kext` 抄自他机，或没关 `XhciPortLimit`）：

1. 临时禁用 `USBMap.kext`/`UTBMap.kext`，或改 `USBInjectAll` 先跑起来
2. 确认 `XhciPortLimit` 已关闭
3. 进系统后用 USBToolBox 重新定制本机端口

### `OCB: System has no boot entries` / `no boot device found`

`Misc → Security → ScanPolicy = 0`。

### `OCB: StartImage failed - Aborted`

安装阶段删掉多余 kext，只留 `Lilu` + `VirtualSMC` + `WhateverGreen`。

### `ACPI Error: ...` 后禁止图标

SSDT 冲突（常见于套用别人 OC）：删掉不必要的 SSDT 与多余的 `ACPI → Patch` 条目。

### 卡 `End SetConsoleMode`

`SecureBootModel` 改 `Disabled`。等 5~10 分钟可能自动继续。

### `oc grabbed zero systm-id for sb. this is not allowed`

同上，`SecureBootModel = Disabled`。

### 安装进度条卡 1/3 很久（QA-167）

1. 看硬盘灯，闪就继续等（多段进度，中间会长时间停顿）
2. 超过 20 分钟且无磁盘活动：`Reset NVRAM`，然后**直接选硬盘上的 macOS 卷**，不要选剩下的安装项
3. 检查 OC 与 kext 是否满足当前系统的最低版本
4. AMD APU：安装阶段先禁用 `NootedRed`

### 安装器选完语言点「继续」没反应（QA-168）

`prev-lang:kbd` 类型不对（Tahoe 要求 `Data`）→ 删掉或改成 Data 重写；把 OC/Lilu/VirtualSMC/WhateverGreen 更新到最新；确认安装过程中有可用网络（有线优先）。

---

## 二、内核崩溃（Panic）

### `** In Memory Panic Stackshot Succeeded ** ... MACH Reboot`

1. OC 0.5.7 起部分 .efi 改名（`FWRuntimeService → OpenRuntime`、`AppleUsbKbDxe → OpenUsbKbDxe`、`BootLiquor → OpenCanopy`）
2. CFG 相关

→ 更新 .efi 并同步 config；开 `AppleCpuPmCfgLock` + `AppleXcpmCfgLock`；12 代+ 检查大小核；仍不行删非必备 kext。

### `Cannot perform kext summary` / `Invalid frame pointer`

kext 顺序或预链接问题：`Lilu` 最先；主插件（VirtualSMC）在卫星插件（SuperIO）之前；注意无可执行文件的 kext（`USBPort.kext`、`XHCI-unsupported.kext`）；检查是否重复添加（`VoodooPS2Controller` 已含 `VoodooInput`）。

`Invalid frame pointer` 另查 Booter 内存三项。

### `IOPCIFamily ... AppleIntelCFLGraphicsFramebuffer`

Framebuffer 设错（如 7 代用了 9 代）：换对应代际 `ig-platform-id`；先清空核显属性验证；更新 Lilu/WEG；核对 DVMT 与机型。

### `AppleIntelCPUPowerManagement` panic / 30 秒后冻结

删掉 `NullCPUPowerManagement`（`Kernel → Add` 和 `EFI/OC/Kexts` 两处），改开 `DummyPowerManagement`。

### `AppleIntelMCEReporter` panic

加 `AppleMCEReporterDisabler.kext`；或 `Kernel → Block` 屏蔽 `com.apple.driver.AppleTyMCEDriver`。

### `IOPCIFamily(2.9) ... AppleACPIPlatform(6.1)`（X79/X99）

加 `npci=0x2000` 或 `0x3000`；试 `SSDT-RTC0-RANGE.aml` / `SSDT-UNC.aml`。

### `Generation from SMC report as 2` / `AppleLMUController::smcGetKey Info Error` / `SMCLightSensor alsd: @ No iterator` / `AppleIntelLpssI2CController ... timed out`

多余 SSDT 或 I2C 驱动不匹配：删掉 `SSDT-ALS0`、`SSDT-RTC0`、`SSDT-SBUS-MCHC` 这类多余 SSDT；关闭 `SMCLightSensor.kext`；`Kernel → Block` 屏蔽 `com.apple.driver.AppleIntelLpssI2C` 与 `...I2CController`，改用 `VoodooI2C`。

### `Couldn't alloc class "AppleKeyStoreTest"` / `Couldn't alloc class "AppleIntelPchSeriesAHCI"`

升级 `Lilu`/`VirtualSMC`；`boot-args` 加 `smcgen=1`。

### 登录输入密码后立即冻结 / 登录界面出现 ⊘

TSC 不同步：加 `CpuTscSync.kext`（或 `VoodooTSCSync`）；Skylake-X 用 `TSCAdjustReset`（改 `IOCPUNumber` 为线程数 -1，i9-7980XE 18 核填 35）。

### A 卡开 WhateverGreen 就 panic / 安装器黑屏（QA-162）

macOS 26 上 WEG 的连接器补丁与新 AMD 驱动不兼容：

1. 禁用 `WhateverGreen`，改用 `agdpmod=pikera` 单独解决黑屏
2. 需要 framebuffer 定制就手工注入 `DeviceProperties`，不靠 WEG 自动打补丁
3. 进桌面后再逐项验证 Metal、硬解、多屏
4. **注意**：用 Intel 核显的机器仍依赖 WEG，不要一刀切

### Tahoe 装 Intel 蓝牙后直接 panic（QA-171）

1. 先禁用 `IntelBTPatcher` 与其余蓝牙 kext，把系统装完能进桌面
2. 再逐个加回（`IntelBluetoothFirmware` → `IntelBTPatcher` → `BlueToolFixup`），每加一个重启
3. 部分机型需社区参数 `-ibtcompatbeta`
4. 仍 panic 就先用 USB 蓝牙适配器过渡

---

## 三、引导器自身报错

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

---

## 四、安装器与系统类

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
| 磁盘工具看不到硬盘（SATA 平台，QA-169） | 苹果从 Ventura 起移除了部分 SATA 控制器驱动 → 加 `CtlnaAHCIPort.kext`；确认 AHCI；确认没走第三方阵列卡 |
| 拷贝 EFI 空间不足 | `cd /Volumes/EFI && rm -rf .Trashes` |
| 挂不上 EFI | 格式化时漏了 ESP；用 DiskGenius 或命令行格为 FAT32 |
| 安装界面是俄语 | `prev-lang:kbd` 设 `7A682D48 616E7732 3532` 或 `zh-Hans:252`；必要时重置 NVRAM |
| `BIError Domain 3` | SMBIOS 改 2018 年及以后机型 |
| 卡 `VM Swap Subsystem is ON` | `Kernel → Quirks → ThirdPartyDrives` 取消勾选 |
| `Failed to parse real field of type 1` | `<real>2147483648</real>` 应为 `<integer>` |
| 主题失效、光标打滑 | 主题包与 OC 版本不匹配，`Resources` 覆盖到 `EFI/OC/` |
| 看不到 U 盘（惠普常见） | `UEFI → Quirks → UnblockFsConnect = True` |
| 双硬盘干扰安装 | 物理拔掉非目标盘 |
| 系统收不到更新 / 更新后卡 Apple Logo（QA-166） | `RestrictEvents.kext` + `revpatch=sbvmm` + `SecureBootModel=Disabled`；更新前先升级 OC/Lilu/VirtualSMC/显卡驱动；更新后开不了机先 `Reset NVRAM` 再选硬盘卷 |

---

## 五、显卡与显示

| 现象 | 修法 |
|---|---|
| 唤醒黑屏 / 要插拔线才亮 | `igfxonln=1`，或 `gfxrst=1` |
| A 卡免驱但进系统黑屏 | `agdpmod=pikera`（RX 5500/5600/5700/6600/6800/6900） |
| 睡眠唤醒花屏 | 增大 `framebuffer-unifiedmem`（2048MB，Data） |
| 首装进灰屏、鼠标可动无内容 | 实际是 Recovery 第二屏 → 重新插拔显示器线，或接第二台显示设备 |
| 笔记本 Type-C 无视频输出 | 确认核显 ID；16 寸机型可试改 13 寸 |
| 设置都对但一直黑屏（AMD） | BIOS 关 Serial Port |
| 输出接口选择 | 首选 DP 1.2+，其次 HDMI（4K 需 2.0+）；避免 VGA 与转接头 |

---

## 六、USB 与输入设备

| 现象 | 修法 |
|---|---|
| 跑完代码出现妙控板/鼠标画面 | USB 未定制 / 缺键鼠驱动 / Big Sur 11.3+ 使 `XhciPortLimit` 失效 → Windows 下重新定制；笔记本加 `VoodooPS2Controller` |
| 定制后卡 APFS | 某接口（ASMedia ASM1142）→ 定制时选「I 忽略」 |
| 定制完 USB3 仍不正常 | 400 系加 `XHCI-unsupported.kext` |
| 跑码禁止符号后乱码 | BIOS 开 XHCI Handoff / Legacy USB，SATA = AHCI；U 盘插纯 2.0 口 |
| I2C 触控板不工作 | 打 `SSDT-SSCN`；或 `SSDT-GPI0` + `SSDT-XOSI` |
| 键鼠失效 | PS/2 加 `VoodooPS2Controller`；USB 查端口映射 |

---

## 七、网络、蓝牙与声卡

| 现象 | 修法 |
|---|---|
| 进系统几分钟死机重启（I225-V） | 核对网卡路径与驱动；12.3 起参数由 `dk.e1000=0` 改为 `e1000=0` |
| `ifnet_attach ... kernelmanagerd stall[0] (240s) 'PXSX'` | Big Sur 删了 AirPortBrcm4360 → 用 `AirportBrcmFixup` 时不加载 `AirPortBrcm4360_Injector`；免驱卡不需要 `AirportBrcmFixup` |
| Monterey 12+ 无线/蓝牙不通 | 用 `BlueToolFixup`；`BrcmBluetoothInjector` 在 12.0 不能启用；Intel 升级 `IntelBluetoothFirmware` 且不用 `IntelBluetoothInjector` |
| Sonoma+ 博通 Wi-Fi 失效（QA-160） | 改用 `SimpleBCM`，禁用独立的三件套条目，**删除 `IOSkywalkFamily` 的 Block 规则**，`MinKernel 23.0.0` / `MaxKernel 25.99.99`；DW1560/DW1830 另加 `AirportBrcmFixup` 组合 |
| Sequoia 15.2+/Tahoe Intel 网卡失效（QA-161） | 换 `laobamac/itlwm` 分支（Sequoia 限 24.2.0-24.99.99，Tahoe 限 25.x）；用 `Min/MaxKernel` 隔开；Wi-Fi 6 需 `itlwm_he=1`；不支持 WPA3-only/PMF/AirDrop/MLO |
| Intel 千兆显示已连接但上不了网（QA-164） | Tahoe 对 VT-d 要求变严 → BIOS 开 VT-d（与装机时相反），或 `DisableIoMapper=true` + `DisableIoMapperMapping`；老平台修补 DMAR；都不行换 PCIe/USB 网卡 |
| RTL8125 驱动导致 panic 或网卡消失（QA-165） | Tahoe 自带 `AppleEthernetRL` 抢设备 → 第三方驱动与系统驱动**只能留一个** |
| Tahoe 声卡装了 kext 但无输出设备（QA-159） | macOS 26 删了 AppleHDA → 装 `SimpleHDA`（`Lilu → AppleALC → SimpleHDA`），必须开 `DisableLinkeditJettison`，保留原 `alcid`；先卸载其他音频恢复方案；仍不行退回 OCLP 音频根补丁 |
| 声卡试遍 ID 都不行 | IRQ 冲突 → `SSDT-HPET`；或 `HDAS→HDEF` 重命名 |

---

## 八、睡眠与电源

| 现象 | 修法 |
|---|---|
| 笔记本睡眠唤醒黑屏 | 可能未屏蔽独显 → `SSDT-dGPU-Off`（推荐）或 `-wegnoegpu` |
| 睡眠秒醒 | 90% 是 USB → 先做定制；再看唤醒源（`field-notes.md` 经验-04）；`SSDT-GPRW/UPRW` |
| 唤醒后花屏 | 增大显存 |
| CPU 一直满频 | `SSDT-PLUG` 未生效；`ioreg -l \| grep plugin-type` 应为 1 |
| 12~14 代只用小核 / 分数偏低（QA-170） | 加 `CpuTopologyRebuild.kext` + `ProvideCurrentCpuInfo`；SMBIOS 选接近代际的机型（10 代 `iMac20,x`）；Geekbench 与白果差 20% 以上才算异常 |
| ThinkPad 睡眠异常 | BIOS 休眠策略改 Linux，启用 S3 |

---

## 九、新驱动专属问题

### NullMoth NVIDIA

| 现象 | 修法 |
|---|---|
| 卡 `PCI configuration end` 很久（QA-155） | **正常**，首次最多停 1 分钟；等 1~2 分钟别强关。超 3 分钟检查 `boot-args` 完整性、没有 `nv_disable=1`/`-wegnoegpu`、`IONDRVSupport` 已 Exclude、Above 4G 已开 |
| 桌面闪烁/撕裂，或黑屏只有鼠标（QA-156） | 闪烁加 `-nvrmnoflip`；黑屏确认 `ResizeAppleGpuBars=0`、`ResizeGpuBars=-1`；同装 WEG 加 `gfxrst=4`；确认 kext 没同时注入 `EFI/OC/Kexts`；用 `system_profiler` 确认 Metal |
| 睡眠唤醒后显卡消失/卡死（QA-157） | 加 `-nvrmnopm`，或直接关闭睡眠；**不要**硬改 `hibernatemode`；看仓库 `docs/SLEEP-WAKE.md` |
| 未识别到显卡 | `kmutil showloaded --list-only \| grep nullmoth` 为空 = 未从 AuxKC 加载；重跑 `install.sh` 并重启（注销不生效） |
| 系统扩展被阻止 | 「隐私与安全性」允许后**再重启一次** |

### WhateverXe

| 现象 | 修法 |
|---|---|
| 仍黑屏 / 显存 7MB（QA-158） | 按序排查：① DVMT 96MB（锁 60MB 则加 `-igfxdvmt` + stolenmem）② `-allow3d -disablegfxfirmware` ③ SIP `03080000` ④ AMFIPass 必须是 **1.4.1 Mod** ⑤ `WhateverGreen` 必须禁用 ⑥ `WhateverXe Graphics` pkg 必须真装上（只在 EFI 放 kext 不会加速） |
| 内屏亮度调不了 | 加 `SSDT-PNLF` |
| DP 重连黑屏/卡死 | 已知问题，换接口或重插；TGL 的 USB-C 重连也不可靠 |
| App Store 播视频冻结 GPU | 已知问题（Sequoia），暂无解 |
| 睡眠唤醒 | 官方未验证，属已知限制 |
| 还要用 OCLP 其他根补丁 | 必须换成签名链匹配的定制版 OCLP |

> Meteor Lake（Core Ultra 1 代）的 Xe-LPG 与 Xe2 架构，作者明确不支持，别浪费时间。

---

## 十、通用排查顺序

1. **BIOS 五项重查**：Secure Boot、CSM、AHCI、Above 4G、CFG Lock。
2. **最小化**：config 只留 `Lilu` + `VirtualSMC` + 显卡驱动，SSDT 只留必需。
3. **版本一致**：OC 本体、.efi 驱动、kext 三者配套；config 是该版本的 Sample 结构。
4. **重置**：OC 菜单按空格 → `Reset NVRAM`。
5. **换变量**：U 盘插 2.0 口；显示器换接口；拔掉多余外设。
6. **看日志**：`Target = 67`，把 `opencore-*.log` 拿到再分析。
7. **回退**：撤回最近一次改动，确认能开机后再单个加回。
