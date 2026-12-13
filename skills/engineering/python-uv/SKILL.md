---
name: python-uv
description: uv 管理 Python 项目的规范：初始化、依赖分层、锁文件、镜像源、Docker、CI、以及从 GitHub clone 项目时按仓库状态分流初始化。当用户要新建 Python 项目、配置 Python 环境、管理依赖、装 Python 版本、写 Dockerfile 或 CI、遇到 requirements.txt 迁移、锁文件不一致、镜像源配置问题时使用；用户提到 uv、pyproject.toml、uv.lock、uv sync、uv run、virtualenv、pyenv、pip install 时也应使用，即使用户没有明确说"用 uv"。
---

# Skill：uv Python 环境规范化管理

## 1. 核心原则

1. **每个项目独立环境，绝不碰系统 Python。** 不得 `sudo pip install`，不得向系统解释器安装任何项目依赖。
2. **`pyproject.toml` 是唯一项目配置源。** 依赖、Python 版本要求、镜像源、工具配置全部收敛到 `pyproject.toml`。
3. **`uv.lock` 必须提交到版本控制。** 应用项目和库项目都应提交，以保证开发与部署可复现。

### 1.3 `uv.lock` 提交决策表

| 项目类型 | uv.lock 是否提交 | 理由 |
|----------|------------------|------|
| **应用/CLI/服务**（最终部署、供 `uvx` 安装） | ✅ **必须提交** | 锁定部署版本，clone 即用，CI 可复现 |
| **库/包**（发布到 PyPI） | ✅ **建议提交** | 保证开发环境一致，发布时不随包分发 |
| **模板/脚手架** | ❌ 不提交 | 使用者需自行解析最新依赖 |
4. **CI 使用 `uv sync --locked`，禁止裸 `pip install -r requirements.txt`。** `--locked` 在锁文件与 `pyproject.toml` 不一致时直接失败，防止部署未经验证的依赖版本。
5. **镜像源必须作为项目决策写入 `pyproject.toml`，随 `uv.lock` 一同提交。** 禁止开发者通过用户级配置或环境变量私下切换索引，避免锁文件漂移。


## 2. 安装 uv

### 2.1 推荐方式：独立安装器

macOS / Linux：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows（PowerShell）：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

独立安装器不依赖 Python 环境，是官方推荐的首选方式。

### 2.2 备选方式

- Homebrew：`brew install uv`
- pipx：`pipx install uv`

安装后验证：`uv --version`。


## 3. 项目初始化与标准结构

### 3.1 从零新建项目

```bash
uv init my-project
cd my-project
```

`uv init` 生成 `pyproject.toml`，并在首次运行项目命令（`uv run` / `uv sync` / `uv lock`）时惰性创建 `.venv/` 和 `uv.lock`。库项目使用：

```bash
uv init --lib mypkg
```

如果项目不需要被打包分发（如内部脚本、简单应用），使用 `--no-package` 创建扁平、非打包布局：

```bash
uv init --no-package
```

### 3.2 标准项目结构

```
my-project/
├── .venv/               # 虚拟环境（不提交）
├── pyproject.toml       # 唯一配置源（提交）
├── uv.lock              # 锁文件（提交）
├── .python-version      # Python 版本固定（提交）
├── src/                 # 推荐 src 布局
│   └── my-project/
├── tests/
└── README.md
```

`.venv/` 加入 `.gitignore`；`pyproject.toml`、`uv.lock`、`.python-version` 必须提交。


## 4. 从 GitHub Clone 项目的初始化

从远程仓库 clone 下来的项目，初始化方式**完全取决于仓库中是否已有 `pyproject.toml` 和 `uv.lock`**。核心决策规则只有一条：**已有 `pyproject.toml` 就不要 `uv init`，直接 `uv sync`；没有 `pyproject.toml` 才需要 `uv init` 建立 uv 管理基线。**

### 4.1 场景一：仓库已有 `pyproject.toml` + `uv.lock`（标准 uv 项目）

```bash
git clone https://github.com/username/project.git
cd project
uv sync
```

`uv sync` 会：

- 根据 `.python-version` / `pyproject.toml` 安装所需 Python 版本（本机缺失时）；
- 创建 `.venv/`（如果尚不存在）；
- 根据 `uv.lock` 安装精确锁定版本的依赖，并移除环境中多余的包。

