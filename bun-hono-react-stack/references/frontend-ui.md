# 前端路由、组件样式与 Web 平台规范

编写或修改 `apps/web` 的页面、路由、React 组件或样式时读取本文件。

## TanStack Router 与 React 19

- **纯客户端 Vite + TanStack Router 范式**：所有路由能力从 `@tanstack/react-router` 导入（不引入 Next.js 指令/模块或 `react-router-dom`）。
- **路由树自动生成**：`routeTree.gen.ts` 由插件维护，不手动编辑；新增、删除或重命名 `src/routes/` 下的文件后，运行仓库的路由生成或构建脚本刷新。
- **URL Search 参数强类型校验**：路由接收 Query 参数时，在 `createFileRoute` 中通过 `validateSearch` 绑定 Zod Schema，不手写 `new URLSearchParams(window.location.search)` 解析。
- **React 19 写法**：组件直接将 `ref` 作为普通 prop 接收，不再包裹 `React.forwardRef`。
- **数据请求**：结合 `TanStack Query` 与前端 `hc<AppType>()` 单例发起请求，保持请求与响应类型直通后端契约。

## Tailwind CSS v4 与本地 `shadcn/ui`

- **CSS-first 配置**：在主样式表通过 `@import "tailwindcss";` 与 `@theme { ... }` 维护主题变量和扩展，不创建旧版 `tailwind.config.js`。
- **组件先查后写**：编写弹窗、表单、下拉菜单、表格等 UI 前，先读取本地 `components/ui/` 目录确认已有组件及其真实 props 签名，优先复用已有原语，不凭猜测调用 UI 组件 API。

## 现代 Web 平台能力与 `modern-web-guidance` 协作

涉及浏览器原生 UI 原语（模态框、浮层、自定义下拉、工具提示、折叠面板）、现代 CSS 布局与动效（容器查询、`subgrid`、Anchor Positioning、View Transitions、滚动驱动动画、深色模式）、表单与校验、无障碍（A11y）、Core Web Vitals 性能或客户端安全（HTML 清理、Passkeys、Origin 校验）时：

1. **优先委派 `modern-web-guidance`**：若环境已安装 `modern-web-guidance` skill，先执行 `search` → `retrieve`，按返回指南实现并对照其 fallback 要求自检。
2. **Baseline-first 兜底**（环境未安装或检索无命中时）：
   - 优先使用浏览器原生能力（如 `<dialog>`、`popover`、`:user-invalid`、`overscroll-behavior: contain`、容器查询），避免用重型 JS 复刻焦点陷阱、遮罩滚动锁或定位逻辑。
   - 默认以 **Baseline Widely Available** 为安全基线；项目 `AGENTS.md` 若声明了自定义浏览器支持策略，以项目策略为准。对尚未广泛支持的特性提供轻量渐进降级。
3. **React / Vite 框架适配规则**（落地原生 Web 特性时不丢弃特性本身）：
   - **新 HTML 属性类型**：React 类型定义尚未收录的新原生 HTML 属性（如 `commandfor`、`interestfor`、`popover="hint"`）在 JSX 属性位通过 `as Record<string, unknown>` 局部展开传入，保留原生能力且不修改全局 `@types/react`（仅限标准 HTML 属性类型滞后场景，不用于业务或 RPC 契约）。
   - **DOM ref 与 ID 隔离**：对 `<dialog>` 的 `showModal()` 等命令式原生 API 通过 ref 调用；锚点名（`anchor-name`）与无障碍关联 ID 用 `useId()` 按组件实例生成，避免多实例冲突；全局 `@starting-style` 与 `:root` 保持在顶层样式表中，不做局部作用域包裹。
   - **SSR / 构建守卫**：如存在预渲染或 SSR 路径，访问 `window`/`HTMLElement` 前先做环境守卫；按需 polyfill 通过动态 `import('<pkg>')` 在客户端加载。
