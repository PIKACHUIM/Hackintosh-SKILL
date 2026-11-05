# USB 定制与 SSDT 定制

## 一、USB 定制（必做）

不做会导致：睡眠秒醒、蓝牙失效、USB 掉线、部分接口不工作。**推荐在 Windows 下用 USBToolBox 做**。

### 1.1 准备

- USBToolBox 工具（Windows `.exe`）
- `USBToolBox.kext`
- 一个 USB 2.0 设备（鼠标/旧 U 盘）+ 一个 USB 3.0 设备（U 盘）

### 1.2 步骤

1. Windows 下运行 `Windows.exe`。
2. 输入 `D` 回车，进入端口探测。
3. USB 2.0 设备依次插**所有**物理接口（含 Type-C），每口停 5 秒。
4. USB 3.0 设备依次插所有 3.0/Type-C 接口，每口停 5 秒；**Type-C 正反各插一次**。
5. `B` 返回 → `S` 查看已识别端口 → `K` 导出 `UTBMap.kext`。

### 1.3 安装

1. `UTBMap.kext` + `USBToolBox.kext` 放进 `EFI/OC/Kexts`。
2. `Kernel → Add` 添加两个。
3. **`Kernel → Quirks → XhciPortLimit = False`**（端口已固定，必须关闭）。
4. 重启，用 Hackintool 的 USB 页验证：USB2 显示 `HSxx`，USB3 显示 `SSxx`，多余端口消失。

### 1.4 坑

| 现象 | 处理 |
|---|---|
| 定制后卡 APFS 进不去 | 某接口（常见 ASMedia ASM1142）兼容问题 → 定制时对该口选「I 忽略」 |
| USB3.1 一体接口不工作 | 用 `SSDT-USB3-1-XHC2.aml` |
| 400 系主板 USB3 异常 | 加 `XHCI-unsupported.kext` |
| 蓝牙时好时坏 | 蓝牙走 USB，先确认对应端口已正确映射 |
| Big Sur 11.3+ 定制后仍失效 | `XhciPortLimit` 在该版本后失效，必须在 Windows 下重新定制 |
| 键鼠在安装器里失效 | PS/2 键鼠加 `VoodooPS2Controller`；USB 键鼠查端口映射 |

## 二、SSDT 定制

### 2.1 三个前提概念

**ACPI 表的分层**

| 表 | 数量 | 作用 |
|---|---|---|
| `DSDT` | 1 | 主板硬件完整描述：CPU、PCI、EC、电池、背光、`_PTS`/`_WAK` |
| `SSDT` | 多个 | 固件自带的补充表，也可由我们注入 |
| 其他 | 多个 | `FACP`、`APIC`、`DMAR`、`HPET`、`MCFG`，一般不改 |

固件里的表是给 Windows 写的，所以常出现「设备名不一样、缺方法、路径不同」——这就是要打 SSDT 的原因。

**热补丁（Hot Patch）**

老做法是改 DSDT 整体替换（Clover 时代），升级 BIOS 就全废，还会影响 Windows。现在统一用热补丁，DSDT 一个字节都不动：

1. **重命名（Rename）**：`ACPI → Patch` 把名字改掉，如 `_OSI → XOSI`、`EC0 → EC`、`_PRW → XPRW`。
2. **注入（Add）**：加自己的 SSDT，定义新名字对应的设备/方法，接管原逻辑。

好处：可逆、升级 BIOS 不失效、不影响双系统。

**什么时候不需要 SSDT**

台式机 + 原生 CPU + 免驱显卡，很多时候一个都不需要。只有出现症状才针对性加：

| 症状 | 需要 |
|---|---|
| CPU 频率锁死、跑分偏低 | `SSDT-PLUG` |
| 睡眠秒醒 | `SSDT-GPRW`/`UPRW`、`SSDT-PTSWAK` |
| 300 系装完变自检循环 | `SSDT-AWAC`/`SSDT-RTC0` |
| NVRAM 存不住（`boot-args` 每次回默认） | `SSDT-PMC` |
| 笔记本没电池图标 / 亮度不能调 / 触摸板不动 | 对应 SSDT（见 `laptop.md`） |
| USB 端口异常、X79/X99 的 IRQ 冲突 | `SSDT-EC-USBX`、`SSDT-HPET` |

