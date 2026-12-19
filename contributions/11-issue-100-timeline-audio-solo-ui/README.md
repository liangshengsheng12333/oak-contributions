# Issue #100 / oak-editor #8: Timeline Audio Track Solo Toggle & Quercus Engine Sync

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)（原仓库 [oak PR #103](https://github.com/OakVideoEditorCommunity/oak/pull/103) 因上游迁移至 `oak-editor` 而关闭并重开）
- **关联 Issue / 联动 PR**：[oak-editor #8](https://github.com/OakVideoEditorCommunity/oak-editor/issues/8) / [Oak #100](https://github.com/OakVideoEditorCommunity/oak/issues/100)（由本人提出）· 引擎前置 [quercus-engine PR #52](../09-quercus-pr52-audio-track-solo/README.md)、[PR #53](../10-quercus-pr53-audio-e2e-regression/README.md)、[PR #59](../19-quercus-pr59-pts-overflow-ofx-message-v1/README.md)、[PR #60](../20-quercus-pr60-audio-effect-nodes/README.md)、[PR #61](../21-quercus-pr61-audio-loudness-normalization/README.md)
- **提交 PR**：[oak-editor PR #3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)（✅ 已合并于 `2026-12-18`，merge commit `2e20661fb`；初提于 `2026-12-06`，`2026-12-12` 迁移至 `oak-editor`）
- **改动规模**：`16 files changed, +903 / -397`
- **提交 Commit**：
  - `e14fcea68` `feat(timeline): wire audio track solo toggle and update quercus-engine (#100)`
  - `0275a64cb` `test(ofx): sync interact fixture and lifecycle assertion with quercus-engine`
  - `4588b6848` `chore(deps): bump quercus-engine submodule to eec9d68`
  - `e4075223d` `fix(i18n): add translations for built-in audio effect nodes`
- **补丁文件**：[timeline-audio-solo-ui.patch](timeline-audio-solo-ui.patch)

---

## 一、背景与动机

此前前端时间轴中 `RealTrack.solo` 被硬编码为 `false`，轨道头 `"S"` 按钮触发的 `TrackHeaderEvent::ToggleSolo` 仅为 `Ok(())` 空操作，且当某条音轨开启 Solo 时，其余被隐式静音的音轨在视觉上没有任何置灰提示。在引擎端 `quercus-engine#52/#53/#59/#60/#61` 合入后，本 PR 完成应用层完整接线、submodule 升级、内置音频效果节点 8 语言本地化与播放预取缓冲一致性修复。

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

1. **升级 `quercus-engine` submodule（`b402df7` → `eec9d68`）**
   - 同步引入音轨 `SetTrackSolo`、`track_solo`、Solo/Mute 混音语义、音频 E2E 回归修复、`#59` PTS 防溢出与 `OfxMessageSuite` v1 修复、`#60` 5 个内置音频效果节点及 `#61` 目标 LUFS 响度归一化；同步修正 `oak_test_plugin.c` 与 `oakui/ofx/tests.rs` 对新版引擎生命周期断言的适配。
2. **时间轴 Solo 交互与防过期播放缓冲（`oakui/real.rs`, `oakui/graphops.rs`）**
   - 将 `RealEngine` 轨道快照中的 `solo` 字段与 `ToggleSolo` 事件完整接到可撤销 SDK 命令 `EditCommand::SetTrackSolo`。
   - 新增 `reset_program_audio`，在编辑、撤销、重做、Seek 时清空待播音频队列并**轮换后台 Worker 完成通道**，彻底杜绝旧混音分片在切换 Solo 后继续回放的竞态问题。
3. **非 Solo 音轨视觉降噪反馈（`timeline_view.rs`, `track_header.rs`）**
   - 当任意音轨处于 Solo 状态时，`mark_solo_silenced` 仅定位未 Solo 的音轨，将其轨道标题切换为 `colors.disabled` 并将对应片段行降为 `opacity(0.45)`，不影响视频轨。
4. **8 语言内置音频效果节点翻译（`assets/i18n/*.yaml`）**
   - 配合引擎升级至 `eec9d68`（含 `#60` 新增 EQ / Compressor / Limiter / Gate / Ducking 节点），为 `de / en-US / es / fr / ja / pt / ru / zh-CN` 8 份语言文件补充 `+29` 行/文件的节点与参数本地化词条，避免 UI 与 i18n 完整性测试缺词。

---

## 三、改动文件清单（16 files）

| 文件路径 | 变更统计 |
| :--- | :---: |
| `crates/oak-app/src/widgets/timeline/timeline_view.rs` | `+351 / -347` |
| `crates/oak-app/src/oakui/real.rs` | `+222 / -16` |
| `assets/i18n/{de,en-US,es,fr,ja,pt,ru,zh-CN}.yaml`（8 文件，每文件 `+29`） | `+232 / -0` |
| `crates/oak-app/src/widgets/timeline/timeline_view/tests.rs` | `+67 / -17` |
| `crates/oak-app/src/widgets/timeline/track_header.rs` | `+14 / -1` |
| `crates/oak-app/src/oakui/graphops.rs` | `+11 / -0` |
| `crates/oak-app/src/oakui/ofx/tests.rs` | `+3 / -3` |
| `crates/oak-app/resources/ofx-test/oak_test_plugin.c` | `+2 / -12` |
| `quercus-engine`（submodule 指针更新至 `eec9d68`） | `+1 / -1` |

---

## 四、测试与验证证据

- `cargo fmt -p oak-app -- --check`：通过
- `python tooling/check_sdk_consumers.py`：`SDK consumers OK: 3 crates use only quercus-engine-rs`
- `cargo check --workspace --locked` & `cargo test --workspace --locked --no-run`：通过
- `cargo test -p oak-app --locked --lib -- track_solo --test-threads=1`：通过（`real_engine_track_solo_toggles_and_undoes`、`real_engine_track_solo_resets_audio_prefetch_and_drops_stale_chunks`）
- `cargo test -p oak-app --locked --lib -- timeline_view::tests --test-threads=1`：通过（含 `mark_solo_silenced_targets_only_unsoloed_audio_tracks` 与 `audio_solo_toggle_click_emits_request`）
- `cargo test -p oak-app --locked --lib -- oakui::mock::tests --test-threads=1`：`29 passed; 0 failed`
- `cargo test -p oak-app --locked --lib -- oakui::ofx::tests --test-threads=1`：`17 passed; 0 failed`
- 迁移至 `oak-editor#3` 并更新至 `eec9d68` + 8 语言音频节点翻译后，已于 `2026-12-18` 正式合入 `oak-editor` 主干（merge commit `2e20661fb`）。
