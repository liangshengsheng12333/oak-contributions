# Oak Editor PR #64: Target LUFS & True-Peak Loudness Normalization UI

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)
- **关联引擎 PR / Issue**：[quercus-engine #61](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/61) / [quercus-engine #48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48)
- **提交 PR**：[oak-editor PR #64](https://github.com/OakVideoEditorCommunity/oak-editor/pull/64)（✅ 已合并于 `2026-12-27` UTC / 北京时间 `2026-12-28 07:14`，merge commit `4ad5d2ba6`）
- **改动规模**：`23 files changed, +1,702 / -8`
- **提交 Commit**：
  - `be1c0f1b2` `feat(audio): add loudness normalization dialog for master bus and clips`
- **补丁文件**：[audio-loudness-normalization-ui.patch](audio-loudness-normalization-ui.patch)

---

## 一、背景与动机

对接 `quercus-engine#61` 提供的目标 LUFS 与可选真峰值上限响度归一化能力，在 Oak Editor 中提供独立的 `Sequence → Audio → Normalize Loudness...` 对话框，覆盖序列主总线与选中片段两种作用域。

## 二、核心改动

1. **菜单入口与弹窗接线（`actions.rs`、`app/{menu_bar,actions,dialogs,modal,shell}.rs`）**：新增 `AudioNormalizeLoudness`（`menu_id: 632`）与 `ModalState::LoudnessNormalize`，有活动序列即可直接打开（不强求先选中片段）。
2. **专用响度归一化对话框（`dialogs/loudness.rs`、`panels/status_bar.rs`）**：支持 `Sequence (Master Bus)` / `Selected Clip` 作用域，内置 Streaming/YouTube（`-14.0 LUFS / -1.0 dBFS`）、Podcast/Web（`-16.0 / -1.0`）、EBU R128（`-23.0 / -1.0`）、ATSC A/85（`-24.0 / -2.0`）与 `Custom` 预设联动，支持按需 `Measure` 实测读数、失败内联报错与成功状态栏增益提示。
3. **SDK 接入、8 语言本地化与回归测试**：新增 `AppEngine::normalize_sequence_loudness` / `normalize_clip_loudness`，避免双重包裹 undo 组并仅在 `result.applied == true` 时刷新缓存；补齐 8 套语言包 20 项词条及 `MockEngine`/`RealEngine` 回归测试。

## 三、验证证据

- `python tooling/check_sdk_consumers.py`：通过（`3 crates use only quercus-engine-rs`）
- `rustfmt --edition 2024 --check`：通过
- `cargo test -q -p oak-app --lib -- --test-threads=1 loudness i18n::tests:: actions::tests:: audio_properties`：`31 passed, 0 failed`