**不要一次性全塞进去**，每加一个都要能说清「它解决什么」。

### 2.2 工具

| 工具 | 用途 |
|---|---|
| **SSDTTime** | 自动生成常用 SSDT（首选），需 Python 3 |
| **MaciASL** | 查看/编辑/编译 ASL |
| `iasl` | 编译器/反编译器，随 MaciASL 或 ACPICA |
| ProperTree | 编辑 config，`OC Snapshot` 可自动扫描 ACPI 目录 |
| Hackintool | 查 PCI 路径、ACPI、设备信息 |
| OC-little | 中文 SSDT 补丁合集与模板 |

### 2.3 提取本机 ACPI（四种方法）

**① OpenCore SysReport（当前推荐）**

必须用 **DEBUG 版 OpenCore**（RELEASE 没有此功能）：

1. 下载 `OpenCore-x.x.x-DEBUG.zip`。
2. 替换四个文件：`EFI/BOOT/BOOTx64.efi`、`EFI/OC/Bootstrap/Bootstrap.efi`、`EFI/OC/Drivers/OpenRuntime.efi`、`EFI/OC/OpenCore.efi`。
3. `Misc → Debug → SysReport = true`。
4. 用它启动，**停在选择器不要选系统**，直接关机。
5. 挂载 EFI，`EFI/SysReport/` 下有 `ACPI/`（`DSDT.aml`、`SSDT-*.aml`）、`Audio/`（需 AudioDxe.efi）、`CPU/`、`PCI/`。
6. 用完换回 RELEASE，`SysReport = false`。

> SysReport 导出的是**经过 OpenCore 补丁后**的 ACPI。要手写 SSDT（比如改 `_OFF` 路径）时，更推荐 `acpidump.efi` 或 Linux 的原始固件表——否则会被重命名后的名字误导（`GFX0` 已变 `IGPU`）。

**② SSDTTime Dump DSDT**

Windows：装 Python 3（勾 Add to PATH）→ 双击 `SSDTTime.bat` → 输入 `P` → `Results/DSDT.aml`。
macOS：`python3 SSDTTime.py` → `P`。
Linux 也可直接从 sysfs 拷：

```bash
mkdir -p ~/acpi && sudo cp -R /sys/firmware/acpi/tables/* ~/acpi/
sudo chmod -R 755 ~/acpi
cd ~/acpi && for f in DSDT SSDT*; do mv "$f" "$f.aml" 2>/dev/null; done
```

**③ Clover F4（仅兜底）**：Clover 界面按 F4（笔记本 Fn+F4），落在 `EFI/Clover/ACPI/origin`。现在不推荐——Clover 会注入 Fix，导出的表可能已被改过。

**④ acpidump.efi**：UEFI 层原始表，适合要对比/手写时用。

### 2.4 反编译

```bash
iasl -da -dl *.aml
# -da 反编译所有表，-dl 生成混合 ASL/AML 列表
```

批量反编译能自动处理表间依赖，比逐个用 MaciASL 打开错误更少。

### 2.5 按平台选 SSDT

**Intel 台式机（8~10 代，最典型）**

| SSDT | 必要性 | 说明 |
|---|---|---|
| `SSDT-PLUG` | 必需 | CPU 电源管理，路径通常 `\_PR.CPU0` |
| `SSDT-EC-USBX` | 必需 | 虚拟 EC + USB 供电属性 |
| `SSDT-AWAC` / `SSDT-RTC0` | 300/400 系必需 | 修 AWAC 时钟 |
| `SSDT-PMC` | 300 系必需 | 启用原生 NVRAM |
| `SSDT-HPET` | 少数主板 | 修 IRQ 冲突（配合 Rename） |
| `SSDT-RHUB` | 400 系部分主板 | USB 端口重建 |

