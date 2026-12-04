---
name: project-workflow
description: "项目工作流总入口，管理整体流程并编排技能执行。用于复杂功能、多文件变更、跨阶段协作，或用户明确提及工作流时。任何任务开始前都先按本 skill 判断是否该调用其它 skill；简单缺陷和细微变更改用 quick-fix 模式。"
---

# 项目工作流管理

## 概述

项目工作流是**总入口**：跨阶段编排技能执行，提供结构化跟踪和进度报告。

<EXTREMELY-IMPORTANT>
只要有 1% 的可能某个 skill 适用于当前任务，就必须调用它。

如果 skill 适用于你的任务，你没有选择，必须用它。这不是可谈判的，也不是可选的，你无法用「这次情况特殊」说服自己跳过。
</EXTREMELY-IMPORTANT>

**三阶段骨架：**

| 阶段 | 内容 | 用户参与 |
|------|------|----------|
| 第一阶段 | `brainstorming` | ✅ 参与点，设计需获批 |
| 中间阶段 | 规划 → 执行 → 审查 | 自动执行 |
| 最终阶段 | 文档对齐 + 收尾 | 报告结果 |

**`[execute]`** = 在 `executing-plans` 或 `subagent-driven-development` 之间选择（见「执行模式选择」）。

## 第一步：判断该调用哪个 skill

收到用户消息后，在任何回复或动作之前先过一遍：

```mermaid
graph TD
    A["收到用户消息"] --> D{"可能有 skill 适用吗？"};
    B["准备进入实现？"] --> C{"已经头脑风暴过？"};
    C -->|否| E["调用 brainstorming"];
    C -->|是| D;
    E --> D;
    D -->|是，哪怕 1%| F["用 skill 工具加载"];
    D -->|完全不适用| L["直接回复<br/>（含澄清问题）"];
    F --> G["声明：用 [skill] 来 [目的]"];
    G --> H{"有检查清单吗？"};
    H -->|有| I["每项建一条 todo"];
    H -->|没有| J["严格照做"];
    I --> J;
```

**这些念头意味着「停」——你在给自己找理由：**

| 念头 | 事实 |
|---------|---------|
| 「这只是个简单问题」 | 问题也是任务，先查 skill |
| 「我需要先了解上下文」 | 查 skill 在澄清问题之前 |
| 「我先探索一下代码」 | skill 会告诉你怎么探索，先查 |
| 「我先快速看下 git/文件」 | 文件没有对话上下文，先查 |
| 「这个不需要正式 skill」 | 只要 skill 存在，就用 |
| 「我记得这个 skill」 | skill 会演进，读当前版本 |
| 「这不算一个任务」 | 动作即任务，先查 |
| 「这个 skill 太小题大做」 | 简单的事会变复杂，用它 |
| 「我就先做这一件事」 | 做任何事之前先查 |
| 「我知道这是什么意思」 | 知道概念 ≠ 用了 skill，去调用 |

**多个 skill 都适用时的顺序：**

1. **流程类优先**（brainstorming、debugging）——决定「怎么切入」
2. **实现类其次**（frontend-design、mermaid-diagram）——指导「怎么执行」

「做个 X」→ 先 brainstorming，再实现类；「修这个 bug」→ 先调试类，再领域类。

**skill 分两种，skill 自己会说明属于哪种：**
- **刚性**（TDD、调试）：严格照做，不要为了省事打折扣
- **柔性**（模式、惯例）：按上下文灵活套用原则

**用户指令说的是 WHAT，不是 HOW。**「加个 X」「修下 Y」不等于可以跳过流程。

## 何时使用

### ✅ 走工作流

- **复杂功能**，需要设计、规划和审查
- **多文件重构**，影响架构
- **重大缺陷**，需要根因分析
- **跨阶段协作**，需要跟踪进度
- **用户明确要求**工作流管理

### ❌ 跳过工作流（用 quick-fix）

- 拼写错误、文档小修
- 单行变更（配置更新、import 修复）
- 细微重构（重命名、移动文件）
- 根因明显的单文件缺陷

### 复杂度评估

| 复杂度 | 信号词 | 方法 |
|--------|--------|------|
| **低** | 「拼写错误」「重命名」「简单」「细微」 | Quick-fix |
| **中** | 标准功能 / 缺陷修复 | 用户选择 |
| **高** | 「架构」「重构」「迁移」「异步」 | 完整工作流 |

拿不准时按「中」处理，先问用户要不要走完整流程。

