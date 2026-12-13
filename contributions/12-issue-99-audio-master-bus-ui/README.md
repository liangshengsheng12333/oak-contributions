# Issue #99: Master-Bus Full Audio Effect Chain Controls in Audio Properties UI

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)（原仓库 [oak PR #104](https://github.com/OakVideoEditorCommunity/oak/pull/104) 因上游迁移至 `oak-editor` 而关闭并重开）
- **关联 Issue / 联动 PR**：[Oak #99](https://github.com/OakVideoEditorCommunity/oak/issues/99)（由本人提出）· 建议在 [oak-editor PR #3](../11-issue-100-timeline-audio-solo-ui/README.md) 后合入并统一 rebase
- **提交 PR**：[oak-editor PR #4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)（🔄 Open，待合入；初提于 `2026-12-07`，`2026-12-12` 迁移至 `oak-editor`）
- **改动规模**：`16 files changed, +1055 / -242`
- **提交 Commit**：`968dc5427` `feat(audio): expose full master-bus effect chain in Audio Properties (#99)`
- **补丁文件**：[audio-master-bus-ui.patch](audio-master-bus-ui.patch)

---

## 一、背景与动机

此前 `AudioPropertiesContent` 对话框在主总线（Master Bus）部分仅暴露了 Limiter 的 3 个固定字段（`bus_limiter_enabled` / `ceiling` / `release`），无法添加或调节 `Volume`、`Pan`、`EQ`、`Compressor`、`Gate` 等完整母带效果链；同时存在三个交互缺陷：
1. 点击 OK 时无条件重写 Clip 音频控件，会意外启用原本禁用的片段效果；
2. 对话框加载时会把超出默认滑块范围的已有工程参数强行钳位截断；
3. 直接键入数值后未失焦就点击 OK 时，`SpinBox` 新值未能及时提交。

---

## 二、核心架构与实现细节

```text
AudioPropertiesContent (dialogs/audio.rs)
  ├─ Master Bus Effects: Volume / Pan / EQ / Compressor / Limiter / Gate
  │    └─ bus_effect_edits(cx) ──> Vec<AudioBusEdit> (value_on_commit + widened initial bounds)
  └─ Clip Audio: clip_changed(cx) ──> Option<ClipAudioCommit> (skipped when untouched)
       └─ Modal OK (app/modal.rs)
            └─ AppEngine::commit_audio_properties (oakui/real.rs)
                 └─ AudioUndoGuard ("Audio Properties") ──> atomic commit / rollback + audio reset
```

1. **完整有序主总线效果链编辑器（`dialogs/audio.rs`）**
   - 取代原 Limiter-only 控件，支持对 `Volume`、`Pan`、`EQ`、`Compressor`、`Limiter`、`Gate` 进行按序添加、启停切换、移除与参数编辑，同时对工程中已有的未知效果项保持原位透传不破坏。
   - 初始化控件范围时按存储值动态放宽边界，避免加载阶段破坏用户已保存的超范围参数。
2. **数值提交完整性与脏检测（`oakui/component/controls.rs`, `dialogs/audio.rs`）**
   - 新增 `SpinBox::value_on_commit`，确保在输入框尚未失焦就点击 OK 确认时也能准确提交当前输入值。
   - 通过 `clip_changed(cx)` 保护片段音频写入，仅在用户实际改动片段控件时才提交对应变更。
3. **原子撤销事务与失败回滚（`app/modal.rs`, `oakui/{engine,real}.rs`）**
   - 汇总片段与主总线改动至统一入口 `AppEngine::commit_audio_properties`，以 `AudioUndoGuard("Audio Properties")` 包装为单一撤销步骤，并在部分失败或存在外部未闭合撤销组时自动回滚；同步轮换播放音频通道（`reset_program_audio`）确保新母带链立即生效。
4. **8 语言完整本地化（`assets/i18n/*.yaml`）**
   - 跨 8 份语言文件补充 Audio Properties 分组标题与主总线效果名称词条。

---

## 三、改动文件清单（16 files）

| 分类 | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| 对话框与模态提交 | `dialogs/audio.rs` (`+403/-129`), `dialogs/tests.rs` (`+81`), `app/modal.rs` (`+45/-69`), `app/dialogs.rs` (`+3/-3`), `app/tests.rs` (`+109`) | `+641 / -201` |
| 引擎事务与控件 | `oakui/real.rs` (`+267/-35`), `oakui/engine.rs` (`+87`), `oakui/component/controls.rs` (`+20/-6`) | `+374 / -41` |
| 国际化 | `assets/i18n/{de,en-US,es,fr,ja,pt,ru,zh-CN}.yaml`（8 文件，每文件 `+5`） | `+40 / -0` |

---

## 四、测试与验证证据

- `cargo fmt -p oak-app -- --check`：通过
- `git diff --check`：通过
- `python tooling/check_sdk_consumers.py`：`SDK consumers OK: 3 crates use only quercus-engine-rs`
- `cargo check --workspace --locked` & `cargo test --workspace --locked --no-run`：通过
- `cargo test -p oak-app --locked --lib -- i18n::tests master_bus spinbox_ real_engine_edits_undo_and_auxiliary_state --test-threads=1`：`14 passed; 0 failed`（含 `master_bus_edits_round_trip_as_one_undo_step`、`master_bus_controls_stage_chain_edits`、`master_bus_audio_properties_ok_commits_and_cancel_discards`、`i18n::tests::*`、`spinbox_*`、`real_engine_edits_undo_and_auxiliary_state`）
