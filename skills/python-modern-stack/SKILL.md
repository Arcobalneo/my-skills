---
name: python-modern-stack
description: uv + Ruff + ty + Pydantic v2 现代 Python 工程规范。编写、初始化或改造 Python 项目与脚本时使用。
---

# python-modern-stack

所有 Python 项目与脚本统一遵循以下现代工具链规范，并始终采用各工具的最新稳定版行为（不确定选项时以当前环境 `--help` 与 `pyproject.toml` 为准）：

1. **包与环境（`uv`）**：用 `uv` 统一管理 Python 版本、依赖、锁文件（`uv.lock`）、命令执行与 PEP 723 单文件脚本（`uv init`、`uv add`、`uv sync`、`uv run`、`uvx`），不用 `pip`、`poetry`、`conda` 或手工 `venv`。
2. **Lint 与格式化（`Ruff`）**：用 `Ruff` 统一代码检查与格式化（`uv run ruff check --fix .` 与 `uv run ruff format .`），不用 `black`、`isort`、`flake8`。
3. **静态类型与注解（`ty`）**：函数参数与返回值全部标注现代原生类型（`list[str]`、`X | None`、`type Alias = ...`，遵循 `pyproject.toml` 的 `requires-python`；不从 `typing` 导入历史泛型 `List`、`Optional`、`Union`），用 `uv run ty check` 校验，不用 `mypy` 或 `pyright`。
4. **数据校验（`Pydantic v2`）**：外部数据边界与结构化模型统一使用 Pydantic v2 API（`model_config = ConfigDict(...)`、`model_validate`、`model_validate_json`、`model_dump`、`model_dump_json`、`field_validator`、`model_validator`），不用已废弃的 v1 API（`.dict()`、`.json()`、`.parse_obj()`、`class Config:`、`@validator`）。
5. **单一配置源（`pyproject.toml`）**：所有项目元数据、依赖组与工具配置（`[tool.uv]`、`[tool.ruff]`、`[tool.ty]`、`[tool.pytest.ini_options]`）集中在 `pyproject.toml`；由 `uv` 动态写入依赖版本、工具默认复用 `requires-python`，不分散维护 `requirements.txt`、`.flake8`、`mypy.ini` 等旧配置文件。

## 完成前验证闭环

每次代码变更后按序执行，全部零报错通过才算完成（未将 `ruff` / `ty` 装入项目依赖时改用 `uvx`）：

1. `uv run ruff check --fix .`
2. `uv run ruff format .`
3. `uv run ty check`
4. `uv run pytest`（项目含测试时）

---

本 skill 为 my-skills 仓库原创，无上游。
