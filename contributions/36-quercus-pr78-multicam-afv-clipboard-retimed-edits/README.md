# Quercus PR #78: Multicam AFV Mute State, Cross-FPS Clipboard Precision & Retimed Roll/Slide

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联应用 PR**：[oak-editor PR #90](https://github.com/OakVideoEditorCommunity/oak-editor/pull/90)（配套更新 `PrecisionEdit.cs` 倒放尾裁与涟漪顺序契约）
- **提交 PR**：[quercus-engine PR #78](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/78)（✅ 已合并于 `2026-12-25` UTC / 北京时间 `2026-12-25 13:31`，merge commit `46bd260c9`）
- **改动规模**：`15 files changed, +894 / -302`
- **提交 Commit**：
  - `ce78c2bfc` `Fix multicam AFV mute, cross-FPS clipboard collapse, and retimed roll/slide`
- **补丁文件**：[multicam-afv-clipboard-retimed-edits.patch](multicam-afv-clipboard-retimed-edits.patch)

---

## 一、背景与动机

在 `0.6.0-beta-rc1` 第二轮集成测试中，定位出三项影响多机位剪辑、跨帧率剪贴板粘贴与变速/倒放精密修剪的引擎层回归问题。本 PR 在**零 C ABI 布局变更、零 XML/SQLite 工程格式变更**的前提下，采用 TDD 先行方式一次根治三类缺陷并补齐 14 项回归测试。

---

## 二、核心改动

1. **多机位 AFV 与用户手动静音状态解耦（`quercus-node/src/block.rs`、`editor_commands/{multicam,moving}.rs`、`quercus-timeline/src/{util,undogeneral}.rs`）**
   - 在 `BlockCore` 上新增纯运行期字段 `pub afv_muted: bool`（不序列化进 `.ove` XML），区分“AFV 因切至静音机位自动静音”与“用户通过 `Shift+E` 或单轨禁用显式关闭音频”。
   - 在 `afv_audio_switch` 中以 `follows = audio.enabled || audio.afv_muted` 判定跟随资格，切机位（含 `音频机位 -> 静音机位 -> 音频机位`）时绝不误恢复用户主动禁用的音频，并在 `Undo` 时精确恢复 `(old_enabled, old_afv_muted)` 状态对；显式启停命令会清除 `afv_muted` 并支持可逆撤销。
2. **分数帧剪贴板精确区间与原子粘贴/嵌套前置校验（`editor_commands/{moving,edit_menu}.rs`）**
   - 修复 `copy_clips` 截断整除导致 `1/25s` 在 `24fps` 下被截为 `0` 帧的问题：将 `start_ts` / `length_ts` 改为舍入帧摘要，并在 `ClipboardClip` 上保留私有 `copied_time_base` 与精确 `Rational` 区间。
   - 在 `paste_clips` / `paste_clips_insert` / `duplicate_clips` / `nest_clips` 执行图节点分配或推移尾部片段前，先由 `paste_clip_layout` 原子校验正时长、跨帧率防坍缩（`out <= start`）、目标轨道、侧链与分数帧嵌套悬垂边界，避免失败后残留碎片。
3. **变速/倒放 Roll、Slide、Ripple Trim 与 C ABI 直调修复（`editor_commands/{editing,generators}.rs`、`quercus-timeline/src/undopointer.rs`、`quercus-engine/src/timeline.rs`）**
   - 将 `roll_edit`、`slide_clip`、`ripple_trim_clip`、`BlockTrimCommand` 与 `TrackSlideCommand` 中的原始时间轴差值累加改为 `core.media_in_for_range(start, end)`，并在撤销时直接恢复 `(old_range, old_media_in)` 无损快照，修复 `2x`/`0.5x`/倒放片段 `media_in` 漂移。
   - 在 `slide_clip` / `ripple_trim_clip` 原子拒绝隐式间隙邻块坍缩与负/空/反转区间；在 `BlockTrimCommand::redo` 引入幂等懒初始化并在 `quercus_timeline_block_trim` C ABI 入口显式调用 `cmd.prepare()`，消除直接调用 C ABI 时的无操作失效。

---

## 三、改动文件清单（15 files）

| 分类 | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| 编辑器命令与 C ABI 入口 | `quercus-engine/src/editor_commands/{edit_menu,editing,generators,moving,multicam}.rs`、`timeline.rs`（6 文件） | `+250 / -239` |
| 编辑器回归测试 | `quercus-engine/src/editor_commands/tests/{edit_menu,multicam,timeline_edit_regressions}.rs`（3 文件） | `+469 / -0` |
| 节点模型与单测 | `quercus-node/src/{block.rs,block/tests.rs}`（2 文件） | `+17 / -0` |
| 时间轴撤销命令与单测 | `quercus-timeline/src/{undogeneral,undopointer,util}.rs`、`tests/undocommands_test.rs`（4 文件） | `+158 / -63` |

---

## 四、验证证据

- `cargo test -p quercus-node --no-run` / `-p quercus-timeline --no-run` / `-p quercus-engine --no-run` / `-p quercus-engine-rs --no-run`：全部通过
- `cargo test -p quercus-node block`：`16 passed, 0 failed`
- `cargo test -p quercus-timeline`：`111 passed, 0 failed`
- `cargo test -p quercus-engine --lib -- editor_commands:: timeline`：`124 passed, 0 failed`
- `git diff --check` 与 15 个改动文件 `rustfmt` 增量零差异：通过
