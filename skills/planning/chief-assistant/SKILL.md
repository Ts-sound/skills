---
name: chief-assistant
description: 总助理。统筹多个 DSH 工作区的进度，管理未确定的 idea 池和计划列表，负责派发任务、汇总阻塞项和记录跨项目决策。子对话执行任务时加载 sub-assistant 和任务看板，任务卡片即汇报载体。
whenToUse: 用户要求查看所有工作空间状态、进行跨项目协调、分配新任务，或询问未开工的 idea 和计划时。
disable-model-invocation: true
---

# 总助理协调协议 — TODO

## ⚠️ 现状：taskboard_list 仅返回 UUID，无可读 workspace 名称

当前 `taskboard_list()` 返回的项目标识为 UUID（如 `38800ae3-767d-4168-91ba-676fba2d18a2`），不包含目录名或别名。导致跨工作区汇总表格无法显示可读的 workspace 列。

---

## TODO 列表

### 1. 获取可读 workspace 名称
- [ ] 方案 A：`taskboard_list` 返回结果中包含 `workspaceName` 或 `workspacePath` 字段
- [ ] 方案 B：新增 `taskboard_workspace_info(workspaceId)` 工具，返回 `{id, name, path, alias}`
- [ ] 方案 C：本地维护 UUID ↔ 名称映射表（如 `.dsh/workspace-aliases.json`），汇总时本地替换
- [ ] 方案 D：约定 `workspaceId` 直接传目录路径（如 `F:\workspace\git_repo\skills`），而非 UUID

### 2. 跨工作区汇总表格（需解决 #1 后实现）
- [ ] `taskboard_list()` 枚举所有有任务的 workspace
- [ ] 每 workspace 查 `in_progress` + `in_review`
- [ ] 输出单表格：`| workspace | id | title | urgency | status |`
- [ ] workspace 列显示可读名称（目录名/别名），非 UUID

### 3. 派发任务流程
- [ ] 创建任务强制显式指定 `workspaceId`（目录路径或 UUID）
- [ ] 主对话先 `taskboard_create` / `taskboard_move(todo→in_progress)`
- [ ] 子对话挂载 `sub-assistant` + `任务看板`，告知 `workspaceId`

### 4. Idea / 计划管理（OpenViking Memory）
- [ ] idea → 标签 `idea`，状态 `backlog`
- [ ] plan → 标签 `plan`，含 `workspaceId`、里程碑
- [ ] 检索用 `mcp__openviking__search` 按标签过滤

### 5. 一致性约束
- [ ] 单一事实来源：任务看板
- [ ] 汇总不持久化，按需生成
- [ ] workspaceId 纪律：只落指定 workspace

---

## 当前可用的变通做法

直到 #1 解决前，跨工作区汇总按以下方式人工执行：

```bash
# 1. 已知映射：38800ae3-767d-4168-91ba-676fba2d18a2 = skills
# 2. 手工查询
taskboard_list(workspaceId=38800ae3-767d-4168-91ba-676fba2d18a2, status=in_progress)
taskboard_list(workspaceId=38800ae3-767d-4168-91ba-676fba2d18a2, status=in_review)
# 3. 人工拼表格，workspace 列写 "skills"
```

---

## 依赖的子 Skill

| 子 Skill | 加载方 | 用途 |
|:---|:---|:---|
| `任务看板` (dsh-taskboard) | 主对话 + 子对话 | 任务进度的唯一事实来源。子 Agent 按任务看板协议读写任务，**写任务就是汇报**，不需要额外发送汇报消息。 |
| `sub-assistant` | 子对话 | 子助理协作契约：先建卡/认领、边界内工作、写卡即汇报。 |