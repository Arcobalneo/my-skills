# Prompts

单次复制即用的提示词模板（系统提示词、任务提示词、审阅提示词等）。

- **完全自研**：单文件放于 `prompts/<slug>.md`；含附带文件时用 `prompts/<slug>/PROMPT.md`。
- **参考改造**：目录放于 `prompts/<slug>/`，正文为 `PROMPT.md`，同目录 `UPSTREAM.md` 记录上游与改动。
- **直接引用**：仅在本表记录外部链接，不存放副本。

超过 50 条或单主题超过 20 条时，按 [AGENTS.md](../AGENTS.md) 拆入 `prompts/topics/<topic>.md`。

## 前端与 UI

| 名称 | 来源 | 说明 |
| --- | --- | --- |
| [avoid-secondary-labels](./avoid-secondary-labels/) | 参考改造 · zihua（无公开 URL） | 生成或修改 UI 时减少冗余标签与描述，靠布局传达信息层级 |

## 开发协作

| 名称 | 来源 | 说明 |
| --- | --- | --- |
| [record-taste-decisions](./record-taste-decisions/) | 参考改造 · [@trq212](https://x.com/trq212/status/2136923689232855137) | 开发功能时记录提示词未涵盖的品味与设计决策，收尾列出各项备选方案 |
