---
name: bun-hono-react-stack
description: Bun + Hono RPC + Drizzle + React 19 + TanStack + Tailwind v4 全栈 Monorepo 工程规范。新建此技术栈项目、开发或重构 API/Schema/前端路由、或排查前后端类型契约断裂时使用。
---

# bun-hono-react-stack

维护以**端到端类型契约**（Drizzle → Zod → Hono RPC → Web）为核心的全栈 Web Monorepo。所有命令与包名先读取当前仓库的 `package.json` 确认，不凭记忆假设脚本名。

## 技术栈基线

| 层级 | 标准选型 |
| --- | --- |
| 运行时与包管理 | `Bun`（`bun add`、`bunx`、`bun test`，原生加载 `.env`） |
| 检查与格式化 | `Biome`（单文件 `biome.json` 统一 lint + format） |
| 后端 API | `Hono` + `@hono/zod-validator` + `Hono RPC` |
| 数据库与 ORM | `PostgreSQL` + `Drizzle ORM` |
| 共享契约 | `Zod`（零端侧运行时依赖） |
| 前端与路由 | `React 19` + `Vite` + `TanStack Router` + `TanStack Query` |
| 样式与组件 | `Tailwind CSS v4`（CSS-first）+ 本地 `shadcn/ui` |
| 测试 | `bun:test`（后端无端口测试）+ `Playwright`（关键链路 E2E） |

## 架构与契约原则

- **单向依赖**：`api` 运行时依赖 `db` 与 `shared`；`web` 运行时只依赖 `shared`，对 `api` **仅做类型导入**（`import type { AppType }`），保持前后端运行时隔离。`shared` 保持纯 TypeScript，不引用 `Bun.*`、`process.env` 或 `window`/`document`。
- **单一真源 Schema**：数据库实体类型从 Drizzle 表定义推导，请求/查询校验与业务常量收敛在 `shared` 的 Zod Schema 中；环境变量在入口经 Zod 校验后统一导出。
- **契约零掩盖**：遇到类型报错时，沿数据流源头修复 Schema、Drizzle 查询或 Hono 路由签名，不用 `any`、`@ts-ignore` 或无依据的类型断言掩盖。

## 按分支读取细则

仅按当前任务涉及的分支加载对应参考文件：

- **新建仓库、搭建目录骨架或生成项目级 `AGENTS.md`**：先读 [references/scaffold.md](references/scaffold.md)。
- **编写或修改 Hono 路由、Drizzle Schema/查询、环境变量或后端测试**：先读 [references/backend-data.md](references/backend-data.md)。
- **编写或修改 TanStack Router 页面、React 19 组件、Tailwind v4 样式或本地 `shadcn/ui`**：先读 [references/frontend-ui.md](references/frontend-ui.md)。
- **实现现代浏览器原生 UI、CSS 布局/动效、表单、无障碍（A11y）、性能（CWV）或客户端安全**：优先调用 `modern-web-guidance` skill（先 `search` 再 `retrieve`）；若当前环境未安装该 skill，按 [references/frontend-ui.md](references/frontend-ui.md) 中的 Baseline-first 兜底规则执行。

## 完成前强制验证闭环

交付任何代码变更前，按当前仓库 `package.json` 的实际脚本依次运行以下检查，全部零报错通过才算完成：

1. **刷新路由树**（仅在新增、删除或重命名前端路由文件时）：运行仓库的路由生成或前端构建脚本，确认自动生成的 `routeTree.gen.ts` 已同步。
2. **全仓静态类型检查**：运行全仓 `typecheck`，一次性验证 `db` → `Hono RPC` → `web` 的端到端类型契约。
3. **代码规范检查**：运行 `bunx biome check --write .`（或仓库对应 lint 脚本），确认无残留诊断错误。
4. **运行测试**：运行受影响模块的 `bun test`（涉及核心页面流程时补充对应 Playwright 用例）。

---

本 skill 为 my-skills 仓库原创，无上游。
