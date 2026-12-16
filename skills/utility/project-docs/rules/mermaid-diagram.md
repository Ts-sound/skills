# Mermaid Diagram Rules

Mermaid 图表使用规范，按需加载。

## 图表类型选择

根据表达目标选择合适的图表类型：

| 场景 | 图表类型 |
|------|----------|
| 架构概览 | `flowchart TD` |
| 模块结构 | `flowchart LR` |
| 数据流图 | `flowchart TB` |
| 类结构 | `classDiagram` |
| 时序/交互 | `sequenceDiagram` |
| 状态机 | `stateDiagram-v2` |
| 甘特图 | `gantt` |
| 饼图 | `pie` |
| 用户旅程 | `journey` |

## 数据流图要求

模块间数据流图必须同时标注：

- **消息类型**：具体的数据类型，如 `sensor_msgs::Imu`。
- **数据含义**：数据的业务含义，如 `IMU data`。

示例参见 `../rules/dataflow.md`。仅当该文件存在时加载参考示例。

## 样式规范

- 使用 `classDef` 定义不同节点类型的样式。
- 使用 `subgraph` 对相关节点分组。
- 保持图表简洁，避免不必要的装饰。

## 直接生成

直接编写 Mermaid 图表，无需调用外部 skill。

## 校验要求

- 确保 Mermaid 语法正确且可渲染。
- 确保节点、连线及标签准确表达实际关系。
- 不得添加代码或架构中不存在的组件及关系。
