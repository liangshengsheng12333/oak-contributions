# Issue #88: OFX & Built-in Effects Panel: Ordinary Parameter Keyframes & Animation Curve Drawer

- **所属仓库**：[OakVideoEditorCommunity/oak](https://github.com/OakVideoEditorCommunity/oak)
- **关联 Issue / 联动 PR**：[Oak #88](https://github.com/OakVideoEditorCommunity/oak/issues/88) · 引擎前置 [quercus-engine PR #28](../05-quercus-pr28-ofx-param-keyframes/README.md)
- **提交 PR**：[PR #98](https://github.com/OakVideoEditorCommunity/oak/pull/98)（已于 `2026-12-05` 合入）
- **改动规模**：`22 files changed, +4129 / -390`
- **提交 Commit**：
  - `e0b3200f5` `chore(deps): bump quercus-engine submodule for OFX parameter keyframes`
  - `2a6e0f396` `feat(ofx): expose ordinary parameter keyframes in effects panel (#88)`
  - `489f2cd35` `fix(ofx): address PR #98 review feedback on keyframe editing and hold curves`
- **补丁文件**：[ofx-param-keyframes-ui.patch](ofx-param-keyframes-ui.patch)

---

## 一、背景与动机

在 `quercus-engine#28` 打通 OpenFX 普通可动画参数到 `NodeCore::KeyframeTrack` 的底层桥接之后，Oak 前端 Effects / Inspector 面板仍仅能编辑静态参数值或专用 `Parametric` 曲线，无法为普通标量/向量/颜色参数打关键帧、跳转关键帧或在播放拖拽时动态求值。本 PR 是全仓库规模最大的一次前端交互与引擎桥接交付，端到端补齐了普通参数的关键帧控制条、内联动画曲线抽屉、单步撤销事务与 `.ove` 持久化验证。

---

## 二、核心架构与实现细节

### 1. 引擎适配与 SDK 桥接层（`crates/oak-app/src/oakui/{engine,effectchain,real,mock,mod}.rs`）
- 新增 `EffectKeyframe`、`EffectKeyframeInterpolation`（使用标准 `From` trait 互转）与 `EffectParam::keyframes`，完善 `Int`、`Float`、`Vec2`、`Vec3`、`Vec4`、`Color` 参数的可关键帧判定（排除 `NOT_KEYFRAMABLE` 与 `ARRAY`）及前/后关键帧导航辅助。
- 在 `AppEngine` 中新增 `effect_params_at`、`sequence_time_base`、`upsert_effect_keyframe`、`remove_effect_keyframe`、`replace_effect_keyframes`，并将标量/向量/颜色参数写入路由至 `EditCommand::SetNodeValueAtTime`（`set_sdk_input_value_at_time`）。
- 曲线批量替换通过 `UndoGroupGuard` 包装，保证一次曲线拖拽只产生一条原子撤销记录。

### 2. Effects 面板与交互式动画曲线抽屉（`panels/ofx_params.rs`, `widgets/curve_editor/*`, `controls.rs`, `glyphs.rs`, `keyable.rs`）
- **播放同步与活动编辑保护**：同时订阅 `program_clock` 与 `engine`，在播放与时间轴拖拽（scrub）期间实时求值刷新参数显示，但严格避开正在进行中的用户交互（`Slider::is_dragging`、`SpinBox::is_editing`、聚焦文本框、打开的取色器、`CurveEditor::is_dragging`），按需扩展无界 `Slider` 与 `Vec4` `SpinBox` 范围。
- **参数级关键帧控制条**：为每个可动画参数（含 `WheelGroup` 的各色轮波段）提供 `[<] [◆] [>]` 跳转与增删关键帧按钮；对静态或不可关键帧参数不渲染误导性控件。
- **可折叠标量曲线抽屉（`Int` / `Float`）**：支持 `Hold` / `Linear` / `Bezier` 插值切换、`Escape` 取消拖拽还原、`DragStarted` / `DragFinished` 单次提交门控、控制柄 X 坐标钳位、单边非对称定义域支持及 `effect.0` 作用域元素 ID，同时保持既有 `Parametric` 曲线编辑行为完全不变。
- **PR Review 反馈闭环（`489f2cd35`）**：修复了审阅中发现的关键帧编辑边界与 `Hold` 阶梯曲线渲染/交互细节。

### 3. 8 语言本地化（`assets/i18n/*.yaml`）
- 跨 8 份语言文件补充 `ofx.keyframe.{curve_title, interp_hold, interp_linear, interp_bezier}`。

---

## 三、改动文件清单（22 files）

| 分类 | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| Effects 面板与测试 | `panels/ofx_params.rs` (`+1008/-79`), `panels/ofx_params/tests.rs` (`+1468/-0`) | `+2476 / -79` |
| 引擎/SDK 桥接 | `oakui/{effectchain,engine,mock,real,mod}.rs` | `+1225 / -300` |
| 曲线编辑器与控件 | `widgets/curve_editor/{curve,mod,tests}.rs`, `widgets/{glyphs,keyable}.rs`, `controls.rs` | `+395 / -10` |
| 国际化与依赖 | `assets/i18n/*.yaml`（8 文件，`+32`） + `quercus-engine` submodule 指针 | `+33 / -1` |

---

## 四、测试与验证证据

- `python tooling/check_sdk_consumers.py`：`3 crates use only quercus-engine-rs`
- `cargo fmt -p oak-app -p oak-cli -p simple_player -p sdk_editor -- --check`：通过
- `cargo check --workspace --locked` & `cargo test --workspace --locked --no-run`：通过
- `cargo test -p oak-app ofx_params -- --test-threads=1`：`51 passed; 0 failed`（覆盖门控/导航、非对称边界坐标往返、`Int`/`Vec2`/`Vec4`/`Color`/`WheelGroup`、播放中编辑保护、`Escape` 取消、内置 `org.olivevideoeditor.Olive.blur` scrub/Hold/单次撤销、`Undo`/`Redo` 与 `.ove` 保存重开持久化）
- `cargo test -p oak-app curve_editor -- --test-threads=1`：`14 passed; 0 failed`
- `cargo test -p oak-app i18n -- --test-threads=1`：`10 passed; 0 failed`
- `cargo test -p oak-app inspector -- --test-threads=1`：`4 passed; 0 failed`
- `cargo test -p oak-app widgets:: -- --test-threads=1`：`167 passed; 0 failed`
- `cargo test -p oak-app oakui::mock:: -- --test-threads=1`：`29 passed; 0 failed`
- `cargo test -p oak-app oakui::engine:: -- --test-threads=1`：`3 passed; 0 failed`
