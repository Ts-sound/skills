---
name: dev-reflection
description: Analyze completed development workflows using Git history, plans, and implementation evidence to identify recurring problems and generate evidence-based Superpowers skill optimization suggestions.
---

# 开发流程复盘

## 目标

分析已完成的开发流程，通过识别重复出现的问题、追溯根本原因，生成可执行的 Skill 优化建议。基于经过验证的证据改进 Skill，而不是仅依赖 Commit 统计数据。

**触发条件：**
- `finishing-a-development-branch` 成功完成开发分支收尾后自动触发。
- 用户手动请求开发流程分析时触发。

**执行提示：** "Analyzing development workflow for optimization opportunities."

**执行模式：**
- 自动模式：使用已有开发上下文进行分析并生成报告。绝不自动修改 Skill 文件。
- 手动模式：允许用户指定分析范围，并审查或批准建议的 Skill 修改。

## 执行流程

### 第一步：收集 Commit 数据

#### 1.1 确定分析范围

按照以下优先级确定分析范围：
1. 开发任务记录的起始和结束 Commit。
2. 当前开发分支与目标基准分支的比较范围，以两者的 Merge Base 作为起始点。
3. 手动模式下由用户指定的 Commit 范围。

对于基于分支的分析：

```bash
BASE=$(git merge-base HEAD <base-branch>)
git log --oneline --no-merges "$BASE"..HEAD
```

使用开发上下文中实际指定的目标基准分支，不要擅自假定分支名称。

对于用户明确指定的 Commit 范围：

```bash
git log --oneline --no-merges <start-commit>..<end-commit>
```

规则：
- 只分析属于当前开发任务的 Commit。
- 排除无关的历史 Commit。
- Commit 统计中排除 Merge Commit，避免重复计数。
- 后续所有统计必须使用相同的 Commit 范围。
- 在报告中记录分析范围的起止边界。
- 已有 Commit 边界时，不要使用任意日期范围代替。
- 无法可靠确定分析范围时，手动模式应询问用户；自动模式应报告上下文不足并停止。

#### 1.2 收集 Commit 统计数据

```bash
# Commit count by conventional commit type
git log --no-merges --format="%h|%s" <range>

# Count feat commits
git log --no-merges --format="%s" <range> | grep -ciE '^feat(\([^)]*\))?!?:' || true

# Count fix commits
git log --no-merges --format="%s" <range> | grep -ciE '^fix(\([^)]*\))?!?:' || true

# Count refactor commits
git log --no-merges --format="%s" <range> | grep -ciE '^refactor(\([^)]*\))?!?:' || true

# Count test commits
git log --no-merges --format="%s" <range> | grep -ciE '^test(\([^)]*\))?!?:' || true

# Count docs commits
git log --no-merges --format="%s" <range> | grep -ciE '^docs(\([^)]*\))?!?:' || true

# Count other conventional and non-conventional commits
git log --no-merges --format="%s" <range>
```

将 `<range>` 替换为第一步确定的准确 Commit 范围。

分别统计以下类型：
- `feat`：新增功能。
- `fix`：缺陷修复或问题纠正。
- `refactor`：不改变预期行为的结构调整。
- `test`：测试新增或修改。
- `docs`：文档修改。
- 其他：`chore`、`build`、`CI`、`style`、`revert` 及无法分类的 Commit。

不要将 `refactor`、`test` 或 `docs` 归类为 `fix`。当 Commit 类型缺失、标记不准确或无法判断实际用途时，应检查 Commit Subject 和 Diff。

#### 1.3 收集辅助证据

收集可用的证据：
- Commit Subject、Hash 和 Diff。
- 开发计划和任务清单。
- 设计文档和验收标准。
- 测试结果和验证记录。
- 之前的复盘报告。
- 相关 Superpowers Skill 文件。

统计：
- Commit 总数。
- 各类型 Commit 数量。
- Fix Commit 数量。
- 重复问题数量。
- 额外任务数量（仅在能够可靠比较计划与执行时统计）。
- 时间偏差（仅在存在可靠的预估耗时和实际耗时数据时统计）。

