# 存量 Python 项目现代化迁移清单

仅在将已有旧项目迁移到 `uv` + `Ruff` + `ty` + `Pydantic v2` 时读取本文件。按小步可验证的顺序推进，每完成一层立刻运行对应检查并确认测试通过。

## 工具替换对照

| 旧工具 / 配置文件 | 现代替代 | 迁移动作 |
| --- | --- | --- |
| `pip` / `requirements*.txt` / `virtualenv` / `pyenv` | `uv` + `pyproject.toml` + `uv.lock` | `uv init` 或补齐 `pyproject.toml`，用 `uv add -r requirements.txt` 导入依赖后删除旧锁/清单 |
| `poetry` / `pipenv` | `uv` | 将 `[tool.poetry.*]` 迁为标准 PEP 621 `[project]` 与 `[dependency-groups]`，生成 `uv.lock` 后移除旧锁文件 |
| `flake8` / `black` / `isort` / `pyupgrade` / `autoflake` | `Ruff` | 将规则迁入 `[tool.ruff]`，移除 `.flake8`、`setup.cfg` 等碎片配置 |
| `mypy` / `pyright` | `ty` | 引入 `ty`（默认复用 `requires-python`，仅需自定义规则时补充 `[tool.ty]`），运行 `uv run ty check` 逐步收敛诊断后移除 `mypy.ini` / `pyrightconfig.json` |
| `Pydantic v1` | `Pydantic v2` | 按下表替换废弃 API，并补齐边界单测 |

## Pydantic v1 → v2 高频替换对照

| Pydantic v1 写法 | Pydantic v2 标准写法 |
| --- | --- |
| `class Config:` | `model_config = ConfigDict(...)` |
| `Model.parse_obj(data)` | `Model.model_validate(data)` |
| `Model.parse_raw(raw)` | `Model.model_validate_json(raw)` |
| `obj.dict()` | `obj.model_dump()` |
| `obj.json()` | `obj.model_dump_json()` |
| `Model.schema()` | `Model.model_json_schema()` |
| `@validator(...)` | `@field_validator(...)`（搭配 `@classmethod`） |
| `@root_validator` | `@model_validator(mode="before" \| "after")` |

## 推荐迁移顺序

1. **先切 `uv`**：建立 `pyproject.toml` 与 `uv.lock`，确保 `uv sync` 和现有 `uv run pytest` 全绿。
2. **再切 `Ruff`**：引入 `[tool.ruff]`，运行 `uv run ruff check --fix .` 与 `uv run ruff format .`（可用 `UP` 规则自动将大部分旧 `typing.List`/`Optional` 升级为原生语法）。
3. **接入 `ty`**：运行 `uv run ty check`，优先修复真实类型 bug 与边界空值，再清理旧 `mypy`/`pyright` 配置。
4. **升级 `Pydantic v2`**（如仍停留在 v1）：按上表替换 API 并重跑全量测试，最后清理遗留的旧配置文件。
