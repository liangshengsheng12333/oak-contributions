# Oak Editor PR #65: Track-Level Audio Effect Chains UI & Ducking Sidechain Routing

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)
- **关联引擎 PR / Issue**：[quercus-engine #64](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/64) & [#72](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/72) / [quercus-engine #49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49)
- **提交 PR**：[oak-editor PR #65](https://github.com/OakVideoEditorCommunity/oak-editor/pull/65)（✅ 已合并于 `2026-12-27` UTC / 北京时间 `2026-12-28 07:14`，merge commit `2030700eb`）
- **改动规模**：`23 files changed, +2,320 / -18`
- **提交 Commits**：
  - `e5054eb9f` `feat(audio): add track-level audio effect chains UI with Ducking sidechain routing`
  - `1974cca67` `style(audio): satisfy rustfmt in RealEngine track audio helpers`
- **补丁文件**：[audio-track-effect-chains-ui.patch](audio-track-effect-chains-ui.patch)

---

## 一、背景与动机

基于已合入的 `quercus-engine#64`（音轨级效果链）与 `#72`（显式侧链路由），在 Oak Editor 中完整交付音轨级音频效果链编辑器与音轨级 Ducking 侧链路由交互。

## 二、核心改动

1. **SDK 引擎抽象与多轨原子事务（`oakui/{engine,mock,real}.rs`）**：新增 `AudioTrackInfo`、`TrackAudioEdit` 与 `audio_track_options` / `track_audio_effects` / `commit_track_audio_effects` / `selected_audio_track`；前置校验音轨存在性与锁轨状态，多轨暂存修改在单个 `run_audio_transaction` 中原子提交或完整回滚。
2. **音轨音频效果弹窗（`dialogs/track_audio.rs`，`+1,279` 行）**：支持在当前序列所有音轨间切换并保留内存草稿，覆盖全部 7 类内置音频效果（Volume / Pan / 3-Band EQ / Compressor / Limiter / Noise Gate / Ducking）及音轨级 Ducking 侧链源选择（自动排除本轨并显式标记失效引用），只读保留未知 `type_id` 效果并禁用锁定音轨的写控件。
3. **双入口接入、8 语言本地化与回归测试**：在时间轴音轨头右键菜单（仅 `TrackKind::Audio`）与菜单栏 `Sequence → Audio → Track Audio Effects…`（`menu_id: 633`）提供双入口，补齐 8 套语言包 20 项词条及 50 项单元/`RealEngine` 集成测试。

## 三、验证证据

- `python tooling/check_sdk_consumers.py`：通过（`3 crates use only quercus-engine-rs`）
- `rustfmt --edition 2024 --check`：通过
- `cargo test -q -p oak-app --lib -- --test-threads=1 track_audio i18n::tests:: actions::tests:: timeline::tests::`：`50 passed, 0 failed`
