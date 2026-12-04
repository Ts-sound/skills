# 项目 AGENTS 模板

把本文件复制到项目根目录作为 `AGENTS.md`，让 AI agent 了解项目约定。

## 技术栈

- 前端：[e.g., React 18 + TypeScript + Vite]
- 后端：[e.g., Node.js + Express + PostgreSQL]
- 部署：[e.g., Docker + AWS]

## 编码规范

- 使用 [e.g., ESLint + Prettier]
- 组件使用 [e.g., 函数式 + Hooks]
- 状态管理使用 [e.g., Zustand]
- API 调用使用 [e.g., React Query]

## 目录结构

- `/src/components` - 可复用组件
- `/src/features` - 功能模块
- `/src/hooks` - 自定义 Hooks
- `/src/utils` - 工具函数

## 命名规范

- 组件：PascalCase
- 函数：camelCase
- 常量：UPPER_SNAKE_CASE
- 文件：kebab-case

## 文档约定

- 设计文档：`docs/design/`，总体设计 `docs/design/README.md`，模块设计 `docs/design/<module>/README.md`
- 实施计划：`docs/plans/YYYY-MM-DD-<topic>.md`
- 工作流状态（可选）：`docs/workflow/<feature-slug>.yaml`

## Git 提交规范

- `feat`: 新功能
- `fix`: Bug 修复
- `refactor`: 重构
- `docs`: 文档更新
- `test`: 测试
- `chore`: 构建/工具

## Agent 使用指南

### 新功能开发

```
@architect 设计方案
@explorer 搜索相关代码
@plan 制定实施计划
@build 实现功能
@reviewer 审查代码
```

### Bug 修复

```
@explorer 定位问题
@architect 分析原因
@build 修复 Bug
@tester 回归测试
```

### 代码审查

```
@reviewer 审查代码，检查：
1. 安全性
2. 性能
3. 可维护性
4. 测试覆盖
```

## 完成标准

- 实现前先有失败的测试
- 合并前跑完验证命令并贴出输出
- 设计文档与代码同步更新