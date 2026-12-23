# my-skills

个人 Agent Skill 收藏库（公开）。

Skill 按三种方式收录。完整规则见 [AGENTS.md](./AGENTS.md)。

| 方式 | 含义 |
| --- | --- |
| 方式 1 · 直接引用 | 只收录上游链接，本仓库不放文件副本。安装和使用去上游仓库。 |
| 方式 2 · 参考改造 | 本仓库有目录和文件，并标注上游与相对上游的改动。 |
| 方式 3 · 完全自研 | 本仓库原创，无上游。 |

## 已收录

| Skill | 说明 | 收录方式 | 上游 |
| --- | --- | --- | --- |
| [stc](./stc/) | STC（Simplified Technical Chinese）简明技术性中文写作、改写与审阅规范 | 方式 2 · 参考改造 | [daimonia-ai/STC-Simplified-Technical-Chinese](https://github.com/daimonia-ai/STC-Simplified-Technical-Chinese) |
| [answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) | 用一页 HTML 回答复杂问题（Answer me with HTML） | 方式 1 · 直接引用 | [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) |
| [upy-project-adapter](https://github.com/AaronConlon/upy/tree/main/skills/upy-project-adapter) | 为应用项目接入 upy 部署，生成服务器配置、bundle、GitHub Actions Release 与 CI Webhook 自动部署 | 方式 1 · 直接引用 | [AaronConlon/upy](https://github.com/AaronConlon/upy) |
| [pi-init](./pi-init/) | 在新设备初始化 pi agent：安装 pi-web-access、pi-subagents、shell-background 三个必选插件，修正 DeepSeek 官方 provider 的压缩阈值 | 方式 3 · 完全自研 | 无 |
| [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 编辑已有文章、评论和文档中的空话、重复及模板化表达，保留事实、确定程度和作者声音 | 方式 1 · 直接引用 | [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) |
| [BeautifulRust](https://github.com/morganlinton/BeautifulRust) | 三套标准 Agent Skills 和一份 Clippy 配置，教编程助手编写、审阅、移植并检查地道 Rust 代码 | 方式 1 · 直接引用 | [morganlinton/BeautifulRust](https://github.com/morganlinton/BeautifulRust) |
| [show-me](https://github.com/humanlayer/skills/tree/main/plugins/show-me/skills/show-me) | 用简洁图示、代码结构草图和聚焦的 HTML 成品，可视化地帮助理解当前话题 | 方式 1 · 直接引用 | [humanlayer/skills](https://github.com/humanlayer/skills) |
| [migrate-to-rust](https://github.com/google/skills/tree/main/skills/developers/migrate-to-rust) | 把 GitHub 或本地的遗留代码库（C++、Fortran、Java、Python、C、Shell）迁移为高性能、确定性的 100% Safe Rust，并记录遥测、输出报告和交互式 HTML 信息图 | 方式 1 · 直接引用 | [google/skills](https://github.com/google/skills) |
| [storage-analyzer](https://github.com/KKKKhazix/khazix-skills/tree/main/storage-analyzer) | macOS / Windows / Linux 只读存储分析助手（自动识别系统）。扫描整机磁盘占用，找出占空间大户，把每一项分成 🟢可自动清理 / 🟡需人工判断 / 🔴谨慎清理 三级并给出可执行处置方案，生成排版精美、可折叠、命令可一键复制的交互式 HTML 报告，并可起本地服务在网页上一键删除（移废纸篓/直接删）。扫描全程只读。 | 方式 1 · 直接引用 | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) |
| [neat-freak](https://github.com/KKKKhazix/khazix-skills/tree/main/neat-freak) | 干完活的知识收尾：把项目文档、CLAUDE.md/AGENTS.md 等规则文件、Agent 记忆和会话留下的临时文件，对齐到代码和线上的真实现状，让下一个会话或接手的人读到的是唯一、正确的现役答案。 | 方式 1 · 直接引用 | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) |
| [modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | Google Chrome、Edge、Firefox 与 MDN 团队维护的现代 Web 平台最佳实践检索工具，覆盖原生 UI、现代 CSS 布局与动效、表单、无障碍、性能（CWV）及客户端安全，引导 agent 告别过时前端模式 | 方式 1 · 直接引用 | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) |
| [bun-hono-react-stack](./bun-hono-react-stack/) | Bun + Hono RPC + Drizzle + React 19 + TanStack + Tailwind v4 全栈 Monorepo 工程规范，覆盖架构边界、端到端类型契约、无端口测试与验证闭环，并在浏览器平台层与 modern-web-guidance 协作 | 方式 3 · 完全自研 | 无 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design/tree/main/skills/diagram-design) | 按品牌视觉体系生成单文件 HTML + 内联 SVG 出版级图表（支持导出 PNG/SVG），涵盖架构图、流程图、时序图、状态机、数据模型、甘特图、桑基图、Wardley Map 等 54 类图表，并支持从 .drawio、Mermaid、.excalidraw 与 PlantUML 导入 | 方式 1 · 直接引用 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 精选真实网站提炼的 DESIGN.md 设计系统文档集合（含设计模式、Token 与视觉规则），放入项目根目录即可供 AI coding agent 直接读取，生成视觉一致的高质量 UI | 方式 1 · 直接引用 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) |
| [python-modern-stack](./python-modern-stack/) | 约束 agent 遵循 uv + Ruff + ty + Pydantic v2 + pyproject.toml 现代 Python 最新稳定版工程规范与验证闭环 | 方式 3 · 完全自研 | 无 |
| [impeccable](https://github.com/pbakaus/impeccable) | 面向 AI coding agent 的前端设计词汇与质量防线，提供 24 个定向设计、评审与润色指令（含 `critique`、`audit`、`live` 浏览器实时迭代）及 63 条确定性 AI slop 检测规则 | 方式 1 · 直接引用 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| [webmcpify](https://github.com/TueJon/webmcpify) | 基于 WebMCP（`document.modelContext`）的 agent skill，自动盘点现有 Web 应用、生成待人工审批的工具清单、接入轻量运行时并在真实 Chrome 中原生验证每个工具的执行结果与 UI 状态 | 方式 1 · 直接引用 | [TueJon/webmcpify](https://github.com/TueJon/webmcpify) |
| [a7s-builder](https://github.com/A7s-AI/a7s-builder/blob/main/START.md) | 面向编程 Agent 的 Cloudflare 原生全栈 AI 产品构建与发布总指南（`START.md`），集成 Workers、D1、R2、Containers、账号体系、三网关支付、多语言营销页、`/mcp` 与 A7s Analytics，支持免 Docker 零费用本地预览并按需部署上线 | 方式 1 · 直接引用 | [A7s-AI/a7s-builder](https://github.com/A7s-AI/a7s-builder) |
| [writing-guide](https://github.com/zlab-princeton-internal/writing-guide) | 普林斯顿大学 Zhuang Liu Lab 的学术论文写作规范（含中英文版），涵盖核心贡献表达、章节与段落结构、引用与 Related Work、语言风格、图表与数值精度、LaTeX 规范、LLM 辅助写作及投稿/arXiv/代码发布检查项 | 方式 1 · 直接引用 | [zlab-princeton-internal/writing-guide](https://github.com/zlab-princeton-internal/writing-guide) |
| [Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills) | HKUST DIAL 开源的 AI 科研副导师指南与技能合集（Guide + Skills 双轨架构，中英文），覆盖文献调研（`deep-research`）、Idea 评估、技术/基准论文模板、Introduction 起草、正文写作、语言润色、图表设计、投稿前评审及科研工作流等 10 个技能 | 方式 1 · 直接引用 | [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills) |

## 使用

- **方式 1**：打开目录表中的上游链接，按上游仓库的说明安装。本仓库没有该 skill 的文件。
- **方式 2、方式 3**：把对应 skill 目录拷到你的 agent skills 目录，或按你所用平台的 skill 安装方式引用本仓库中的路径。每个 skill 以目录为单位，入口是该目录下的 `SKILL.md`。方式 2 有更新时对照该目录中的上游标注。
