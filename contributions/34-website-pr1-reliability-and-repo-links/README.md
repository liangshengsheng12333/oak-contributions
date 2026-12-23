# Oak Website PR #1: Release Sync Persistence, Report Validation, Admin Safety & Repo Links

- **所属仓库**：[OakVideoEditorCommunity/oak-website](https://github.com/OakVideoEditorCommunity/oak-website)
- **提交 PR**：[oak-website PR #1](https://github.com/OakVideoEditorCommunity/oak-website/pull/1)（✅ 已合并于 `2026-12-22` UTC / 北京时间 `2026-12-23 01:11`，merge commit `3a2248a`）
- **改动规模**：`10 files changed, +607 / -67`
- **提交 Commit**：
  - `d7efb56` `Fix release sync persistence, report validation, admin form safety, and repo links`
- **补丁文件**：[website-reliability-and-repo-links.patch](website-reliability-and-repo-links.patch)

---

## 一、背景与动机

针对 Go 重构版 Oak 官网与发布服务上线前的底层可靠性隐患进行第一阶段硬修复，保持桌面端硬编码端点（`/download`、`/bug-report`、`/api/v1/update/latest`）零破坏性变更。

## 二、核心改动

1. **发布目录持久化与 R2 缓存一致性（`releases.go`、`storage.go`）**：启动时优先从 PostgreSQL 恢复已有 release/asset（保留原 UUID 与 R2 键，避免重启导致桌面端下载链失效）；上游资产 URL/体积变更时自动失效旧 R2 缓存；撤回资产改软下架以保留历史 `download_logs`；`refresh()` 改库前先校验 tag 合法性；空目录时 `/api/v1/update/latest` 安全返回 `404` 避免越界 panic。
2. **表单校验与管理后台安全（`reports.go`、`web/index.html`、`web/static/site.js`）**：对齐旧 SeaORM 表 `varchar(255)` 长度校验与附件文件名清洗；加固 `/admin` token 表单安全性；修复概念演示页缺失的 `panel-left` 图标与空闲定时器泄漏。
3. **主仓/发布源解耦与回归测试（`main.go`、`main_test.go`）**：区分编辑器主仓 `oak-editor` 与当前发布源 `oak`，补齐 `+304` 行单元与 Postgres 集成回归测试。

## 三、验证证据

- 上游 GitHub Actions CI [Run #50996789511](https://github.com/OakVideoEditorCommunity/oak-website/actions/runs/50996789511) 全绿通过（`go vet ./...`、`go test -race ./...` 含 `postgres:16-alpine`、`go build ./...`、`docker compose config --quiet`）
