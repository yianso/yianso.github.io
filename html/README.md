# 站点公开 HTML（`/html/`）

本目录文件经 Vite `publicDir` 原样进 `dist/html/`，随 `pnpm deploy:ecs` / `pnpm deploy:pages` 发布。SEO 构建会扫描本目录写入 `/public-docs.json` 与 `llms.txt`。

## 人读 / Agent

- 访问：`https://yianso.cn/html/<文件名>.html`（完整 HTML 直出，不下载、不回落 SPA）
- Agent 可先读 `https://yianso.cn/public-docs.json`，再按列表抓取

约定：只放可公开的静态页；业务页面仍走 `apps/web`。`README.md` 不进入文档清单。
