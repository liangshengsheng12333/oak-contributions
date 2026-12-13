# Quercus PR #52 / Issue #45: Audio Track Solo & Solo/Mute Mixing Semantics

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue / 联动 PR**：[quercus-engine #45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45)（由本人提出并闭环）· 应用层联动 [oak-editor PR #3](../11-issue-100-timeline-audio-solo-ui/README.md)
- **提交 PR**：[quercus-engine PR #52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52)（已于 `2026-12-05` 合入）
- **改动规模**：`22 files changed, +734 / -24`
- **提交 Commit**：`c5faa97dd` `feat(audio): support audio track solo and solo/mute mixing semantics (#45)`
- **补丁文件**：[audio-track-solo-engine.patch](audio-track-solo-engine.patch)

---

## 一、背景与动机

在多轨非线性视频剪辑中，音轨 Solo（独奏）是日常混音与对白排查的核心基础能力。此前 Quercus 引擎的轨道模型只有 `muted` 状态而无 `solo` 状态。本 PR 在引擎全栈（节点模型、`.ove` 序列化、撤销命令、C ABI、Rust SDK、预览混音与离线导出）中建立了统一且符合专业 NLE 标准的 Solo / Mute 优先级语义。

---

## 二、核心架构与实现细节

### 1. 轨道数据模型与 `.ove` 持久化（`crates/quercus-node/src/track.rs`）
- 在 `TrackBehavior` 中新增 `solo: bool`（默认 `false`），在 `duplicate()` 中完整复制，并在 `.ove` XML 中序列化/反序列化 `<solo>`（旧工程文件缺省 `<solo>` 时向后兼容为 `false`）。
- 抽离公共判定函数 `any_audio_track_solo` 与 `is_audio_track_audible(muted, solo, any_solo)`，严格定义混音优先级：
  - **`muted` 始终优先于 `solo`**（同时开启 Solo 与 Mute 的音轨保持静音）；
  - **当任意音轨处于 Solo 时，仅未静音的 Solo 音轨参与混音**；
  - 仅作用于音轨，视频轨保持原有 Mute 逻辑不变。

### 2. 可撤销命令、C ABI 与 Rust SDK 贯通（`quercus-engine` + `quercus-engine-rs`）
- 在 `editor_commands/tracks.rs` 中新增 `track_solo` 与可撤销命令 `set_track_solo`（`"Set Track Solo"`），对非音频轨道直接拒绝且不修改状态、不压入撤销栈。
- C ABI 尾部追加 `QuercusEditOp::SetTrackSolo = 75` 并导出 `quercus_track_solo`；同步重新生成 `include/quercus_engine.h` 与 `docs/c-api/reference.md`（共 `749` 个导出函数）。
- Rust SDK 新增 `Project::track_solo`、`TrackSnapshot::solo` 与 `EditCommand::SetTrackSolo`。

### 3. 预览与导出混音完全一致（`preview_audio.rs` & `quercus-task/src/render.rs`）
- 在 `preview_audio::audio_montage` 与 `RenderTask::audio_montage_in` 两处统一复用 `any_audio_track_solo` + `is_audio_track_audible`，确保实时预览、离线音频渲染（`render_audio`）与 WAV/成片导出的听感与波形完全一致。

---

## 三、改动文件清单（22 files）

| 所属 Crate / 目录 | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| `quercus-engine-rs` | `src/edit{,/abi,/execute/map,/tests}.rs`, `src/editor/snapshot.rs`, `src/node.rs`, `src/preview_audio.rs` | `+248 / -0` |
| `quercus-engine` | `src/preview_audio.rs`, `src/node.rs`, `src/editor_commands/*`, `src/editor_dispatch/*`, `include/quercus_engine.h` | `+234 / -8` |
| `quercus-node` | `src/track.rs`, `tests/serializer_test.rs` | `+134 / -2` |
| `quercus-task` | `src/render.rs` | `+103 / -5` |
| `docs` & `tooling` | `docs/c-api/reference.md`, `tooling/gen_c_api_docs.py` | `+14 / -9` |

---

## 四、测试与验证证据

- `rustfmt --edition 2024 --check`（全部修改 `.rs` 文件）：通过
- `python tooling/gen_c_header.py --check` & `python tooling/gen_c_api_docs.py --check`：通过
- `cargo test --workspace --no-run`：通过
- `cargo test -p quercus-node --lib`：`695 passed`；`--test serializer_test`：`12 passed, 1 ignored`
- `cargo test -p quercus-task --lib`：`50 passed`（含多轨 Solo/Mute 优先级覆盖）
- `cargo test -p quercus-engine --lib -- --test-threads=1`：`336 passed`
- `cargo test -p quercus-engine-rs --lib`（排除 7 个 Windows 无头 GL 视频渲染用例）：`133 passed`（含 `SetTrackSolo` 撤销/重做/快照/非音轨拒绝，以及双轨预览 + `render_audio` + WAV 导出一致性验证）
