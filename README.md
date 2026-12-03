# 技能目录

按用途查找技能。每个技能的入口是目录下的 `SKILL.md`。原有的来源分类、依赖图和流程速查见 [SKILLS-CATALOG.md](SKILLS-CATALOG.md)。

目录记录本地工作树的审计结果，包括尚未纳入 Git 的技能。技能名称沿用 `SKILL.md` 中声明的 `name`；目录路径与名称不一定相同。只有 Git 已跟踪的目录提供链接。

## 需求、规划与协作

| Skill Name | Purpose / Trigger | Directory Path | Status |
| --- | --- | --- | --- |
| `ask-matt(技能路由·手动)` | 不确定该用哪个 Matt Pocock 技能时，按场景推荐入口和流程。 | [`ask-matt/`](ask-matt/) | 命名警告 |
| `grill-me(无库追问·手动)` | 不依赖代码库，用连续追问打磨计划。 | [`grill-me/`](grill-me/) | 命名警告 |
| `grill-with-docs(带文档追问·手动)` | 结合代码库追问，将术语和决策写入领域文档或 ADR。 | [`grill-with-docs/`](grill-with-docs/) | 命名警告 |
| `grilling(压力追问·↑被5个skill调用·一般不手动)` | 按决策之间的依赖关系追问，直到双方对计划达成共识。 | [`grilling/`](grilling/) | 命名警告 |
| `handoff(交接文档·手动)` | 将当前对话压缩成下一次会话可接手的 Markdown 文档。 | [`handoff/`](handoff/) | 命名警告 |
| `loop-me(工作流设计·手动)` | 通过追问把重复工作整理成可执行的工作流规格。 | [`loop-me/`](loop-me/) | 命名警告 |
| `retro(会话复盘·手动)` | 复盘编码会话，提出能改善下次协作的环境调整。 | [`retro/`](retro/) | 命名警告 |
| `to-spec(生成规格·手动)` | 将已经讨论清楚的需求整理成规格，并发布到任务跟踪器。 | [`to-spec/`](to-spec/) | 命名警告 |
| `to-tickets(拆分任务·手动)` | 把规格拆成可独立验证的纵向任务，标明阻塞关系。 | [`to-tickets/`](to-tickets/) | 命名警告 |
| `triage(分类处理·手动)` | 分类、验证和追问问题单，整理成可交给 Agent 的任务说明。 | [`triage/`](triage/) | 命名警告 |
| `wayfinder(大型规划·手动)` | 把庞大或模糊的工作拆成一组决策任务，维护决策地图。 | [`wayfinder/`](wayfinder/) | 命名警告 |

## 软件开发、调试与审查

| Skill Name | Purpose / Trigger | Directory Path | Status |
| --- | --- | --- | --- |
| `code-guidelines` | 编写、审查或重构代码时控制改动范围、说明假设并明确验证目标。 | `code-guidelines/` | 通过；本地外部链接 |
| `code-review(代码审查·↑被implement调用)` | 独立核对变更是否符合项目规范和原始需求。 | [`code-review/`](code-review/) | 命名警告 |
| `codex-cli-worker` | 通过已登录的 Codex CLI 委派项目阅读、代码、测试或电脑操作。 | `codex-cli-worker/` | 通过；本地未跟踪 |
| `diagnosing-bugs(诊断bug·手动)` | 诊断疑难 Bug、间歇性故障或性能回归，优先建立复现路径。 | [`diagnosing-bugs/`](diagnosing-bugs/) | 命名警告 |
| `implement(实现功能·手动)` | 根据规格或任务实现功能，使用测试驱动开发并在完成后审查。 | [`implement/`](implement/) | 命名警告 |
| `implement-spec(完整规格实现·手动)` | 根据完整规格和任务依赖，在同一分支实现整项变更。 | [`implement-spec/`](implement-spec/) | 命名警告 |
| `personal-code-change` | 在代码变更获得授权后，约束改动范围、检查和结果汇报。 | [`personal-code-change/`](personal-code-change/) | 通过 |
| `personal-commenting` | 在已授权的代码变更中，同步维护相关注释、命名和 JavaScript API 数据契约。 | [`personal-commenting/`](personal-commenting/) | 引用未跟踪 |
| `personal-solution-design` | 分析代码需求、比较方案或处理设计取舍时，以实际证据确定最小方案。 | `personal-solution-design/` | 通过；本地未跟踪 |
| `personal-subagent-delegation` | 判断是否委派独立且阅读量大的子任务，并限定授权与汇报范围。 | `personal-subagent-delegation/` | 通过；本地未跟踪 |
| `resolving-merge-conflicts(解决冲突·手动)` | 处理进行中的 Git merge 或 rebase 冲突，保留双方的变更意图。 | [`resolving-merge-conflicts/`](resolving-merge-conflicts/) | 命名警告 |
| `tdd(测试驱动·↑被implement调用)` | 先写失败的行为测试，再补最少代码使其通过。 | [`tdd/`](tdd/) | 命名警告 |

