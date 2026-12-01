---
title: "Vite 使用指南：从项目创建到生产构建"
summary: "现代前端开发服务器与构建工具，提供原生 ESM、快速 HMR、Rolldown 生产构建和插件体系，支持 Bun、npm、pnpm 等工作流。"
date: "2026-11-28T07:32:16.349Z"
updated: "2026-11-28T07:32:16.349Z"
tags: ["frontend","build-tool","javascript","typescript"]
slug: "vite"
---
# Vite 使用指南：从项目创建到生产构建

> Vite 是面向现代 Web 项目的开发服务器与构建工具。它利用原生 ES 模块提供快速启动和 HMR（模块热更新），并通过生产构建命令生成适合静态托管的优化资源。

## 核心结论

- **开发快**：开发服务器基于原生 ESM 提供源码，HMR 只更新发生变化的模块，而不是每次刷新整个页面。
- **构建省心**：当前官方文档使用 Rolldown 进行生产打包，默认输出到 `dist/`。
- **框架无关**：可创建 Vanilla、Vue、React、Preact、Lit、Svelte、Solid、Qwik 等项目，框架能力通过官方或社区插件接入。
- **入口是 `index.html`**：Vite 将 HTML 视为源码和模块图的一部分，而不是只把某个 JS 文件当作唯一入口。
- **配置按需添加**：很多常见场景开箱即用；需要时使用 `vite.config.ts` 和插件扩展。
- **开源协议**：Vite 使用 MIT 许可证。

当前官方主分支文档已采用 Rolldown 相关配置。旧版本 Vite 的底层实现和部分选项可能不同，维护旧项目时应以实际安装版本的文档为准。

## 适合哪些场景

- 创建 React、Vue、Svelte 等现代前端单页应用。
- 开发原生 JavaScript/TypeScript 网站或组件。
- 构建多页面应用、静态站点和浏览器端库。
- 需要快速 HMR、本地 HTTPS/代理、环境变量或静态资源处理。
- 希望通过插件统一开发与生产构建流程。

Vite 本身不是生产 Web 服务器，也不是完整的后端框架。`vite preview` 只用于本地检查构建结果。

## 环境要求

当前官方入门文档标注的 Node.js 要求为：

- Node.js `20.19+`，或
- Node.js `22.12+`

部分模板可能要求更高版本，应同时留意包管理器的引擎警告。可以使用 npm、pnpm、Yarn、Bun 或 Deno 创建和运行项目；本指南以 **Bun** 命令为主，并给出少量 npm 等价命令。

## 最快上手：创建一个 React + TypeScript 项目

```bash
# 创建项目
bun create vite my-app --template react-ts

# 进入项目并安装依赖
cd my-app
bun install

# 启动开发服务器
bun run dev
```

默认开发地址通常是：

```text
http://localhost:5173
```

如果端口被占用，开发服务器可能选择其他端口，以终端输出为准。

其他常见模板：

```bash
# 原生 TypeScript
bun create vite my-app --template vanilla-ts

# Vue
bun create vite my-app --template vue

# Vue + TypeScript
bun create vite my-app --template vue-ts

# Svelte + TypeScript
bun create vite my-app --template svelte-ts
```

使用 `.` 作为项目名可以在当前目录脚手架化；使用 `--no-interactive` 可关闭交互提示：

```bash
bun create vite . --template vanilla-ts --no-interactive
```

npm 的等价创建方式为：

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install
npm run dev
```

## 项目脚本与常用命令

脚手架项目通常包含以下 `package.json` 脚本：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

对应的日常操作：

| 目的 | Bun 命令 | 说明 |
| --- | --- | --- |
| 启动开发服务器 | `bun run dev` | `vite dev`、`vite serve` 也是别名 |
| 指定端口 | `bun run dev -- --port 5174` | 使用指定开发端口 |
| 端口占用时直接失败 | `bun run dev -- --port 5173 --strictPort` | 不自动换端口 |
| 自动打开浏览器 | `bun run dev -- --open` | 启动后打开页面 |
| 监听所有网卡 | `bun run dev -- --host 0.0.0.0` | 允许局域网访问，需谨慎 |
| 强制重新预构建依赖 | `bun run dev -- --force` | 忽略优化缓存并重新打包 |
| 生产构建 | `bun run build` | 默认生成 `dist/` |
| 本地预览构建 | `bun run preview` | 先执行生产构建 |
| 查看当前 CLI 参数 | `bunx vite --help` | 以项目安装版本为准 |
| 查看版本 | `bunx vite --version` | 显示 Vite 版本 |

**安全提示：** `--host 0.0.0.0` 会将开发服务器暴露给可访问该网卡的其他设备，只应在可信网络中使用，不要把它当作公网生产服务。

## 在已有项目中手动安装

```bash
bun add -D vite
```

在项目根目录创建 `index.html`：

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vite App</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

再创建 `src/main.ts`：

```ts
const app = document.querySelector<HTMLDivElement>('#app')