**数据充分性要求：**
- 如果 Commit 范围为空、无效，或与当前开发任务无关，应停止分析并报告数据不足。
- 如果存在 Commit 历史，但缺少计划、测试或其他证据，可以继续分析已有证据，并将无法完成的分析项明确标记为 `N/A`。
- 绝不编造缺失数据，也不推断没有记录的开发活动。

### 第二步：对比计划与实际执行

读取本次开发实际使用的开发计划，优先使用 `writing-plans` 生成的计划文档。

对比：
- 计划任务与实际完成任务。
- 计划交付物与实际交付物。
- 计划验证标准与实际验证结果。
- 执行过程中新增的任务。
- 被遗漏、调整顺序或修改的任务。
- 时间偏差（存在可靠时间数据时）。

根据 Commit 内容、任务描述和可用的开发记录，建立任务与 Commit 之间的对应关系。

规则：
- 一个任务可以对应多个 Commit。
- 一个 Commit 可以涉及多个任务。
- 不得将 Commit 数量直接视为任务数量。
- 区分计划内工作、必要的范围变更、遗漏工作和可避免的返工。
- 不要将用户合理提出的需求变更归类为计划质量问题。
- 不要仅根据 Commit 时间戳推断实际开发耗时。

按照原因对额外任务进行分类：
- 用户提出的需求变更。
- 新发现的需求。
- 设计遗漏。
- 计划遗漏。
- 实现返工。
- 其他或未知原因。

如果原始计划不可用，跳过计划对比，并将其标记为 `N/A`。

### 第三步：识别问题模式

#### 3.1 分类 Fix 和返工问题

使用以下分类：

| 类型 | 问题模式 | 示例 |
|------|---------|---------|
| Terminology | 术语不一致 | "组长" vs "正式组长" |
| Format | 表示格式不一致 | 20% vs 0.2 |
| Validation | 约束条件错误 | 0-100 vs 0-1 |
| Logic | 逻辑错误 | 缺少边界条件 |
| Architecture | 架构分层违规 | UI 直接访问 Models |
| Testing | 测试覆盖不足 | 未检测到回归问题 |
| Interface | 接口不兼容 | API 或 Enum 不匹配 |
| Integration | 集成失败 | 组件之间的约定冲突 |
| Build/Config | 构建或配置问题 | 依赖或构建配置错误 |
| Performance | 性能退化 | 不必要的重复计算 |
| Planning | 计划遗漏 | 缺少依赖或验收标准 |
| Other | 未分类问题 | 暂无合适分类的问题 |

规则：
- 每个问题指定一个主要分类。
- 可以附加多个次要标签。
- 将独立问题数量与 Fix Commit 数量分开统计。
- 多个 Commit 修复同一个问题时，不得将其计为多个独立问题。
- 不要假设每个 `fix` Commit 都代表流程缺陷。
- 不要假设每个 `refactor` Commit 都代表返工。

#### 3.2 验证证据并追溯根本原因

针对每个潜在问题：
1. 确定相关 Commit 或任务。
2. 在可用时检查对应的 Diff 和相关文件。
3. 检查相关测试、验证结果和失败记录。
4. 将实际行为与原始计划或设计进行对比。
5. 检查相关 Skill 规则，判断指导是否缺失、含糊、未被遵循或不足。
6. 确定最早可以合理预防该问题的开发阶段。

区分以下情况：
- **规则缺失：** 相关 Skill 没有覆盖该问题。
- **规则含糊：** 现有指导允许不同的理解和执行方式。
- **缺少有效约束：** 规则存在，但没有有效的验证步骤。
- **执行偏离：** 现有指导已经明确，但实际执行时没有遵循。
- **外部变更：** 问题由需求变化或外部条件引起。
- **原因未知：** 现有证据不足以确定根本原因。

不要将相关性当作因果关系。较晚发现的 Fix 不代表更早阶段的 Skill 一定存在缺陷。重复出现的问题也不代表一定需要增加新规则。证据不足时，将根本原因标记为 `Unverified`，不得提出确定性的 Skill 修改建议。

