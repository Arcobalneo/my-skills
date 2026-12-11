---
name: python-modern-stack
description: uv + Ruff + ty + Pydantic v2 现代 Python 工程规范。新建 Python 项目或单文件脚本、开发或重构代码与数据校验边界、或将旧项目迁移到现代工具链时使用。
---

# python-modern-stack

维护以 **`uv` + `Ruff` + `ty` + `Pydantic v2`** 为核心、配置收敛于**单一配置源（`pyproject.toml`）**的现代 Python 项目。执行命令前先读取当前仓库的 `pyproject.toml`（确认 `requires-python`、依赖组与工具配置），不凭假设覆盖项目约定。

## 技术栈基线

| 层级 | 标准选型 | 常用入口 |
| --- | --- | --- |
| 环境、Python 版本与包管理 | `uv` | `uv add`、`uv sync`、`uv run`、`uvx` |
| 代码检查与格式化 | `Ruff` | `uv run ruff check --fix .`、`uv run ruff format .` |
| 静态类型检查与 LSP | `ty` | `uv run ty check`（未装入 dev 依赖时用 `uvx ty check`） |
| 运行时数据边界校验 | `Pydantic v2` | `BaseModel`、`ConfigDict`、`model_validate_json` |
| 测试 | `pytest` | `uv run pytest` |
| 单一配置源 | `pyproject.toml` + `uv.lock` | `[tool.uv]`、`[tool.ruff]`、`[tool.ty]`、`[tool.pytest.ini_options]` |

## 核心工程原则

- **全托管环境**：所有依赖增删、锁文件同步与命令执行统一通过 `uv` 完成，保持跨平台 `uv.lock` 与虚拟环境隔离；临时 CLI 工具通过 `uvx` 运行。
- **单一配置源**：所有项目元数据、依赖组与工具配置集中在 `pyproject.toml`，不分散维护 `requirements.txt`、`setup.cfg`、`flake8`/`mypy` 等独立配置文件。
- **静态检查 + 运行时边界校验分工**：内部函数签名全量使用 Python 3.12+ 原生类型语法并交给 `ty` 静态验证；外部输入（HTTP、JSON、环境变量、LLM 输出）在入口经 `Pydantic v2` 解析为强类型模型，避免未校验的裸 `dict` 在业务层透传。
- **按 `requires-python` 选用新特性**：先核对 `pyproject.toml` 声明的最低 Python 版本，再决定是否使用 3.12+ `type` 别名或 3.15+ `lazy import` 等版本特性。

## 按分支读取细则

仅按当前任务涉及的分支加载对应参考文件：

- **新建项目、配置 `pyproject.toml`、写 PEP 723 单文件脚本或生成项目级 `AGENTS.md`**：先读 [references/scaffold.md](references/scaffold.md)。
- **编写或修改函数类型签名、处理 `ty` 诊断、定义 Pydantic v2 模型或 LLM 结构化输出**：先读 [references/typing-pydantic.md](references/typing-pydantic.md)。
- **改造存量旧项目（从 `pip`/`poetry`、`black`/`isort`/`flake8`、`mypy`/`pyright`、`Pydantic v1` 迁移）**：先读 [references/migrate.md](references/migrate.md)。

## 完成前强制验证闭环

交付任何代码变更前，依次执行以下毫秒级验证闭环，全部零报错通过才算完成（若项目未将 `ruff`/`ty` 列入 dev 依赖，将 `uv run` 替换为 `uvx`）：

1. **代码检查与自动修复**：`uv run ruff check --fix .`（确认无残留诊断）。
2. **代码格式化**：`uv run ruff format .`（CI 或只读检查用 `uv run ruff format --check .`）。
3. **静态类型检查**：`uv run ty check`（修复真实类型缺陷，不靠裸 `# type: ignore` 掩盖边界问题）。
4. **运行测试**：`uv run pytest`（无测试套件的独立脚本则运行 `uv run <script>.py` 验证关键路径）。

---

本 skill 为 my-skills 仓库原创，无上游。
