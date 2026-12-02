# 前端调试工具使用指南

本文说明本仓库开发调试时用到的三套工具：**Redux DevTools**、**React Query Devtools**、**React Developer Tools**。它们分工不同，**不能互相替代**；遇到「下拉框 / 点按钮看不到数据」时，先对照下文选对工具。

若只想了解官方扩展本身（**不借助 zustand、不绑定本仓库**），见独立文档：[`Redux-DevTools-扩展独立指南.md`](./Redux-DevTools-扩展独立指南.md)。

---

## 1. 先搞清：应用里的数据分几层

本项目是 React + zustand + React Query + Ant Design。一次页面操作可能只动其中一层：

| 层级 | 是什么 | 典型例子 | 谁负责调试 |
|------|--------|----------|------------|
| **Store（全局状态）** | 跨页面共享的「仓库」数据 | 登录 token、用户、UAC 菜单、主题、语言、已开 Tab | Redux DevTools |
| **React Query 缓存** | 服务端接口数据的客户端缓存 | 列表查询、保存 mutation 的请求/响应 | React Query Devtools |
| **组件本地状态** | 单组件内部 `useState` / Form / Ant Design 内部状态 | 下拉是否展开、输入框内容、弹窗显隐 | React Developer Tools |
| **DOM / 网络** | 浏览器原生层 | 真实点击、CSS、HTTP 请求 | Chrome DevTools（Elements / Network） |

### Store 是什么？

**Store = 全局状态仓库**：把多个页面、组件都要用的数据集中放一处，任意处可读；写入后订阅了这块数据的界面会更新。

本项目用 **zustand**（不是 Redux），目前两个 store：

| 实例名（DevTools 里） | 文件 | 存什么 |
|----------------------|------|--------|
| `AuthStore` | `src/stores/authStore.ts` | token、用户、权限 features/roles/menu/cities |
| `UiStore` | `src/stores/uiStore.ts` | 侧栏折叠、主题 `env`、语言 `locale`、`openedTabs` |

```ts
// 读
const user = useAuthStore((s) => s.user);

// 写（会进入 Redux DevTools 时间线）
useAuthStore.getState().setAuth(token, user);
```

和组件本地状态对比：

- **`useState` / Form**：只服务当前组件（如下拉开合）→ **不会**进 Redux DevTools
- **Store**：跨路由/跨布局共享 → **会**进 Redux DevTools（开发环境）

---

## 2. 三套工具的关系（总览）

```
用户操作（鼠标点击 / 打开下拉）
        │
        ├─► 只改 Ant Design / 组件 useState
        │         └─► React Developer Tools（Components）
        │
        ├─► 触发 React Query useQuery / useMutation
        │         └─► React Query Devtools（右下角花形图标）
        │              └─► 同时可在 Chrome Network 看原始 HTTP
        │
        └─► 调用 zustand set（如 setAuth、setLocale、setOpenedTabs）
                  └─► Redux DevTools（Zustand 通过 __REDUX_DEVTOOLS_EXTENSION__ 对接）
```

**关系一句话：**

- **Redux DevTools**：看「全局 Store 改了什么」
- **React Query Devtools**：看「接口请求与缓存数据」
- **React DevTools**：看「组件树和局部 UI 状态」

没有哪一个能单独覆盖「所有鼠标事件 + 所有数据」。配置再多，也不会让 Redux 面板自动录下拉框开合——那不是它的职责。

### 按场景选型

| 你想看什么 | 用哪个 | 为什么 |
|------------|--------|--------|
| 登录后用户 / 权限有没有进内存 | Redux DevTools → `AuthStore` | 数据在 zustand |
| 切语言、开 Tab、改主题预览 | Redux DevTools → `UiStore` | 同上 |
| 点「搜索 / 保存」后接口参数和返回 | React Query Devtools | 业务数据在 QueryClient |
| Select / Dropdown 是否打开、Form 字段值 | React DevTools Components | 状态在组件内部 |
| 请求 URL、Header、原始 JSON | Chrome → Network | 传输层真相 |
| 「点了按钮但什么都没发生」 | 先 Components 看是否触发；再 Network / RQ 看有没有请求 | 分层排查 |

