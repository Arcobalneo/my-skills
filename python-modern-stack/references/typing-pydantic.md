# 现代类型标注、`ty` 与 `Pydantic v2` 规范

编写或重构业务逻辑、函数签名、外部数据解析、配置加载或 LLM 结构化输出时读取本文件。

## 现代原生类型语法与 `ty`

所有公开与内部函数的参数、返回值都写明静态类型标注，直接采用原生语法（无需从 `typing` 导入历史泛型包装 `List`、`Dict`、`Tuple`、`Set`、`Optional`、`Union`）：

- 内置泛型与联合类型：`list[str]`、`dict[str, int]`、`tuple[str, ...]`、`User | None`
- 抽象入参优先用 `collections.abc`：`Sequence[str]`、`Mapping[str, Any]`、`Callable[[int], bool]`、`Iterable[Path]`
- 类型别名与泛型函数（`requires-python >= 3.12` 时优先使用）：`type JsonValue = str | int | float | bool | None | list[JsonValue] | dict[JsonValue, JsonValue]`、`def first[T](items: Sequence[T]) -> T | None:`

### 处理 `ty` 与第三方动态黑盒

Python 生态存在依赖动态属性、`**kwargs` 或缺少 `.pyi` 存根的库，容易在边界处退化为 `Any`：

- **在边界收口**：在调用第三方动态库或反序列化 I/O 的出口，立刻用 `Pydantic` 模型、`TypeGuard` / `TypeIs` 或显式校验收窄类型，保持核心业务层无 `Any` 扩散。
- **精准修复诊断**：遇到 `ty check` 报错先修正真实签名、空值分支或模型定义；确属第三方存根缺陷且无法通过收窄解决时，仅在最小单行添加带具体规则码与原因说明的抑制注释（`# ty: ignore[<rule>]`），不用裸 `# type: ignore`。

## Pydantic v2 运行时边界校验

`ty` 负责编译期静态契约，`Pydantic v2`（Rust `pydantic-core` 内核）负责运行时外部数据守门。统一使用 v2 API（避免已废弃的 v1 `.dict()`、`.json()`、`.parse_obj()`、`class Config:`、`@validator`）：

- **模型配置**：使用 `model_config = ConfigDict(...)`（需要拒绝隐式类型转换时设为 `strict=True`，拒绝未声明字段时设为 `extra="forbid"`）。
- **JSON 一步解析**：外部原始 JSON 字符串直接调用 `Model.model_validate_json(raw)`，在 Rust 层一步完成反序列化与校验，不先 `json.loads()` 再转模型；已有字典对象用 `Model.model_validate(data)`。
- **序列化输出**：使用 `model.model_dump()` 与 `model.model_dump_json()`。
- **自定义校验**：字段级用 `@field_validator`，跨字段用 `@model_validator(mode="after")`。
- **环境变量与配置**：应用配置使用 `pydantic-settings`（`BaseSettings`）在启动入口统一解析并导出强类型配置对象，不在业务模块散落读取未校验的 `os.environ`。

### 标准范式

```python
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field, field_validator


class CreateUserRequest(BaseModel):
    model_config = ConfigDict(extra="forbid")

    username: str = Field(min_length=3, max_length=20)
    age: int = Field(ge=18)
    role: Literal["admin", "member"] = "member"

    @field_validator("username")
    @classmethod
    def strip_username(cls, value: str) -> str:
        return value.strip()


# 外部 JSON 字符串直接在 pydantic-core 中解析并校验
raw_json = '{"username": "alice", "age": 25, "role": "member"}'
user = CreateUserRequest.model_validate_json(raw_json)
payload = user.model_dump(mode="json")
```

### AI / LLM 结构化输出闭环

- **输出协议单一真源**：定义 `BaseModel` 后直接通过 `Model.model_json_schema()` 或 SDK 原生响应格式参数约束大模型输出。
- **校验失败自愈**：捕获 `pydantic.ValidationError` 后，将其精确的字段路径与错误描述（`exc.errors()` 或 `str(exc)`）作为纠错反馈送回模型重试，不在解析失败时静默降级为脏字典。