#### 3.3 检测重复问题模式

检查：
- 同一问题是否出现在多个 Commit 中？
- 同一根本原因是否影响多个任务？
- 该问题是否在之前的开发周期中出现过？
- 现有 Skill 是否已经包含相关指导？
- 现有指导是否得到遵循？
- 问题是偶发情况还是系统性问题？

存在历史复盘报告时，应一并参考。区分首次发现的问题和已经确认的重复问题。

#### 3.4 将问题映射到 Superpowers Skill

根据问题根本原因产生的阶段进行映射，而不是仅根据问题被发现的阶段进行映射。

| Skill | 职责 | 典型问题 |
|-------|------|----------|
| brainstorming | 需求澄清、设计探索和设计决策 | 需求含糊、设计决策缺失、设计阶段未明确术语 |
| writing-plans | 实施计划、任务拆分、依赖关系和验收标准 | 任务遗漏、任务顺序错误、验收标准不明确、实现范围估算不足 |
| subagent-driven-development | 子 Agent 任务执行、协调、审查和集成 | 任务边界不清、接口约定缺失、修改冲突、集成验证不足 |
| finishing-a-development-branch | 最终验证和开发分支收尾 | 最终检查缺失、验证不完整、收尾阶段未发现集成问题 |

映射规则：
- `brainstorming`：有证据表明问题源于需求澄清或设计探索阶段时使用。
- `writing-plans`：有证据表明问题源于计划制定、任务拆分、依赖关系或验收标准时使用。
- `subagent-driven-development`：仅在实际使用该工作流，且证据表明问题与任务委派、协调、审查或集成有关时使用。
- `finishing-a-development-branch`：有证据表明最终验证或分支收尾未能发现本应在收尾阶段发现的问题时使用。

其他规则：
- 有证据支持时，一个问题可以影响多个 Skill。
- 尽可能确定一个主要目标 Skill。
- 不要仅因为 Skill 名称看起来相关就修改该 Skill。
- 如果问题实际属于其他 Skill 或项目级规范，应指出正确的目标，不要强行映射到上述四个 Skill。
- 必须尊重各 Superpowers Skill 原有的职责与边界。

### 第四步：生成优化建议

输出到：`temp/skill-optimization-YYYY-MM-DD.md`
必要时创建目标目录。不得覆盖已有报告。如果当天的报告已经存在，使用唯一后缀生成新文件。

#### 4.1 评估指标

| 指标 | 公式 | 含义 |
|--------|---------|----------------|
| Fix rate | fix / (feat + fix) | 辅助观察 Commit 类型构成 |
| Extra task rate | additional tasks / planned tasks | 反映范围偏差，不一定代表计划失败 |
| Time deviation | (actual - estimated) / estimated | 正值表示超出预估，负值表示提前完成 |
| Recurring issue count | 具有重复根本原因的独立问题数量 | 反映潜在的系统性问题 |

规则：

**Fix rate：**
- 仅包含 `feat` 和 `fix` Commit。
- 排除 `refactor`、`test`、`docs` 和其他类型的 Commit。
- 分母为零时，报告 `N/A`。
- 不得将 Fix rate 解释为代码质量或缺陷率的直接衡量指标。
- 应结合任务规模、Commit 习惯和实际问题证据进行分析。

**Extra task rate：**
- 仅在计划任务和实际任务能够可靠对应时计算。
- 将合理的范围变更与计划遗漏、可避免的返工分别统计。
- 计划任务为零或不可用时，报告 `N/A`。

**Time deviation：**
- 仅在存在可靠的预估耗时和实际耗时数据时计算。
- 不得根据 Commit 时间戳推算实际开发耗时。
- 预估耗时为零或不可用时，报告 `N/A`。

**阈值：**

| 指标 | 健康信号 | 警告信号 |
|--------|----------------|----------------|
| Fix rate | < 20% | > 30% |
| Extra task rate | < 10% | > 20% |
| Time deviation | < 30% | > 50% |

