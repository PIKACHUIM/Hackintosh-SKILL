# 社区驱动生态：laobamac 系列与「独立驱动 vs 根补丁」

国内黑果圈现在一半的「新硬件可用性」由 laobamac（王孝慈）在做：Tahoe 上的博通 Wi-Fi、被苹果删掉的 AppleHDA、Intel 网卡的新系统适配，以及 OCLP-Mod 这个补丁工具本身。

项目命名有规律：**`Simple*` 前缀 = 纯 OpenCore 注入、不改系统卷的驱动**；`*-Mod` = 工具类。记住这条就不会把一堆 kext 乱塞。

## 1. 核心驱动

| 项目 | 作用 | 支持系统 | 性质 | 详见 |
|---|---|---|---|---|
| **OCLP-Mod** | OCLP 改良版（中文界面、大陆节点、Intel 无线补丁）；**Tahoe 26 只有它支持** | 11 ~ 26 | 根补丁工具（改系统卷） | §5 |
| **SimpleBCM** | 恢复博通 Wi-Fi，复用系统原生 `IOSkywalkFamily`，免根补丁 | 14 / 15 / 26 | OpenCore 注入 | `network-audio.md` §1.3 |
| **SimpleHDA** | Tahoe 上恢复原版 AppleHDA（苹果在 26 里删了） | 26 | Lilu 插件，纯注入 | `network-audio.md` §2.4 |
| **itlwm（分支）** | Intel 网卡，拆出 Sequoia 15.2+ 与 Tahoe 两套 target | 15.2+ / 26 | kext | `network-audio.md` §1.2 |
| SimpleMtkWlan | 联发科 MT7921/MT7922 PCIe Wi-Fi（实验） | 开发中 | kext，无稳定版 | `network-audio.md` §1.4 |
| SimpleMtkBtFw | 联发科 USB 蓝牙固件（实验） | 开发中 | kext | 同上 |
| SimpleMTKClient | SimpleMtkWlan 的菜单栏客户端 | 配套 | app | 同上 |
| NootedRed（分支） | AMD Vega APU 核显补丁 | Catalina ~ 最新 | kext | `gpu-drivers.md` §2.2 |
| AMD_Vanilla（分支） | AMD CPU 内核补丁集 | 视版本 | Kernel Patch | `compatibility.md` §3.2 |
| WhateverGreenPR | WEG 的 PR 分支，新卡试水 | — | 参考用，不建议日常 | — |
| Lilu（分支） | 随 OCLP-Mod 分发的 Lilu | — | 跟随上游 | — |

## 2. 有线网卡

| 项目 | 作用 | 状态 |
|---|---|---|
| SimpleGBE | Intel 千兆补充驱动 | 已归档（可用，不再更新） |
| SimpleRTLHV | Realtek RTL8125 2.5G（Lilu 插件） | 已归档 |
| SimpleRTK5 | Realtek RTL8126 5G | 已归档 |

> 「归档」只代表作者不再维护，不代表不能用。但 **Tahoe 自带的 `AppleEthernetRL` 会和第三方 RTL8125 驱动抢设备，必须二选一**，否则 panic。

## 3. 工具与辅助

| 项目 | 作用 | 说明 |
|---|---|---|
| Hackintool（分支） | 硬件信息、PCI 路径、USB | 跟随上游 |
| USBToolBox（分支） | USB 端口定制 | 跟随上游 |
| SimpleLaunchPadRestore | 一键恢复 LaunchPad 布局 | 已归档，纯工具 |
| SimpleKaruzi | 一键生成 OpenCore EFI | **已归档**，新装机请用 RapidEFI 或手工构建 |
| PatcherSupportPkg / MetallibSupportPkg / KdkSupportPkg | OCLP-Mod 依赖的补丁资源与 KDK 镜像 | 一般不用手动下 |
| OCLP-Mod-API-Sources | OCLP-Mod 下载节点数据 | 不用管 |

## 4. 与黑果无关的项目（不要误装）

| 项目 | 实际用途 |
|---|---|
| MirageWallpaper / OpenMetalWallpaper / SceneWallpaperUnpackingTest | macOS 动态壁纸引擎，白果黑果都能用，不是驱动 |
| OpenSteamTool | Steam 工具，与 macOS 驱动无关 |
| nvidia-macos-driver（fork） | NullMoth 驱动的镜像，**以原作者仓库为准** |

## 5. 安装顺序与依赖

`SimpleHDA` 是 Lilu 插件，`SimpleBCM` 与 `itlwm` 分支是独立 kext，三者互不依赖，但遵守同一套底层规则：

