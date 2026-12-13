# Issue #100: Timeline Audio Track Solo Toggle & Quercus Engine Sync

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)（原仓库 [oak PR #103](https://github.com/OakVideoEditorCommunity/oak/pull/103) 因上游迁移至 `oak-editor` 而关闭并重开）
- **关联 Issue / 联动 PR**：[Oak #100](https://github.com/OakVideoEditorCommunity/oak/issues/100)（由本人提出）· 引擎前置 [quercus-engine PR #52](../09-quercus-pr52-audio-track-solo/README.md) & [PR #53](../10-quercus-pr53-audio-e2e-regression/README.md)
- **提交 PR**：[oak-editor PR #3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)（🔄 Open，待合入；初提于 `2026-12-06`，`2026-12-12` 迁移至 `oak-editor`）
- **改动规模**：`8 files changed, +671 / -397`
- **提交 Commit**：
  - `dde8d98df` `feat(timeline): wire audio track solo toggle and update quercus-engine (#100)`
  - `1c74551ef` `test(ofx): sync interact fixture and lifecycle assertion with quercus-engine`
- **补丁文件**：[timeline-audio-solo-ui.patch](timeline-audio-solo-ui.patch)

---

## 一、背景与动机

此前前端时间轴中 `RealTrack.solo` 被硬编码为 `false`，轨道头 `"S"` 按钮触发的 `TrackHeaderEvent::ToggleSolo` 仅为 `Ok(())` 空操作，且当某条音轨开启 Solo 时，其余被隐式静音的音轨在视觉上没有任何置灰提示。在 `quercus-engine#52` 与 `#53` 合入后，本 PR 完成应用层完整接线与播放预取缓冲一致性修复。

---

## 二、核心架构与实现细节

```text
TrackHeader ("S" button)
  └─ TrackHeaderEvent::ToggleSolo
       └─ TimelineView ──> RealEngine::apply_timeline_event
                             ├─ graphops::set_track_solo ──> EditCommand::SetTrackSolo (undoable)
                             └─ apply_edit ──> reset_program_audio (clears queue & rotates channel)

TimelineView::render
  └─ mark_solo_silenced(&mut rows)
       ├─ TrackHeader.solo_silenced(true)  ──> disabled track label color
       └─ clip row                         ──> opacity(0.45)
```

1. **升级 `quercus-engine` submodule（`b402df7` → `10295ee`）**
   - 引入 `SetTrackSolo`、`track_solo`、Solo/Mute 混音语义及音频 E2E 回归修复；并同步修正了 `oak_test_plugin.c` 与 `oakui/ofx/tests.rs` 对新版引擎生命周期断言的适配。
2. **时间轴 Solo 交互与防过期播放缓冲（`oakui/real.rs`, `oakui/graphops.rs`）**
   - 将 `RealEngine` 轨道快照中的 `solo` 字段与 `ToggleSolo` 事件完整接到可撤销 SDK 命令 `EditCommand::SetTrackSolo`。
   - 新增 `reset_program_audio`，在编辑、撤销、重做、Seek 时清空待播音频队列并**轮换后台 Worker 完成通道**，彻底杜绝旧混音分片在切换 Solo 后继续回放的竞态问题。
3. **非 Solo 音轨视觉降噪反馈（`timeline_view.rs`, `track_header.rs`）**
   - 当任意音轨处于 Solo 状态时，`mark_solo_silenced` 仅定位未 Solo 的音轨，将其轨道标题切换为 `colors.disabled` 并将对应片段行降为 `opacity(0.45)`，不影响视频轨。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `crates/oak-app/src/widgets/timeline/timeline_view.rs` | `+351 / -347` |
| `crates/oak-app/src/oakui/real.rs` | `+222 / -16` |
| `crates/oak-app/src/widgets/timeline/timeline_view/tests.rs` | `+67 / -17` |
| `crates/oak-app/src/widgets/timeline/track_header.rs` | `+14 / -1` |
| `crates/oak-app/src/oakui/graphops.rs` | `+11 / -0` |
| `crates/oak-app/src/oakui/ofx/tests.rs` | `+3 / -3` |
| `crates/oak-app/resources/ofx-test/oak_test_plugin.c` | `+2 / -12` |
| `quercus-engine`（submodule 指针更新） | `+1 / -1` |

---

## 四、测试与验证证据

- `cargo fmt -p oak-app -- --check`：通过
- `python tooling/check_sdk_consumers.py`：`SDK consumers OK: 3 crates use only quercus-engine-rs`
- `cargo check --workspace --locked` & `cargo test --workspace --locked --no-run`：通过
- `cargo test -p oak-app --locked track_solo -- --test-threads=1`：通过（`real_engine_track_solo_toggles_and_undoes`、`real_engine_track_solo_resets_audio_prefetch_and_drops_stale_chunks`）
- `cargo test -p oak-app --locked timeline_view::tests -- --test-threads=1`：通过（含 `mark_solo_silenced_targets_only_unsoloed_audio_tracks` 与 `audio_solo_toggle_click_emits_request`）
- `cargo test -p oak-app --locked oakui::mock::tests -- --test-threads=1`：`29 passed; 0 failed`
- 原 `oak#103` 在 GitHub Actions 三平台（Ubuntu / macOS / Windows）CI 均已全绿通过；现迁移至 `oak-editor#3` 等待维护者合入。