解释规则：
- 处于健康阈值与警告阈值之间的数值属于不确定状态。
- 阈值只是观察信号，不代表质量保证。
- 应考虑样本量、开发类型、历史基线和任务复杂度。
- 存在历史数据时，优先与同类任务的历史基线进行比较。
- 数据不足时必须报告 `N/A`。
- 超过阈值意味着需要进一步调查，而不是自动修改 Skill。
- 只有证据表明存在可预防的流程问题时，才提出 Skill 优化建议。

#### 4.2 生成报告

使用以下模板：

```markdown
# Skill Optimization Suggestions

## Summary

- Development: <task or version>
- Analysis range: <start commit>..<end commit>
- Planned tasks: N / N/A
- Completed tasks: N / N/A
- Total commits: N
- Feat commits: N
- Fix commits: N
- Refactor commits: N
- Fix rate: X% / N/A
- Additional tasks: N / N/A
- Time deviation: X% / N/A
- Recurring issues: N

## Overall Assessment

- Main findings:
- Most affected development stage:
- Systematic problems identified:
- Evidence sufficiency:
- Skill optimization recommended: Yes / No

## Problem Patterns

| Type | Issue Count | Evidence | Root Cause |
|------|-------------|----------|------------|
| Terminology | N | Commit hashes | Missing design decision |

## Evidence and Root Cause Analysis

### <problem-name>

- Evidence:
  - Commit: <hash>
  - Files: <relevant files>
  - Related plan or test: <reference>
- Observed problem:
- Root cause:
- Originating stage:
- Existing skill guidance:
- Root cause confidence: High / Medium / Low

## Suggestions by Skill

### <skill-name> (<P0/P1/P2>)

**Problem:**
- <specific problem>

**Evidence:**
- <commit, file, plan, or test reference>

**Root Cause:**
- <verified root cause>

**Proposed Change:**
- <specific actionable modification>

**Expected Impact:**
- <expected improvement>

**Confidence:**
- High / Medium / Low

## Priority

| Skill | Priority | Impact | Evidence |
|-------|----------|--------|----------|
| brainstorming | P1 | Prevent design omissions | <reference> |

## Limitations

- <missing data, unavailable evidence, or uncertain conclusions>
```

#### 4.3 建议质量要求

每项 Skill 修改建议必须：
- 解决已经验证的根本原因。
- 明确指定目标 Skill。
- 说明修改内容及其适合放置的位置。
- 避免重复现有规则。
- 保留现有 Skill 的职责和约束。
- 优先采用满足需求的最小修改。
- 说明预期影响。

优先级定义：
- **P0：** 影响正确性、安全性或核心工作流的问题，必须处理。
- **P1：** 明显影响可靠性或效率的问题，建议修复。
- **P2：** 可读性、易用性或局部优化，可选处理。

不得仅根据 Commit 数量或指标阈值分配优先级。
如果没有经过验证的可执行问题，应明确报告当前没有充分依据支持 Skill 优化。

### 第五步：交互式选择

生成并保存报告后，向用户展示分析结果和可选操作。

```text
Found N optimization suggestions.
Report: <report-path>

1. Review and apply approved changes to skill files
2. Save document only
3. View full report
4. Handle later

Choose?
```

**自动模式：**
- 始终保存复盘报告。
- 展示报告和可用的分析结果。
- 绝不自动修改 Skill 文件。
- 不得将自动触发视为修改其他文件的授权。

**手动模式：** 允许用户选择操作。

**选项 1：应用已批准的修改**

修改任何 Skill 之前，必须：
1. 向用户展示目标 Skill、已识别的问题和建议修改内容。
2. 获取用户对具体修改内容的明确批准。
3. 修改前完整读取目标 `SKILL.md`。
4. 检查现有规则，避免重复或冲突。
5. 仅应用用户批准的最小修改。
6. 保留 frontmatter、现有约束和无关内容。
7. 审查修改后的完整 Skill。
8. 验证 frontmatter、文档结构、规则一致性和相关集成引用。
9. 报告修改文件及验证结果。

