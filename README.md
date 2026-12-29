# my-skills

个人 AI Agent 资产收录库（公开），集中管理 **Skills**、**Prompts** 与 **`AGENTS.md` 模板**。

根目录 `README.md` 只承担导航职责，不列具体条目。收录规则与防膨胀约束见 [AGENTS.md](./AGENTS.md)。

## 分类索引

| 分类 | 收录范围 | 索引 |
| --- | --- | --- |
| Skills | 按需触发的能力包（入口 `SKILL.md`） | [skills/README.md](./skills/README.md) |
| Prompts | 单次复制即用的提示词模板 | [prompts/README.md](./prompts/README.md) |
| `AGENTS.md` 模板 | 面向整个项目常驻加载的指令模板 | [agents-md/README.md](./agents-md/README.md) |

## 目录结构

```text
my-skills/
├── README.md        # 固定入口：导航与使用方式
├── AGENTS.md        # 收录与维护规范
├── skills/          # Skills 索引与本地目录（skills/<slug>/SKILL.md）
├── prompts/         # Prompts 索引与本地模板（<slug>.md 或 <slug>/PROMPT.md）
├── agents-md/       # AGENTS.md 模板索引与本地模板（避免使用裸文件名 AGENTS.md）
└── .agents/skills/  # 本仓库自身的维护技能，不进入收录索引
```

## 来源说明

每条记录按内容归属分为三类：

- **直接引用**：只收外部链接，本仓库不存副本。按上游仓库说明使用或安装。
- **参考改造**：本仓库保留副本并可本地调整，同目录 `UPSTREAM.md` 记录上游地址与改动说明。
- **完全自研**：本仓库原创，无外部上游。

## 使用方式

- **Skills**：本地条目在 `skills/<slug>/` 下，按所用工具将目录复制或安装到 agent skills 目录；直接引用条目按索引链接前往上游安装。
- **Prompts**：打开 `prompts/README.md` 找到对应模板，直接复制正文或前往上游。
- **`AGENTS.md` 模板**：打开 `agents-md/README.md` 找到对应模板，复制到目标项目根目录并重命名为 `AGENTS.md`。
