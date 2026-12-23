# Oak Website PR #2: Homepage Screenshot Showcase, Download UX, Community Links & Bilingual SEO

- **所属仓库**：[OakVideoEditorCommunity/oak-website](https://github.com/OakVideoEditorCommunity/oak-website)
- **前置 PR**：[oak-website PR #1](https://github.com/OakVideoEditorCommunity/oak-website/pull/1)（已合并，本分支已干净 rebase 至 `main` `3a2248a`）
- **提交 PR**：[oak-website PR #2](https://github.com/OakVideoEditorCommunity/oak-website/pull/2)（✅ 已合并于 `2026-12-23` UTC / 北京时间 `2026-12-23 15:15`，merge commit `4896ba9`）
- **改动规模**：`10 files changed, +581 / -44`
- **提交 Commit**：
  - `ded44d1` `Add homepage screenshot showcase, download UX, community links, and bilingual SEO`
- **补丁文件**：[website-showcase-download-ux-seo.patch](website-showcase-download-ux-seo.patch)

---

## 一、背景与动机

在 PR #1 完成底层可靠性加固后，延续零依赖 Go `html/template` + 原生 CSS/JS 架构，对官网产品展示、下载辨识度、社区入口与双语 SEO/无障碍做第二阶段体验升级，并保持 `/download`、`/bug-report`、`/api/v1/update/latest` 契约完全不变。

## 二、核心改动

1. **首页实机界面展区与社区渠道恢复（`web/intro.html`、`web/demo.html`、`web/index.html`、`web/static/icons.svg`）**：为内置 `3198×1866` Oak 0.5 桌面端实机截图（`/static/editor.png`）建立独立双语 `#screenshot` 展区（懒加载 + 高清原图入口）；恢复并同步至页脚的 4 个已核实社区渠道（邮件列表、Telegram、Facebook 群组、GitHub `oak-editor`）。
2. **下载页渐进增强与空态兜底（`releases.go`、`web/index.html`、`web/static/site.js`、`web/static/site.css`）**：新增 `Asset.ArchLabel()` / `Asset.Ext()` 标准化架构与格式标签；实现严格 64 位客户端识别高亮（排除移动端/iPadOS 桌面模式、Linux 仅推荐架构匹配的通用 AppImage，绝不向通用 Linux ARM64 误推 openKylin `.deb`，未知架构不推荐）；渐进渲染 `/api/v1/stats/downloads` 全版本累计与单包下载数；目录为空时展示双语兜底卡片。
3. **双语 SEO、URL 安全校验与无障碍（`main.go`、`README.md`、`main_test.go`）**：实现 `publicURL()` 严格校验 `APP__SERVER__PUBLIC_URL`（仅接受无凭据/查询串/片段的 `http`/`https` 绝对地址），为公开页输出 `canonical`、`hreflang`（`zh-CN`/`en`/`x-default`）、OpenGraph 与 Twitter Card，私密页 `/admin` 与 `/bug-report` 保持 `noindex`；补齐 `:focus-visible` 键盘焦点框、响应式修复与回归测试。

## 三、验证证据

- Node 13 组跨端客户端识别矩阵：`13/13 passed`；SVG sprite 与模板引用核验：`39 symbols, 30 referenced, 0 missing`
- 上游 GitHub Actions CI [Run #51257886802](https://github.com/OakVideoEditorCommunity/oak-website/actions/runs/51257886802) 全绿通过（`go vet ./...`、`go test -race ./...` 含 `postgres:16-alpine`、`go build ./...`、`docker compose config --quiet`）