if (app) {
  app.innerHTML = '<h1>Hello Vite!</h1>'
}
```

添加前述 `dev`、`build`、`preview` 脚本后即可运行：

```bash
bun run dev
```

也可以不配置脚本，直接执行：

```bash
bunx vite
```

## 为什么 `index.html` 位于项目根目录

Vite 将 `<root>/index.html` 同时用作：

1. 开发服务器入口；
2. 应用模块图的一部分；
3. 默认生产构建入口。

HTML 中的 `<script type="module" src="...">`、内联模块脚本和 CSS 引用都会进入 Vite 的处理流程。源码中以 `/` 开头的 URL 默认以项目根目录为基准。

如果源码位于子目录，可指定另一个 root：

```bash
bunx vite serve some/sub/dir
```

注意配置文件也会相对于新的项目 root 解析，因此移动 root 时可能需要一并移动 `vite.config.ts`。

## 配置文件

Vite 会自动寻找项目根目录下的 `vite.config.js`、`vite.config.ts` 等配置文件。一个基础 TypeScript 配置如下：

```ts
// vite.config.ts
import { defineConfig } from 'vite'

export default defineConfig({
  server: {
    port: 5173,
    open: true,
  },
  build: {
    outDir: 'dist',
    sourcemap: false,
  },
})
```

显式指定其他配置文件：

```bash
bunx vite --config vite.custom.config.ts
```

根据开发或构建阶段返回不同配置：

```ts
import { defineConfig } from 'vite'

export default defineConfig(({ command, mode }) => {
  return {
    server: {
      port: command === 'serve' ? 5173 : undefined,
    },
    define: {
      __APP_MODE__: JSON.stringify(mode),
    },
  }
})
```

## React 项目中的插件

官方 `react-ts` 模板使用 `@vitejs/plugin-react`。已有项目需要手动接入时：

```bash
bun add -D @vitejs/plugin-react
```

```ts
// vite.config.ts
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [react()],
})
```

插件会同时影响开发和构建。安装插件前，先确认所需能力是否已经由 Vite 内置，避免为 CSS、静态资源等常见需求重复引入插件。

## 环境变量与模式

### 客户端可读取的变量

在项目根目录创建 `.env`：

```dotenv
VITE_APP_TITLE=我的应用
VITE_API_BASE_URL=https://api.example.com
```

在客户端源码中读取：

```ts
const title = import.meta.env.VITE_APP_TITLE
const apiBaseUrl = import.meta.env.VITE_API_BASE_URL
```

只有默认带 `VITE_` 前缀的变量会暴露给客户端源码。环境变量读取结果是字符串，需要数字或布尔值时应自行转换。

**不要在 `VITE_*` 中放密钥。** 这些值会在构建时进入前端产物，任何能访问页面的人都可能读取。真正的 API Secret、数据库密码和私有令牌必须保留在服务端。

### 常用内置常量

```ts
if (import.meta.env.DEV) {
  console.log('开发模式')
}

console.log(import.meta.env.MODE)
console.log(import.meta.env.BASE_URL)
console.log(import.meta.env.PROD)
console.log(import.meta.env.SSR)
```

### 环境文件

Vite 会按场景加载：

```text
.env                # 所有场景
.env.local          # 本地配置，不应提交 Git
.env.[mode]         # 指定模式
.env.[mode].local   # 指定模式的本地配置，不应提交 Git
```

例如 `.env.staging`：

```dotenv
VITE_APP_TITLE=我的应用（预发布）
```

执行预发布构建：

```bash
bun run build -- --mode staging
```

修改 `.env*` 后需要重启开发服务器。已经存在于进程环境中的同名变量优先级最高，不会被 `.env` 文件覆盖。

**Bun 用户特别注意：** Bun 会在脚本运行前自动加载 `.env` 到 `process.env`，这可能影响 Vite 原本的环境变量加载与优先级行为。遇到“修改了环境文件却不生效”时，应同时检查 Bun 的自动加载机制和官方列出的相关 issue。

### 在配置文件中读取 `.env`

`vite.config.ts` 求值时，`.env*` 不会自动注入 `process.env`。如果这些值需要影响配置本身，使用 `loadEnv`：

```ts
import { defineConfig, loadEnv } from 'vite'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    server: {
      port: env.APP_PORT ? Number(env.APP_PORT) : 5173,
    },
  }
})
```

第三个参数为 `''` 表示不按 `VITE_` 前缀过滤。此时尤其要注意不要把秘密写入会被发送到客户端的配置。

## 生产构建与部署

```bash
bun run build
```

默认结果：

```text
dist/
├── index.html
└── assets/
    ├── index-xxx.js
    └── index-xxx.css
