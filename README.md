# Hackintosh-SKILL

黑苹果（Hackintosh）装机、驱动、配置与排错的口径库，打包成一个可复用的技能包。

核心价值不是背步骤，而是三件事：**动手前判掉不可行的组合**、**给出该改哪个键改成什么值**、**把报错文本直接映射到原因**。

## 三种形态

| 文件 | 作用 | 适用场景 |
|---|---|---|
| `SKILL.md` + `references/` | 主工作流 + 12 个主题分册，按需读取 | Agent / CLI 等**能读目录**的宿主，推荐 |
| `SKILL.standalone.md` | 全部知识压进一个 Markdown（≈3 万 token） | **API system prompt**、单文件注入、离线问答、纯文本语料 |
| `SKILL.prompt.md` | 行为层提示词：何时触发、如何执行、输出格式、红线 | 与上面任一知识层**配对**使用；也可单独注入 |

三层的关系：**提示词管行为，知识管事实**。提示词不重复技术细节，只规定流程与边界；知识层不规定流程，只提供表格与参数。

常见组合：

- 分册版 + 提示词：Agent 场景，提示词约束行为，路由到对应分册取细节。
- 单文件版 + 提示词：API 场景，两段内容拼进同一个 system prompt，知识段在后。
- 只注入单文件版：模型自由发挥，流程与格式不受约束，适合问答式使用。

只有在宿主读不到 `references/` 时才用单文件版——分册版可以按需只加载某一块，省上下文。

## 目录结构

```text
Hackintosh-SKILL/
├── SKILL.md                     # 工作流、路由表、红线
├── SKILL.standalone.md          # 单文件知识层（API 用途）
├── SKILL.prompt.md              # 行为层提示词（何时用 + 怎么执行）
├── references/
│   ├── compatibility.md         # 硬件兼容性与版本选择
│   ├── install-flow.md          # BIOS、镜像、EFI、安装、假故障
│   ├── config-reference.md      # config.plist 逐节（OpenCore 1.0.x）
│   ├── gpu-drivers.md           # Intel / AMD / NVIDIA / Xe 显卡
│   ├── network-audio.md         # 网卡、蓝牙、声卡（含 SimpleBCM / SimpleHDA）
│   ├── usb-ssdt.md              # USB 定制、SSDT 与 ACPI 重命名
│   ├── laptop.md                # 笔记本：电池亮度触摸板独显合盖睡眠
│   ├── community-drivers.md     # laobamac 生态、独立驱动 vs 根补丁
│   ├── troubleshooting.md       # 按报错文本组织的排错表
│   ├── field-notes.md           # 升级、Tahoe 避坑、iServices、睡眠排查
│   ├── optimization.md          # 验收、HiDPI、OTA、备份、主题、虚拟机
│   └── sources.md               # 出处、工具与下载地址、许可
└── LICENSE                      # AGPL-3.0（代码部分）
```

## 安装

**团队共享 / 项目内使用**：把整个目录放到工作区的 `.workbuddy/skills/hackintosh-skill/`。

**个人全局使用**：放到 `~/.workbuddy/skills/hackintosh-skill/`。

放好后目录里应有 `SKILL.md` 与 `references/`，`SKILL.md` 的 frontmatter 含 `name`、`description`、`agent_created`。结构与 `quick_validate` 校验通过。

## 用法

### 作为技能（能读目录）

触发条件写在 `description` 里：涉及在非苹果硬件上安装 macOS、OpenCore 配置、kext/SSDT、显卡网卡声卡驱动、卡代码排错时生效。

技能内部按「阶段 0 判死 → 阶段 1 准备 → 阶段 2 安装 → 阶段 3 配置 → 阶段 4 驱动 → 阶段 5 排错 → 阶段 6 验收」推进，每个阶段指向对应的 `references/` 文件，不一次性全读。

### 作为单文件注入（API）

