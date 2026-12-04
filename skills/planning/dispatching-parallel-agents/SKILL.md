
---
name: dispatching-parallel-agents
description: 面对 2 个以上相互独立、无共享状态、无先后依赖的任务时使用。
---

# 并行派发 agent

## 概述

当你面对多个互不相关的失败（不同测试文件、不同子系统、不同 bug）时，逐个排查很浪费时间。每次排查彼此独立，可以并行进行。

**核心原则：** 每个独立问题域派一个 agent，让它们同时干活。

## 何时使用

```mermaid
graph TD
    A{{"存在多个失败？"}} -->|是| B{{"它们相互独立吗？"}};
    B -->|否，相关| C["单个 agent 统一排查"];
    B -->|是| D{{"能并行处理吗？"}};
    D -->|是| E["并行派发"];
    D -->|否，有共享状态| F["串行派发"];

    classDef endnode fill:#f9f;
    classDef decision fill:#ddf;
    classDef process fill:#e6f2ff;

    class A,B,D decision;
    class C,E,F process;
```

**适用：**
- 3 个以上测试文件失败，且根因各不相同
- 多个子系统各自独立地坏掉
- 每个问题无需他人上下文即可理解
- 各次排查之间没有共享状态

**不适用：**
- 失败之间有关联（修好一个可能连带修好其他）
- 需要理解整个系统的状态
- agent 之间会相互干扰（改同一批文件、占用同一资源）

## 模式

### 1. 识别独立的问题域

按「哪里坏了」对失败分组：
- 文件 A 的测试：工具审批流程
- 文件 B 的测试：批量完成行为
- 文件 C 的测试：中止功能

每个域彼此独立——修工具审批不会影响中止相关的测试。

### 2. 编写聚焦的 agent 任务

每个 agent 拿到：
- **明确范围：** 一个测试文件或一个子系统
- **清晰目标：** 让这些测试通过
- **约束：** 不要改动其他代码
- **预期产出：** 你发现了什么、修了什么，一段总结

### 3. 并行派发

```typescript
// 在 Claude Code / AI 环境中
Task("修复 agent-tool-abort.test.ts 的失败")
Task("修复 batch-completion-behavior.test.ts 的失败")
Task("修复 tool-approval-race-conditions.test.ts 的失败")
// 三者同时运行
```

### 4. 审阅与整合

agent 返回后：
- 逐个阅读总结
- 核对各项修复是否冲突
- 跑完整测试套件
- 整合所有改动

## agent prompt 的结构

好的 agent prompt 应当：
1. **聚焦** — 一个清晰的问题域
2. **自包含** — 所需上下文一应俱全
3. **对产出有具体要求** — agent 该返回什么？

```markdown
修复 src/agents/agent-tool-abort.test.ts 中 3 个失败的测试：

1. "should abort tool with partial output capture" — 期望消息中含 'interrupted at'
2. "should handle mixed completed and aborted tools" — 快速工具被中止而非完成
3. "should properly track pendingToolCount" — 期望 3 个结果却得到 0

这些是时序 / 竞态问题。你的任务：

1. 阅读测试文件，理解每个测试验证的是什么
2. 定位根因——是时序问题还是真实 bug？
3. 修复方式：
   - 用基于事件的等待替换任意超时
   - 若发现中止实现有 bug，修掉它
   - 若测试预期已随行为变化而过时，调整预期

不要只是调大超时时间——找出真正的问题。

返回：你发现了什么、修了什么的总结。
```

## 常见错误

**❌ 范围太宽：** "修好所有测试" — agent 会迷失
**✅ 具体：** "修 agent-tool-abort.test.ts" — 范围聚焦

**❌ 没有上下文：** "修一下竞态条件" — agent 不知道在哪
**✅ 给上下文：** 附上错误信息和测试名称

**❌ 没有约束：** agent 可能把整个仓库重构一遍
**✅ 有约束：** "不要改生产代码" 或 "只修测试"

**❌ 产出要求含糊：** "修好它" — 你不知道到底改了什么
**✅ 具体：** "返回根因和改动的总结"

## 为什么有些场景不该用

**失败相互关联：** 修好一个可能连带修好其他——应先统一排查
**需要全局上下文：** 必须看到整个系统才能理解
**探索式调试：** 你还不清楚到底哪里坏了
**存在共享状态：** agent 之间会相互干扰（编辑同一批文件、占用同一资源）

## 实战案例

**场景：** 大规模重构之后，3 个文件里共 6 个测试失败

**失败情况：**
- agent-tool-abort.test.ts：3 个失败（时序问题）
- batch-completion-behavior.test.ts：2 个失败（工具未被执行）
- tool-approval-race-conditions.test.ts：1 个失败（执行次数 = 0）

**判断：** 属独立问题域——中止逻辑、批量完成、竞态条件彼此分离

**派发：**
```
Agent 1 → 修 agent-tool-abort.test.ts
Agent 2 → 修 batch-completion-behavior.test.ts
Agent 3 → 修 tool-approval-race-conditions.test.ts
```

**结果：**
- Agent 1：把超时替换为基于事件的等待
- Agent 2：修复事件结构 bug（threadId 放错了位置）
- Agent 3：补上对异步工具执行完成的等待

**整合：** 三处修复彼此独立、无冲突，完整套件通过

**节省的时间：** 3 个问题并行解决，而非串行

## 核心收益

1. **并行** — 多项排查同时进行
2. **聚焦** — 每个 agent 范围窄，需要跟踪的上下文更少
3. **独立** — agent 之间互不干扰
4. **速度** — 3 个问题用 1 个问题的时间解决

## 验收

agent 返回后：
1. **逐个读总结** — 弄清改了什么
2. **检查冲突** — agent 是否动了同一处代码？
3. **跑完整套件** — 确认所有修复协同工作
4. **抽查** — agent 可能犯系统性错误
