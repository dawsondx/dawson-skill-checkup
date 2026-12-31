<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="dawson-skill-checkup · Skill 深度体检工作台 — 百分制健康分从 38 分提升至 95 分，常驻上下文立省 84%">
</p>

<h1 align="center">dawson-skill-checkup · Skill 深度体检工作台</h1>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#界面实拍与核心能力">界面实拍</a> ·
  <a href="#为什么需要-dawson-skill-checkup">解决什么痛点</a> ·
  <a href="#工作原理">工作原理</a> ·
  <a href="#兼容性与安全机制">兼容性与安全</a>
</p>

---

**装了几十上百个 Agent Skill 后，上下文不断报超标、AI 越用越笨，甚至有些 Skill 在对话框里输 `/` 怎么都找不到？**

`dawson-skill-checkup`（Dawson Skill Checkup，内部 Skill 标识 `skill-checkup`）是一个**跨平台、零第三方依赖**的通用 Agent Skill。它能在几秒内扫描你电脑里全部用户级与工作区 Skill，结合**真实历史调用日志**与**隐藏配置文件**生成一份可离线打开的交互式 HTML 体检工作台；你在网页上点选去留与恢复项后，**一键复制自然语言指令粘贴回对话框**，由 AI 自动完成备份、瘦身、路径修复与前后验收——全程无需自己敲一行终端命令。

---

## 界面实拍与核心能力

### 1. 体检总览：百分制双态健康仪表 + 首屏直出病根 + 吸底步骤推进栏

告别让人摸不着头脑的术语和“还没执行就先报健康”的误导——打开首页默认展示**当前实测百分制健康分**（透明拆解上下文负载 45 分 + 有效使用率 25 分 + 配置路径 20 分 + 无撞车污染 10 分），顶部可随时在「当前现状」与「整理后预计」之间一键对照；首屏直接呈现诊断结论、主要膨胀源与历史高频 TOP 10，底部固定停靠**步骤推进栏**，滚动到任何位置都能顺手点「下一步」：

<p align="center">
  <img src="./assets/readme/screen-overview.png" width="100%" alt="Dawson Skill Checkup 第 1 步体检总览：暖纸浅色主题下的百分制双态健康仪表、首屏诊断结论、膨胀源解剖、历史高频 TOP 10 与吸底步骤推进栏">
</p>

<details>
<summary>🌙 展开查看「暗房墨色」夜间主题实拍（顶栏按钮或按 <code>D</code> 键圆形扩散切换）</summary>
<p align="center">
  <img src="./assets/readme/screen-dark.png" width="100%" alt="Dawson Skill Checkup 暗房墨色主题实拍：低眩光暖调深墨双主题视觉，保持高对比度可读性">
</p>
</details>

| 处置方式 | 一句话解释 | 常驻 Token 占用 | 适用场景 |
| :--- | :--- | :---: | :--- |
| **全局常驻** | 每天高频主力，所有项目对话默认加载 | 计入预算（建议 &lt; 5K） | 15–30 个跨项目核心技能，每条赛道只留 1–2 个冠军 |
| **暂存停用** | 保留文件但先暂停加载（写入 `.skillignore` / 停用目录） | **0** | 偶尔才用的好工具，像换季衣服收进衣柜，要用随时秒开 |
| **移入单项目** | 放进指定项目的 `.agents/skills/`，离开该项目零负担 | **0（全局）** | 强场景绑定技能（如某项目的宣传片、面试助手、公众号套件） |
| **卸载清理** | 长期 0 使用、同类撞车或 `node_modules` / `examples` 污染 | **0** | 优先移入 7 天回收站或备份快照，随时可反悔恢复 |

---

### 2. 隐藏关闭与排障：揪出「偷关配置」，逐个挑选重新启用

很多时候并不是 Skill 坏了，而是被 `~/.claude/settings.json`（`skillOverrides: "off"`）、`~/.codex/config.toml`、`.skillignore` 悄悄关掉，或是 Antigravity 同步到了旧路径（`~/.gemini/skills` 而非真实的 `~/.gemini/config/skills`）。