## 场景总览

| 场景 | ID | 适用 | 流程 |
|------|-----|------|------|
| 项目初始化 | `project_init` | 新项目、仓库搭建 | brainstorming → project-structure → project-docs → writing-plans → [execute] → project-docs |
| 功能开发 | `feature_dev` | 新增功能、模块 | brainstorming → project-docs → writing-plans → using-git-worktrees → [execute] → requesting-code-review → finishing-a-development-branch |
| 缺陷修复 | `bug_fix` | 修缺陷、解决问题 | brainstorming → diagnosing-bugs → project-docs → [execute] → verification-before-completion |
| 文档更新 | `docs_update` | 设计变更、文档同步 | brainstorming → project-docs → [execute] → project-docs |
| 代码重构 | `refactor` | 重构现有代码 | brainstorming → using-git-worktrees → [execute] → verification-before-completion → requesting-code-review → project-docs |
| 技术研究 | `tech_research` | 技术选型、POC | brainstorming → using-git-worktrees → [execute] → project-docs |
| 计划拆票 | `plan_to_tickets` | 计划已定，要落地成票 | to-tickets → using-git-worktrees → [execute] → verification-before-completion |

拆票场景（`plan_to_tickets`）用于计划已经写好、需要变成可领取的任务时；`to-tickets` 需要外部任务系统或 `.scratch/` 目录，不具备就退回 `writing-plans` + `executing-plans`。

**工作区按执行模式定**：走隔离并行执行（`subagent-driven-development`）的场景（`feature_dev`、`refactor`、`tech_research`、`plan_to_tickets`）先建 worktree 再进 `[execute]`；走同会话执行（`executing-plans`）的场景在当前工作区做，`bug_fix`、`docs_update` 也在这里做。

## 工作流定义

### 项目初始化（`project_init`）

| 阶段 | 技能 | 输出 |
|-------|-------|--------|
| 1 | brainstorming | 项目设计（已获批） |
| 2 | project-structure | `src/`、`tests/`、`docs/`、`scripts/` |
| 3 | project-docs | `docs/design/README.md` |
| 4 | writing-plans | `docs/plans/YYYY-MM-DD-init-plan.md` |
| 5 | [execute] | 代码实现 |
| 6 | project-docs | 代码与文档对齐检查 |

### 功能开发（`feature_dev`）

| 阶段 | 技能 | 输出 |
|-------|-------|--------|
| 1 | brainstorming | 功能设计 |
| 2 | project-docs | `docs/design/<feature>/README.md` |
| 3 | writing-plans | `docs/plans/YYYY-MM-DD-feature-plan.md` |
| 4 | using-git-worktrees | 隔离工作区（已通过基线测试） |
| 5 | [execute] | 代码实现 |
| 6 | requesting-code-review | 审查报告 |
| 7 | receiving-code-review | 反馈处理意见 |
| 8 | finishing-a-development-branch | 分支合并 / PR |

第 7 阶段只在审查有意见时触发；没有意见直接进第 8 阶段。第 4 阶段在 `writing-plans` 之后、`[execute]` 之前，确保计划已定再建隔离区。

### 缺陷修复（`bug_fix`）

| 阶段 | 技能 | 输出 |
|-------|-------|--------|
| 1 | brainstorming | 问题归类（设计问题 vs 代码问题） |
| 2 | diagnosing-bugs | 根因定位与证据 |
| 3 | project-docs | 需要时更新设计文档 |
| 4 | [execute] | 修复代码（先写失败测试） |
| 5 | verification-before-completion | 验证证据 |

**问题归类：**
- 设计问题 → 更新设计文档，走 `feature_dev` 的文档阶段
- 代码问题 → 核对现有文档仍然正确

根因不明、需要复现实验时，`diagnosing-bugs` 优先于 `systematic-debugging`；后者更适合已有明确失败信号的排查循环。

### 文档更新（`docs_update`）

| 阶段 | 技能 | 输出 |
|-------|-------|--------|
| 1 | brainstorming | 更新范围定义 |
| 2 | project-docs | 更新后的设计文档 |
| 3 | [execute] | 文档变更 |
| 4 | project-docs | 复核链接与图表可渲染 |

### 代码重构（`refactor`）

