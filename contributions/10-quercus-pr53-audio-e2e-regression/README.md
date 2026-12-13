# Quercus PR #53 / Issue #46: E2E Audio Regression Suite & Export/Resampling Bug Fixes

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue**：[quercus-engine #46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46)（由本人提出并闭环）
- **提交 PR**：[quercus-engine PR #53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53)（已于 `2026-12-05` 合入）
- **改动规模**：`6 files changed, +851 / -66`
- **提交 Commit**：`d0636a0a9` `test(audio): add E2E audio regression suite and fix export/resampling bugs (#46)`
- **补丁文件**：[audio-e2e-regression.patch](audio-e2e-regression.patch)

---

## 一、背景与动机

在规划 Oak v0.6 音频路线图时，发现引擎虽然具备混音、重采样、声道布局转换与导出链路，但缺乏确定性的端到端（E2E）波形与能量回归测试。本 PR 构建了完整的 Phase-1 音频 E2E 回归测试套件，并在实测过程中顺藤摸瓜暴露并修复了 **3 个隐藏在音频导出与 FFmpeg 重采样解码器中的真实生产级 Bug**。

---

## 二、核心交付与 3 个真实 Bug 根因修复

### 1. 确定性端到端音频回归测试套件（`crates/quercus-engine-rs/tests/audio_e2e.rs`, `+633` 行）
新增 6 组完整覆盖引擎音频链路的 E2E 测试：
- 音量 `-6 dB` 增益精度与声像（Pan L/R）声道能量分布；
- 淡入/淡出包络（Fades）与效果链执行顺序；
- `44.1 kHz ↔ 48 kHz` 采样率转换与 `Mono ↔ Stereo` 声道布局转换的帧数、连续性与 RMS 能量守恒；
- 实时预览、`render_audio` 离线渲染、WAV 与 M4A 导出结果的一致性对拍；
- 未知 `type_id` 音频效果的安全透传旁路与警告记录（`unsupported_warned()`）。

### 2. 修复的 3 个音频管线底层 Bug
1. **导出音频参数覆盖缺失（`quercus-task/src/{export,render}.rs`）**
   - **现象**：将 `48 kHz Stereo` 序列导出为 `44.1 kHz` 或 `Mono (0x4)` 时，编码器按目标格式打开，但 `RenderTask::build_audio_ticket` 仍按原序列参数提交 `(48000, 0x3)` 缓冲。
   - **修复**：在 `ExportTask::run` 中调用 `render.set_audio_params(audio_sample_rate, audio_channel_layout)`，并在 `RenderTask::build_audio_ticket` 中优先采用 `audio_override`。
2. **`AV_CHANNEL_ORDER_UNSPEC` 单声道布局误判（`quercus-codec/src/ffmpeg.rs`）**
   - **现象**：解码部分无显式掩码的单声道 WAV 时，`ChannelLayout::from(ch_layout).bits()` 误开为 2 声道立体声，导致 `48s_to_48m` 测试 RMS 偏差（实测 `0.5359` vs 预期 `0.5000`）。
   - **修复**：抽象与 `probe()` 共享的 `channel_layout_mask(ch_layout)` 辅助函数，按声道数安全回退 `UNSPEC` 布局。
3. **分块重采样连续性断裂与中途误刷缓冲区（`quercus-codec/src/ffmpeg.rs`）**
   - **现象**：`48 kHz → 44.1 kHz` 分块重采样时出现 `0.3534` 的大幅跳变台阶——根因在于每包直接用 `round(audio.pts() * rate)` 忽略了 `swr` 滤波器延迟、在流中途非 EOF 时误调 `flush_resampler_interleaved_f32()`、以及 carry 缓冲已填满目标帧时覆盖剩余样本且未校验格式切换。
   - **修复**：校验 `carry_format == (rate, layout)` 连续性；carry 足够填满 `dest_frames` 时直接早返回保留余量；使用连续游标仅在真实 PTS 跳变时重锚定；仅在 `hit_eof` 时刷新重采样器，并在 `ffmpeg/tests.rs` 补充针对性回归单测。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `crates/quercus-engine-rs/tests/audio_e2e.rs`（新增） | `+633 / -0` |
| `crates/quercus-codec/src/ffmpeg/tests.rs` | `+101 / -0` |
| `crates/quercus-codec/src/ffmpeg.rs` | `+89 / -63` |
| `crates/quercus-task/src/render.rs` | `+15 / -2` |
| `crates/quercus-render/src/eval/tests.rs` | `+7 / -1` |
| `crates/quercus-task/src/export.rs` | `+6 / -0` |

---

## 四、测试与验证证据

- `cargo test -p quercus-engine-rs --test audio_e2e -- --test-threads=1`：`6 passed; 0 failed`
- `QUERCUS_HWACCEL=0 cargo test -p quercus-codec -- --test-threads=1`：`216 passed; 0 failed`（含 `retrieve_audio_resampled_chunks_stay_contiguous_and_keep_carry_remainder`）
- `cargo test -p quercus-task -- --test-threads=1`：`136 passed; 0 failed`
- `QUERCUS_HWACCEL=0 cargo test -p quercus-engine-rs --lib -- --test-threads=1`：`139 passed; 0 failed`
- `cargo test -p quercus-render --lib clip_audio_effects_bypass_disabled_and_unknown -- --test-threads=1`：`1 passed; 0 failed`
- `cargo build --workspace`、`cargo test --workspace --no-run`、`tooling/gen_c_header.py --check`、`tooling/gen_c_api_docs.py --check`、`DOCS_RS=1 cargo doc`：全部通过
