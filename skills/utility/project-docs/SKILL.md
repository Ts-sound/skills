---
name: project-docs
description: "项目文档结构管理。当用户提到项目文档、设计文档、文档结构、新建设计文档、更新架构文档，或需要整理 docs/design/ 目录时使用。新增功能、修完 bug、初始化项目时也应用它检查设计文档是否需要更新。与 writing-plans、mermaid-diagram 配合使用。"
---

# 项目文档管理

## 概述

管理项目文档结构，重点是设计文档。本 skill 负责创建与维护 `docs/design/` 目录，配合 mermaid 出图，并与 writing-plans 衔接。

## 规则（按需加载）

规则是模块化的，只从 `rules/` 加载当前任务需要的那几份：

| 规则文件 | 何时加载 |
|----------|----------|
| `rules/editing.md` | 文档编辑、校对、润色 |
| `rules/directory-structure.md` | 搭建或重组 `docs/` |
| `rules/design-doc-template.md` | 新建设计文档或模块文档 |
| `rules/mermaid-diagram.md` | 往文档里加图 |
| `rules/sync-rules.md` | 代码改动后核对文档准确性 |
| `rules/best-practices.md` | 通用指引、文档评审 |

## 工作流

### 创建设计文档

1. **摸清范围** — 问清要写哪个项目/模块
2. **查已有文档** — 看有没有现成的设计文档
3. **套模板** — 用 `templates/design-overview.md` 或 `templates/module-design.md`
4. **配图** — 用 mermaid 画可视化
5. **评审校验** — 确认内容完整

### 文档同步检查

触发时机：新增功能、修完 bug、模块重构之后。

**检查流程：**
1. 确认改了什么（新文件、改动的模块）
2. 找出受影响的设计文档
3. 汇报哪些需要更新
4. 主动提出可以自动更新

## 与其他 skill 的配合

### 与 writing-plans

```
brainstorming → project-docs (docs/design/) → writing-plans (docs/plans/) → 实现
```

- `project-docs`：负责**做什么**（设计、架构）
- `writing-plans`：负责**怎么做**（实现任务）

### 与 mermaid-diagram

mermaid 图直接生成，不需要调用外部 skill。
图表类型选择见 `rules/mermaid-diagram.md`。

### 与 writing-for-agents

`AGENTS.md` / `CLAUDE.md` 这类给 agent 看的项目规范由 `writing-for-agents` 负责，`project-docs` 只管 `docs/` 下的设计文档，两者不重叠。

## 何时使用

- 用户说「创建设计文档」或「把架构写成文档」
- 用户想「整理文档」或「搭文档体系」
- 新增功能 → 检查设计文档是否要更新
- 修完 bug → 核对设计是否准确
- 项目初始化 → 建立初始设计文档结构