```

这些文件可部署到静态托管服务。部署前在本地检查：

```bash
bun run preview
bun run preview -- --port 4173
```

`preview` 仅用于本地预览，**不要将它用作生产服务器**。生产环境应使用静态托管平台、CDN、nginx 或应用自身的正式服务器。

### 部署到子路径

若应用位于 `https://example.com/my-app/`，需要设置 `base`：

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  base: '/my-app/',
})
```

也可以临时通过 CLI 构建：

```bash
bun run build -- --base=/my-app/
```

Vite 会相应调整 JS、CSS 和 HTML 中的资源 URL。运行时代码如需读取 base，应使用：

```ts
const baseUrl = import.meta.env.BASE_URL
```

### 浏览器兼容性

当前官方文档默认以固定日期对应的 Baseline Widely Available 浏览器版本作为生产构建目标。可以通过 `build.target` 调整语法目标，但 Vite 默认主要处理语法转换，并不会自动补齐所有旧浏览器缺失的 API polyfill。

需要支持没有原生 ESM 的旧浏览器时，使用官方 `@vitejs/plugin-legacy`，不要只把 `target` 调低。

## 常见问题与排查

### 修改 `.env` 后没有变化

重启开发服务器，并检查是否存在同名 shell 环境变量。Bun 用户还要检查 Bun 自动加载 `.env` 带来的优先级影响。

### 端口被占用

更换端口，或要求 Vite 在端口占用时直接退出：

```bash
bun run dev -- --port 5174
bun run dev -- --port 5173 --strictPort
```

### 怀疑依赖预构建缓存异常

```bash
bun run dev -- --force
```

当前官方 CLI 文档已将 `vite optimize` 标为废弃：依赖预构建会自动进行，通常不需要手动执行。

### 构建后部署到子目录，资源全部 404

检查 `base` 是否与实际公共路径一致，并确认服务器正确托管了 `dist/` 中的全部文件。

### 新部署后旧页面动态导入失败

新版本部署可能删除旧哈希资源，而用户浏览器仍持有旧 HTML。可监听 `vite:preloadError` 执行刷新，并确保 HTML 使用合适的 `Cache-Control: no-cache` 策略，避免长期缓存旧入口。

### 可以把 Vite 开发服务器直接暴露到公网吗？

不建议。开发服务器面向开发工作流，不是经过硬化的生产服务器。公网部署应使用生产构建和正式托管服务。

## 推荐工作流

1. 使用 `bun create vite` 和明确模板创建项目。
2. 将常用命令固定在 `package.json` 脚本中。
3. 只把可公开的前端配置放进 `VITE_*`，秘密留在服务端。
4. 开发完成后运行 `bun run build`。
5. 用 `bun run preview` 做本地验收，但不把它用于生产。
6. 根据部署路径设置 `base`，再发布整个 `dist/`。
7. 升级大版本时核对对应版本的 Node.js、浏览器和插件要求。

## 参考来源

- [Vite 官方网站](https://vite.dev/)
- [官方入门指南](https://vite.dev/guide/)
- [官方 CLI 文档](https://vite.dev/guide/cli)
- [官方配置文档](https://vite.dev/config/)
- [环境变量与模式](https://vite.dev/guide/env-and-mode)
- [生产构建指南](https://vite.dev/guide/build)
- [插件使用指南](https://vite.dev/guide/using-plugins)
- [GitHub 官方仓库](https://github.com/vitejs/vite)
- [React 官方插件](https://github.com/vitejs/vite-plugin-react)
- [Bun 环境变量相关 issue](https://github.com/oven-sh/bun/issues/5515)
- [MIT 许可证](https://github.com/vitejs/vite/blob/main/LICENSE)

---

收录日期：2026-11-28  
最近核验：2026-11-28  
内容依据：Vite 官方主分支入门、CLI、配置、环境变量、构建与插件文档。命令和默认值请以项目实际安装版本的 `bunx vite --help` 与对应版本文档为准。
