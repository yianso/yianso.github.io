# 站点公开 Markdown（`/md/`）

本目录文件经 Vite `publicDir` 原样进 `dist/md/`，随 `pnpm deploy:ecs` / `pnpm deploy:pages` 发布。SEO 构建会扫描本目录写入 `/public-docs.json` 与 `llms.txt`。

## 人读

- 浏览器打开：`https://yianso.cn/md/<文件名>.md` → HTML 阅读页（`Accept` 含 `text/html`）
- 阅读页：同目录 `view.html`

## Agent / 机器读

1. 目录：`https://yianso.cn/public-docs.json`（或 `https://yianso.cn/llms.txt`「静态文档」节）
2. 正文：同 URL `/md/<文件名>.md`（`Accept: */*` 或不带 `text/html` 时返回 Markdown 原文）
3. 强制原文：`?raw=1`（`text/plain`）

约定：只放可公开说明；敏感内容仍走 `docs/`。`README.md` / `view.html` 不进入文档清单。