**不要从原机器复制 `.venv/`。** 只依赖源码、`pyproject.toml` 和 `uv.lock` 即可在任何机器上重建完全一致的环境。

### 4.2 场景二：仓库只有 `requirements.txt` 或遗留结构（无 `pyproject.toml`）

如果仓库没有 `pyproject.toml`，说明维护者尚未迁移到 uv。你需要在本地为项目建立 uv 管理基线：

```bash
cd project

# 1. 只生成 pyproject.toml，不创建 README、src/、.python-version 等额外文件
uv init --bare

# 2. 将 requirements.txt 中的依赖导入 pyproject.toml 并生成 uv.lock
uv add -r requirements.txt
```

`uv init --bare` 的行为是：**仅创建 `pyproject.toml`**，禁用 `README.md`、`src/` 树、`.python-version` 等额外文件的生成，**也不会自动添加 `[build-system]`**。对于已有完整目录结构的现有项目，这是侵入性最小的方式。

> ⚠️ `uv init --bare` **不会写入 `[build-system]`**。
> 若项目后续需要 `uv build` / 发布到 PyPI，需手动补全：
> ```toml
> [build-system]
> requires = ["setuptools>=68.0", "wheel"]
> build-backend = "setuptools.build_meta"
> ```
> 或改用 `uv init --lib` / 普通 `uv init` 再手动删多余文件。

`uv add -r requirements.txt` 会将依赖写入 `pyproject.toml` 的 `[project.dependencies]`，同时生成 `uv.lock` 并创建/同步 `.venv/`。

完成后，`requirements.txt` 可以删除，后续统一使用 `uv add` / `uv remove` / `uv sync` / `uv run`。**如果这是你维护的仓库，应将 `pyproject.toml` 和 `uv.lock` 提交回远程仓库**；如果只是临时本地使用，至少保留 `uv.lock` 以便复现。

### 4.3 场景三：仓库有 `pyproject.toml` 但没有 `uv.lock`

```bash
uv sync
```

uv 会自动解析依赖并生成 `uv.lock`。**建议将生成的 `uv.lock` 提交回仓库**，否则每次 clone 都可能解析出不同的依赖版本，失去可复现性。

### 4.4 如果 `uv init` 报错 "project already exists"

`uv init` 在目标目录已存在 `pyproject.toml` 时会直接报错退出。此时不要强行初始化，先判断：

- 如果已有 `pyproject.toml` **包含 `[project]` 表**，说明项目已是 uv/PEP 621 项目，直接 `uv sync` 即可；
- 如果已有 `pyproject.toml` 但**只包含工具配置、缺少 `[project]` 表**，可以手动添加 `[project]` 元数据，或使用 `uv init --bare --name <项目名>` 在确认不覆盖现有文件的前提下建立项目表；
- 如果存在 `setup.py` / `setup.cfg` 等旧标识文件，`uv init` 也可能将其识别为"项目已存在"。这种情况下，优先使用 `uv init --bare` 并手动整理 `pyproject.toml`，而不是删除旧文件。

### 4.5 Clone 场景速查

| 仓库状态 | 命令 | 是否修改仓库文件 |
|---|---|---|
| 有 `pyproject.toml` + `uv.lock` | `uv sync` | 否（仅本地生成 `.venv/`） |
| 只有 `requirements.txt` / 遗留结构 | `uv init --bare` → `uv add -r requirements.txt` | **是**（新增 `pyproject.toml`、`uv.lock`） |
| 有 `pyproject.toml` 无 `uv.lock` | `uv sync` | 是（新增 `uv.lock`） |

无论哪种场景，**都不需要先手动激活虚拟环境**。`uv sync` 之后直接 `uv run python ...` 或 `uv run pytest` 即可。


## 5. Python 版本管理（替代 pyenv）

uv 自身即可安装和管理 Python 版本，无需 pyenv 或系统包管理器。

### 5.1 安装与查看

```bash
uv python install 3.12
uv python install 3.11 3.12 3.13    # 一次安装多个版本
uv python list                       # 已安装 + 可下载版本
uv python find                       # 当前项目实际使用的解释器路径
```

### 5.2 固定项目 Python 版本

```bash
uv python pin 3.12
```

该命令在当前目录写入 `.python-version`，后续所有 `uv` 命令自动使用该版本。**`.python-version` 应提交到仓库**，保证团队和 CI 使用同一解释器版本。


