# 项目初始化、单一配置源与独立脚本

仅在新建 Python 项目、整理 `pyproject.toml`、编写 PEP 723 单文件脚本或生成项目级 `AGENTS.md` 时读取本文件。

## 用 `uv` 初始化（不手写样板与版本号）

始终由当前安装的 `uv` 生成 `pyproject.toml`、依赖下限与 `uv.lock`，不在文档或模板里硬编码 Python 或第三方包版本号：

```bash
uv init <project-name>               # 需要指定解释器版本时追加 --python <version>
uv add pydantic                      # 运行时依赖，自动写入最新兼容版本并锁进 uv.lock
uv add --dev ruff ty pytest          # 开发依赖，写入 PEP 735 [dependency-groups]
```

- 需要确定性环境同步时运行 `uv sync`；需要临时切换解释器直接运行 `uv run --python <version> <cmd>`。
- 仓库提交 `uv.lock`；具体命令选项如有疑问直接查 `uv init --help` / `uv add --help`。

## `pyproject.toml` 增量工具配置

保留 `uv init` 与 `uv add` 生成的 `[project]` 与 `[dependency-groups]`，仅按需在文件末尾补充工具段：

```toml
[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

- **版本单一真源**：`Ruff` 与 `ty` 默认从 `[project].requires-python` 推导目标 Python 版本，无需重复写 `target-version` 或 `[tool.ty.environment].python-version`（仅在需要刻意覆盖下限时显式配置）。
- 其余工具选项保持默认，确有项目定制需求再增量写入 `[tool.ruff]` 或 `[tool.ty]`。

## PEP 723 单文件脚本

写独立自动化脚本或一次性工具时，直接用 `uv` 创建并维护 PEP 723 内联依赖块，无需手写头部模板或建虚拟环境：

```bash
uv init --script <script>.py         # 生成带当前 requires-python 的脚本骨架
uv add --script <script>.py pydantic # 自动写入并更新内联依赖
uv run <script>.py                   # 自动在隔离缓存中解析依赖并执行
```

## 项目级 `AGENTS.md` 模板

在新建仓库根目录放一份极简 `AGENTS.md`，只写本仓库独有的约定（Python 版本、依赖与脚本以 `pyproject.toml` 为真源，不重复缓存）：

```markdown
# AGENTS.md

遵循 `python-modern-stack` skill（`uv` + `Ruff` + `ty` + `Pydantic v2`）。

## 验证命令
- `uv run ruff check --fix .`
- `uv run ruff format --check .`
- `uv run ty check`
- `uv run pytest`

## 仓库特有约定
- 入口模块：`<src/...>`
- 额外约束：`<仅记录本仓库独有的非默认约定，无则删除>`
```
