# Issue #99 / oak-editor #9: Master-Bus Full Audio Effect Chain Controls in Audio Properties UI

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)（原仓库 [oak PR #104](https://github.com/OakVideoEditorCommunity/oak/pull/104) 因上游迁移至 `oak-editor` 而关闭并重开）
- **关联 Issue / 联动 PR**：[oak-editor #9](https://github.com/OakVideoEditorCommunity/oak-editor/issues/9) / [Oak #99](https://github.com/OakVideoEditorCommunity/oak/issues/99)（由本人提出）· 前置 [oak-editor PR #3](../11-issue-100-timeline-audio-solo-ui/README.md) 已合并，本分支同步 `upstream/main` 后于同日合入主干
- **提交 PR**：[oak-editor PR #4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)（✅ 已合并于 `2026-12-19` UTC / 北京时间 `2026-12-19 19:00`，merge commit `94d88c27`；初提于 `2026-12-07`，`2026-12-12` 迁移至 `oak-editor`）
- **改动规模**：`16 files changed, +2252 / -994`
- **提交 Commit**：
  - `714b0b093` `feat(audio): expose full master-bus effect chain in Audio Properties (#99)`
  - `fec652fb3` `fix(audio): address PR #4 review feedback on rollback, tests, and cleanup`
  - `f07ccd6e6` `style(audio): bind master-bus click listeners to locals for stable rustfmt`
  - `eaa53b7cb` `fix(audio): preserve untouched and bypassed clip effects in Audio Properties`
  - `1cc14f6f8` `Merge upstream/main into feat/audio-master-bus-ui-99`
  - `ec790343f` `Merge upstream/main into feat/audio-master-bus-ui-99`
- **补丁文件**：[audio-master-bus-ui.patch](audio-master-bus-ui.patch)

---

## 一、背景与动机

此前 `AudioPropertiesContent` 对话框在主总线（Master Bus）部分仅暴露了 Limiter 的 3 个固定字段（`bus_limiter_enabled` / `ceiling` / `release`），无法添加或调节 `Volume`、`Pan`、`EQ`、`Compressor`、`Gate` 等完整母带效果链；同时在片段与主总线编辑链路中存在多个隐藏缺陷：
1. 点击 OK 时无条件重写 Clip 音频控件，会意外启用原本禁用的片段效果，或在存在重复/旁路 clip 效果时破坏用户原有配置；
2. 对话框加载时会把超出默认滑块范围的已有工程参数强行钳位截断；
3. 直接键入数值后未失焦就点击 OK 时，`SpinBox` 新值未能及时提交；
4. 播放过程中如果音频属性提交失败并回滚，在途的播放音频缓冲若不失效，可能残留脏混音状态。

---

## 二、核心架构与实现细节

```text
AudioPropertiesContent (dialogs/audio.rs)
  ├─ Master Bus Effects: Volume / Pan / EQ / Compressor / Limiter / Gate
  │    └─ bus_effect_edits(cx) ──> Vec<AudioBusEdit> (value_on_commit + widened initial bounds)
  └─ Clip Audio: per-control dirty tracking (preserves untouched, duplicate, & bypassed clip effects)
       └─ Modal OK (app/modal.rs)
            └─ AppEngine::commit_audio_properties (oakui/real.rs)
                 └─ AudioUndoGuard ("Audio Properties") ──> atomic commit / rollback + playback audio reset
```

1. **完整有序主总线效果链编辑器（`dialogs/audio.rs`）**
   - 取代原 Limiter-only 控件，支持对 `Volume`、`Pan`、`EQ`、`Compressor`、`Limiter`、`Gate` 进行按序添加、启停切换、移除与参数编辑，同时对工程中已有的未知效果项保持原位透传不破坏；将参数元信息从裸元组重构为具名结构体 `BusParamSpec`，并移除废弃的 `set_audio_bus_limiter` 路径。
   - 初始化控件范围时按存储值动态放宽边界，避免加载阶段破坏用户已保存的超范围参数。
2. **数值提交完整性与精细化片段脏检测（`oakui/component/controls.rs`, `dialogs/audio.rs`, `eaa53b7cb`）**
   - 新增 `SpinBox::value_on_commit`，确保在输入框尚未失焦就点击 OK 确认时也能准确提交当前输入值。
   - 在 `eaa53b7cb` 中将片段音频提交升级为按控件精细化变更追踪：仅修改增益（Gain）或单一效果时，完整保留未改动、重复实例及已旁路（bypassed）的片段效果，不再覆盖或意外开启未触碰的 clip 效果。
3. **原子撤销事务、失败回滚与播放缓冲失效（`app/modal.rs`, `oakui/{engine,real}.rs`, `fec652fb3`）**
   - 汇总片段与主总线改动至统一入口 `AppEngine::commit_audio_properties`，以 `AudioUndoGuard("Audio Properties")` 包装为单一撤销步骤，并在部分失败或存在外部未闭合撤销组时自动回滚；在 `fec652fb3` 中补充失败回滚后的 `reset_program_audio` 播放缓冲失效保护，杜绝播放期部分写入污染。
4. **8 语言完整本地化（`assets/i18n/*.yaml`）**
   - 跨 8 份语言文件补充 Audio Properties 分组标题与主总线效果名称词条。

---

## 三、改动文件清单（16 files）

| 分类 | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| 对话框与模态提交 | `dialogs/audio.rs` (`+947/-871`), `dialogs/tests.rs` (`+302`), `app/modal.rs` (`+3/-71`), `app/dialogs.rs` (`+3/-3`), `app/tests.rs` (`+369`) | `+1624 / -945` |
| 引擎事务与控件 | `oakui/real.rs` (`+464/-32`), `oakui/engine.rs` (`+104/-11`), `oakui/component/controls.rs` (`+20/-6`) | `+588 / -49` |
| 国际化 | `assets/i18n/{de,en-US,es,fr,ja,pt,ru,zh-CN}.yaml`（8 文件，每文件 `+5`） | `+40 / -0` |

---

## 四、测试与验证证据

- `cargo fmt -p oak-app -- --check` & `git diff --check`：通过
- `python tooling/check_sdk_consumers.py`：`SDK consumers OK: 3 crates use only quercus-engine-rs`
- `cargo check --workspace --locked` & `cargo test --workspace --locked --no-run`：通过
- 核心回归测试覆盖（含 `fec652fb3` 与 `eaa53b7cb` 新增用例）：
  - 主总线链路与撤销：`master_bus_edits_round_trip_as_one_undo_step`、`master_bus_controls_stage_chain_edits`、`master_bus_audio_properties_ok_commits_and_cancel_discards`
  - 失败回滚与组合提交：failed audio commit playback invalidation 及 combined clip + master-bus commit undo/redo round-trips
  - 片段保留与精准提交：`audio_properties_gain_only_preserves_duplicate_and_bypassed_clip_effects`、`clip_audio_controls_preserve_untouched_effects_and_stage_only_edits`
  - 基础组件与国际化：`i18n::tests::*`、`spinbox_*`、`real_engine_edits_undo_and_auxiliary_state`