把 `SKILL.standalone.md` 整篇作为 system prompt 或上下文注入即可。上下文紧张时按优先级裁剪：

```text
§11 红线  →  §2 兼容性  →  §0 三条事实  →  §9 报错速查  →  §5 显卡  →  §4 config
```

§12 出处与 §10 优化可整段省略，不影响技术判断。

单文件版的章节编号固定（`§0`~`§12`），可以用 `§` 前缀做检索锚点。

### 配提示词使用（推荐）

`SKILL.prompt.md` 是行为层，解决「模型不知道该什么时候出手、出手后又爱自由发挥」的问题。它规定四件事：

1. **何时介入**：强触发（黑苹果生态词、专有标识）、软触发（非苹果硬件装 macOS）、不介入（白果、Windows/Linux）。
2. **先拦住的情况**：命中判死清单、公司资产 + 非商用许可驱动、破解与序列号欺诈。
3. **执行流程**：采集 6 项 → 三档判定 → 可执行方案 → 要报错文本排错 → 验收 → 风险合规。
4. **输出规范与红线**：结论先行、表格化、给可复制键值、代价写在步骤前、不编造参数。

拼装顺序建议：

```text
[SKILL.prompt.md]  ← 行为约束
      +
[SKILL.standalone.md]  ← 知识事实
      ↓
   一段 system prompt
```

单独注入提示词也能用，但模型只能给通用流程（提示词内已写明此时要降级、不得编造键值）。

## 覆盖范围

- **判定**：显卡（Intel 1~14 代 / AMD 独显与 APU / NVIDIA 五档）、主板、CPU、硬盘黑名单、网卡，输出「可行 / 有条件可行 / 不可行」三档结论。
- **安装**：BIOS 八项 + 六大品牌路径、镜像类型、EFI 三条获取路线、ESP 结构、多阶段安装、假故障表。
- **配置**：OpenCore 1.0.x 逐节（ACPI / Booter / DeviceProperties / Kernel / Misc / NVRAM / PlatformInfo / UEFI）+ boot-args 全表 + 四项校验命令。
- **驱动**：`ig-platform-id` 与 Base64 转换、AMD 三条路、NullMoth N 卡、WhateverXe、SimpleBCM、SimpleHDA、itlwm 分支。
- **定制**：USB 端口映射、ACPI 四种提取法、SSDT 按平台选型、重命名十六进制速查。
- **排错**：卡代码、Panic、引导器报错、安装器、显卡、USB、网络、睡眠、新驱动专属问题，按报错文本检索。
- **笔记本**：电池、亮度、I2C 触摸板、热键、屏蔽独显、合盖睡眠、续航、12 项验收。

## 内容来源

整理自公开教程《黑果教程和资源下载和常见问题(FAQ)》（作者：皮卡丘 PIKACHUIM、鹰击长空）：

- 主线：https://record.pika.net.cn/blog/hackintosh-tutorials
- 原始发布：https://coding.pika.net.cn/index.php/archives/531/

内容部分遵循 **CC BY-NC-SA 4.0**：不得用于商业用途，转载/演绎需保留署名与原链。本仓库代码部分为 AGPL-3.0，两者互不影响。

第三方驱动各有独立许可，其中 **NullMoth NVIDIA Driver 为 PolyForm Noncommercial 1.0.0，禁止任何商业用途**——在公司资产上使用前请先确认内部合规。

## 维护提示

以下内容时效性强，升级前先核对来源仓库的 Release 说明：

- 第三方驱动支持的系统版本（NullMoth：15.5+ / 26；WhateverXe：11.7.11 ~ 26.7）
- OpenCore 版本与 config 字段（`No schema for xxx` 即版本不匹配）
- 博通 / Intel 网卡在新系统上的方案（Sonoma 起的分水岭、15.2+ 与 26 的分支 kext）
- 硬盘兼容黑名单与 macOS 版本上限表
