# Oak Editor PR #5: Lightweight PR Preflight CI Workflow

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)
- **提交 PR**：[oak-editor PR #5](https://github.com/OakVideoEditorCommunity/oak-editor/pull/5)（已于 `2026-12-13` 合入）
- **改动规模**：`1 file changed, +463 / -0`
- **提交 Commit**：`b1426cf29` `ci: add lightweight PR preflight workflow`（合并提交 `16233c95`）
- **联动 PR**：引擎仓对称实现 [quercus-engine PR #56](../13-quercus-pr56-ci-pr-preflight/README.md)
- **补丁文件**：[ci-pr-preflight.patch](ci-pr-preflight.patch)

---

## 一、背景与动机

`oak-editor` 的三平台完整 CI 需要配置 Rust、FFmpeg 与 OpenColorIO 环境，反馈周期较长。本 PR 为应用仓引入与引擎仓对称的 `.github/workflows/pr-preflight.yml`（`Early PR checks`），在无需重型构建环境的前提下提前拦截 SDK 边界违规、Workflow 语法错误、增量格式回归与 `quercus-engine` submodule 指向未合入提交等高频问题。

---

## 二、核心设计与实现细节

1. **SDK 消费边界守卫（阻断）**
   - 提前执行 `python3 tooling/check_sdk_consumers.py`，确保应用层 crate 仅通过 `quercus-engine-rs` 接入引擎，不越权直连内部 crate。
2. **GitHub Workflow 静态检查（阻断）**
   - 当 PR 改动 `.github/workflows/` 时自动调用仓库既有 `ai/ci/scripts/lint-workflows.sh`。
3. **基线感知的增量 `rustfmt` 检查**
   - 自动识别各 crate 的 Rust edition（2021 / 2024，排除 `vendor/` 与 `quercus-engine/`），使用 `--config skip_children=true`：新增或原本干净的 `.rs` 文件阻断格式回归，历史带债文件仅给非阻断建议。
4. **`quercus-engine` Submodule 合入状态探测（非阻断）**
   - 对比 `git ls-tree` 中的 `quercus-engine` 条目，检测结构变更或 `.gitmodules` URL 漂移；
   - 通过公开 GitHub Compare API（带重试、超时及独立的 `verification unavailable` 降级提示）告警指向尚未合入 `OakVideoEditorCommunity/quercus-engine` `main` 的 submodule 指针，防止跨仓抢跑触发必红 CI。
5. **`Signed-off-by` 提示与最小权限**
   - 原生 Git trailer 解析提醒 `Signed-off-by`；限定 `contents: read` 与 `persist-credentials: false`。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `.github/workflows/pr-preflight.yml`（新增） | `+463 / -0` |

---

## 四、验证与落地情况

- 本地结合 `oak-editor` 与合成 Git 测试用例验证通过；合入后与完整 `ci.yml` 并行运行，不替代现有检查。
