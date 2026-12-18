# Quercus PR #61 / Issue #48: Target-LUFS Loudness Normalization with True-Peak Guard

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue**：[quercus-engine #48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48)（由本人提出并闭环）
- **提交 PR**：[quercus-engine PR #61](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/61)（已于 `2026-12-15` 合入）
- **改动规模**：`26 files changed, +1705 / -46`
- **提交 Commit**：
  - `63e0466eb` `feat(audio): add target-LUFS loudness normalization with true-peak guard (#48)`
  - `61cc48140` `style(audio): simplify two multiline expressions for stable rustfmt`
  - `9ce06beb5` `Merge upstream/main into feat/audio-loudness-normalization-48`
  - 合并提交：`eec9d68b`
- **补丁文件**：[audio-loudness-normalization.patch](audio-loudness-normalization.patch)

---

## 一、背景与动机

此前引擎仅提供只读的 `measure_loudness`，且主总线后级渲染在返回测量样本前会直接执行 `[-1.0, 1.0]` 削波钳位，导致超过 `0 dBFS` 的过载混音无法测得真实峰值；同时引擎缺少面向整条序列与单片段的可撤销目标 LUFS 响度归一化 API。

---

## 二、核心架构与实现细节

```text
quercus-render (audio.rs)
  normalization_gain(measured, target_lufs, max_true_peak_dbfs)
    -> Option<LoudnessNormalization { gain_db, linear_gain, peak_clamped }>

unclipped measurement path (AudioTicketParams/Spec.unclipped + HelloCapsMsg.unclipped_audio)
  worker advertises unclipped_audio -> render pre-clamp post-bus f32 audio
  legacy worker lacks cap           -> reject dispatch before slot pop, fall back to inline render

quercus-engine / quercus-engine-rs
  quercus_editor_normalize_loudness       -> undoable master-bus trailing Volume gain update
  quercus_editor_normalize_clip_loudness  -> undoable single-clip gain update (rejects disabled clips & enabled nonlinear clip dynamics)
```

1. **目标 LUFS + 真峰值天花板增益求解（`quercus-render/src/audio.rs`）**
   - 新增 `normalization_gain` 与 `LoudnessNormalization`，在满足目标集成响度（如 `-14` / `-23` LUFS）的同时受 `max_true_peak_dbfs` 保护并标记 `peak_clamped`，对静音/`NaN`/`±Inf` 安全返回无操作。
2. **未削波（Unclipped）测量通路与跨进程 Worker 能力协商（`ticket.rs`, `ipc.rs`, `procpool.rs`, `worker/`）**
   - 以 `#[serde(default)]` 向后兼容扩展 `AudioTicketParams/Spec.unclipped` 与 `HelloCapsMsg.unclipped_audio`：支持该能力的隔离 Worker 直接输出主总线后未削波的 `f32` 采样；遇到旧版 Worker 时在弹出槽位前拒绝派发并自动降级为内联渲染。
3. **序列与单片段可撤销归一化命令、C ABI 与 Rust SDK（`quercus-engine`, `quercus-engine-rs`）**
   - 新增 POD 结构体 `QuercusLoudnessNormalization`（`61 -> 62`）与 2 个 C ABI 入口 `quercus_editor_normalize_loudness` / `quercus_editor_normalize_clip_loudness`（`749 -> 751`），以及对应的 `EditorSession` SDK 方法。
   - 序列归一化通过可撤销命令更新主总线末尾 `Volume` 增益；单片段归一化拒绝禁用片段及启用了非线性动态处理（Compressor/Limiter/Gate/Ducking）的片段以防测量与线性缩放失配；保证无操作调用返回 `applied = false` 且不压入撤销栈，失败路径零污染。
   - 同步重新生成 `quercus_engine.h`、`docs/c-api/reference.md` 并更新两遍导出文档与能力矩阵。

---

## 三、改动文件清单（26 files）

| 分类 | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| C ABI / 编辑命令 / 预览 | `quercus-engine/src/editor/audio.rs` (`+632`), `preview_audio.rs` (`+163/-1`), `editor_commands/{audio_bus,multicam,tests/multicam}.rs` (`+168/-8`), `worker/*.rs` (`+9`) | `+972 / -9` |
| Rust SDK 与 E2E 测试 | `quercus-engine-rs/src/editor/audio.rs` (`+110`), `tests/audio_e2e.rs` (`+252`) | `+362 / -0` |
| 渲染与 Worker IPC | `quercus-render/src/{audio,procpool,procpool/tests,ipc,ticket,eval/audio,eval/tests}.rs`, `examples/render_audio_wav.rs`, `quercus-task/src/render.rs` | `+315 / -15` |
| 头文件与文档 | `include/quercus_engine.h`, `docs/c-api/reference.md`, `docs/zh/*.md`, `tooling/gen_c_api_docs.py` | `+56 / -22` |

---

## 四、测试与验证证据

- `cargo test -p quercus-render -- --test-threads=1`：`420 passed; 0 failed; 3 ignored`（含 `normalization_gain_*` 及 `post_refuses_unclipped_audio_when_worker_lacks_cap`）
- `cargo test -p quercus-engine -- --test-threads=1`：`342 passed; 0 failed; 1 ignored`（含 `normalize_ffi_*` 与 `apply_audio_bus_gain_*`）
- `cargo test -p quercus-engine-rs --test audio_e2e -- --test-threads=1`：`8 passed; 0 failed`（覆盖 `-14`/`-23` LUFS、> 0 dBFS 过载真峰值钳制、单片段非线性守卫、两遍 WAV 导出一致性及 Undo/Redo）
- `QUERCUS_HWACCEL=0 cargo test -p quercus-task`（`138 passed`）与 `quercus-engine-rs`（`148 passed`）、`cargo build --workspace`、`cargo test --workspace --no-run` 全部通过
- `tooling/gen_c_header.py --check`、`tooling/gen_c_api_docs.py --check`、`clang -std=c11 -Wall -Wextra -Werror`、`clang++ -std=c++17 -Wall -Wextra -Werror`、`DOCS_RS=1 cargo doc` 与 `pr-preflight` `rustfmt` 全部通过
