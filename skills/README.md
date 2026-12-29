# Skills

按需触发的 Agent 能力包，通常以 `SKILL.md` 为入口，包含触发描述、工作流、参考资料或工具脚本。

- 本地 skill 位于本目录的 `<slug>/SKILL.md`。
- 直接引用条目只在本表记录链接，安装与使用请前往上游。
- 本表按主题分组；超过 50 条或单主题超过 20 条时，按 [AGENTS.md](../AGENTS.md) 拆入 `skills/topics/<topic>.md`。

## 工程与语言

| 名称 | 来源 | 说明 |
| --- | --- | --- |
| [bun-hono-react-stack](./bun-hono-react-stack/) | 完全自研 | Bun + Hono RPC + Drizzle + React 19 + TanStack + Tailwind v4 全栈 Monorepo 规范、无端口测试与交付前检查 |
| [python-modern-stack](./python-modern-stack/) | 完全自研 | uv + Ruff + ty + Pydantic v2 + `pyproject.toml` 现代 Python 工程规范与交付前检查 |
| [BeautifulRust](https://github.com/morganlinton/BeautifulRust) | 直接引用 | 三套 Agent Skills 与 Clippy 配置，指导编写、审阅、移植并检查地道 Rust 代码 |
| [migrate-to-rust](https://github.com/google/skills/tree/main/skills/developers/migrate-to-rust) | 直接引用 · [google/skills](https://github.com/google/skills) | 将遗留代码库（C/C++/Fortran/Java/Python/Shell）迁移为 Safe Rust，并输出报告与信息图 |
| [upy-project-adapter](https://github.com/AaronConlon/upy/tree/main/skills/upy-project-adapter) | 直接引用 · [AaronConlon/upy](https://github.com/AaronConlon/upy) | 为应用接入 upy 部署，生成服务器配置、bundle 与 GitHub Actions 自动部署 |
| [a7s-builder](https://github.com/A7s-AI/a7s-builder/blob/main/START.md) | 直接引用 · [A7s-AI/a7s-builder](https://github.com/A7s-AI/a7s-builder) | Cloudflare 原生全栈 AI 产品构建与发布总指南（`START.md`），含本地预览与部署 |
| [webmcpify](https://github.com/TueJon/webmcpify) | 直接引用 | 盘点现有 Web 应用并接入 WebMCP（`document.modelContext`）工具，在真实 Chrome 中验证 |

## 前端、设计与可视化

| 名称 | 来源 | 说明 |
| --- | --- | --- |
| [modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | 直接引用 | 浏览器团队与 MDN 维护的现代 Web 平台最佳实践（CSS、表单、无障碍、CWV、安全） |
| [impeccable](https://github.com/pbakaus/impeccable) | 直接引用 | 前端设计词汇与质量防线，提供 24 个设计/评审指令与 63 条 AI slop 检测规则 |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 直接引用 | 从真实网站提炼的 `DESIGN.md` 设计系统集合，供 coding agent 生成一致 UI |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/main/skills/diagram-design) | 直接引用 · [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 生成单文件 HTML + 内联 SVG 出版级图表（54 类），支持导入 draw.io/Mermaid 等 |
| [show-me](https://github.com/humanlayer/skills/tree/main/plugins/show-me/skills/show-me) | 直接引用 · [humanlayer/skills](https://github.com/humanlayer/skills) | 用简洁图示、代码结构草图和聚焦 HTML 成品帮助理解当前话题 |
| [answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) | 直接引用 | 用一页 HTML 回答复杂问题（Answer me with HTML） |
| [pixel-search-zh](https://github.com/nativejie/pixel-search-zh/blob/main/SKILL.md) | 直接引用 · [nativejie/pixel-search-zh](https://github.com/nativejie/pixel-search-zh) | 本地用中文或英文检索 140 万张 CC0 16×16 像素图，导出放大透明底 PNG、道具套图或拼图（需 Node 22.6+） |

## 写作与科研

| 名称 | 来源 | 说明 |
| --- | --- | --- |
| [stc](./stc/) | 参考改造 · [daimonia-ai/STC-Simplified-Technical-Chinese](https://github.com/daimonia-ai/STC-Simplified-Technical-Chinese) | STC 简明技术性中文写作、改写、审阅规范及本地检查工具 |
| [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 直接引用 | 编辑中文文章与文档中的空话、重复及模板化表达，保留事实与作者声音 |
| [writing-guide](https://github.com/zlab-princeton-internal/writing-guide) | 直接引用 | 普林斯顿 Zhuang Liu Lab 学术论文写作规范（中英文），覆盖结构、图表、LaTeX 与投稿检查 |
| [Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills) | 直接引用 | HKUST DIAL AI 科研副导师指南与 10 个技能合集，覆盖文献调研、写作、润色与评审 |
| [anti-defensive-writing](./anti-defensive-writing/) | 完全自研 | 论文写作、修改、压缩与实验组织的学术发布会原则，防止防御性写作（含中英文） |

## 环境与工作流

| 名称 | 来源 | 说明 |
| --- | --- | --- |
| [pi-init](./pi-init/) | 完全自研 | 在新设备初始化 pi agent、必选插件，并核对 DeepSeek 压缩阈值 |
| [neat-freak](https://github.com/KKKKhazix/khazix-skills/tree/main/neat-freak) | 直接引用 · [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 任务收尾：把文档、规则文件、记忆与临时文件更新至与代码和线上现状一致 |
| [storage-analyzer](https://github.com/KKKKhazix/khazix-skills/tree/main/storage-analyzer) | 直接引用 · [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 跨平台只读磁盘占用分析，按三级风险生成可交互 HTML 清理报告 |
