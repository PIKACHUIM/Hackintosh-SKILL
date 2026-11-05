# 准备与安装流程

## 1. BIOS 设置

BIOS 配错会直接导致无法启动、性能异常或功能缺失。按「通用 → 平台 → 品牌路径」三层检查。

### 1.1 通用（所有主板必查）

| 设置项 | 推荐值 | 原因 |
|---|---|---|
| Secure Boot | **Disabled** | 安全启动会拦非苹果签名引导器，不禁用 OC 起不来 |
| OS Type / Boot Mode | **UEFI only** | 现代黑果必需，不支持 Legacy |
| CSM | **Disabled** | 老主板可能必须开才能启动，一般建议禁用 |
| SATA Mode | **AHCI** | macOS 必需；IDE/RAID 认不到盘 |
| Above 4G Decoding | **Enabled** | 大内存/多显卡必须开 |
| VT-d / AMD IOMMU | **Disabled** | 关不掉则在 config 开 `DisableIoMapper` |
| VT-x / SVM | 新手 **Disabled**，装好可开 | 先排除虚拟化干扰 |
| Fast Boot | **Disabled** | 避免跳过设备检测 |
| **CFG Lock / MSR 0xE2** | **Disabled** | **最关键**。无此项则在 `Kernel → Quirks` 开 `AppleCpuPmCfgLock` + `AppleXcpmCfgLock` |

### 1.2 Intel 平台补充

| 项 | 值 |
|---|---|
| Intel PTT | Disabled |
| SGX | Disabled |
| Power Technology | Custom |
| Intel Speed Shift | Disabled（某些情况需关，避免卡顿） |
| Hyper-Threading | Enabled（可选） |
| Execute Disable Bit | Enabled |
| Intel Virtualization Technology | Disabled |

### 1.3 AMD 平台补充

| 项 | 值 |
|---|---|
| AMD IOMMU | Disabled |
| SVM Mode | Disabled |
| CPPC | Disabled |
| Global C-State Control | Auto/Enabled |
| Package C-State | Auto/Enabled |
| C6 State | Enabled（可选） |

### 1.4 品牌 BIOS 路径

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

### 1.5 四种特殊情况

**① 找不到 CFG Lock（X79/X99/X299 常见）**

```text
Kernel → Quirks:
  AppleCpuPmCfgLock = Yes
  AppleXcpmCfgLock  = Yes
```

**② VT-d 关不掉** → `Kernel → Quirks → DisableIoMapper = Yes`

**③ 主板必须开 CSM 才能启动**
1. `OS Type` 设 `Other OS` 或 `Windows UEFI Mode`
2. `UEFI → Drivers` 加 `OpenCanopy.efi`
3. 显示异常时开 `ProvideConsoleGop`

**④ 睡眠唤醒黑屏 / 秒醒**
- `S3 Sleep State` 选 S3，不要 S1 / Modern Standby
- 试禁用 Wake on LAN
- 通常需要启用 Wake on USB

### 1.6 BIOS 检查清单

- [ ] Secure Boot 已禁用
- [ ] 启动模式为 UEFI
- [ ] SATA = AHCI
- [ ] Above 4G Decoding 已启用
- [ ] VT-d/IOMMU 已禁用（或已开 `DisableIoMapper`）
- [ ] CFG Lock 已禁用（或已开两个 CfgLock quirk）
- [ ] 快速启动已禁用
- [ ] 保存并重启

## 2. 镜像类型

| 类型 | 说明 | 适用 |
|---|---|---|
| 离线安装 DMG | 无需网络 | 常规实机，推荐 |
| 在线安装版 | 安装时联网下载 | 想省下载带宽（但无网卡驱动时会卡住） |
| ISO 离线版 | 给虚拟机用 | VMware/PVE/ESXi |
| VM / PVE 懒人包 | 已装好或一键启动 | 只想快速跑起来 |
| RDR / PHD 恢复版 | R-Drive Image / Paragon 恢复 | 快速部署多台 |

## 3. 写入 U 盘

1. balenaEtcher → 「从文件烧录」→ 选 DMG/ISO/CDR/IMG。
2. 选目标 USB → 现在烧录 → 自动校验。
3. `.rar` 需先解压；文件名含 `part*` 时必须下载全部 part。
4. **提示「校验失败」通常是正常的**——Etcher 无法自动拔插读取导致误报，镜像多半已写好。

