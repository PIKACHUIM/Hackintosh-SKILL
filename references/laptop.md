# 笔记本专项

台式机装完能进系统就算成功一半，笔记本不算。**笔记本有一半的功夫在装完之后**：电池、亮度、触摸板、键盘热键、独显屏蔽、合盖睡眠，任何一项没做，日常用起来都别扭。

本章只讲笔记本多出来的部分，通用内容（显卡/网卡/声卡/USB/SSDT 基础）见对应文件。

## 0. 与台式机的六个差别

| 项目 | 台式机 | 笔记本 |
|---|---|---|
| 电池 | 无 | 需 `SMCBatteryManager` + 电池补丁 |
| 屏幕 | 外接，亮度由显示器控制 | 内屏需 `SSDT-PNLF` 才能调亮度 |
| 输入 | USB 键鼠免驱 | PS/2 或 I2C，需 `VoodooPS2` / `VoodooI2C` |
| 显卡 | 一张卡 | 核显 + 独显（Optimus），独显通常要屏蔽 |
| 睡眠 | 手动 | 合盖即睡，唤醒源更多（USB/网卡/蓝牙/盖子） |
| 功耗 | 插电不在意 | 续航直接决定能不能用 |

## 1. 必备 kext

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

## 2. 电池电量

**症状**：没有电池图标、一直「正在计算剩余时间」、显示 0%、插拔电源无反应。

1. 确认 `SMCBatteryManager.kext` 已加载——它在 `VirtualSMC.kext/Contents/PlugIns/` 里，**用 PlugIns 下那份**，不要单独下载旧版。
2. 真 EC 存在但名字不是 `EC` 的，加重命名 `EC0 → EC` / `H_EC → EC`，再配 `SSDT-EC`（笔记本版保留真 EC）。
3. 仍不显示 → 需要**机型专属电池补丁**（`SSDT-BAT` / `SSDT-BATX`）：把厂商自定义的 `_BST`/`_BIF` 字段翻译成苹果认识的格式。ThinkPad、小米、华为、机械革命都有现成模板，按自己 DSDT 路径改。
4. 验证：

```bash
ioreg -rn AppleSmartBattery | grep -E "CycleCount|DesignCapacity|MaxCapacity|ExternalConnected"
```

能读到循环次数和设计容量说明生效。

> 常见坑：电池补丁和 `SMCBatteryManager` 缺一不可。只装 kext 不打补丁，通常只能看到「电池 0%」。

## 3. 亮度调节

**症状**：亮度条拖动无效、快捷键没反应、重启后亮度不保存、最低亮度直接黑屏。

1. 加 `SSDT-PNLF`（Coffee Lake 及更新用 `SSDT-PNLF-CFL`），前提是显卡已驱动、`WhateverGreen` 已加载。
2. 快捷键不生效：在 `VoodooPS2Keyboard` 里映射亮度键，或「系统设置 → 键盘 → 快捷键 → 显示器」手动绑定。
3. 重启后亮度不保存：加 `SSDT-ALS0`。
4. 拖到最低就黑屏：在核显 DeviceProperties 加 `enable-backlight-registers-fix`，或 boot-args `-igfxblr`。
5. 验证：

```bash
ioreg -l | grep -i "AppleBacklightDisplay"
```

> 用 WhateverXe 的 Xe 机器，背光同样需要 `SSDT-PNLF`，但不能再加载 WhateverGreen。

## 4. I2C 触摸板

最容易卡住的一项。

**判断类型**

| ACPI / 设备管理器里 | 用哪个 |
|---|---|
| `PS2` | `VoodooPS2Controller`（简单，手势少） |
| `I2C HID` / `Microsoft HID-compliant touch pad` | `VoodooI2C` 系列 |
| Synaptics 走 SMBus | `VoodooRMI` |

**I2C 配置顺序**

1. kext：`VoodooI2C` + `VoodooI2CHID`（或厂商插件 `VoodooI2CSynaptics` / `VoodooI2CELAN` / `VoodooI2CAtmelMXT`）。
2. ACPI：`SSDT-GPI0`（提供中断引脚）+ `SSDT-XOSI`，并启用 `_OSI → XOSI` 重命名。
3. `VoodooI2C` 需要知道 GPIO 引脚，属性形如 `gpio-pin = 0x00000023`；不填就走轮询（能用但费电、手势少）。
4. 触摸板不响应但键盘正常：先试 `force-polling`（属性或 `ForcePolling`），能用了再回头修中断。
5. 部分机型需要 `SSDT-SSCN` 修轮询失败（如 Dell Latitude 3400，IRQ 0x33 大于 2F 且 `i2cAddress 0x2c` 缺 SSCN）。
6. 验证：