## 6. 依赖管理规范

### 6.1 依赖分层：运行时 vs 开发时

| 字段 | 用途 | 典型内容 |
|---|---|---|
| `project.dependencies` | 运行时依赖（会被发布/部署） | `httpx`、`pydantic` |
| `project.optional-dependencies` | 面向用户的可选 extras | `[project.optional-dependencies] extra = [...]` |
| `dependency-groups` | 仅开发者使用（PEP 735） | `pytest`、`ruff`、`mypy` |

**开发工具必须放入 `[dependency-groups]`，不要放入 `optional-dependencies`。** Extras 是给用户用的，dependency-groups 是给开发者用的。PEP 735 的 `[dependency-groups]` 不会被打入分发包，且 `uv sync` 默认会安装 `dev` 组。

### 6.1.1 `dependency-groups` 组名约定

**组名约定**：
- `dev` = 通用开发工具（`pytest`、`ruff`、`mypy`、`pre-commit`）
- `test` = 仅测试相关（如 `pytest-cov`、`hypothesis`）
- `docs` = 文档构建（`sphinx`、`mkdocs`）
- `release` = 发布工具（`twine`、`build`）

`uv sync` 默认安装 `dev` 组；CI 按需 `uv sync --group test --group docs`。

### 6.2 添加与移除依赖

```bash
uv add httpx 'pydantic>=2.7'
uv add --dev pytest ruff
uv remove httpx
```

`uv add` 同时更新 `pyproject.toml`、`uv.lock` 并同步环境。`uv add --dev` 自动在 `[dependency-groups]` 下创建 `dev` 组。

### 6.3 版本约束策略

- **运行时依赖只设下界**，精确版本交给 `uv.lock` 锁定。
- **不要 blanket 设上界**（如 `<4`），除非该依赖有明确的 breaking 历史，否则会导致下游解析困难。

### 6.4 从 `requirements.txt` 迁移

```bash
uv add -r requirements.txt
```

迁移后删除 `requirements.txt`。如需为旧工具导出：

```bash
uv export --format requirements-txt --output-file requirements.txt
```


## 7. 镜像源配置（中国区推荐）

### 7.1 关键前提：uv 镜像独立于 pip

uv **不读取** pip 的 `pip.conf` / `pip.ini`，必须通过 uv 自身的配置机制设置镜像。

### 7.2 配置优先级（从高到低）

1. 命令行参数（`--index-url` / `--default-index`）
2. 环境变量（`UV_INDEX_URL` / `UV_DEFAULT_INDEX`）
3. 项目级配置（`pyproject.toml` 中的 `[tool.uv]`）
4. 用户级配置（`~/.config/uv/uv.toml`）
5. 系统级配置（`/etc/uv/uv.toml`）

项目级覆盖用户级，用户级覆盖系统级；环境变量覆盖所有持久化配置；命令行参数覆盖一切。

### 7.3 团队推荐方式：项目级 `pyproject.toml`（必须随项目提交）

```toml
[[tool.uv.index]]
url = "https://pypi.tuna.tsinghua.edu.cn/simple"
default = true
```

`default = true` 使该源成为默认索引，替代 PyPI 官方源。这是最适合团队的方式：配置随仓库走，克隆即生效，天然保证团队一致性，且会随 `uv.lock` 一同锁定。

> **要求 uv ≥ 0.4.0**（2024-06 发布）。旧版本只支持 `[tool.uv]` 下的 `index-url` 字符串，不支持数组语法。
> ```toml
> # uv < 0.4.0 兼容写法（不推荐新项目用）
> [tool.uv]
> index-url = "https://pypi.tuna.tsinghua.edu.cn/simple"
> ```

其他可选镜像：

| 镜像 | URL |
|---|---|
| 清华（推荐默认） | `https://pypi.tuna.tsinghua.edu.cn/simple` |
| 阿里云 | `https://mirrors.aliyun.com/pypi/simple/` |
| 中科大 | `https://mirrors.ustc.edu.cn/pypi/simple` |

### 7.4 环境变量方式（仅限 CI 临时覆盖）

```bash
export UV_INDEX_URL="https://pypi.tuna.tsinghua.edu.cn/simple"
```

**不要将环境变量作为团队统一方案**，因为它无法随仓库传递，新成员容易遗漏，且会与 `pyproject.toml` 中的配置产生冲突。

