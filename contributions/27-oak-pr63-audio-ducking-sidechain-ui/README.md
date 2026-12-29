# Oak Editor PR #63: Explicit Ducking Sidechain Track Routing UI

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)
- **关联引擎 PR / Issue**：[quercus-engine #72](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/72) / [quercus-engine #50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50)
- **提交 PR**：[oak-editor PR #63](https://github.com/OakVideoEditorCommunity/oak-editor/pull/63)（✅ 已合并于 `2026-12-24` UTC / 北京时间 `2026-12-24 20:59`，merge commit `77ce18c1e`）
- **改动规模**：`18 files changed, +1,490 / -28`
- **提交 Commits**：
  - `8d29e32d2` `feat(audio): add explicit sidechain track routing UI for ducking`
  - `e6db8d57e` `style(tests): simplify sine sample expression for stable rustfmt`
- **补丁文件**：[audio-ducking-sidechain-ui.patch](audio-ducking-sidechain-ui.patch)

---

## 一、背景与动机

在 `quercus-engine#72` 落地显式侧链音轨路由 Ducking 的引擎能力与 C ABI 后，本 PR 将该能力接入 Oak Editor 的音频属性（Audio Properties）弹窗，让用户能够直接为片段 Ducking 效果指定触发侧链的源音轨，并保持单步原子撤销与全 8 语言本地化。

## 二、核心改动

1. **SDK 引擎抽象与原子提交（`oakui/{engine,real,mock}.rs`）**：新增 `SidechainTrackOption`、`clip_sidechain_track_options` 与 `set_clip_audio_effect_sidechain_track`，扩展 `ClipAudioCommit` 在现有 `run_audio_transaction` / `AudioUndoGuard` 内原子提交侧链变更，严格过滤当前序列中排除自身音轨的 `TrackKind::Audio` 轨道。
2. **音频属性弹窗交互（`dialogs/audio.rs`、`app/{dialogs,modal,shell}.rs`）**：在片段 Ducking 区域新增侧链源音轨下拉选择器，默认 `Auto (Legacy Mix)`，安全展示失效/已删轨道（`Unavailable Track (#id)`）且未改动时不发多余写操作。
3. **8 语言本地化与全层回归测试**：在 8 套语言包补齐 `audio.props.duck_sidechain*` 词条，并在 `dialogs/tests.rs`、`oakui/mock/tests.rs`、`oakui/real.rs`、`app/tests.rs` 覆盖选择/清空/失效轨道/多选往返与 `RealEngine` 撤销回滚。

## 三、验证证据

- `python tooling/check_sdk_consumers.py`：通过（`3 crates use only quercus-engine-rs`）
- `rustfmt --edition 2024 --check`：通过
- `cargo test -p oak-app --lib -- --test-threads=1` 定向音频与弹窗套件：`16 passed` + `60 passed`（0 failed）
