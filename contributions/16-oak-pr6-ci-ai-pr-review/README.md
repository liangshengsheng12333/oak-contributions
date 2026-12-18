# Oak Editor PR #6: Kimi-Powered AI PR Review Workflow

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)
- **提交 PR**：[oak-editor PR #6](https://github.com/OakVideoEditorCommunity/oak-editor/pull/6)（已于 `2026-12-13` 合入）
- **改动规模**：`2 files changed, +1197 / -0`
- **提交 Commit**：
  - `bdd72914a` `ci: add Kimi-powered AI PR review workflow`
  - `1ba217f06` `ci: harden AI PR review with two-stage auth, protected environment, and audit summary`
  - 合并提交：`98cc4179`
- **联动 PR**：引擎仓对称实现 [quercus-engine PR #57](../15-quercus-pr57-ci-ai-pr-review/README.md) · 后续流式加固 [oak-editor PR #25](../18-oak-pr25-ci-ai-review-streaming/README.md)
- **补丁文件**：[ci-ai-pr-review.patch](ci-ai-pr-review.patch)

---

## 一、背景与动机

与引擎仓对称，为 `oak-editor` 引入解耦、非阻断、安全加固的 Kimi AI PR Review 工作流（`.github/workflows/ai-pr-review.yml` + `tooling/ai_pr_review.py`），针对应用层 GPUI 并发、SDK 边界与 submodule 协同提供自动化初审反馈。

---

## 二、核心设计与仓库定制能力

1. **统一两阶段鉴权与供应链防线**
   - 采用与 `quercus-engine#57` 相同的安全体系：只读 `authorize` 前置权限门禁 + `main`-only 受保护 `ai-review` Environment + 零 PR head 代码检出（彻底规避 `pwn-request`）+ 禁重定向防凭证外泄 + `try/finally` Token 计费审计 + 随机 nonce 输入隔离与 Markdown 清洗。
2. **面向 `oak-editor` 定制的审查焦点**
   - 核查 SDK 消费边界（仅允许依赖 `quercus-engine-rs`）；
   - 排查 Rust 正确性、并发竞争与 GPUI 主线程阻塞风险；
   - 在跳过第三方 vendor 目录的同时，显式保留 `quercus-engine` gitlink submodule 变更 diff 并提醒核对引擎同步状态；
   - 核对项目 Rust 编码惯用法与幂等单评论更新。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `tooling/ai_pr_review.py`（新增） | `+1114 / -0` |
| `.github/workflows/ai-pr-review.yml`（新增） | `+83 / -0` |

---

## 四、验证与落地情况

- 经过两轮独立安全审查与本地单元测试后合入，并率先在 `oak-editor#4` 上完成首次线上 `/ai-review` 实战压测（顺带暴露并促成 `#25` / `#58` 的 SSE 流式超时修复）。