### 7.5 必须写入规范的警告：镜像源与 `uv.lock` 的一致性

将镜像源写入 `pyproject.toml` 后，`uv.lock` 中会记录该索引 URL。如果开发者通过用户级配置或 `UV_INDEX_URL` 私下切换索引，而 `uv.lock` 中记录的是项目配置的镜像，**锁文件与实际解析行为可能不一致**，`uv sync --locked` 可能失败。

**`uv sync --frozen` 会忽略所有索引配置，直接使用 `uv.lock` 中硬编码的 URL**，即使设置了镜像环境变量也不会生效。团队规范应统一使用 `--locked`，而非 `--frozen`，以保留一致性校验能力。

### 7.6 镜像源不可用时的临时绕过

```bash
UV_INDEX_URL=https://pypi.org/simple uv lock --refresh
```

该操作会改变 `uv.lock` 中的索引 URL，**必须作为显式变更提交审查**，不应在常规依赖更新中无意触发。


## 8. 虚拟环境操作

### 8.1 创建

`uv init` 后首次运行项目命令时，uv 会惰性创建 `.venv/`。手动创建：

```bash
uv venv                          # 默认 .venv
uv venv my-env                   # 指定名称
uv venv --python 3.11            # 指定 Python 版本
```

`uv venv` 替代 `python -m venv` 和 `virtualenv`。

### 8.2 激活（非必需）

uv 的核心理念是 **"不需要手动激活"**：`uv run`、`uv sync`、`uv add` 会自动找到并使用项目的 `.venv/`。如果习惯传统方式，也可以激活：

```bash
source .venv/bin/activate        # Linux/macOS
.venv\Scripts\activate           # Windows
```

但应逐步养成 **优先使用 `uv run`** 的习惯。

### 8.3 同步环境

```bash
uv sync                  # 使 .venv 与 uv.lock 完全一致
uv sync --locked         # CI 用：锁文件过期则失败
uv sync --no-dev         # 不安装 dev 依赖（部署用）
```

`uv sync` 默认执行精确同步，**手动往 `.venv` 里额外安装的包可能在下次 `uv sync` 时被移除**。需要保留的依赖应通过 `uv add` 声明。


## 9. 运行命令：`uv run` 替代"先激活再跑"

```bash
uv run python main.py
uv run pytest
uv run uvicorn main:app --reload
```

`uv run` 的保证是：**命令永远在锁文件精确锁定的环境中执行**。如果环境缺失或锁文件过期，uv 会先自动锁定并同步，再执行命令。这是 uv 工作流中最重要的日常命令，应完全替代"`source .venv/bin/activate` → `python ...`"的旧模式。

### 9.1 `uv run` 的隐式同步与缓存

`uv run` 会在必要时自动 `uv sync`，**下载的 wheel 缓存在 `UV_CACHE_DIR`**（默认 `~/.cache/uv`）。

**CI 必须设置缓存键包含 `uv.lock` 哈希**，并在最后清理：

```yaml
- uses: astral-sh/setup-uv@v5
  with:
    enable-cache: true
    cache-key: ${{ runner.os }}-uv-${{ hashFiles('uv.lock') }}

# 流水线末尾
- run: uv cache prune --ci
```

**本地开发**：定期 `uv cache clean` 释放空间。


## 10. 工具运行：`uvx` 与 `uv tool run`

对于**不属于项目依赖**的 CLI 工具，使用临时隔离环境运行：

```bash
uvx ruff check .
```

`uvx` 是 `uv tool run` 的别名，在临时虚拟环境中安装并运行工具，不污染项目环境。

**例外**：如果工具需要读取项目依赖（如 `pytest`、`mypy` 需要项目已安装的包），应使用 `uv run pytest` 而非 `uvx pytest`。


## 11. 一次性脚本：PEP 723 内联元数据

仓库中的维护脚本、数据同步脚本不应假设"全局已经装了什么"。使用 PEP 723 内联依赖声明：

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["httpx", "rich"]
# ///
import httpx
...
```

直接运行：

```bash
uv run script.py
```

uv 会解析内联依赖、缓存并执行，不污染任何项目环境或全局环境。


## 12. Docker 集成规范

### 12.1 多阶段构建示例

```dockerfile
# ---------- Build stage ----------
FROM python:3.12-slim AS builder
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/
ENV UV_COMPILE_BYTECODE=1
ENV UV_LINK_MODE=copy
WORKDIR /app

COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-editable --no-dev

COPY . .
RUN uv sync --locked --no-editable --no-dev

# ---------- Runtime stage ----------
FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /app/.venv /app/.venv
COPY --from=builder /app /app
ENV PATH="/app/.venv/bin:$PATH"
CMD ["python", "-m", "yourapp"]
```

关键要点：

- 使用官方 `ghcr.io/astral-sh/uv` 镜像，通过 `COPY --from` 集成，**最终镜像不包含 uv 和构建工具**。
- **`UV_COMPILE_BYTECODE=1`**：容器启动更快。
- **`UV_LINK_MODE=copy`**：跨阶段复制 venv 时避免硬链接失效。
- **`--no-editable`**：将项目作为普通包安装，最终镜像不依赖源码树。
- **先复制 `pyproject.toml` + `uv.lock`，再 `uv sync`**，充分利用 Docker 层缓存。
- Docker 中使用 **`uv sync --locked`**，与 CI 保持一致；避免 `--frozen`，因为它会忽略镜像源配置并直接使用锁文件中的 URL。

### 12.1.1 `--locked` vs `--frozen` 选型对比

| 标志 | 行为 | 适用场景 |
|------|------|----------|
| `--locked` | 校验锁文件一致性，**允许**按 `pyproject.toml` 镜像源重新下载 | **CI / Docker / 生产部署**（推荐） |
| `--frozen` | 完全离线，**忽略** `pyproject.toml` 镜像源，直接用 `uv.lock` 里的硬编码 URL | 仅用于完全断网的离线构建镜像 |

**实战**：`xcom-video-downloader` Dockerfile 用 `--locked`，清华镜像生效；若用 `--frozen` 会走 PyPI 官方源，国内极慢。

### 12.2 `.dockerignore`

```
.venv/
.git/
__pycache__/
*.pyc
.pytest_cache/
.ruff_cache/
```


## 13. CI/CD 集成规范

### 13.1 必守规则

| 规则 | 理由 |
|---|---|
| 使用 `astral-sh/setup-uv` 官方 Action | 自动安装并支持缓存持久化 |
| 执行 `uv sync --locked` | 锁文件过期直接失败，防止部署未测试依赖 |
| 不要 `pip install -r requirements.txt` | 绕过锁文件，不可复现 |
| 启用缓存，以 `uv.lock` 为缓存键 | 未变依赖不重复安装 |
| 巨型流水线末尾执行 `uv cache prune --ci` | 控制缓存体积 |

### 13.2 GitHub Actions 最小示例

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: astral-sh/setup-uv@v5
        with:
          enable-cache: true

      - run: uv sync --locked
      - run: uv run pytest
```

多 Python 版本矩阵测试时，在 `setup-uv` 中指定版本，并保持 `--locked`。如需在 CI 中临时覆盖镜像（仅在项目未配置镜像或镜像故障时使用）：

```yaml
      - run: uv sync --locked
        env:
          UV_INDEX_URL: https://pypi.tuna.tsinghua.edu.cn/simple
```

`UV_INDEX_URL` 仅在 `--locked` 模式下参与解析；`--frozen` 会忽略它，直接使用 `uv.lock` 中硬编码的 URL。

### 13.2.1 `--locked` vs `--frozen` 选型对比

| 标志 | 行为 | 适用场景 |
|------|------|----------|
| `--locked` | 校验锁文件一致性，**允许**按 `pyproject.toml` 镜像源重新下载 | **CI / Docker / 生产部署**（推荐） |
| `--frozen` | 完全离线，**忽略** `pyproject.toml` 镜像源，直接用 `uv.lock` 里的硬编码 URL | 仅用于完全断网的离线构建镜像 |


## 14. 反模式清单（Skill 红线）