## 架构、设计与界面

| Skill Name | Purpose / Trigger | Directory Path | Status |
| --- | --- | --- | --- |
| `archify` | 将架构、工作流、时序、数据流或状态描述做成可交互的 HTML 图，也可转换 Mermaid。 | `archify/` | 通过；本地未跟踪 |
| `architecture-report(架构报告·手动)` | 将代码模块的入口、数据交互和运行规则整理成中文 HTML 架构报告。 | `architecture-report/` | 命名警告；本地未跟踪 |
| `aro-ui-usage` | 在已安装 `aro-ui` 的项目中，按团队规范使用表格、搜索、弹窗、导入和上传组件。 | `aro-ui-usage/` | 通过；本地未跟踪 |
| `codebase-design(深模块设计词汇·↑被架构改进调用)` | 使用深模块、接缝、适配器等概念分析模块边界和接口。 | [`codebase-design/`](codebase-design/) | 命名警告 |
| `codebase-memory` | 用代码知识图谱查看调用链、依赖、影响范围和代码结构。 | `codebase-memory/` | YAML 错误；本地外部链接 |
| `domain-modeling(术语锤炼/ADR·↑被追问/架构改进调用)` | 澄清领域术语，把定义和技术决策记入领域文档与 ADR。 | [`domain-modeling/`](domain-modeling/) | 命名警告 |
| `improve-codebase-architecture(架构改进·手动)` | 找出难以测试或理解的模块边界，用 HTML 报告呈现改进候选。 | [`improve-codebase-architecture/`](improve-codebase-architecture/) | 命名警告 |
| `ip-as-logo` | 将动物、物件等做成简洁的方形拟人角色标志。 | `ip-as-logo/` | 通过；本地未跟踪 |
| `prototype(原型验证·手动)` | 用一次性逻辑或界面原型验证还无法确定的设计。 | [`prototype/`](prototype/) | 命名警告 |
| `screenshot-to-modular-code` | 先从截图或设计稿提取界面规格，再分模块实现。 | [`screenshot-to-modular-code/`](screenshot-to-modular-code/) | 通过 |

## 写作与学习

| Skill Name | Purpose / Trigger | Directory Path | Status |
| --- | --- | --- | --- |
| `eli5` | 用大图和少量文字制作 HTML，把陌生概念讲给初学者。 | `eli5/` | 通过；本地未跟踪 |
| `humanizer` | 找出并改写文本中的 AI 套路，保留原意和作者口吻。 | `humanizer/` | 通过；本地未跟踪 |
| `qu-ai-wei` | 清理简体中文的 AI 写作痕迹，保留事实、语体和原文口吻。 | `qu-ai-wei/` | 通过；本地未跟踪 |
| `stop-ai-slop-zh` | 按改写规则和评分量规处理中文套话、排比和抽象表达。 | `stop-slop-zh/` | 命名警告；本地未跟踪 |
| `teach(教学·手动)` | 建立跨会话的教学工作区，维护课程、学习记录和参考资料。 | [`teach/`](teach/) | 命名警告 |
| `wait-what(重新解释·手动)` | 上一条解释没讲明白时，补上必要背景，用直白的语言重讲。 | [`wait-what/`](wait-what/) | 命名警告 |
| `writing-for-agents(编写Agent文档)` | 编写或修订供 Agent 使用的技能、规则文件和参考文档。 | [`writing-for-agents/`](writing-for-agents/) | 命名警告 |

