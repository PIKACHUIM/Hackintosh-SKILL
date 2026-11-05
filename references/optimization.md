# 验收、优化、主题与虚拟机

## 一、验收：装完先生看这四项

### 1.1 性能与功耗

| 工具 | 用途 | 说明 |
|---|---|---|
| `powermetrics`（系统自带） | CPU/GPU 频率、功耗、温度 | 最可靠 |
| Stats | 菜单栏监控 | 免费开源，替代 iStat |
| HWMonitorSMC2 | 传感器读数 | 配合 VirtualSMC 传感器插件 |
| Intel Power Gadget | 老牌工具 | **已停止维护**，新系统可能装不上，仅作参考 |

```bash
# CPU / GPU 功耗与频率（每 2 秒一次，共 3 次）
sudo powermetrics --samplers cpu_power,gpu_power -i 2000 -n 3

# 只看频率与负载
sudo powermetrics --samplers cpu_power -i 1000 -n 1 | grep -E "freq|PkgWatt"
```

判读：

- **正常**：空闲降到 0.8~1.0GHz，功耗个位数瓦；高负载能到睿频上限。
- **异常**：频率钉在基频或最高频 → 电源管理没生效，查 `SSDT-PLUG`、CFG Lock、`AppleXcpmCfgLock`。
- **异常**：待机 60℃+ → 检查风扇曲线（部分机型需 `SMCProcessor`/`SMCSuperIO`）或散热。

### 1.2 硬件加速

Hackintool → System 页：**VDA Decoder** 应为 `Fully Supported`；**Metal** 应显示显卡名而不是 `Not Supported`。

```bash
system_profiler SPDisplaysDataType | grep -E "Chipset|Metal|VRAM"
ioreg -l | grep -i "IOAccelerator" | head -5
```

### 1.3 视频编解码

VideoProc Converter（免费版够用）→ `Setting → Options`：H.264 与 HEVC 都应显示绿色 `Available`。

只支持 H.264、HEVC 不可用：核显没加速或机型不匹配；`VideoToolbox` 相关问题可换 `MacPro7,1` 试。

> macOS 26 起对老 GPU 的编码器支持进一步收紧，实测以系统版本为准。

### 1.4 跑分

- **Geekbench 6**：与同型号白果对比，差距 **20% 以上**才算异常。
- **Cinebench R23**：看持续性能释放（散热与功耗墙）。
- **Blackmagic Disk Speed Test**：NVMe 应在 1500MB/s 以上（PCIe 3.0 ×4）。

分数偏低常见原因：电源管理未生效、内存没开 XMP、温度墙、`WhateverGreen` 未加载导致无加速。

## 二、HiDPI