- ❌ `sudo pip install <pkg>`
- ❌ 向系统 Python / 全局环境安装项目依赖
- ❌ 新项目使用 `pip install -r requirements.txt` 替代 `uv sync --locked`
- ❌ 不提交 `uv.lock`
- ❌ 把 dev 工具放进 `project.optional-dependencies` 而不是 `dependency-groups`
- ❌ 运行时依赖 blanket 设上界（如 `<4`）
- ❌ 维护脚本假设"全局已安装某些包"，不使用 PEP 723
- ❌ Docker 最终镜像中包含 uv、编译器和 dev 依赖
- ❌ CI 中不校验锁文件一致性就直接安装
- ❌ 将镜像源配置在用户级 `uv.toml` 中作为团队统一方案
- ❌ 开发者本地使用与项目 `pyproject.toml` 不一致的索引源
- ❌ CI 中通过环境变量切换索引后不重新校验 `uv.lock` 一致性
- ❌ 在生产/CI 中使用 `uv sync --frozen` 替代 `--locked`（会绕过镜像配置和一致性校验）
- ❌ **对已有 `pyproject.toml` 的 clone 项目盲目执行 `uv init`**（会报错或引入不必要的文件变更）
- ❌ **从原机器复制 `.venv/` 到新 clone 的项目**（应依赖 `uv sync` 重建）


## 15. 附录：`pyproject.toml` 审查清单

代码审查时可直接对照：

- [ ] `[project]` 表完整：`name`、`version`、`description`、`requires-python`、`dependencies`
- [ ] `[project.optional-dependencies]` 仅含面向用户的 extras
- [ ] `[dependency-groups]` 含 `dev` 组，开发工具全在里面
- [ ] `[build-system]` 存在（`setuptools`/`wheel` 或 `hatch`/`flit`/`pdm`）
- [ ] `[tool.uv]` 镜像源用 `[[tool.uv.index]]` + `default = true`
- [ ] 无 `[tool.pytest.ini_options]` 等工具配置散落在根表（应归入各自 `[tool.*]`）
- [ ] 版本号单一事实来源：`[project].version` 或 `dynamic = ["version"]` + `hatchling`/`setuptools_scm`


## 16. 实战暴露的小坑（FAQ / 反模式补充）

| 现象 | 原因 | 修正 |
|------|------|------|
| `uv init` 报错 "project already exists" 但目录里只有 `setup.py` | uv 识别旧标识文件 | 用 `uv init --bare` 或先重命名 `setup.py` |
| `uv sync` 报错 "no Python interpreter found" | 缺 `.python-version` 且系统无匹配版本 | `uv python install 3.12 && uv python pin 3.12` |
| `uv run pytest` 找不到项目包 | 包未安装（非 editable） | `uv sync` 默认 editable；若 `--no-editable` 需 `uv add -e .` |
| Docker 层缓存失效 | `COPY . .` 在 `uv sync` 前 | 先 `COPY pyproject.toml uv.lock .` 再 `uv sync`，最后 `COPY . .` |
| 团队成员 `uv sync` 版本不一致 | 有人用 `UV_INDEX_URL` 环境变量覆盖 | 统一走 `pyproject.toml` 镜像源，禁用用户级配置 |


## 17. 速查卡

| 场景 | 命令 |
|---|---|
| 从零新建项目 | `uv init my-project` |
| 新建非打包项目 | `uv init --no-package` |
| **Clone 已有 uv 项目（有 `uv.lock`）** | **`uv sync`** |
| **Clone 遗留项目（只有 `requirements.txt`）** | **`uv init --bare` → `uv add -r requirements.txt`** |
| **Clone 有 `pyproject.toml` 无 `uv.lock`** | **`uv sync`（提交生成的 `uv.lock`）** |
| 固定 Python 版本 | `uv python pin 3.12` |
| 添加运行时依赖 | `uv add httpx` |
| 添加 dev 依赖 | `uv add --dev pytest` |
| 移除依赖 | `uv remove httpx` |
| 同步环境 | `uv sync` / `uv sync --locked` |
| 运行项目命令 | `uv run python main.py` |
| 临时运行 CLI 工具 | `uvx ruff check .` |
| 手动创建虚拟环境 | `uv venv --python 3.11` |
| 迁移 requirements.txt | `uv add -r requirements.txt` |
| 导出 requirements.txt | `uv export --format requirements-txt` |
| 安装 Python | `uv python install 3.12` |
| 查看 Python 版本 | `uv python list` / `uv python find` |
| 项目级镜像源 | `[[tool.uv.index]]` + `default = true` 写入 `pyproject.toml` |
| CI 临时覆盖镜像 | `UV_INDEX_URL=... uv sync --locked` |


以上规范以 **"项目即环境、锁文件即契约、`uv run` 即执行入口、镜像源随项目走、clone 项目按仓库状态分流初始化"** 为核心逻辑，可直接作为团队 `uv` 使用规范或 `SKILL.md` 落地。
