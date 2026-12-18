# Quercus PR #57: Kimi-Powered AI PR Review Workflow

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **提交 PR**：[quercus-engine PR #57](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/57)（已于 `2026-12-13` 合入）
- **改动规模**：`2 files changed, +1197 / -0`
- **提交 Commit**：
  - `58617e496` `ci: add Kimi-powered AI PR review workflow`
  - `370cec087` `ci: harden AI PR review with two-stage auth, protected environment, and audit summary`
  - 合并提交：`1d9911c0`
- **联动 PR**：应用仓对称实现 [oak-editor PR #6](../16-oak-pr6-ci-ai-pr-review/README.md) · 后续流式加固 [quercus-engine PR #58](../17-quercus-pr58-ci-ai-review-streaming/README.md)
- **补丁文件**：[ci-ai-pr-review.patch](ci-ai-pr-review.patch)

---

## 一、背景与动机

随着社区 PR 吞吐量上升，人工初审需要反复核对 C ABI/FFI 内存与 unwind 安全、生成头文件同步、跨平台 CI 守卫及仓库 Rust 惯用法。本 PR 为 `quercus-engine` 搭建解耦、非阻断、具备严格安全加固的 AI PR 辅助审查工作流（基于 Moonshot Kimi 官方 API，默认 `kimi-k3.1-pro`）。

---

## 二、核心架构与安全加固设计

1. **防滥用触发策略与幂等评论管理**
   - 仅对拥有仓库 `write`/`admin` 权限的维护者发起的同仓非 Draft PR 自动触发；外部 fork PR 绝不自动消耗 API 额度，仅在维护者评论 `/ai-review`（或 `/ai-review --force`）时按需触发。
   - 原地更新单条 Bot 评论，按 commit SHA 去重，对 `--force` 强制重跑施加 120s 冷却时间，限制 diff 体积，并对外部 API 故障保持 `continue-on-error: true`（退出码 0）绝不阻塞合入。
2. **两阶段鉴权 + 受保护 Environment + 消除 `pwn-request` 攻击面**
   - `authorize` 阶段仅持只读权限、无受保护环境、无 API Key，通过 `/collaborators/{user}/permission` 核验权限后才进入绑定至 `main`-only 受保护环境（`ai-review`）的审查任务读取 `KIMI_API_KEY`。
   - 仅检出受信任默认分支（`persist-credentials: false`），绝不检出或执行 PR head 代码，所有元数据与 diff 严格经由 GitHub REST API 拉取。
3. **密钥/日志脱敏、计费审计与 Markdown 注入防护**
   - 硬编码官方 Moonshot HTTPS 端点（`api.moonshot.cn` / 可选 `KIMI_REGION=ai`），禁用 HTTP 重定向防 `Authorization` 头泄漏，日志绝不输出密钥/Token/HTTP 原始错误体，超时不自动重试防重复扣费。
   - `try/finally` 保证每次请求输出结构化 `[audit]` 账单摘要（run ID、actor、PR/SHA、模型、重试次数、outcome 与 token 用量）。
   - 用随机 nonce JSON 边界包裹不可信 PR 输入，发布前二次校验 `head.sha`/`base.sha`；保留代码围栏内的 Rust/C++ 泛型语法（`Option<T>`、`#include <...>`），自动闭合截断代码块，并剥离代码块外的 HTML、图片、外链与 `@mentions`。
4. **面向 `quercus-engine` 定制的审查规则**
   - 聚焦 C ABI / FFI 内存与 unwind 安全、跳过生成文件时的结构化同步元数据提示、Linux/macOS/Windows 能力守卫以及仓库 Rust 规范（`From` trait、`..Default::default()`、直接访问 `pub` 字段）。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `tooling/ai_pr_review.py`（新增） | `+1114 / -0` |
| `.github/workflows/ai-pr-review.yml`（新增） | `+83 / -0` |

---

## 四、验证与落地情况

- 经过两轮独立安全审查与本地单元测试后合入，成为 `quercus-engine` 生产级 AI PR Review 基础设施。