## 调研、浏览与天气

| Skill Name | Purpose / Trigger | Directory Path | Status |
| --- | --- | --- | --- |
| `agent-reach` | 只读搜索或读取社媒、视频、招聘等平台内容，也可管理 Agent Reach。 | [`agent-reach/`](agent-reach/) | 引用未跟踪 |
| `research(调研·手动)` | 委派后台调研，依据一手资料给出带引用的 Markdown 结论。 | [`research/`](research/) | 命名警告 |
| `tabbit` | 通过已安装的 CLI 在 Tabbit 浏览器中打开、检查和操作网页。 | `tabbit/` | 通过；本地外部链接 |
| `xiamen-dehua-route-weather` | 查询厦门思明区至德化收费站固定驾车路线上的降雨和能见度。 | `xiamen-dehua-route-weather/` | 通过；本地未跟踪 |

## 安装、向导与禅道

| Skill Name | Purpose / Trigger | Directory Path | Status |
| --- | --- | --- | --- |
| `find-skills` | 按需求在技能生态中搜索、评估并推荐可安装的技能。 | [`find-skills/`](find-skills/) | 通过 |
| `setup-matt-pocock-skills(初始化配置·↑被5个skill依赖·只跑一次)` | 为项目配置 Matt Pocock 技能所用的任务跟踪器、分类标签和领域文档。 | [`setup-matt-pocock-skills/`](setup-matt-pocock-skills/) | 命名警告 |
| `wizard(人工向导)` | 为必须由用户完成的配置、凭据处理或迁移编写交互式 Bash 向导。 | [`wizard/`](wizard/) | 命名警告 |
| `zentao-cli` | 使用禅道 CLI 查询和维护产品、项目、需求、任务和 Bug，或排查 CLI 配置问题。 | `zentao-cli/` | 通过；本地未跟踪 |
| `zentao-tour` | 按产品、开发、测试等角色带新用户熟悉禅道对象和工作流。 | `zentao-tour/` | 通过；本地未跟踪 |

## Audit Summary

- **覆盖范围：** 检查了 49 个技能目录及其脚本、示例、提示词和参考资产。49 个目录都有 `SKILL.md` 和使用说明，包括仅含一条转发指令的技能。48 份 YAML frontmatter 可解析，且都有非空的 `name` 和 `description`。
- **YAML 错误（1 个）：** `codebase-memory/SKILL.md` 第 3 行的 `description` 没有用引号或块标量包裹，其中的 `Triggers on: ` 使 YAML 解析失败。
- **命名警告（29 个）：** 28 个名称带有说明性后缀，不符合 [Agent Skills 命名规范](https://agentskills.io/specification) 的小写短横线格式，也与目录名不同。`stop-ai-slop-zh` 的名称格式合规，但目录名为 `stop-slop-zh/`。这些是兼容性提示，不代表所有加载器都会拒绝。
- **仅本地可用：** 17 个目录未纳入 Git，其中 `code-guidelines/`、`codebase-memory/` 和 `tabbit/` 是指向仓库外的符号链接。`agent-reach/` 的 `references/{capabilities,maintenance,sessions}.md` 和 `personal-commenting/` 的 `references/javascript-api-contracts.md` 由工作树中的技能说明引用，但尚未纳入 Git。只检出本次 README 提交不会得到这些本地文件。
- **验证边界：** “通过”仅表示文档结构和配套引用通过静态检查；未运行技能脚本，也未验证外部服务。
