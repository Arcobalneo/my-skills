# 后端 API、数据层与测试规范

编写或修改 `apps/api`、`packages/db`、`packages/shared` 或后端测试时读取本文件。

## 链式 Hono RPC（端到端类型契约核心）

Hono RPC 依赖 TypeScript 对完整链式表达式的静态类型累积。拆分挂载语句（`app.get(...); app.post(...);`）会直接丢掉整张路由表的 RPC 类型。

- **全程链式赋值**：子路由与根入口都直接导出链式表达式结果。
- **显式状态码字面量**：所有 `c.json(payload, statusCode)` 显式传入数字状态码字面量（如 `200`、`201`、`400`、`404`、`500`），让前端精确推导按状态码区分的联合返回类型。
- **统一输入校验**：所有外部输入（`json`、`query`、`param`）通过 `@hono/zod-validator` 的 `zValidator` 绑定 `shared` 中的 Zod Schema。

### 标准范式

```typescript
// apps/api/src/routes/projects.ts
import { zValidator } from '@hono/zod-validator'
import { db, projects } from '@repo/db'
import { createProjectSchema, projectQuerySchema } from '@repo/shared/schemas/project'
import { Hono } from 'hono'

export const projectRoutes = new Hono()
  .get('/', zValidator('query', projectQuerySchema), async (c) => {
    const { limit } = c.req.valid('query')
    const items = await db.select().from(projects).limit(limit)
    return c.json({ items }, 200)
  })
  .post('/', zValidator('json', createProjectSchema), async (c) => {
    const input = c.req.valid('json')
    const [created] = await db.insert(projects).values(input).returning()
    if (!created) {
      return c.json({ code: 'CREATE_FAILED', message: 'Failed to insert project' }, 500)
    }
    return c.json({ project: created }, 201)
  })
```

```typescript
// apps/api/src/index.ts — 汇总子路由保持链式调用
import { Hono } from 'hono'
import { projectRoutes } from './routes/projects'
import { userRoutes } from './routes/users'

export const app = new Hono()
  .basePath('/api')
  .route('/projects', projectRoutes)
  .route('/users', userRoutes)

export type AppType = typeof app
```

```typescript
// apps/web/src/lib/api.ts — 前端仅类型导入，零代码生成
import type { AppType } from '@repo/api'
import { hc } from 'hono/client'

export const api = hc<AppType>('/')
```

前端需要提取单接口请求/响应类型时，从 `hono/client` 使用 `InferRequestType` 与 `InferResponseType`。

### RPC 类型断裂排错

当 `typecheck` 在前端报 `Property 'xxx' does not exist on type 'ClientRequest...'` 或响应类型退化为宽泛类型时，按顺序检查后端源头，不在前端强转：

1. 子路由或 `index.ts` 是否把链式调用拆成了多条独立语句。
2. 路由处理器是否漏写 `c.json(payload, statusCode)` 的状态码字面量。
3. 中间件或输入校验是否改用 `zValidator` 并返回了稳定类型。

## Drizzle ORM 与单一真源 Schema

- **直接推导类型**：从表定义推导实体类型（`typeof users.$inferSelect`、`typeof users.$inferInsert`），不手写重复的实体 `interface`。
- **解构先判空**：在 `noUncheckedIndexedAccess: true` 下，`const [row] = await db.insert(...).returning()` 的 `row` 类型为 `T | undefined`，先判空再继续使用或返回。
- **写操作护栏**：
  - 每次 `db.update()` 与 `db.delete()` 紧跟 `.where(eq(...))`（或显式过滤条件）。
  - 涉及两张及以上表的写操作包裹在 `await db.transaction(async (tx) => { ... })` 中，闭包内全部使用 `tx`，不混用外层 `db`。
- **Schema 变更同步**：修改 `packages/db/src/schema/*` 后 TypeScript 类型即时生效（无需代码生成）；在集成测试或本地验证前执行仓库的 `db:push` 或 `db:generate` 同步数据库结构。

## 环境变量

Bun 原生加载 `.env`，无需 `dotenv`。在应用启动入口用 Zod 解析并导出强类型 `env` 对象（如 `env.DATABASE_URL`），业务模块只消费 `env`，不直接散落读取未校验的 `process.env`。

## 无端口测试（Portless Test）

后端测试直接使用 Web Standard 内存接口 `await app.request('/api/...', init)` 配合 `bun:test`，不调用 `Bun.serve()` 或监听真实端口，避免并行测试与多 agent 运行时的端口冲突。

```typescript
// apps/api/tests/projects.test.ts
import { describe, expect, it } from 'bun:test'
import { app } from '../src/index'

describe('Projects API', () => {
  it('creates a project with valid payload', async () => {
    const res = await app.request('/api/projects', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: 'Agent Stack' }),
    })
    expect(res.status).toBe(201)
    const body = await res.json()
    expect(body.project.name).toBe('Agent Stack')
  })
})
```
