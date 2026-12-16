# Directory Structure Rules

项目文档目录结构规范，按需加载。

## 目录结构

```text
docs/
├── design/                     # 设计文档
│   ├── README.md               # 系统总体设计
│   └── <module>/README.md      # 模块设计
├── plans/                      # 实施计划（writing-plans）
│   └── YYYY-MM-DD-<topic>.md
├── requirements.md             # 需求文档
└── terminology.md              # 术语定义

根目录文档：
├── README.md                   # 主文档（英文）
├── README.zh.md                # 中文文档（可选）
└── AGENTS.md                   # AI 协作规范
```

## 目录结构规则

- 上述结构是推荐基线，不要求一次性创建所有目录和文件。
- 根据项目实际情况创建必要的目录和文档。
- 创建或重组目录前，先检查现有结构。
- 优先保留已有目录和文档，不得无故删除或重命名。
- 不创建空洞或重复的文档。

## 设计 vs 计划

- `docs/design/` — **是什么**：系统架构、模块设计及设计决策。
- `docs/plans/` — **怎么做**：实施步骤、任务分解及执行计划。

两者必须分开存放，不得混写。

## 模块命名

- 使用简短名称：`auth/`，不使用 `authentication/`。
- 使用小写字母和短横线：`api-gateway/`，不使用 `APIGateway/`。
