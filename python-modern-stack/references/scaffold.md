# 项目初始化、单一配置源与独立脚本

仅在新建 Python 项目、整理 `pyproject.toml`、编写 PEP 723 单文件脚本或生成项目级 `AGENTS.md` 时读取本文件。

## 标准项目初始化

```bash
# 初始化应用或包（自动生成 pyproject.toml）
uv init <project-name> --python 3.13

# 添加运行时依赖与开发依赖（自动更新 pyproject.toml 与 uv.lock）
uv add pydantic
uv add --dev ruff ty pytest
```

- 指定版本运行或临时切换解释器：`uv run --python 3.13 pytest`，无需预先手工安装系统 Python。
- 仓库提交 `uv.lock` 以锁定跨平台确定性依赖；团队或 CI 同步环境统一用 `uv sync`。

## `pyproject.toml` 单一配置源模板

将项目元数据与工具配置集中在一个文件中：

```toml
[project]
name = "my-app"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = [
    "pydantic>=2.10",
]

[dependency-groups]
dev = [
    "pytest>=8.0",
    "ruff>=0.9",
    "ty>=1.0",
]

[tool.ruff]
line-length = 100
target-version = "py313"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.ty.environment]
python-version = "3.13"

[tool.pytest.ini_options]
testpaths = ["tests"]
```

- `target-version` 与 `[tool.ty.environment].python-version` 与 `requires-python` 下限保持一致，避免生成目标解释器不支持的语法。

## PEP 723 单文件脚本

写一次性工具或独立自动化脚本时，使用 PEP 723 内联元数据声明依赖，让任意安装 `uv` 的机器可直接 `uv run script.py` 秒跑，无需创建项目或手工建虚拟环境：

```python
# /// script
# requires-python = ">=3.13"
# dependencies = [
#   "httpx>=0.28",
#   "pydantic>=2.10",
# ]
# ///

from pydantic import BaseModel


class Health(BaseModel):
    status: str


if __name__ == "__main__":
    print(Health.model_validate_json('{"status": "ok"}'))
```

也可用 `uv add --script script.py httpx pydantic` 自动写入和更新头部依赖块。

## 项目级 `AGENTS.md` 模板

在新建 Python 仓库根目录放一份精简 `AGENTS.md`，只记录本仓库独有的命令与约定（不复写本 skill 的通用规则）：

```markdown
# AGENTS.md

遵循 `python-modern-stack` skill（`uv` + `Ruff` + `ty` + `Pydantic v2`）。

## 仓库命令
- 同步环境：`uv sync`
- 代码检查：`uv run ruff check --fix . && uv run ruff format .`
- 类型检查：`uv run ty check`
- 运行测试：`uv run pytest`

## 仓库约定
- 最低 Python 版本：`<3.13>`（与 `pyproject.toml` 一致）
- 入口模块：`<src/app/main.py>`
```
