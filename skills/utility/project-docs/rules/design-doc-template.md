---
name: design-doc-template
description: 设计文档的模板与章节规范。创建、修改或评审总体设计文档及模块设计文档时使用。
---

撰写或评审设计文档时，必须遵循本文档规定的章节结构。

## 何时使用

- 新建或大幅修改 `docs/design/README.md`（总体设计）。
- 新建或大幅修改 `docs/design/<module>/README.md`（模块设计）。
- 评审现有设计文档的完整性。

## 通用原则

- **直接使用模板**：创建文档时，从 `templates/` 复制对应模板作为起点，不得将模板内容内联到本文件或对话中。
- **必填章节**：必须保留并填写，不得删除。
- **按需章节**：不适用时保留标题，并注明 `不适用：<原因>`，不得直接删除。
- **内容裁剪**：允许根据项目实际情况调整章节内部内容，但不得删除规定章节。
- **图表按需**：推荐图表仅作参考，不是强制要求。流程简单时可使用文字或表格。Mermaid 代码块必须保持可渲染。
- **架构图要求**：Architecture 章节必须提供架构图；其他章节根据实际需要决定是否使用图表。

## 总体设计文档（`docs/design/README.md`）

| 章节 | 必填 | 内容要点 | 图表 |
|------|:---:|----------|------|
| Overview | ✅ | 系统定位、核心价值、非目标 | — |
| Architecture | ✅ | 高层架构图 | `flowchart TD` |
| Modules | ✅ | 模块清单表格，每行链接到对应模块设计文档 | — |
| Technical Decisions | ✅ | 关键决策、备选方案对比及取舍理由 | — |
| Data Model | 按需 | 核心数据结构与关系 | `classDiagram` |
| API Design | 按需 | 对外接口表格（方法/路径/入参/出参/错误码） | — |
| Security Considerations | ✅ | 认证、授权、数据保护及威胁模型 | — |
| Deployment | ✅ | 部署拓扑及环境差异 | `flowchart LR` |

## 模块设计文档（`docs/design/<module>/README.md`）

| 章节 | 必填 | 内容要点 | 图表 |
|------|:---:|----------|------|
| Overview | ✅ | 模块职责与非职责，明确职责边界 | — |
| Architecture | ✅ | 组件图及职责划分 | `flowchart TD` |
| Interfaces | ✅ | 公开 API 及上下游依赖模块 | — |
| Key Sequences | 按需 | 关键交互时序 | `sequenceDiagram` |
| State Machine | 按需 | 存在有状态实体时使用 | `stateDiagram-v2` |
| Error Handling | ✅ | 错误分类、传播方式及恢复策略 | — |
| Testing Strategy | ✅ | 单元测试、集成测试及 E2E 的覆盖范围和关键用例 | — |
| Performance Considerations | 按需 | 预期负载、性能瓶颈及优化点 | — |
| Future Improvements | ✅ | 已知限制及后续改进计划 | — |

## 模板文件

- 总体设计：`templates/design-overview.md`
- 模块设计：`templates/module-design.md`
