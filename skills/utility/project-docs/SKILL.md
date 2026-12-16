---
name: project-docs
description: "项目文档结构管理。用户提及项目文档、设计文档、文档结构、新建设计文档、更新架构文档，或整理 docs/ 时使用。新增功能、修复 bug、模块重构、技术栈变更及项目初始化后，也应检查设计文档是否需要更新。与 writing-plans、mermaid-diagram 配合使用。"
---

# 项目文档管理

## 概述

管理项目文档结构，重点维护 `docs/design/` 下的设计文档。负责设计文档的创建、维护、评审及代码变更后的同步检查。

## 规则（按需加载）

规则模块化，仅加载当前任务需要的文件：

| 规则文件 | 加载时机 |
|----------|----------|
| `rules/editing.md` | 编辑、校对或润色文档 |
| `rules/directory-structure.md` | 创建或重组 `docs/` |
| `rules/design-doc-template.md` | 新建或评审设计文档 |
| `rules/mermaid-diagram.md` | 在文档中添加或修改图表 |
| `rules/sync-rules.md` | 代码改动后检查文档同步 |
| `rules/best-practices.md` | 通用文档指导或评审 |

规则冲突时，按以下优先级处理：

1. 明确的硬性约束。
2. 当前任务对应的专用规则。
3. 通用最佳实践。

不得以通用最佳实践覆盖专用规则中的明确约束。

## 工作流

### 创建设计文档

1. **明确范围** — 确认目标项目、模块及文档范围。
2. **检查现有文档** — 查找并阅读相关文档，避免重复创建。
3. **应用模板** — 从 `templates/` 复制对应模板。
4. **添加图表** — 根据内容需要使用 Mermaid。
5. **评审校验** — 检查章节完整性、内容准确性及文档链接。

### 文档同步检查

**触发时机：** 新增功能、修复 bug、模块重构或技术栈变更后。

**检查流程：**
1. 识别变更涉及的文件和模块。
2. 查找对应设计文档。
3. 判断变更是否影响文档描述的架构、职责、接口、依赖、行为或技术决策。
4. 汇报需要更新的文档及具体原因。
5. 获得用户确认后执行更新。

不影响设计文档描述的实现细节变更，无需更新设计文档。

## 与其他 skill 的配合

### 与 writing-plans

工作流程：

```text
brainstorming → project-docs (docs/design/) → writing-plans (docs/plans/) → implementation
```

- `project-docs`：定义**做什么**（设计与架构）。
- `writing-plans`：定义**怎么做**（实施步骤与任务分解）。

两者职责分离，不得混写。

### 与 mermaid-diagram

直接编写 Mermaid 图表，无需调用外部 skill。图表类型选择遵循 `rules/mermaid-diagram.md`。


### 与 writing-for-agents

`project-docs` 负责管理 `docs/` 下的项目文档；`writing-for-agents` 负责管理 `AGENTS.md`、`CLAUDE.md` 等 Agent 项目规范。

当项目文档结构、开发流程、技术约定或项目规范发生变更，且影响 Agent 的工作方式时：

1. 检查现有 `AGENTS.md`、`CLAUDE.md` 是否需要同步。
2. 需要新增或修改时，调用 `writing-for-agents` 完成。
3. 不涉及 Agent 工作规范的文档变更，无需调用。

两个 Skill 职责分离，不由 `project-docs` 直接编写或维护 Agent 规范。


## 何时使用

- 用户要求创建设计文档或将架构整理成文档。
- 用户要求整理项目文档或建立文档体系。
- 新增功能后，检查设计文档是否需要更新。
- 修复 bug 后，检查设计描述是否仍然准确。
- 模块重构或技术栈变更后，检查相关设计文档。
- 初始化项目时，建立初始设计文档结构。
