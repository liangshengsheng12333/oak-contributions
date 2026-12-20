# Oak Editor PR #29 / Issue #7: Implement `render.get_audio_levels` via `task::render_audio`

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)
- **关联 Issue**：[oak-editor #7](https://github.com/OakVideoEditorCommunity/oak-editor/issues/7) / [Oak #101](https://github.com/OakVideoEditorCommunity/oak/issues/101)（由本人提出）
- **提交 PR**：[oak-editor PR #29](https://github.com/OakVideoEditorCommunity/oak-editor/pull/29)（✅ 已合并于 `2026-12-19` UTC / 北京时间 `2026-12-19 19:00`，merge commit `8276eab0`；初提于 `2026-12-16`，`2026-12-18` 完成流式分块防 OOM 加固）
- **改动规模**：`13 files changed, +1622 / -110`
- **提交 Commit**：
  - `46240c6b3` `feat(ai): implement render.get_audio_levels via task::render_audio (#7)`
  - `84fab5344` `fix(ai): stream audio level analysis in bounded chunks and document limits`
- **补丁文件**：[ai-audio-levels.patch](ai-audio-levels.patch)

---

## 一、背景与动机

此前 `ai/oak-ai-tools` 的 `SdkBackend::render_get_audio_levels` 处于缺失状态（标记 `GAP_RENDER_AUDIO_SAMPLES`），AI Agent 无法在真实工程中查询时间轴区间的音量包络、峰值、RMS、静音区间与集成响度。本 PR 接入 `quercus-engine-rs` 的 `task::render_audio` 与 `audio::analyze_samples` 补齐该工具，并在二次审校提交 `84fab5344` 中将一次性整段分析升级为**有界分块流式累加**，防止超长工程区间引发内存飙升或 OOM。

---

## 二、核心架构与实现细节

1. **引擎 SDK 版本对齐与独立 Headless 构建（`ai/oak-ai-{tools,mcp}/Cargo.{toml,lock}`）**
   - 将可选依赖 `quercus-engine-rs` 从 `=0.7.1` 升级至已发布的 `=0.7.2`，移除已废弃的 `ocio-rs 0.2.1` `[patch.crates-io]` 覆写，与根 `Cargo.toml` 对齐的同时保持 AI crate 可脱离 submodule 独立构建。
2. **有界分块流式电平分析引擎（`ai/oak-ai-tools/src/render.rs`, `+857` 行）**
   - 实现与 feature 无关的交错音频电平分析工具链：`AUDIO_LEVEL_CHUNK_SECONDS = 10`（10 秒分块流式拉取）、`MAX_AUDIO_LEVEL_RANGE_SECONDS = 24 * 3_600`（24 小时区间上限与防大分数溢出校验 `range_exceeds_seconds`）、`iter_audio_chunks` 精确 telescoping 帧数切分、流式累加器（`push_interleaved` / `finish`）及 `NaN`/`±Inf` 样本净化。
   - 支持默认 `resolution = 100`、上限 `16_384`、OPP/1 §8.6 规范的 channel-major `f32le` base64 `peaks` 编码，并安全处理短区间（`frame_count < resolution`）、欠载与超载边界。
3. **真实后端接线与 Gap 移除（`sdk/backend.rs`, `sdk/gaps.rs`, `tools/render_tools.rs`, `ai/schema/`）**
   - 将 `SdkBackend::render_get_audio_levels` 接入 `task::render_audio`（48 kHz 立体声）与 `audio::analyze_samples`，返回完整兼容 mock 与 OPP/1 §8.6 的超集字段（`levels`、`rms`、`peaks`、`peak_linear`/`peak_db`、`rms_linear`/`rms_db`、`integrated_lufs`、`silence`、`channel_stats`），移除 `GAP_RENDER_AUDIO_SAMPLES`，同步更新 schema 文档与 `ai-feature-status.md`。
4. **合成媒体真实引擎 E2E 测试（`ai/oak-ai-tools/tests/sdk_e2e.rs`, `+470` 行）**
   - 在测试内动态合成 2 秒“静音 + 非对称 440 Hz 立体声”媒体夹具，完整覆盖空序列、真实多轨混音、静音子区间、帧索引区间、`resolution == 1`、短区间、超 24 小时拒绝与错误路径。

---

## 三、改动文件清单（13 files）

| 分类 | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| 音频电平核心与流式累加 | `ai/oak-ai-tools/src/render.rs`（新增） | `+857 / -0` |
| 真实引擎 E2E 测试 | `ai/oak-ai-tools/tests/sdk_e2e.rs` | `+470 / -1` |
| SDK 后端与工具路由 | `ai/oak-ai-tools/src/sdk/backend.rs` (`+163/-11`), `sdk/gaps.rs` (`+0/-11`), `tools/render_tools.rs` (`+27/-2`) | `+190 / -24` |
| 依赖对齐 | `ai/oak-ai-{tools,mcp}/Cargo.{toml,lock}`（4 文件） | `+86 / -77` |
| Schema 与文档 | `ai/oak-ai-tools/README.md`, `ai/schema/method-map.md`, `ai/schema/tools/render.get_audio_levels.json`, `docs/zh/plans/ai-feature-status.md` | `+19 / -8` |

---

## 四、测试与验证证据

- `cargo fmt --check`（根 workspace、`ai/oak-ai-tools`、`ai/oak-ai-mcp`）：通过
- `python tooling/check_sdk_consumers.py`：`3 crates use only quercus-engine-rs`
- `cargo test --manifest-path ai/oak-ai-tools/Cargo.toml --locked`：通过（含流式分块一致性 `chunked_accumulator_matches_single_shot_across_arbitrary_splits`、超长低分辨率有界缓冲 `chunked_streaming_handles_oversized_range_at_low_resolution_within_bounded_buffer`、欠载/超载安全与大分数边界单测）
- `QUERCUS_RENDER_BACKEND=vulkan cargo test --manifest-path ai/oak-ai-tools/Cargo.toml --features sdk --locked -- --test-threads=1`：通过（含真实引擎 `sdk_e2e` 与 doctest）
- `cargo test --manifest-path ai/oak-ai-mcp/Cargo.toml --locked` & `--features sdk` `cargo check`：通过
- `cargo check --workspace --locked` & `cargo test --workspace --locked --no-run`：通过
