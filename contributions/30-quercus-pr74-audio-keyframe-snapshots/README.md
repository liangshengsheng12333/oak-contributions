# Quercus PR #74: Immutable Clip Audio Keyframe Snapshots (C ABI & Rust SDK)

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联上游 PR**：[quercus-engine #68](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/68)
- **提交 PR**：[quercus-engine PR #74](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/74)（✅ 已合并于 `2026-12-26` UTC / 北京时间 `2026-12-26 16:14`，merge commit `986935158`）
- **改动规模**：`12 files changed, +464 / -30`
- **提交 Commit**：
  - `f50a677ca` `feat(editor): expose immutable clip audio keyframe snapshots via C ABI and Rust SDK`
- **补丁文件**：[audio-keyframe-snapshots.patch](audio-keyframe-snapshots.patch)

---

## 一、背景与动机

`quercus-engine#68` 已落地片段基础增益（`audio_gain`）及 `Volume`/`Pan` 音频效果关键帧的写入与混音求值，本 PR 补齐只读快照查询面，供 Oak Editor 等上层 UI 读取并展示音频关键帧曲线。

## 二、核心改动

1. **共享目标解析与只读快照 C ABI（`editor_commands/audio_keyframes.rs`、`editor_params/{snapshot,abi}.rs`）**：抽取统一目标校验并导出 `quercus_editor_clip_audio_keyframes_snapshot`，复用既有 `EditorParamHandle` 与 `quercus_editor_params_keyframe_*` 释放机制，保持 63 POD / 16 枚举布局零变更（C ABI 函数 `787 → 788`），严格无副作用。
2. **安全 Rust SDK 封装（`quercus-engine-rs/src/editor/{audio,params,params/raw}.rs`）**：新增 `EditorSession::clip_audio_keyframes`，通过 RAII 管理句柄并对 `KeyframeRaw`（时间分母、有限浮点、Bezier 手柄与插值枚举）执行严格校验。
3. **产物再生与测试**：同步刷新 `quercus_engine.h`、`docs/c-api/reference.md` 与 `tooling/gen_c_api_docs.py`，补齐单元、ABI、畸形记录与 `.ove` 持久化往返测试。

## 三、验证证据

- `python tooling/gen_c_header.py --check` & `gen_c_api_docs.py --check`：通过
- `cargo test`（`audio_keyframes`、`edit::tests::effects`、`editor::params`、`audio_e2e`）：全部通过