```bash
ioreg -l | grep -i VoodooI2C
log show --last 2m | grep -i voodooi2c
```

> 经验：**先把键盘搞定再搞触摸板**。触摸板调不通时至少保证键盘 + 外接鼠标能用，否则机器等于砖。

## 5. 键盘与热键

| 问题 | 处理 |
|---|---|
| 键盘完全无反应 | 确认 PS/2 还是 I2C；PS/2 用 `VoodooPS2Controller` 并启用 `VoodooPS2Keyboard` |
| 键位错乱（`\` 与 `` ` `` 互换） | 系统设置改键盘类型，或 `VoodooPS2Keyboard` 换布局 |
| 亮度/音量快捷键无效 | `SSDT-PNLF` + 快捷键绑定；音量键需要 AppleALC 正常 |
| Fn 键全部失效 | 部分机型需厂商专属 SSDT，或在 BIOS 切换 Fn Lock |
| ThinkPad 小红点/三键 | `VoodooPS2` + `SSDT-Thinkpad_Clickpad`，TrackPoint 需单独启用 |
| 指纹导致登录卡死 | 加 `NoTouchID.kext` |

## 6. 屏蔽独显（Optimus）

绝大多数笔记本的 NVIDIA 独显在 macOS 下**既不能输出也不能加速**，还会带来持续耗电、睡醒黑屏、发热。

| 方式 | 效果 | 建议 |
|---|---|---|
| `-wegnoegpu` | 系统忽略独显，ACPI 层没断电 | 临时方案，装系统阶段够用 |
| `DeviceProperties` 加 `disable-external-gpu` | 同上 | 临时方案 |
| **`SSDT-dGPU-Off`（调用 `_OFF`）** | ACPI 层真正断电，唤醒后不易复活 | **推荐** |
| BIOS 关闭独显 / MUX 切核显 | 最彻底 | 有选项优先用 |

写 `SSDT-dGPU-Off` 的关键：把 DSDT 里现成的 `_OFF` 方法挪到独显真实路径（如 `_SB.PCI0.PEG0.PEGP`）下。OC-little 有模板，改路径即可。

验证：

```bash
system_profiler SPDisplaysDataType
ioreg -l | grep -i "PEGP"
```

独显不应出现在 PCI 列表里，或显示为未供电。

## 7. 合盖与睡眠

笔记本睡眠比台式机多三个变量：盖子、电池、外接显示。

1. **先完成 USB 定制**——**80% 的睡眠秒醒都是 USB 引起的**。
2. 合盖不睡 / 合盖就醒：加 `SSDT-LIDpatch`，确认 `_LID` 返回正确。
3. 睡下立刻醒：查唤醒源（见 `field-notes.md` 经验-04），常见是 `XHC`（USB）、`GLAN`（网卡）、蓝牙。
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

## 8. 续航与功耗

1. 确认 `SSDT-PLUG` 生效（`ioreg -l | grep plugin-type` 为 1），否则 CPU 一直跑高频。
2. 确认 BIOS 的 CFG Lock 已关，或 `AppleXcpmCfgLock` 已启用。
3. 看空闲功耗：

```bash
sudo powermetrics --samplers cpu_power,gpu_power -i 2000 -n 3
```

空闲应降到个位数瓦；一直 15W 以上说明变频没生效。

4. 想进一步省电：`CPUFriend` + 用 `CPUFriendFriend` 生成 `CPUFriendDataProvider`，按机型调频点。
5. 关掉不用的后台：Spotlight 索引（对机械盘可排除）、`tcpkeepalive`、iCloud 同步大文件。
6. 电池健康：`ioreg -rn AppleSmartBattery | grep -E "CycleCount|DesignCapacity"`。

## 9. 机型系列经验

| 系列 | 常见坑 | 备注 |
|---|---|---|
| ThinkPad（T/X/P） | 电池补丁、ClickPad、TrackPoint、指纹 | 社区 EFI 最全，优先找同型号 |
| 小米 Air/Pro | 触摸板 I2C、键盘背光、Wi-Fi 白名单 | 需按型号找 DSDT |
| 华为 MateBook | 触摸板、指纹、电源键 | 部分机型核显 ID 需特殊配置 |
| 戴尔 XPS | 4K 屏缩放、雷电、睡眠 | **雷电基本无解**，别指望 |
| 联想小新/拯救者 | 独显屏蔽、混合输出 | 优先屏蔽独显走核显 |
| 神舟/机械革命（同方模具） | 电池、音效、Fn 键 | 模具通用，可跨型号参考 |

## 10. 验收清单

装完逐项打勾，全部通过才算「能日常用」：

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