第 2 步不仅把隐藏问题翻译成大白话并写明**「修完后会怎样」**，还提供专属恢复台——**把「仍在电脑里但被关掉的 Skill」与「已卸载技能的僵尸配置残留」分开**，你可以逐个点击 `保持关闭 · 点此启用`，精准恢复你真正想要的技能：

<p align="center">
  <img src="./assets/readme/screen-reenable.png" width="100%" alt="Dawson Skill Checkup 第 2 步隐藏关闭与排障：逐个勾选重新启用被配置关闭的 Skill，并一键清理僵尸残留记录">
</p>

---

### 3. 逐项决策工作台：吸顶筛选 + 显式多选上下文批量条，彻底防误触

所有 Skill 统一按**功能赛道**（`办公与数据`、`视觉与演示`、`前端与设计`、`写作与内容`、`资讯与调研`、`效率与思维`、`办公套件集成`、`开发与元技能`、`异常与污染项`）归类，并附带独立的体检诊断徽章（如 `高频实证`、`同类撞车`、`套件碎片`）。

滚动长列表时，筛选栏与当前聚焦范围始终吸顶可见；单项点右侧四段开关即可即时切换（Toast 附带**一键撤销**）；需要批量处理时，**先显式勾选目标项才会浮现上下文批量操作条**（批量卸载 ≥ 5 项还需二次点击确认），既高效又绝不误伤其他技能：

<p align="center">
  <img src="./assets/readme/screen-triage.png" width="100%" alt="Dawson Skill Checkup 第 3 步逐项决策工作台：吸顶筛选栏、聚焦范围提示、显式多选勾选与上下文浮现批量条">
</p>

---

### 4. 零命令行交付：自动记录操作账本 + 一键复制给 AI 的执行指令

网页上的每一次点击（重新启用、去留微调、配置修复开关）都会自动存入本地 `localStorage` 并生成可逐条撤销的**操作账本**。

第 4 步不再让你去终端敲一长串危险命令，而是自动编译为一段结构严谨的自然语言执行指令——**一键复制，粘贴回你的 AI 对话框发送**，AI 就会按内置安全手册自动先备份、再清理、最后跑前后对比验收：

<p align="center">
  <img src="./assets/readme/screen-handoff.png" width="100%" alt="Dawson Skill Checkup 第 4 步零命令行交付：自动记录操作账本并生成自然语言执行指令，一键复制粘贴给 AI 代劳">
</p>

---

## 为什么需要 dawson-skill-checkup？

- **不是猜“谁没用”，而是挖真实调用证据**：扫描 Antigravity 2.0（含 Windows 双反斜杠转义路径）、Claude Code、Codex 的本地历史会话与命令记录，并**精准剔除系统提示词（System Prompt）里的全量列表干扰**，真实统计每个 Skill 到底用过几次。
- **专治“寄生膨胀源”**：一眼识别被递归平铺成几十个顶层 Skill 的原子套件（如多子目录工作流）、自带十几份示例文件的 `examples/`、误提交的 `node_modules` 与测试占位 Skill。
- **跨工具隐藏开关全透视**：同时排查 Claude `skillOverrides`、Codex `config.toml`、Skillshare `.skillignore` / `exclude`、Antigravity 2.0 路径错位与 Windows 软链兼容坑、Codex 双重加载冲突。
- **纯标准库 + 离线单文件 + 双主题**：扫描脚本仅用 Python 3 标准库，生成的 HTML 零外部字体与 CDN 依赖，断网秒开，内置编辑部暖纸 / 暗房墨色双主题（支持 `D` 键快速切换）。

---

## 工作原理

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="dawson-skill-checkup 四步闭环工作流：全量扫描、交互决策、复制指令、安全落地">
</p>

---

## 快速开始

### 安装方式（任选其一）

