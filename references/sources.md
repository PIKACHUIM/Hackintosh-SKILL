# 出处、许可与资源

## 1. 内容出处

| 项 | 内容 |
|---|---|
| 标题 | 黑果教程和资源下载和常见问题(FAQ) |
| 主线地址 | https://record.pika.net.cn/blog/hackintosh-tutorials |
| 原始发布 | https://coding.pika.net.cn/index.php/archives/531/ |
| 作者 | 皮卡丘（PIKACHUIM）、鹰击长空 |
| 引用源 | 黑果屋 imacos.top、黑果星球 heipg.cn、果里果气黑果、国光的黑果教程 apple.sqlsec.com、OpenCore Install Guide dortania.github.io |
| 内容许可 | **CC BY-NC-SA 4.0** |

**使用限制**：不得用于商业行为；共享、演绎、转载时必须保留署名与原链接。本技能是该文章的演绎作品，同受此协议约束。团队内部技术共享符合「非商业」范畴，**不得对外售卖或用于商业交付**。

> 本仓库的代码部分（脚本、构建配置等）采用 AGPL-3.0；内容部分（Markdown 文档）沿用 CC BY-NC-SA 4.0。两者互不影响。

## 2. 章节索引

| 章节 | 主题 | 本站对应文件 |
|---|---|---|
| 0x1 | 硬件兼容与版本选择 | `compatibility.md` |
| 0x2 | 镜像与工具下载 | 本文件 §4、§5 |
| 0x3 | 安装准备（BIOS/写盘/EFI） | `install-flow.md` |
| 0x4 | 实机部署安装 | `install-flow.md` |
| 0x5 | OCLP-Mod 补丁 | `community-drivers.md` §8 |
| 0x6 | 驱动显卡 | `gpu-drivers.md` |
| 0x7 | 驱动网卡蓝牙 | `network-audio.md` §1 |
| 0x8 | 驱动声卡 | `network-audio.md` §2 |
| 0x9 | 定制 SSDT | `usb-ssdt.md` §2 |
| 0xA | 定制 USB | `usb-ssdt.md` §1 |
| 0xB | 虚拟机（VMware/PVE/ESXi） | `optimization.md` §7 |
| 0xC | 实用优化 | `optimization.md` §1~§5 |
| 0xD | 主题与启动项 | `optimization.md` §6 |
| 0xE | OC 配置详情单 | `config-reference.md` |
| 0xF | 常见问题（QA-01~171）与实战经验 | `troubleshooting.md`、`field-notes.md` |
| 0xG | laobamac 驱动合集 | `community-drivers.md` |
| 0xH | 笔记本专项 | `laptop.md` |

线上地址规律：`https://record.pika.net.cn/blog/hackintosh-tutorial<章节号>`（如 `tutoriala`、`tutorial6`）。

## 3. 核心工具

| 工具 | 用途 | 地址 |
|---|---|---|
| OpenCorePkg | 引导本体（含 DEBUG 版，SysReport 要用） | https://github.com/acidanthera/OpenCorePkg/releases |
| OCAuxiliaryTools (OCAT) | 图形化编辑 OpenCore 配置、升级 OC 与 kext | https://github.com/ic005k/OCAuxiliaryTools |
| ProperTree | 轻量 plist 编辑器，`OC Snapshot` 很好用 | https://github.com/corpnewt/ProperTree |
| GenSMBIOS | 生成三码 | https://github.com/corpnewt/GenSMBIOS |
| SSDTTime | 自动生成常用 SSDT（需 Python 3） | https://github.com/corpnewt/SSDTTime |
| MaciASL | ACPI 编辑与编译 | https://github.com/acidanthera/MaciASL/releases |
| Hackintool | 查 PCI 路径、核显补丁、USB 验证 | https://github.com/benbaker76/Hackintool |
| balenaEtcher | 烧录镜像 | https://www.balena.io/etcher/ |
| USBToolBox | USB 端口定制（Windows 下做） | https://github.com/USBToolBox/tool/releases |
| OcBinaryData | OpenCanopy 主题资源 | https://github.com/acidanthera/OcBinaryData |
| one-key-hidpi | 一键开 HiDPI | https://github.com/xzhih/one-key-hidpi |
| Stats | 菜单栏性能监控（替代已停止维护的 Intel Power Gadget） | https://github.com/exelban/stats |

## 4. kext 与驱动来源

