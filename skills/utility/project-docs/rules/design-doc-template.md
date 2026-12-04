---
name: design-doc-template
description: 设计文档的模板与章节规范。撰写或评审总体设计文档、模块设计文档时使用。
---

撰写或评审设计文档时，按本文档规定的章节结构组织内容。

## 何时使用

- 新建或大改 `docs/design/README.md`（总体设计）
- 新建或大改 `docs/design/<module>/README.md`（模块设计）
- 评审现有设计文档的完整性

## 通用原则

- **直接用模板**：创建文档时从 `templates/` 复制模板文件起步，不要把模板内容内联到本文件或对话里。
- **章节可裁剪，不可省略**：标注「按需」的章节若不适用，保留标题并写明「不适用：<原因>」，不要直接删除——这样评审者能确认是刻意跳过而非遗漏。
- **图表按需**：推荐图表是指引，不是硬性要求；流程简单时用文字或表格即可。Mermaid 代码块保持可渲染。

## 总体设计文档（`docs/design/README.md`）

| 章节 | 必填 | 内容要点 | 图表 |
|------|:---:|----------|------|
| Overview | ✅ | 系统定位、核心价值、非目标 | — |
| Architecture | ✅ | 高层架构图 | `flowchart TD` |
| Modules | ✅ | 模块清单表格，每行链到模块设计文档 | — |
| Technical Decisions | ✅ | 关键决策 + 备选方案对比 + 取舍理由 | — |
| Data Model | 按需 | 核心数据结构与关系 | `classDiagram` |
| API Design | 按需 | 对外接口表格（方法/路径/入参/出参/错误码） | — |
| Security Considerations | ✅ | 认证、授权、数据保护、威胁模型 | — |
| Deployment | ✅ | 部署拓扑与环境差异 | `flowchart LR` |

## 模块设计文档（`docs/design/<module>/README.md`）

| 章节 | 必填 | 内容要点 | 图表 |
|------|:---:|----------|------|
| Overview | ✅ | 模块职责**与非职责**（明确边界） | — |
| Architecture | ✅ | 组件图及职责划分 | `flowchart TD` |
| Interfaces | ✅ | 公开 API + 依赖的上下游模块 | — |
| Key Sequences | 按需 | 关键交互的时序 | `sequenceDiagram` |
| State Machine | 按需 | 有状态实体时使用 | `stateDiagram-v2` |
| Error Handling | ✅ | 错误分类、传播方式、恢复策略 | — |
| Testing Strategy | ✅ | 单测/集成/E2E 覆盖范围与关键用例 | — |
| Performance Considerations | 按需 | 预期负载、瓶颈、优化点 | — |
| Future Improvements | ✅ | 已知限制与后续计划 | — |

## 模板文件

- 总体设计：`templates/design-overview.md`
- 模块设计：`templates/module-design.md`