**方式 1：使用 Skillshare（推荐）**

```bash
skillshare install dawsondx/dawson-skill-checkup
skillshare sync
```

**方式 2：使用 Vercel `skills` CLI**

```bash
npx skills add dawsondx/dawson-skill-checkup
```

**方式 3：手动克隆到任意 Agent 的全局 Skills 目录**

```bash
# Antigravity 2.0（Windows / macOS / Linux）
git clone https://github.com/dawsondx/dawson-skill-checkup.git ~/.gemini/config/skills/skill-checkup

# 或 Claude Code
git clone https://github.com/dawsondx/dawson-skill-checkup.git ~/.claude/skills/skill-checkup
```

> **命名与兼容性说明**：GitHub 仓库现已统一使用 Dawson 前缀（`dawsondx/dawson-skill-checkup`）；为确保已安装老用户平滑过渡与各工具 `/skill-checkup` 触发词向后兼容，`SKILL.md` 的内部 `name` 标识保持为 `skill-checkup`，在对话中提到 `dawson-skill-checkup` 或 `skill-checkup` 均可正常触发。

### 第一次使用

安装完成并新开一个对话窗口后，直接对你的 AI 说：

```text
帮我用 skill-checkup 给本机所有 Skill 做一次全面体检，看看哪些被隐藏关掉了、哪些长期没用，生成交互式 HTML 报告给我。
```

拿到 HTML 后：
1. 在浏览器里按 **第 1 步 → 第 2 步 → 第 3 步** 查看诊断、勾选想重新启用的 Skill 并微调去留；
2. 进入 **第 4 步**，点击 **「一键复制给 AI 的执行指令」**；
3. 直接粘贴回刚才的 AI 对话框发送，等待 AI 完成备份、整理与前后对比验收即可。

### 也可以独立运行本地扫描脚本（仅需 Python 3.9+）

```bash
python scripts/scan_audit.py --out audit_raw.json
python scripts/render_report.py --input audit_raw.json --out skill-checkup-report.html
```

---

## 兼容性与安全机制

- **支持工具**：Skillshare（自动识别 `config.yaml` 与 `.skillignore`）、Antigravity 2.0、Claude Code、Codex、Cursor、Trae / Trae CN、Kiro、通用 `~/.agents/skills` 与项目级 `.agents/skills`。
- **支持平台**：Windows 10/11、macOS、Linux（仅需 Python 3.9+ 标准库，无需 `pip install`）。
- **安全底线**（内置于 `references/execution-playbook.md`）：
  1. **先备份再改动**：强制先做 `skillshare backup`（或时间戳备份目录）以及配置文件 `.bak` 快照；
  2. **清理嵌套污染绝不误删父技能**：清理 `examples/` 或 `node_modules/` 时只删子目录，不波及保留的本体；
  3. **下沉项目先验证再移除全局**：先复制到目标项目的 `.agents/skills/` 并校验 `SKILL.md` 存在；
  4. **保护外部软链/联接**：同步前记录 `ego-browser` 等第三方工具自带的软链/Windows Junction，如被覆盖自动恢复。

---

## 目录结构

```text
dawson-skill-checkup/                 # 内部 Skill 标识保持为 skill-checkup
├── SKILL.md                          # Agent 双模式主协议（Phase 1 体检生成 / Phase 2 接指令安全执行）
├── scripts/
│   ├── scan_audit.py                 # 跨平台零依赖扫描器（9 大赛道 + 隐藏关闭 + 真实使用频次）
│   └── render_report.py              # 离线单文件 HTML 渲染器
├── assets/
│   ├── report_template.html          # 零 CDN 交互式 4 步体检工作台模板
│   └── readme/                       # README 专属矢量图与界面实拍
└── references/
    └── execution-playbook.md         # Phase 2 安全备份、执行与回滚手册
```

---

## License

[MIT](./LICENSE) © 2026 [Dawson (dawsondx)](https://github.com/dawsondx)