## 4. EFI 从哪来（三条路）

### 4.1 方式一：RapidEFI（最快）

按平台与设备选择后一键生成，把生成的 `EFI` 文件夹覆盖到 U 盘 ESP 分区。

> **生成的是通用骨架，不能当成品用**：三码是公共的、USB 未定制、声卡 `layout-id` 是猜的。装完必须按 0x6~0xA 逐项完善。

### 4.2 方式二：抄现成 EFI

按主板/笔记本型号去 GitHub 搜 `型号 + Hackintosh`，优先选最近 6 个月内更新的仓库。参考 `gpu-drivers.md` 的「三对」原则。

拿到后必须做四件事：**换三码、删不用的 kext、改 `alcid`、禁用对方的 USB 定制**。

### 4.3 方式三：手工构建（最可控）

| 步骤 | 做什么 |
|---|---|
| ① 下载 OpenCore | OpenCorePkg Releases 的 `OpenCore-1.0.x-RELEASE.zip` |
| ② 取骨架 | 解压得到 `BOOT/BOOTx64.efi`、`OC/OpenCore.efi`、`OC/Drivers/`、`OC/Kexts/`、`OC/ACPI/`、`OC/Resources/` |
| ③ 放驱动 | `Drivers/` 至少要有 `OpenRuntime.efi` + `HfsPlus.efi`（或 `OpenHfsPlus.efi`，二选一） |
| ④ 放 kext | 必装 `Lilu`、`VirtualSMC`（笔记本加 `SMCBatteryManager`/`SMCProcessor`/`SMCSuperIO`） |
| ⑤ 放 SSDT | 用 SSDTTime 生成 `SSDT-PLUG`、`SSDT-EC-USBX`、`SSDT-AWAC` 等放进 `ACPI/` |
| ⑥ 改 config | 用 `Docs/Sample.plist` 做底，按 `config-reference.md` 逐节改 |
| ⑦ 校验 | `ocvalidate config.plist` 必须无报错 |

> Sample.plist 的占位值（机型为空、kext 列表为空）直接用必然卡代码，第 ⑥ 步不能跳。

## 5. 把 EFI 放进 ESP 分区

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

**常见错误**

| 现象 | 原因 |
|---|---|
| 目录变成 `EFI/EFI/OC` | 多套了一层，OC 找不到 `OC/config.plist` |
| 复制到一半空间不足 | ESP 太小，删掉没用的 `Resources`（几百 MB） |
| 复制后仍进不去 OC | `BOOTx64.efi` 没放，或 BIOS 里选了 Legacy 启动项 |
| 提示「EFI 上的可用空间不足」 | 见 `troubleshooting.md` QA-18 |

## 6. 开装前检查清单

- [ ] BIOS：Secure Boot 关、CSM 关、AHCI、Above 4G 开、CFG Lock 关（或已加 quirk）、VT-d 关（或 `DisableIoMapper`）
- [ ] U 盘：镜像已写入，`EFI/OC/config.plist` 与 `EFI/BOOT/BOOTx64.efi` 都在
- [ ] config：`ocvalidate` 无报错；`ScanPolicy = 0`；`SecureBootModel = Disabled`；`boot-args` 带 `-v`
- [ ] kext：`Lilu` 在第一，显卡方案只启用一个
- [ ] 机型与三码：`SystemProductName` 已填，序列号本机生成
- [ ] 备份：目标盘数据已备份，装双系统时 **Windows 盘数据线已物理拔掉**
- [ ] U 盘里另存一份「能启动的 EFI」备份

## 7. 安装

### 7.1 从 U 盘启动

1. 插 U 盘，**优先主板后置 USB 2.0 接口**（前面板与部分 3.x 接口在引导阶段会掉盘）。
2. 启动热键：华硕 `F8`、微星 `F11`、技嘉 `F12`、华擎 `F11`、联想 `F12`、戴尔 `F12`、惠普 `F9`。
3. 选带 **UEFI** 前缀的 U 盘项，不要选 Legacy。
4. 进 OC 界面选 **Install macOS xxx**（在线版是 `macOS Base System`）。

| 现象 | 说明 |
|---|---|
| 黑底白字一堆条目 | 正常，这是 OC 选择器 |
| 只有 `OpenShell` / `Reset NVRAM` | 没扫到安装盘 → 查 `ScanPolicy=0`、`HFSPlus.efi` 是否加载 |
| 直接进 Windows | 启动顺序没改，或选了非 UEFI 项 |

