---
name: bun-hono-react-stack
description: Bun + Hono RPC + Drizzle + React 19 + TanStack + Tailwind v4 全栈 Monorepo 工程规范。新建、开发、重构此技术栈项目，或排查端到端类型契约与接口无端口自测时使用。
---

# bun-hono-react-stack

维护以**端到端类型契约**（Drizzle → Zod → Hono RPC → Web）为核心的全栈 Web Monorepo。包名、脚本与工具选项以当前仓库 `package.json` 和 `--help` 为准，不凭假设硬编码。

1. **运行时、工具链与单向依赖（`Bun` + `Biome`）**：包管理、脚本与测试统一用 `Bun`（`bun add`、`bunx`、`bun test`，原生加载 `.env`，入口经 Zod 校验导出 `env`），检查与格式化用单文件 `biome.json`（不混用 `npm`/`npx`、ESLint/Prettier 或 `dotenv`）。TypeScript 开启 `strict`、`noUncheckedIndexedAccess` 与 `moduleResolution: "bundler"`（适配 Hono v5 纯 ESM）。依赖严格单向：`api` 运行时依赖 `db` 与 `shared`；`web` 运行时只依赖 `shared`，对 `api` 仅类型导入（`import type { AppType }`）；`shared` 零端侧运行时依赖。
2. **后端 API 与链式 RPC（`Hono v5`）**：Bun 运行时辅助能力（如 `serveStatic`、`upgradeWebSocket`、`getConnInfo`）从 `@hono/bun` 导入（非 v4 的 `hono/bun`）；`c.req.json()` 默认返回 `unknown`，所有外部输入通过 `@hono/zod-validator`（或 Standard Schema 校验器）绑定 `shared` 的 Zod Schema。子路由与入口保持全程链式赋值（`.get()/.post()/.route()`）、`c.json(payload, statusCode)` 显式传数字状态码字面量，并导出 `export type AppType = typeof app`；前端 `hc<AppType>()` 报类型错时沿后端链式调用、校验器与状态码字面量回溯修复，不靠 `any`、`@ts-ignore` 或强转掩盖。
3. **无端口自测与集成测试（`@hono/cli` + `bun:test`）**：接口自测与测试全程在内存中无端口执行，不启动开发服务或监听真实端口（避免进程常驻阻塞或误杀宿主机端口）。临时查路由、发请求、带状态多步断言或改动前后快照比对，统一用 `@hono/cli` 内存执行并消费 JSON 输出（`bunx hono routes` / `request` / `batch` / `snapshot`，在 API 子包目录运行或显式传入入口文件，详见 `bunx hono --help`）；自动化测试在 `bun:test` 中直接调用 `await app.request(...)`。涉及更细 Hono API/CLI 用法时，若环境已装官方 `hono` skill 则优先委派。
4. **数据库与单一真源 Schema（`PostgreSQL` + `Drizzle ORM`）**：实体类型直接用 `typeof table.$inferSelect` / `$inferInsert` 推导，不手写重复接口；`noUncheckedIndexedAccess` 下 `.returning()` 解构先判空；`update` / `delete` 必带 `.where(...)`；跨表写操作包进 `db.transaction(async (tx) => ...)` 且闭包内只用 `tx`；修改 schema 后按仓库脚本同步库或生成迁移。
5. **前端路由与组件（`React 19` + `Vite` + `TanStack`）**：路由能力全部来自 `@tanstack/react-router`（不引入 Next.js 指令或 `react-router-dom`），不手改自动生成的 `routeTree.gen.ts`；Query 参数在 `createFileRoute` 中用 `validateSearch` 绑定 Zod Schema；React 19 直接接收 `ref` prop（不包 `forwardRef`）；数据请求结合 `TanStack Query` 与 `hc<AppType>()` 保持类型直通。
6. **样式与现代 Web 平台层（`Tailwind v4` + `shadcn/ui`）**：Tailwind v4 用 CSS-first（`@import "tailwindcss";` + `@theme`，不建 `tailwind.config.js`）；写 UI 前先读本地 `components/ui/` 复用已有组件与 props。涉及浏览器原生 UI、现代 CSS 布局/动效、表单、无障碍（A11y）、性能（CWV）或客户端安全时，优先调用 `modern-web-guidance` skill（未安装时遵循 Baseline Widely Available + 轻量降级，新原生 HTML 属性在 JSX 位用 `as Record<string, unknown>` 局部展开、命令式 DOM 用 ref、实例 ID 用 `useId()`）。

## 完成前强制验证闭环

交付任何代码变更前，按当前仓库 `package.json` 的实际脚本依次执行，全部零报错通过才算完成：

1. **刷新路由树**（仅增删或重命名前端路由文件时）：运行仓库的路由生成或构建脚本，确保 `routeTree.gen.ts` 同步。
2. **全仓类型检查**：运行全仓 `typecheck`，一次验证 `db` → `Hono RPC` → `web` 端到端契约。
3. **代码检查**：运行 `bunx biome check --write .`（或仓库 lint 脚本）。
4. **无端口验证与测试**：运行受影响模块的 `bun test`；改动后端接口时用 `bunx hono request` / `batch` / `snapshot` 做无端口行为核验（核心页面流补跑对应 Playwright 用例）。

---

本 skill 为 my-skills 仓库原创，无上游。