| 组件 | 说明 | 地址 |
|---|---|---|
| Lilu | 一切插件的底座 | https://github.com/acidanthera/Lilu |
| VirtualSMC | 模拟 SMC（含 SMCBatteryManager 等插件） | https://github.com/acidanthera/VirtualSMC |
| WhateverGreen | 显卡修补（含 Intel 核显 ID 速查） | https://github.com/acidanthera/WhateverGreen |
| AppleALC | 声卡（含 layout-id 支持列表） | https://github.com/acidanthera/AppleALC |
| NVMeFix | NVMe 电源管理 | https://github.com/acidanthera/NVMeFix |
| BrcmPatchRAM | 博通蓝牙/无线补丁（含 BlueToolFixup） | https://github.com/acidanthera/BrcmPatchRAM |
| NootRX | RX 6700/6750/6650/6400/6500 XT | https://github.com/ChefKissInc/NootRX |
| itlwm / HeliPort | Intel 无线 | https://github.com/OpenIntelWireless/itlwm |
| OC-little | SSDT 补丁合集与模板 | https://github.com/daliansky/OC-little |
| **NullMoth NVIDIA Driver** | **GTX 16 / RTX 20~50 的 Metal 驱动** | https://github.com/nullmoth/nvidia-macos-driver |
| **1401** | NullMoth 的安装/卸载 App | https://github.com/nullmoth/1401 |
| **WhateverXe** | **Intel Xe-LP 核显的 Lilu 插件** | https://github.com/b00t0x/WhateverXe |
| **WhateverXe Graphics** | WhateverXe 的图形组件与 pkg | https://github.com/b00t0x/WhateverXe-Graphics |
| OCLP-Mod | 根补丁工具（Tahoe 只认它） | https://github.com/laobamac/OCLP-Mod |
| SimpleBCM | 博通 Wi-Fi，免根补丁 | https://github.com/laobamac/SimpleBCM |
| SimpleHDA | Tahoe 板载声卡恢复 | https://github.com/laobamac/SimpleHDA |
| itlwm（分支） | Intel 网卡 15.2+/Tahoe | https://github.com/laobamac/itlwm |
| SimpleMtkWlan | 联发科 MT7921/7922（实验） | https://github.com/laobamac/SimpleMtkWlan |
| laobamac 全部项目 | 项目列表 | https://github.com/laobamac?tab=repositories |

## 5. 镜像类型

| 类型 | 说明 |
|---|---|
| 离线安装 DMG | 无需网络，实机首选 |
| 在线安装版 | 安装时联网下载 |
| ISO 离线版 | 给虚拟机用 |
| VM / PVE 懒人包 | 已装好或一键启动 |
| RDR / PHD 恢复版 | R-Drive Image / Paragon 恢复，快速部署多台 |

## 6. 延伸阅读

| 资料 | 链接 |
|---|---|
| OpenCore Install Guide（最权威） | https://dortania.github.io/OpenCore-Install-Guide/ |
| OpenCore Legacy Patcher 文档 | https://dortania.github.io/OpenCore-Legacy-Patcher/ |
| Getting Started With ACPI | https://dortania.github.io/Getting-Started-With-ACPI/ |
| 国光的黑果教程 | https://apple.sqlsec.com/ |
| daliansky 长期维护机型 EFI | https://github.com/daliansky/Hackintosh |
| 黑果星球 | https://heipg.cn/ |
| imacos.top | https://imacos.top/ |

## 7. 第三方驱动的独立许可

与内容许可（CC BY-NC-SA）无关，各有自己的条款：

| 项目 | 许可 | 限制 |
|---|---|---|
| NullMoth NVIDIA Driver | PolyForm Noncommercial 1.0.0 | **禁止任何商业用途**；个人/研究/教育/非营利可用 |
| └ translator 子目录 | LGPL-3.0-or-later | 沿用 metal2vulkan |
| └ nvk 子目录 | MIT（Mesa 修改） | — |
| └ GSP 固件 | NVIDIA 可再分发固件许可 | 不得单独再分发 |
| WhateverXe | BSD-3-Clause | 允许商用，需保留版权与免责声明 |
| laobamac 系列（Simple*） | 见各仓库 | 多为开源，商用前自查 |

**实践建议**：在公司机器上装 NullMoth 驱动前先确认内部合规——这属于「商用环境使用非商用许可软件」，不是纯技术问题。

## 8. 合规提示

在非苹果硬件上安装 macOS 与 Apple 的软件许可条款存在冲突。本技能面向**学习、测试与实验环境**，不建议用于生产或个人主力工作机；涉及公司资产时请先确认内部合规要求。