```text
EFI/OC/Kexts 顺序：
Lilu
 ├── VirtualSMC（+ SMCProcessor / SMCSuperIO / SMCBatteryManager）
 ├── WhateverGreen / WhateverXe / NootRX / NootedRed（四选一）
 ├── AppleALC
 │    └── SimpleHDA        ← Tahoe 才需要，放 AppleALC 之后
 ├── AirportBrcmFixup（可选）
 ├── SimpleBCM             ← 博通新方案，替代旧的三件套注入
 └── USBToolBox + UTBMap

Intel 网卡与蓝牙分开排：
AirportItlwm（Sequoia/Tahoe 分支）→ IntelBluetoothFirmware → IntelBTPatcher → BlueToolFixup
```

对应的 OpenCore 开关：

| 驱动 | 必需设置 |
|---|---|
| SimpleBCM | **删除** `com.apple.iokit.IOSkywalkFamily` 的 Block 规则；`MinKernel 23.0.0` / `MaxKernel 25.99.99` |
| SimpleHDA | `Kernel → Quirks → DisableLinkeditJettison = true` |
| itlwm 分支 | Sequoia/Tahoe 两个 kext 用 `Min/MaxKernel` 隔开 |
| OCLP-Mod | SIP 放宽、`SecureBootModel = Disabled`、KDK 版本匹配 |

## 6. 通用注意事项

1. **SIP 要放宽**：`csr-active-config` 常用 `03080000`；完全禁用 `FF0F0000`。太严注入类驱动不生效，太松影响系统更新与安全。
2. **`SecureBootModel` 必须 `Disabled`**，否则未签名 kext 一个都加载不了，表现为「装了等于没装」。
3. **不要混用同类方案**：旧三件套（`IOSkywalkFamily` + `IO80211FamilyLegacy` + `AirPortBrcmNIC`）与 SimpleBCM 只能留一套；`AppleHDADisabler`/音频根补丁与 SimpleHDA 也只能留一套。
4. **系统更新后要重来一遍**：注入类驱动大多能撑住小版本更新，但根补丁每次更新必须重打；装 pkg 的（WhateverXe Graphics、SimpleHDA HAL）大版本更新后建议重装。
5. **先备份 EFI 再装**：这些项目迭代快，Release 之间行为可能变化，手里必须有一份能启动的 EFI。
6. **以 Release 说明为准**：版本号和限制随时会变。

## 7. 用独立驱动，还是用 OCLP-Mod 根补丁？

| 场景 | 建议 | 理由 |
|---|---|---|
| Tahoe 上要博通 Wi-Fi | **SimpleBCM** | 不改系统卷，更新后不易失效 |
| Tahoe 上要板载声卡 | **SimpleHDA** | 同上，不用反复重打 |
| Kepler / Maxwell / Pascal 显卡 | **只有 OCLP-Mod** | 图形补丁没有独立驱动替代 |
| 非 Metal 老卡、Sidecar/AirPlay 解锁 | **只有 OCLP-Mod** | 功能解锁必须动系统 |
| 需要 OTA 系统更新 | 尽量少用根补丁 | 必须用时配 `RestrictEvents` + `revpatch=sbvmm` |
| 追求「装完就忘」 | 独立驱动 + 免驱硬件 | 黑果最稳的状态就是「不折腾」 |

> 一句话：**能用独立驱动解决的，就别用根补丁。** 根补丁是最后手段，不是首选。

## 8. OCLP-Mod 打补丁流程（需要时）

**前置**（缺一不可）

| 项 | 值 |
|---|---|
| `csr-active-config` | `03080000`（或 `FF0F0000`） |
| `Misc → Security → SecureBootModel` | `Disabled` |
| `boot-args` | `amfi=0x80`（或用 `AMFIPass.kext`） |
| 博通旧方案 | 注入 `IOSkywalkFamily`、`IO80211FamilyLegacy` 并 Block 原生驱动 |

**步骤**

1. 下载 OCLP-Mod（Tahoe 只认它）。
2. 打开 → **Post-Install Root Patch**。
3. 它自动识别可用补丁（`Networking: Broadcom`、`Graphics: Nvidia Kepler` 等）。
4. **Start Root Patching** → 输入密码 → 等完成 → 重启。

**回滚**：再次运行 → Post-Install Root Patch → **Revert Root Patches**。

**注意**

- **每次 macOS 小版本升级后根补丁都会被清除，需要重打。** 升级前先确认 OCLP 已支持新版本。
- macOS 14.4+ 对部分非 Metal 显卡与旧 Wi-Fi 存在兼容问题，升级前看更新日志。
- 提示无法写入时，检查「隐私与安全性 → 完全磁盘访问权限」是否已授权 OCLP 与终端。