未获得用户批准时，不得修改 Skill。
无法读取或验证目标 Skill 时，不得修改该文件。
如果建议修改 `AGENTS.md`、`CLAUDE.md` 或其他项目级 Agent 规范，应在可用时委托 `writing-for-agents` 负责创建或修改。不得在本工作流中直接修改这些文件。

**选项 2：仅保存文档** — 保留已生成的报告，不修改任何 Skill 文件。

**选项 3：查看完整报告** — 展示完整报告，然后再次提供可选操作。

**选项 4：稍后处理** — 保留已保存的报告并退出，不修改 Skill 文件。

## 常见问题模式

### 术语问题 → brainstorming

```text
Problem: Inconsistent terminology discovered during implementation.
Root cause: Important terms were not established during design.
Potential improvement: Add terminology clarification during design exploration.
Check:
- Role names
- Display text
- Domain terminology
- Configuration fields
```

### 格式不一致 → brainstorming / writing-plans

```text
Problem: Inconsistent number formats or validation ranges.
Root cause: Format conventions or validation requirements were not established or included in the implementation plan.
Potential improvement: Define formats during design and include explicit constraints in implementation plans.
Check:
- Decimal vs percentage
- Validation ranges
- Units
- Serialization formats
```

根据问题产生的阶段选择目标 Skill。

### 架构违规 → subagent-driven-development

```text
Problem: Components violate architecture or dependency boundaries.
Root cause: Subtasks lack clear architecture constraints or interface contracts.
Potential improvement: Include relevant architecture constraints and interface contracts in subtask instructions and reviews.
Check:
- Layer access rules
- Dependency direction
- Interface contracts
- Integration boundaries
```

仅当问题与委派执行或集成有关时使用此映射。设计阶段的架构遗漏可能属于 `brainstorming` 或 `writing-plans`。

### 后期发现 Bug → finishing-a-development-branch

```text
Problem: Issues discovered during final verification or after branch completion.
Root cause: Relevant consistency checks were missing from the finishing workflow.
Potential improvement: Add targeted final verification checks when evidence shows existing checks are insufficient.
Check:
- Terminology consistency
- Format consistency
- Validation ranges
- Interface compatibility
- Regression tests
```

不要将所有实现阶段的检查都转移到 finishing。只针对本应在最终验证阶段发现的问题进行优化。

### 计划遗漏 → writing-plans

```text
Problem: Implementation requires unplanned tasks or repeated rework.
Root cause: Dependencies, acceptance criteria, or implementation tasks were omitted.
Potential improvement: Improve task decomposition and acceptance criteria.
Check:
- Missing dependencies
- Task ordering
- Acceptance criteria
- Edge cases
- Validation tasks
```

### 并行执行问题 → subagent-driven-development

```text
Problem: Subagents produce conflicting implementations or integration failures.
Root cause: Task boundaries, shared interfaces, or integration responsibilities are unclear.
Potential improvement: Strengthen delegation instructions and integration verification.
Check:
- Task ownership
- Shared interfaces
- File ownership
- Dependency contracts
- Review feedback
- Integration tests
```

## 集成

**调用方：**
- `finishing-a-development-branch`：开发分支成功完成后调用（Step 5b）。

**调用约定：** 调用方应尽可能提供：
- 开发任务描述。
- 开发分支和目标基准分支。
- 起始和结束 Commit。
- 计划文档路径。
- 开发完成结果。

**职责：**
- 本 Skill 负责分析开发证据并生成优化建议。
- 不负责控制分支收尾流程。
- 不修改 Git 历史或开发代码。
- 不自动修改其他 Skill。
- 本 Skill 执行失败不得影响已经完成的分支收尾流程。

**相关 Skill：**
- `brainstorming`：需求澄清和设计决策。
- `writing-plans`：实施计划和任务拆分。
- `subagent-driven-development`：委派执行、协调、审查和集成。
- `finishing-a-development-branch`：最终验证和分支收尾。

**可调用：**
- 无。