| 阶段 | 技能 | 输出 |
|-------|-------|--------|
| 1 | brainstorming | 重构范围与约束 |
| 2 | using-git-worktrees | 隔离工作区 |
| 3 | [execute] | 重构后的代码 |
| 4 | verification-before-completion | 测试通过证据 |
| 5 | requesting-code-review | 质量审查 |
| 6 | project-docs | 更新后的设计文档 |

改动面大、跨模块时第 2 阶段必做；小范围重构可跳过。

### 技术研究（`tech_research`）

| 阶段 | 技能 | 输出 |
|-------|-------|--------|
| 1 | brainstorming | 方案对比与建议 |
| 2 | using-git-worktrees | 隔离工作区（原型不污染主干） |
| 3 | [execute] | 原型实现 |
| 4 | project-docs | 研究报告（`docs/research/<topic>.md`） |

### 计划拆票（`plan_to_tickets`）

| 阶段 | 技能 | 输出 |
|-------|-------|--------|
| 1 | to-tickets | 带阻塞关系的票 |
| 2 | using-git-worktrees | 隔离工作区 |
| 3 | [execute] | 按前沿顺序实现 |
| 4 | verification-before-completion | 验证证据 |

## 执行模式选择

| 模式 | 技能 | 会话 | 工作区 | 审查时机 | 最适合 |
|------|-------|---------|--------|----------|--------|
| 同会话执行 | `executing-plans` | 当前会话 | 当前工作区 | 每批（默认 3 个任务）后人工审查 | 任务耦合、要人把关、改动可控 |
| 隔离并行执行 | `subagent-driven-development` + `using-git-worktrees` | 主控在当前会话 | 独立 worktree | 每个任务后两段审查（规格 → 质量） | 任务独立、要上下文隔离、快速迭代 |

**决策：**
- 任务耦合 / 要人逐批把关 / 改动就在当前工作区 → `executing-plans`（同会话执行）
- 任务独立 / 要上下文隔离 / 主控不切换会话 → `subagent-driven-development`（隔离并行执行，先建 worktree）
- 两者都**不是**「并行」：并行只发生在任务组之间，用 `dispatching-parallel-agents`

**任务相互独立时**（不同子系统、不同根因、无共享状态），用 `dispatching-parallel-agents` 并行派发；有共享状态或顺序依赖就串行，不要硬并行。

**执行阶段统一遵守：** `test-driven-development` 先写失败测试；动量不足或反复绕圈时停下来，回到设计阶段而不是继续打补丁。

## 与其他技能的集成

| 阶段 | 技能 | 用途 |
|-------|-------|---------|
| 设计 | `brainstorming` | 用户参与的需求澄清 |
| 拷问 | `grill-me` / `grill-with-docs` | 把模糊计划逼成明确决策（可选） |
| 结构 | `project-structure` | 项目脚手架 |
| 持续集成 | `project-ci-cd` | 项目初始化配 CI、验证阶段查流水线 |
| 文档 | `project-docs` | 设计文档创建与同步 |
| 规划 | `writing-plans` | 实施计划 |
| 拆票 | `to-tickets` | 计划转可领取任务 |
| 执行 | `executing-plans` / `subagent-driven-development` | 代码执行（同会话 / 隔离并行） |
| 并行 | `dispatching-parallel-agents` | 独立任务组并行 |
| 隔离 | `using-git-worktrees` | 独立工作区（隔离并行执行） |
| 测试 | `test-driven-development` | 先写失败测试 |
| 调试 | `diagnosing-bugs` / `systematic-debugging` | 根因分析 |
| 审查 | `requesting-code-review` | 代码质量检查 |
| 反馈 | `receiving-code-review` | 审查意见处理 |
| 验证 | `verification-before-completion` | 完成前证据 |
| 收尾 | `finishing-a-development-branch` | 分支合并与清理 |

**不纳入编排的 skill**（用户直接调用，本 skill 不排阶段）：`find-skills`（入口）、`skill-creator`（元能力）、`caveman`（模式开关）、`humanizer-zh`（文本润色）、`md2talk-video`（一次性媒体）、`on-demand-toolkit`（装工具）、`python-uv`（Python 环境）。

**收尾提醒（不自动执行）：** 完成开发时提醒用户可以自行调用 `dev-reflection`（流程反思）、`gen-practice-notes`（经验沉淀）、`kbase`（结论入库）——由用户决定，不排进阶段。

**技能调用规则：**
- 用 `skill` 工具加载技能内容，不凭记忆复述
- 严格按技能指令执行
- 技能检查清单未完成不推进下一阶段

## 状态跟踪