第一次启动建议保留 `-v`，卡住能看到卡在哪一行。

### 7.2 进安装器

进度条走完 → 选「简体中文」→ 进入「macOS 实用工具」。因磁盘未格式化，先点 **磁盘工具 → 继续**。

进不去图形界面（黑屏/花屏）的常见原因：核显 `ig-platform-id` 不对（显存 7MB 或黑屏）、AMD 缺 `agdpmod=pikera`、笔记本没屏蔽独显（先用 `-wegnoegpu` 跑起来）。

### 7.3 抹盘

选中目标磁盘 → 「抹除」→ 输入英文名称，**格式 APFS、方案 GUID 分区图，不要改** → 抹掉 → 完成 → 关闭磁盘工具。

### 7.4 安装 macOS

1. 实用工具窗口选 **安装 macOS xxx** → 继续 → 再继续。
2. 同意许可协议。
3. **先选中刚抹好的磁盘**（不选中「继续」不亮）。
4. 拷贝文件，显示的时间是估算，U 盘慢时一两个小时也正常。
5. **安装器会自动重启，这是正常的**。重启后 OC 菜单多出 `macOS Installer`，**必须选它**继续第二阶段；选回 U 盘安装项会从头再来。
6. 第二阶段同样跑码 → 进度条 → 可能再重启 1~2 次，每次选新出现的安装项或硬盘上的 macOS 条目。
7. 若最后重启后进度条卡 1/3 超过 20 分钟且硬盘灯不闪：先在 OC 菜单 `Reset NVRAM`，然后**直接选硬盘上的 macOS 卷**，不要选剩下的安装项。

> 卡在 `AppleACPICPU`、`apfs_module_start`、`[EB|#LOG:EXITBS:START]` 属于引导配置问题，不是安装步骤问题，查 `troubleshooting.md`。

### 7.5 首次进入系统

原则：**尽量少开服务**，减少首启卡顿，也少踩 iCloud 的坑。

国家/地区 → 语言输入法（默认）→ 辅助功能（「以后」）→ 数据与隐私（继续）→ 迁移助理（「以后」）→ Apple 账户（「稍后设置」→「跳过」）→ 创建本地账户（**用户名纯英文字符**）→ 服务定位（「不使用」）→ 时区（选中国城市）→ 分析（取消「与 Apple 共享」）→ 屏幕使用时间（「稍后设置」）→ 外观。

刚进桌面会明显卡顿；核显显存小时动态壁纸可能永远加载不出来（一直白屏），直接换静态壁纸即可，不用等。

## 8. 安装阶段的「假故障」

| 现象 | 真实原因 | 处理 |
|---|---|---|
| 提示「应用程序副本已损坏」 | 证书过期（多为旧镜像） | 断网装，或把系统时间改到镜像发布年份 |
| 提示需要联网才能安装 | 在线版镜像但没网卡驱动 | 换离线版，或先解决网卡驱动 |
| 进度条卡最后 1 分钟很久 | 正常，在写系统卷 | 等，别断电 |
| 重启后又是安装界面 | 选错启动项 | 选 `macOS Installer` 或硬盘条目 |
| 装完进系统黑屏只有鼠标 | 显卡加速未生效 | 查 `gpu-drivers.md`，核显先用 `-igfxvesa` 验证 |
| 装完没有 Wi-Fi | 网卡未驱动 | 查 `network-audio.md`，注意 kext 与系统版本对应 |
| 装完能进但一睡就醒 | USB 未定制 | 查 `usb-ssdt.md`，先做端口映射 |

## 9. 装完之后该读哪几章

| 需求 | 参考 |
|---|---|
| 显卡加速、多屏、硬解 | `gpu-drivers.md` |
| Wi-Fi / 蓝牙 / AirDrop | `network-audio.md` |
| 声音 | `network-audio.md` |
| SSDT、CPU 变频 | `usb-ssdt.md` |
| USB 端口 | `usb-ssdt.md` |
| 笔记本电池/亮度/触摸板/独显 | `laptop.md` |
| HiDPI、硬解验证、跑分、OTA、备份 | `optimization.md` |
| 配置项含义 | `config-reference.md` |
| 升级前准备、Tahoe 避坑、iServices | `field-notes.md` |