---

## 3. Redux DevTools（全局 Store）

### 是什么

浏览器扩展 [Redux DevTools](https://github.com/reduxjs/redux-devtools/tree/main/extension)。  
本项目 **没有引入 Redux**；zustand 内置 `devtools` 中间件，通过 `window.__REDUX_DEVTOOLS_EXTENSION__` 把 `set` 动作报到该扩展。

依赖：

- 本机安装浏览器扩展（必需）
- 代码：`zustand/middleware` 的 `devtools`（已接在 `authStore` / `uiStore`，**不必再装 `@redux-devtools/extension`**）

### 为什么用

- 追溯全局状态何时变化（登录、登出、权限写入、Tab 列表）
- 时间旅行：回看某次 action 前后的 state
- action 已命名，如 `auth/setAuth`、`ui/setLocale`，便于过滤

### 怎么用

1. 安装扩展（任选）：
   - [Chrome](https://chromewebstore.google.com/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)
   - Firefox / Edge 同名扩展亦可
2. `yarn start`（仅 `NODE_ENV === 'development'` 会 `enabled: true`）
3. 打开页面 → F12 → 面板 **Redux**
4. 在实例列表中选 `AuthStore` 或 `UiStore`
5. 操作顶栏语言 / 登录 / 开关 Tab，在 Action 列表中看命名动作与 Diff

### 项目内配置要点

中间件顺序：`devtools(persist(storeFn))`，devtools 在外层，persist 在内层。

```ts
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

const isDev = process.env.NODE_ENV === 'development';

export const useUiStore = create<UiState>()(
  devtools(
    persist(
      (set) => ({
        // ...
        setLocale: (locale) => set({ locale }, false, 'ui/setLocale'),
      }),
      { name: 'ops3-admin-ui', /* partialize ... */ },
    ),
    { name: 'UiStore', enabled: isDev },
  ),
);
```

- 第三个参数 `'ui/setLocale'`：DevTools 里显示的 action 名
- `enabled: isDev`：生产构建不连扩展

### 明确做不到的事

- **捕获鼠标事件本身**（mousedown / 打开下拉）
- **看到 Ant Design 组件内部 open/value**
- **看到 React Query 的 queryKey / data**（除非你再手动 `set` 进 store）

若业务上一定要把某次点击记进 Redux 面板，只能在 handler 里显式 `set(..., false, 'xxx/clickSave')`；一般不推荐，接口场景优先用 React Query Devtools。

---

## 4. React Query Devtools（接口与缓存）

### 是什么

npm 包 `@tanstack/react-query-devtools`，在页面内嵌一个调试浮层，对接同一个 `QueryClient`。

本项目已接入：

- 依赖：`package.json` → `@tanstack/react-query-devtools`
- 挂载：`src/index.tsx` 中，仅开发环境渲染

```tsx
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

const isDev = process.env.NODE_ENV === 'development';

// QueryClientProvider 内：
{isDev ? (
  <ReactQueryDevtools initialIsOpen={false} position="bottom-right" />
) : null}
```

### 为什么用

本仓库业务 CRUD 几乎都走 `@tanstack/react-query`（`useQuery` / `useMutation`）。  
点「搜索 / 保存 / 提交审批」时，**数据在 Query 缓存里，不在 zustand**。要看：

- 当前有哪些 Query / Mutation
- queryKey、status、data、error、更新时间
- 失效、重试、loading 状态

### 怎么用

1. `yarn start`
2. 页面右下角花形图标 → 打开面板
3. 做一次列表搜索或保存
4. 在 Queries / Mutations 中点开对应项，查看 `data` / `error`

与 Chrome Network 配合：

- **RQ Devtools**：结构化缓存视图（和 hooks 里看到的一致）
- **Network**：原始 HTTP、Header、耗时、是否被代理改写

### 注意

- 仅开发环境显示；生产包不会挂上（`isDev` 判断）
- 版本需与 `@tanstack/react-query` 主版本一致（本仓库均为 v4）

---

## 5. React Developer Tools（组件与局部 UI）

### 是什么

浏览器扩展 **React Developer Tools**，给 Chrome DevTools 增加 **Components** / **Profiler** 面板。  
**不需要改本仓库代码**，也不走 Redux / React Query。

安装：[React Developer Tools（Chrome）](https://chromewebstore.google.com/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)

### 为什么用

下拉框、弹窗、表单字段多数是：

- 组件自己的 `useState`
- Ant Design Form / Select 内部状态

这些**既不进 Store，也不一定立刻发请求**，所以另外两套工具都看不见。只有 React DevTools 能点选组件看 props / hooks。

### 怎么用

1. 安装扩展后刷新页面
2. F12 → **Components**
3. 用左上角「选择元素」🎯 点页面上的下拉或按钮
4. 右侧查看 props、hooks、state（如 `open`、`value`、`visible`）
5. 可选：勾选 Highlight updates，观察点击后哪些组件重渲染

### 和「鼠标事件」的关系

- React DevTools **不录制**完整的鼠标事件流
- 它展示的是**交互之后**组件树上的状态结果
- 若要看原生监听器，用 Chrome → Elements → 选中节点 → Event Listeners

---

## 6. 推荐日常组合

开发本仓库时，建议本机同时具备：

1. **Redux DevTools** 扩展 → 全局 Store  
2. **React Developer Tools** 扩展 → 组件 UI  
3. 项目内 **React Query Devtools**（已配置）→ 接口缓存  
4. Chrome **Network** → 原始请求  

启动：`yarn start`，用测试/本地域名打开后台即可。

### 排障示例

**「点了保存，不确定有没有成功」**

1. Network：有没有 POST、状态码、响应 body  
2. React Query Devtools：对应 mutation 是否 success / error  
3. 若保存后会改 Tab 或权限，再看 Redux 的 `UiStore` / `AuthStore`

**「下拉点开了，Redux 面板没动静」**

- 正常。下拉状态不在 Store。用 React DevTools Components 查看。

**「切了语言，RQ 面板没动静」**

- 正常。语言在 `UiStore.locale`。用 Redux DevTools → `UiStore` → `ui/setLocale`。

---

## 7. 相关代码位置

| 内容 | 路径 |
|------|------|
| Auth Store + devtools | `src/stores/authStore.ts` |
| UI Store + devtools | `src/stores/uiStore.ts` |
| QueryClient + RQ Devtools | `src/index.tsx` |
| 业务 hooks（Query / Mutation） | `src/hooks/**`、`src/hooks/forward/**` |

---

## 8. 小结

| 维度 | Redux DevTools | React Query Devtools | React DevTools |
|------|----------------|----------------------|----------------|
| **是什么** | 浏览器扩展 + zustand `devtools` | npm 包浮层 | 浏览器扩展 |
| **看什么** | 全局 Store action / state | Query / Mutation 缓存 | 组件 props / state |
| **为什么** | 登录、主题、Tab、权限等跨页状态 | 本仓库业务接口几乎都走 RQ | 下拉、弹窗、表单等局部 UI |
| **怎么用** | 装扩展 → F12 Redux → 选 AuthStore/UiStore | `yarn start` → 右下角花形图标 | 装扩展 → F12 Components → 点选组件 |
| **装在哪** | 浏览器 | 仓库依赖 + `index.tsx` | 浏览器 |

三者互补；**按数据所在层级选工具**，而不是指望某一个面板捕获全部鼠标事件。