工作流状态是可选的。需要跨会话恢复时，在项目内维护一份状态文件：

```
docs/workflow/<feature-slug>.yaml
```

```yaml
scenario: feature_dev
current_stage: 4
stages:
  - name: brainstorming
    status: completed
    output: docs/design/<feature>/README.md
  - name: project-docs
    status: completed
  - name: writing-plans
    status: completed
    output: docs/plans/2026-12-04-feature-plan.md
  - name: using-git-worktrees
    status: in_progress
    output: .worktrees/<feature>
```

- 阶段状态只取 `pending` / `in_progress` / `completed` / `skipped`
- 每阶段记录 `output` 路径，便于下一个会话直接接手
- 用户没要求跟踪时不要建这个文件，口头汇报进度即可

## 最佳实践

### 先思考，后编码

始终从设计开始。用 `brainstorming`：理解需求 → 探索方案 → 提交设计获批。设计没批就写代码，返工成本最高。

### 小步快跑

用 `writing-plans` 拆任务：详细清单、清晰边界、可独立验证。每个任务应能在一个上下文窗口内完成。

### 隔离并行先建 worktree

走隔离并行执行就先建 worktree（`using-git-worktrees`）：目录优先级「已有目录 > CLAUDE.md 约定 > 问用户」，项目内目录必须 `git check-ignore` 确认被忽略，建完跑一遍基线测试确认干净——基线红着就开工，分不清新 bug 还是旧问题。同会话执行在当前工作区做，但开工前确认不在 main/master 上。

### 持续审查

不跳过审查。完成前用 `requesting-code-review`：核对实现与设计一致、测试通过、代码质量达标。

### 清晰边界

动手前明确：哪些不能改、API 兼容要求、错误处理预期。写进计划或 `AGENTS.md`。

### 用 AGENTS.md 定义项目规范

在项目根目录放 `AGENTS.md`，模板见 `templates/AGENTS.md`。至少写清技术栈、编码规范、目录结构、命名规范、提交规范。

### 收尾要闭环

合并前跑 `verification-before-completion`，合并用 `finishing-a-development-branch`。收尾时提醒用户可以自行调用 `dev-reflection` / `gen-practice-notes` / `kbase` 沉淀经验，不自动执行。

## 常见陷阱

| 陷阱 | 错误做法 | 正确做法 |
|---------|-------|-------|
| 一次性大任务 | 「实现一个完整电商系统」 | 分阶段：设计 → 模块 → 集成 |
| 无清晰边界 | 「优化这个模块性能」 | 定义约束：不改 API、保持兼容、带测试 |
| 跳过审查 | 实现 → 直接提交 | 实现 → 审查 → 修复 → 提交 |
| 忽视测试 | 功能写完就算完成 | 先写失败测试 → 实现 → 回归 |
| 并行硬凑 | 有共享状态还拆并行 | 串行，或先解耦再并行 |
| 文档滞后 | 代码合了文档没动 | 收尾阶段强制 project-docs 复核 |
| 该隔离却在主干铺开 | 隔离并行执行不建 worktree，多任务互相踩 | 先建 worktree 并跑基线测试，再派 subagent |
| worktree 目录没忽略 |  contents 被 git 跟踪，污染 status | 建之前 `git check-ignore`，没忽略先补 `.gitignore` 并提交 |

## 疑难解答

**问：何时跳过工作流？**
变更明显且局部（单文件）、只是参数/配置调整、用户要快、风险极低。

**问：启动后发现太简单？**
取消工作流，对实际变更走 quick-fix。

**问：如何选场景？**

| 任务 | 场景 |
|------|------|
| 修缺陷 | `bug_fix` |
| 加功能 | `feature_dev` |
| 更新文档 | `docs_update` |
| 新项目 | `project_init` |
| 重构 | `refactor` |
| 技术选型 | `tech_research` |
| 计划转票 | `plan_to_tickets` |

**问：审查意见技术上站不住脚？**
用 `receiving-code-review`：先验证再改，有理由就反驳，不要表演式同意。

**问：并行 agent 互相踩了？**
说明任务实际不独立。停并行，回到设计阶段重新划边界。

## 总结

1. **先思考，后编码** — 设计 → 证据 → 实现
2. **小步快跑** — 分解 → 实现 → 验证
3. **持续审查** — 审查 → 测试 → 改进
4. **清晰边界** — 界定范围 → 控制风险
5. **用户参与** — 第一阶段设计 + 最终审查