1080P/2K 屏开 HiDPI 字体更细腻，代价是显存与一点性能。

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/xzhih/one-key-hidpi/master/hidpi.sh)"
```

- 按提示选显示器与目标分辨率，重启生效。
- 恢复：重跑脚本选「关闭 HiDPI」，或恢复模式删 `/Library/Displays` 下的覆盖文件。
- **4K 屏一般不需要**，系统本身就在 2x 渲染，开了反而可能糊。

## 三、启动速度

| 做法 | 效果 |
|---|---|
| 稳定后删掉 `-v` | 不显示跑码，体感快很多 |
| `Timeout` 设 3~5 秒 | 不用每次等选择器 |
| `HideAuxiliary` 隐藏 Recovery/NVRAM 项 | 界面干净，误选概率低 |
| 精简 kext（删不用的网卡/声卡/输入驱动） | 减少加载时间与冲突面 |
| 关闭不必要的登录项 | 系统设置 → 通用 → 登录项 |

> 别为了好看牺牲可恢复性：Recovery 和 Reset NVRAM 建议保留（隐藏即可，按空格能调出）。

## 四、系统更新与 OTA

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

## 五、备份与迁移

| 场景 | 做法 |
|---|---|
| EFI 备份 | 每次改配置前把整个 `EFI` 复制到 U 盘/网盘，命名带日期 |
| 系统备份 | Time Machine 可用，但**恢复到新盘后需重新放 EFI** |
| 迁移到新硬盘 | 用「迁移助理」或 Time Machine；新盘要先建 ESP 并放 EFI |
| 换机型 / 换 SMBIOS | 改完先 `Reset NVRAM`，登录 iCloud 前确认三码 |
| 想彻底重来 | 保留 EFI，重装系统即可；黑果 90% 的问题在 EFI 而不在系统 |

> 最有用的一条：**U 盘里永远留一份「已知能启动」的 EFI**。系统崩了、配置改错了，插上 U 盘就能进系统改回来。

## 六、主题与启动项

### 6.1 启用 OpenCanopy 图形界面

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

### 6.2 自定义 Windows 启动图标

1. 准备 `.icns` 图标，如 `Windows11.icns`。
2. 在 Windows 的 EFI 分区 `EFI/Microsoft/Boot/` 下新建文本文件，内容 `Windows11:Windows`（格式 `图标文件名:原有类型`）。
3. 把该文件**重命名为 `.contentFlavour`**（没有 `.txt` 后缀）。
4. 图标也放同级目录，重启后 OC 自动读取。

### 6.3 隐藏 / 固定启动项

- 临时：OC 界面按 `Space` 切换辅助条目（需 `HideAuxiliary = True`）。
- 永久：调整 `ScanPolicy`，或用 `Entries` 的忽略规则。
- 固定默认启动项：`AllowSetDefault = True`，在界面选中目标项按 `Ctrl + Enter`。

## 七、虚拟机方案

三条路：VMware（Windows 宿主机最省事）、PVE、ESXi。**没有硬件直通就只有软件渲染**，性能注定有限，别指望剪视频。

### 7.1 VMware

**所需文件**

| 文件 | 作用 |
|---|---|
| `Install_macOS_Sequoia_15.0.iso` | 镜像（约 16GB） |
| `VMware_17.6.1-xxxx_Setup.exe` | VMware Pro 17（17.5.2 起个人免费） |
| `unlocker427.zip` | 让 VMware 支持引导 macOS |
| `darwin12.0.5.iso` | VMware Tools（提升显存、支持拖拽与自适应分辨率） |

**步骤**

1. 管理员身份装 VMware，路径避开中文。
2. 解压 unlocker → `windows` 文件夹 → 管理员运行 `unlock.exe` → 出现 `Patching Complete!` 即成功。
3. 任务管理器 → 服务，重启 `VM` 开头的服务。
4. 新建虚拟机：**典型** → **稍后安装操作系统** → `Apple macOS` / `macOS 15`。**没有 Apple macOS 选项 = unlocker 没生效。**
5. 磁盘 80G 改 100G 以上，勾选「将虚拟磁盘存储为单个文件」。
6. 自定义硬件：内存 4G 起步（建议 8G，越大越流畅但宿主机越卡）；CD/DVD 选安装 ISO。
7. 开机安装，流程与实机一致（抹盘 → 安装 → 多阶段重启）。
8. 装完关机，把 CD/DVD 换成 `darwin12.0.5.iso`，开机后安装 VMware Tools。提示「系统扩展已被阻止」→ 去隐私与安全性点允许并输密码；提示重启就重启，提示失败就再装一次。
9. 装完显存从 3MB 提到 128MB。仍卡就关掉系统动画特效。
10. 最后取消 CD/DVD 的「启动时连接」，否则每次开机都挂这个 ISO。

**限制**：无 GPU 直通 → 无 Metal 硬件加速；显存 128MB 是上限；动态壁纸基本别想。

### 7.2 PVE / ESXi

适合有服务器、需长期跑多台 macOS 的场景，核心是**显卡直通 + OpenCore 引导**：

- CPU 需开启 VT-x/VT-d（与实机安装要求相反，虚拟化场景要开）
- 需隐藏虚拟化特征（`hypervisor=0` 类参数）
- 直通显卡需正确的 ACS 与 IOMMU 分组
- ESXi 8.0 需关闭 UEFI 安全启动
