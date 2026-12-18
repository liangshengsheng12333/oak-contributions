# Oak Editor PR #25: Stream Kimi API Responses to Prevent AI Review Timeouts

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)
- **提交 PR**：[oak-editor PR #25](https://github.com/OakVideoEditorCommunity/oak-editor/pull/25)（已于 `2026-12-13` 合入）
- **改动规模**：`1 file changed, +122 / -25`
- **提交 Commit**：`3d054ad48` `ci: stream Kimi API responses to avoid AI PR review timeouts`（合并提交 `a2a71fb7`）
- **联动 PR**：引擎仓对称修复 [quercus-engine PR #58](../17-quercus-pr58-ci-ai-review-streaming/README.md) · 前置 [oak-editor PR #6](../16-oak-pr6-ci-ai-pr-review/README.md)
- **补丁文件**：[ci-ai-review-streaming.patch](ci-ai-review-streaming.patch)

---

## 一、背景与动机

在 `oak-editor#4` 的首次线上 `/ai-review` 运行（run `49091174844`）中，`kimi-k3.1-pro` 高推理档位审阅 16 文件（~`53.7k` diff 字符）时，因非流式 HTTP 请求等待全量生成超过 120s 触发 socket 超时。本 PR 通过改用 SSE 流式协议彻底解决大 PR 审阅首字节超时问题。

---

## 二、核心修复细节

1. **SSE 流式读取与 JSON 兼容回退**
   - 在 `tooling/ai_pr_review.py` 中启用 `stream: true`、`stream_options: {"include_usage": true}` 与 `Accept: text/event-stream`，同时保留 `application/json` 兜底路径。
2. **精细化超时治理与防重复计费**
   - 将 120s 改为流读取空闲超时（`KIMI_STREAM_IDLE_TIMEOUT_SECONDS = 120`），将 `KIMI_TOTAL_BUDGET_SECONDS` 由 `260` 调整为 `420` 秒，并保持超时不自动重试的安全计费护栏。
3. **输出纯净度与截断防护**
   - 丢弃 `delta.reasoning_content` 防止 CoT 外泄；约束行/正文尺寸上限并要求 `finish_reason == "stop"` 才发评论；在 `[audit]` 与 Actions Summary 增补 `duration` 耗时字段。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `tooling/ai_pr_review.py` | `+122 / -25` |

---

## 四、测试与验证证据

- `python -m py_compile tooling/ai_pr_review.py`：通过
- `python tooling/check_sdk_consumers.py`：通过
- 本地单元与真实 TCP 分片 socket 测试覆盖：SSE 解析、`reasoning_content` 剥离、usage 提取、截断流拒绝、分片行重组、空闲/总预算超时与 503 重试。
