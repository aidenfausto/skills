# Skills 目录（~/.agents/skills）

## 一、按来源分类

### 🧑 自己写的（2 个）

| Skill | 说明 |
|-------|------|
| `personal-code-change` | 代码修改授权后的最小改动、静态检查、逻辑回溯 |
| `personal-commenting` | 注释/JSDoc/docstring/命名规范 |

### 👤 Matt Pocock 的（27 个）

所有含 `agents/` 子目录的 skill，来自 Matt Pocock 的工程技能体系。

| Skill | 说明 |
|-------|------|
| `ask-matt` | 路由器：根据场景推荐该用哪个 skill |
| `code-review` | 双轴 review（Standards + Spec） |
| `codebase-design` | 深模块设计词汇（module, interface, depth, seam…） |
| `diagnosing-bugs` | 硬 bug 诊断循环 |
| `domain-modeling` | 领域建模、术语锤炼、ADR 记录 |
| `grilling` | 对用户进行压力面试式的追问 |
| `grill-me` | 无代码库时的 grilling（无状态） |
| `grill-with-docs` | 有代码库时的 grilling（产出 CONTEXT.md + ADR） |
| `handoff` | 将当前对话压缩为交接文档 |
| `implement` | 基于 spec/ticket 实现功能 |
| `improve-codebase-architecture` | 扫描架构摩擦点，生成 HTML 报告 |
| `prototype` | 构建一次性原型回答设计问题 |
| `research` | 后台 agent 调研，输出带引用的 Markdown |
| `resolving-merge-conflicts` | 解决 git merge/rebase 冲突 |
| `setup-matt-pocock-skills` | 初始化 Matt 技能体系的项目配置 |
| `tdd` | 测试驱动开发 |
| `teach` | 多 session 教学工作区 |
| `to-spec` | 将对话转化为 spec 并发布到 issue tracker |
| `to-tickets` | 将 spec 拆分为 tracer-bullet tickets |
| `triage` | issue 分类、验证、标记状态 |
| `wayfinder` | 大型模糊工作的决策地图规划 |
| `wizard` | 生成需要人工执行的交互式向导 |
| `implement-spec` | 按完整规格和任务图实现完整变更 |
| `loop-me` | 通过追问设计可执行工作流 |
| `retro` | 复盘编码会话并提出环境改进建议 |
| `wait-what` | 对未讲明白的内容重新解释 |
| `writing-for-agents` | 编写高质量 skill 的参考指南 |

### 📦 其他下载的（3 个）

| Skill | 来源 | 说明 |
|-------|------|------|
| `agent-reach` | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 14 平台互联网能力路由器（小红书/推特/B站/Reddit…） |
| `find-skills` | 通用 | 从 skills.sh 生态发现和安装新 skill |
| `screenshot-to-modular-code` | 通用 | 截图 → 结构化 UI spec → 模块化代码 |

---

## 二、按依赖关系分组

依赖指 skill 内容中显式引用了其他 skill（`/skill-name` 或 `$skill-name`）。

### 🔗 依赖关系图

```
                    ┌─────────────────────────────────────────────────────────┐
                    │              setup-matt-pocock-skills (前置)              │
                    └────┬──────────┬──────────┬──────────┬──────────┬────────┘
                         │          │          │          │          │
                         ▼          ▼          ▼          ▼          ▼
                    code-review  to-spec  to-tickets   triage   wayfinder
                         ▲          │          │          │          │
                         │          ▼          ▼          │          │
                         │      (main flow)───────────────┘          │
                         │                                           │
                         │     ┌─────────────────────┐               │
                         │     │    grilling (核心)   │               │
                         │     └──┬──────┬──────┬────┘               │
                         │        │      │      │                    │
                         │        ▼      ▼      ▼                    │
                         │   grill-me grill- improve-                │
                         │           with  codebase-                 │
                         │           docs  architecture              │
                         │            │      ▲                       │
                         │            ▼      │                       │
                         │     domain-modeling                       │
                         │            │                              │
                         │            ▼                              │
                         │     codebase-design                       │
                         │                                           │
                         │     ┌─────────┐                           │
                         └─────│implement│◄──────────────────────────┘
                               └────┬────┘
                                    │
                                    ▼
                                  tdd
```

### 分组详情

#### 1️⃣ Grilling 族（核心追问引擎）

| Skill | 依赖 | 角色 |
|-------|------|------|
| `grilling` | *无* | **核心原语** — 压力面试式追问 |
| `grill-me` | → grilling | 无代码库时调用 grilling |
| `grill-with-docs` | → grilling, domain-modeling | 有代码库时调用 grilling + 产出文档 |
| `improve-codebase-architecture` | → codebase-design, domain-modeling, grilling | 架构改进报告，内含 grilling 环节 |

#### 2️⃣ Domain Modeling 族（领域建模）

| Skill | 依赖 | 角色 |
|-------|------|------|
| `domain-modeling` | *无* | **核心原语** — 术语锤炼、ADR 记录 |
| `codebase-design` | *无* | **核心原语** — 深模块设计词汇 |
| `grill-with-docs` | → domain-modeling | grilling 时产出领域文档 |
| `improve-codebase-architecture` | → domain-modeling, codebase-design | 读取领域词汇和 ADR |

#### 3️⃣ Setup 族（项目配置依赖链）

`setup-matt-pocock-skills` 是 Matt 技能体系的**前置条件**，以下 skill 显式要求先运行它：

| Skill | 引用方式 |
|-------|---------|
| `code-review` | "Run `/setup-matt-pocock-skills` if not" |
| `to-spec` | "run `/setup-matt-pocock-skills` if not" |
| `to-tickets` | "run `/setup-matt-pocock-skills` if not" |
| `triage` | "run `/setup-matt-pocock-skills` if not" |
| `wayfinder` | "run `/setup-matt-pocock-skills` if not" |

#### 4️⃣ Implement 族（实现流水线）

| Skill | 依赖 | 角色 |
|-------|------|------|
| `implement` | → tdd, code-review | 实现功能：内部驱动 TDD，完成后 code-review |
| `tdd` | *无* | **核心原语** — 红绿循环 |

`implement` 是 Matt 主流程的执行终端：spec → tickets → implement（内部调 tdd + code-review）。

#### 5️⃣ 独立 Skill（无 skill 间依赖）

**Matt 的：**

| Skill | 说明 |
|-------|------|
| `handoff` | 对话交接文档 |
| `research` | 后台调研 |
| `resolving-merge-conflicts` | 解决合并冲突 |
| `teach` | 教学工作区 |
| `writing-for-agents` | 编写 skill 的参考 |
| `ask-matt` | 路由器（引用所有其他 skill，但无被依赖） |

**自己的：**

| Skill | 说明 |
|-------|------|
| `personal-code-change` | → `$personal-commenting`（仅内部引用） |
| `personal-commenting` | 无依赖 |

**其他下载的：**

| Skill | 说明 |
|-------|------|
| `agent-reach` | 独立，无 skill 依赖 |
| `find-skills` | 独立，无 skill 依赖 |
| `screenshot-to-modular-code` | 独立，无 skill 依赖 |

---

## 三、Matt 主流程速查

```
idea
  │
  ▼
grill-with-docs ──→ (可选 prototype via handoff)
  │
  ▼
to-spec ──→ to-tickets ──→ implement ──→ tdd + code-review
                │
                ▼
           (可选 wayfinder 用于大型模糊工作)
```

入口路由：`ask-matt`（列出所有场景和对应 skill）。
