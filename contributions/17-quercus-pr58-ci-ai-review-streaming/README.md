# Quercus PR #58: Stream Kimi API Responses to Prevent AI Review Timeouts

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **提交 PR**：[quercus-engine PR #58](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/58)（已于 `2026-12-13` 合入）
- **改动规模**：`1 file changed, +122 / -25`
- **提交 Commit**：`3effdf2ce` `ci: stream Kimi API responses to avoid AI PR review timeouts`（合并提交 `4227a2c1`）
- **联动 PR**：应用仓同步修复 [oak-editor PR #25](../18-oak-pr25-ci-ai-review-streaming/README.md) · 前置 [quercus-engine PR #57](../15-quercus-pr57-ci-ai-pr-review/README.md)
- **补丁文件**：[ci-ai-review-streaming.patch](ci-ai-review-streaming.patch)

---

## 一、背景与动机

在 `oak-editor#4` 的首次线上 `/ai-review` 实战（Actions run `49091174844`）中，`kimi-k3.1-pro`（`reasoning_effort=high`）面对 16 个改动文件（约 `53.7k` diff 字符）在非流式模式下超过 120s 尚未返回首字节，触发 socket 超时失败（`outcome=api_error`, `attempts=1`）。本 PR 将 `oak-editor#25` 的 SSE 流式解析与超时治理同步至 `quercus-engine`。

---

## 二、核心修复细节

1. **切换至 SSE 流式消费并保留 JSON 兜底**
   - 将 `tooling/ai_pr_review.py` 的 `call_kimi_api` 切换为 Server-Sent Events（`stream: true`、`stream_options: {"include_usage": true}`、`Accept: text/event-stream`），同时保留 `application/json` 兼容回退分支。
2. **空闲超时与总预算分离**
   - 将原 120s 单次阻塞 socket 超时改为逐段读取空闲超时（`KIMI_STREAM_IDLE_TIMEOUT_SECONDS = 120`），并将总耗时预算 `KIMI_TOTAL_BUDGET_SECONDS` 从 `260` 提升至 `420` 秒（仍在 10 分钟 job 上限内），同时保留超时不重试的防重复计费保护。
3. **思维链过滤、完整性校验与耗时审计**
   - 忽略 `delta.reasoning_content`，杜绝推理过程泄露到 PR 评论；施加单行与正文体量上限，仅当 `finish_reason == "stop"` 时发布评论（截断流直接拒绝），并在 `[audit]` 日志与 Job Summary 中记录请求耗时 `duration`。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `tooling/ai_pr_review.py` | `+122 / -25` |

---

## 四、测试与验证证据

- `python -m py_compile tooling/ai_pr_review.py`：通过
- `python tooling/gen_c_header.py --check` & `python tooling/gen_c_api_docs.py --check`：通过
- 本地单元与真实 TCP 分片 socket 测试验证通过：SSE 解析、`reasoning_content` 剥离、末尾 chunk 与 choice 级 usage 提取、截断流拒绝、分片行重组、空闲/总预算超时处理与 503 重试行为。