**Intel 11 代及更新 / 大小核**

在上面基础上：`SSDT-PLUG` 换成适配新 `Processor` 路径的版本（SSDTTime 按 DSDT 生成）；12~14 代加 `CpuTopologyRebuild.kext`（是 kext，不是 SSDT）+ `ProvideCurrentCpuInfo`。`SSDT-CPUR` 是 AMD B550/A520 用的，**Intel 不要混用**。

**笔记本**：另需 `SSDT-PNLF`（CFL 平台用 `-CFL` 版）、`SSDT-GPI0`、`SSDT-XOSI`、`SSDT-dGPU-Off`、`SSDT-PTSWAK`/`GPRW`、`SSDT-BAT`/`BATX`、`SSDT-ALS0`、`SSDT-Thinkpad_Clickpad`。详见 `laptop.md`。

**AMD / HEDT**：Ryzen B550/A520 用 `SSDT-CPUR`（X570 及更老不要用）；电源管理用 Ryzen 专用 `SSDT-PLUG`；X79/X99/X299 用 `SSDT-UNC`（禁用未用 PCI 设备防 panic）、`SSDT-HPET`、可能需要 `SSDT-RTC0-RANGE`。

### 2.6 ACPI Patch（重命名）速查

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

> 字节序是 ASCII 十六进制，**不是倒序**。改完务必 `ocvalidate` 并先备份——重命名错了会直接卡开机。

### 2.7 安装到 OpenCore

1. `.aml` 复制到 `EFI/OC/ACPI/`。
2. `ACPI → Add` 逐条添加（ProperTree 的 `OC Snapshot` 可自动扫描目录生成）。
3. 推荐顺序：`PLUG → EC/USBX → AWAC/RTC → PMC → HPET → PNLF/XOSI → 其他`。顺序错一般不崩，但排错更难定位。
4. 有 Rename 的补丁，必须在 `ACPI → Patch` 里同步启用。
5. `ocvalidate EFI/OC/config.plist`。

### 2.8 验证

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

Hackintool 的 `ACPI` 页签可直接看注入了哪些表、是否生效。

### 2.9 排错

| 现象 | 原因 | 处理 |
|---|---|---|
| SSDT「加了但没反应」 | 只放了 `.aml`，漏了配套 Rename | 检查 `ACPI → Patch` 是否启用 |
| 加 SSDT 后开机卡代码 | 设备路径错 / 语法错 | 移除最近加的；MaciASL 编译看 0 Errors |
| `ACPI Error: AE_NOT_FOUND` | `External` 引用的对象不存在 | 核对 DSDT 真实路径 |
| CPU 频率仍锁死 | `SSDT-PLUG` 路径不对，或 CFG Lock 未解 | SSDTTime 重新生成；检查 `AppleXcpmCfgLock` |
| 电池不显示 | 缺 `SMCBatteryManager` 或电池补丁 | 见 `laptop.md` |
| 睡眠秒醒 | 缺 `GPRW/UPRW` 或 USB 未定制 | 先做 USB 定制，再看唤醒源 |
| 双系统 Windows 异常 | 重命名补丁作用到 Windows | 确认没有改 DSDT 本体（热补丁默认只对 macOS 生效） |
| 升级 BIOS 后失效 | 用了整体替换 DSDT 的老方案 | 改用热补丁 |

**回滚**：把该条 `Enabled` 改 false 即可，不用删文件。

### 2.9b 五个常见误区

1. **「SSDT 越多越完美」**——错，每多一个就多一个冲突点。
2. **「抄别人的 SSDT 就能用」**——路径、`Processor` 名、`_OFF` 位置都不同，抄了大概率无效甚至开不了机。
3. **「只放 aml 不加重命名」**——HPET、XOSI、PRW 都是成对的，缺一半等于没做。
4. **「改 DSDT 一起替换」**——老方案，升级 BIOS 就废，还影响 Windows。
5. **「装完不验证」**——`ioreg`、`pmset`、`powermetrics` 三条能验证 90%。

### 2.10 常见 SSDT 用途速查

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
