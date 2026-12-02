# Monorepo 脚手架与初始化

仅在从零搭建仓库、重构 workspace 结构或生成项目级 `AGENTS.md` 时读取本文件。

## 推荐目录结构

```text
.
├── apps/
│   ├── api/                        # Hono 后端服务（Bun runtime）
│   │   ├── src/
│   │   │   ├── routes/             # 按业务域拆分的链式路由模块
│   │   │   ├── middleware/         # 鉴权、日志、错误处理中间件
│   │   │   ├── lib/                # 后端工具与校验后的 env 导出
│   │   │   └── index.ts            # 链式汇总子路由并导出 `export type AppType`
│   │   └── tests/                  # 基于 `app.request()` 的无端口测试
│   └── web/                        # React 19 + Vite 前端应用
│       └── src/
│           ├── routes/             # TanStack Router 文件系统路由
│           ├── routeTree.gen.ts    # 自动生成，不手改
│           ├── components/
│           │   ├── ui/             # shadcn/ui 本地组件源码
│           │   └── features/       # 业务领域组件
│           └── lib/
│               └── api.ts          # Hono RPC 客户端 `hc<AppType>()` 单例
├── packages/
│   ├── db/                         # Drizzle 数据层
│   │   ├── src/
│   │   │   ├── schema/             # 表结构与关系定义
│   │   │   └── index.ts            # 导出 `db` 实例与事务类型
│   │   └── drizzle/                # SQL 迁移文件
│   └── shared/                     # 零运行时依赖的共享契约层
│       └── src/
│           ├── schemas/            # 前后端共用 Zod Schema
│           └── constants/          # 枚举、错误码与常量
├── biome.json                      # 统一 lint 与格式化配置
├── tsconfig.base.json              # 共享严格 TypeScript 配置
└── package.json                    # Bun Workspaces 根配置与聚合脚本
```

## 关键基线配置

- **`tsconfig.base.json`**：开启 `"strict": true` 与 `"noUncheckedIndexedAccess": true`，确保数组/解构访问在编译期强制判空。
- **`biome.json`**：用单个 `biome.json` 接管 lint 与 format，不额外引入 ESLint / Prettier 配置。
- **根目录 `package.json`**：通过 Bun Workspaces 挂载 `apps/*` 与 `packages/*`，提供统一的 `typecheck`、`lint`、`test` 脚本；按需要为子包提供 `db:push`、`db:generate`、`routes:gen`。
- **子包安装依赖**：在子包目录执行 `bun add <pkg> --cwd apps/api`（或对应子包路径）。

## 项目级 `AGENTS.md` 模板

在新建仓库根目录生成精简的 `AGENTS.md`，只记录本仓库独有的元信息（不复写本 skill 的通用规则）：

```markdown
# AGENTS.md

遵循 `bun-hono-react-stack` skill（前端原生 UI/CSS/A11y/性能配合 `modern-web-guidance`）。

## 仓库命令
- 类型检查：`bun run typecheck`
- 代码检查：`bunx biome check --write .`
- 路由生成：`bun --filter <web-pkg> routes:gen`
- 数据库同步：`bun --filter <db-pkg> db:push`
- 测试：`bun test`

## 仓库策略
- Workspace 包名前缀：`<@scope/*>`
- 浏览器支持策略：`Baseline Widely Available`（按需替换为项目目标，如 `Baseline 2025` 或 `Electron`）
```
