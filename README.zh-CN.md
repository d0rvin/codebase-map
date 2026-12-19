# codebase-map

[English](README.md) | [简体中文](README.zh-CN.md)

一个轻量、跨工具通用的 [Agent Skill](https://agentskills.io)，用于在代码仓库中维护一套持续演进的 AI 架构文档体系（`AGENTS.md`、`CLAUDE.md`、`GEMINI.md`、`docs/subsystems/` 与 `LESSONS.md`）。

将已验证的模块契约、源码指针和仓库踩坑规则收敛到同一套活文档结构中，让任意编程 Agent 都能快速摸清项目边界，避免上下文零散和重复踩坑。

---

## 核心特性

- **一次性建全跨工具入口**：初始化时以 `AGENTS.md` 作为唯一正文源，同时创建轻量指针文件 `CLAUDE.md` 与 `GEMINI.md`（`@AGENTS.md`、`@LESSONS.md`），不复制正文、无维护漂移，兼容 Antigravity、Claude Code、Gemini CLI、Codex、Cursor 等主流工具。
- **渐进式披露**：控制 `AGENTS.md` 精简（建议 ≤ 120 行），通过 `docs/subsystems/README.md` 中的 `Key Paths` 快速路由，改代码时按需只读对应的 `<subsystem>.md`。
- **源码优先于文档（Code > Docs）**：强制要求规划和改码前核对链接源码；发现文档滞后时以实际代码为准并在同一次变更中顺手修复，且只把已落地验证的行为写入子系统文档。
- **`LESSONS.md` 防膨胀治理**：过滤一次性笔误与跨项目个人偏好，写入前自动去重合并，控制体量上限（约 30 条 / 150 行），并提供清晰的晋升与淘汰机制（已由 Lint/类型/测试守门或沉淀为子系统长期契约时移出）。
- **目标项目语言自适应**：Skill 本身保持纯英文以兼顾跨团队通用性；在目标仓库生成或更新文档时，自动跟随项目现有文档语言（若尚无文档则默认跟随当前对话语言）。
- **零外部依赖**：纯 Markdown 技能包，结合结构化工作流与人工/Agent 审计清单，无需额外运行时或脚本。

---

## 目标仓库生成的文档结构

在项目中初始化后，`codebase-map` 会建立并维护以下结构：

```text
<your-repo>/
├── AGENTS.md                  # 唯一权威入口：项目概览、常用命令、全局规则与索引指针
├── CLAUDE.md                  # 轻量工具指针（@AGENTS.md、@LESSONS.md）
├── GEMINI.md                  # 轻量工具指针（@AGENTS.md、@LESSONS.md）
├── LESSONS.md                 # 仓库级踩坑记录与可执行防错规则
└── docs/
    └── subsystems/
        ├── README.md          # 子系统索引表（职责边界、核心路径前缀、同步规则）
        └── <subsystem>.md     # 当前职责、源码指针、主链路、上下游契约、状态约束与验证方式
```

---

## 支持的工作模式

| 模式 | 触发场景 | Agent 执行内容 |
| --- | --- | --- |
| **Bootstrap / Migrate（初始化 / 迁移）** | 首次搭建 AI 文档体系或整合已有旧文档 | 扫描构建/测试配置与旧文档，先输出 3–8 个子系统划分草案供确认，确认后建全所有入口与文档并自检链接。 |
| **Code Change（改码同步）** | 在已有文档体系的仓库中规划或修改代码 | 先读 `LESSONS.md` 与对应 `<subsystem>.md` 并核对源码，改动契约时在同一次 PR/提交中同步更新文档。 |
| **Capture Lesson（沉淀教训）** | 用户纠偏、指出遗漏边界或补充隐性规则 | 先检查 `LESSONS.md` 去重或合并，按统一的 `Scope` / `What went wrong` / `Rule` 格式记录。 |
| **Audit / PR Check（PR 前审计）** | 提交 PR 前检查文档是否遗漏同步 | 对照 `git diff --name-only` 与 `Key Paths` 排查受影响子系统，检查契约、链接、符号名、孤儿文档和文件行数。 |
| **Prune / Restructure（瘦身 / 拆合）** | `LESSONS.md`/`AGENTS.md` 偏长，或子系统需拆分/下线 | 将持久不变量晋升到子系统文档、删除已被测试/Lint 约束或过期的教训，并同步更新索引和链接。 |

> **刻意排除的场景**：不用于编写面向用户的 `README.md`、外部 API 文档、Changelog、不改变任何契约的纯内部重构，以及跨项目个人偏好（后者应放在个人全局规则中）。

---

## 使用示例

安装完成后，Agent 会在匹配场景下自动启用 `codebase-map`，你也可以直接口头触发（或在支持的客户端中输入 `/codebase-map`）：

- **初始化仓库文档**：「帮我用 codebase-map 初始化这个项目的文档，先给我子系统划分草案确认。」
- **迁移整合旧文档**：「把项目里现有的 AGENTS.md、CLAUDE.md 和 docs/ 整理迁移成 codebase-map 结构。」
- **记录一条教训**：「把这次踩坑记进 LESSONS.md：不要直接原地修改共享缓存对象，必须先深拷贝。」
- **PR 前同步检查**：「对照当前的 git diff 检查 docs/subsystems/ 是否都已同步，链接和符号名是否有效。」
- **清理膨胀文档**：「帮我给 LESSONS.md 瘦身，把稳定的子系统约束迁进对应子系统文档，删掉过期条目。」

---

## Skill 文件说明

| 文件 | 作用 |
| --- | --- |
| [`SKILL.md`](SKILL.md) | 技能元数据、正负面触发边界、模式路由表与核心操作规则 |
| [`references/templates.md`](references/templates.md) | `AGENTS.md`、`CLAUDE.md`、`GEMINI.md`、`docs/subsystems/` 与 `LESSONS.md` 的标准模板 |
| [`references/maintenance-guide.md`](references/maintenance-guide.md) | 存量项目探测、子系统拆分准则、旧文档迁移指南、`LESSONS.md` 晋升/淘汰矩阵及 PR 审计清单 |

---

## 内置核心约定

- **单一事实源**：每条事实只维护在一处权威文档中，其他位置用链接引用；`CLAUDE.md` 与 `GEMINI.md` 始终保持轻量指针。
- **抗腐化引用**：统一使用仓库相对正斜杠路径（如 `src/auth/session.ts`）加稳定符号名（如 `createSession`），禁止写本机绝对路径、Windows 反斜杠、易失效的行号（如 `#L42`）或大段源码粘贴。
- **只记已验证现状**：子系统文档只描述当前已实现并验证的行为，未落地的方案与讨论留在计划或 PR 描述中。
