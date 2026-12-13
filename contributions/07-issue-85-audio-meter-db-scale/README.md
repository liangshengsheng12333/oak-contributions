# Issue #85: Audio Meter: dB Scale Labels & Numeric Peak Readout

- **所属仓库**：[OakVideoEditorCommunity/oak](https://github.com/OakVideoEditorCommunity/oak)
- **关联 Issue**：[Oak #85](https://github.com/OakVideoEditorCommunity/oak/issues/85)
- **提交 PR**：[PR #102](https://github.com/OakVideoEditorCommunity/oak/pull/102)（已于 `2026-12-05` 合入）
- **改动规模**：`2 files changed, +727 / -30`
- **提交 Commit**：`900a7270c` `feat(audio): add dB scale labels and numeric peak readout to audio meter (#85)`
- **补丁文件**：[audio-meter-db-scale.patch](audio-meter-db-scale.patch)

---

## 一、背景与动机

原有 `AudioLevelMeter` 仅绘制分段电平条，缺少专业非编软件必备的 dBFS 刻度标识与实时峰值数值读数，剪辑师无法直观判断是否逼近 `0 dBFS` 削波（clipping）或处于 `-6 dB` / `-12 dB` / `-20 dB` 标准混音区。本 PR 在不改动 `AudioMeterDataSource` trait 与引擎播放行为的前提下，补齐了可复用的 dBFS 数学工具与自适应布局的音频电平表 UI。

---

## 二、核心实现细节

### 1. 可复用 dBFS 转换与格式化层（`crates/oak-app/src/widgets/scopes/math.rs`）
- 新增 `SILENCE_SYMBOL`（`-∞`）、`SILENCE_DB_THRESHOLD`（`-96.0`）、`METER_SCALE_DB` 及转换/格式化函数：`linear_to_db`、`db_to_linear`、`format_db`、`format_level_db`、`format_db_compact`、`format_db_scale_label`、`peak_level`。
- 延续示波器模块的非有限数防御规范：静音（`<= 0.0` 或 `<= -96.0 dB`）与 `NaN` / `±Inf` 一律安全映射为 `-∞`，并归一化 `-0.0 dB` 四舍五入为 `0.0 dB`。

### 2. 无重叠优先级刻度与峰值数字读数（`crates/oak-app/src/widgets/audio_meter.rs`）
- 重新导出 dB 工具函数，新增 `AudioLevelMeter::peak_db` 与 `AudioLevelMeter::peak_readout`。
- **优先级防重叠刻度排布（`place_scale_ticks`）**：按 `0` → `-∞` → `-6` → `-20` → `-12` 的重要性顺序与电平表线性分段严格对齐排布，同时兼容 `Horizontal` 与 `Vertical` 方向（包括 `ProgramViewerPanel` 中仅 `26px` 宽的紧凑竖条）。
- **稳定读数与削波告警**：横向模式预留固定读数宽度避免电平条左右抖动；峰值 `>= -1.0 dB` 时切换削波高亮配色；所有分段与峰值线坐标严格钳位在组件边界内。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `crates/oak-app/src/widgets/audio_meter.rs` | `+560 / -30` |
| `crates/oak-app/src/widgets/scopes/math.rs` | `+167 / -0` |

---

## 四、测试与验证证据

- `rustfmt --edition 2024 --config-path rustfmt.toml --check crates/oak-app/src/widgets/scopes/math.rs crates/oak-app/src/widgets/audio_meter.rs`：通过
- `python tooling/check_sdk_consumers.py`：`SDK consumers OK: 3 crates use only quercus-engine-rs`
- `cargo test -p oak-app --lib widgets::scopes::math`：`13 passed`
- `cargo test -p oak-app --lib widgets::audio_meter -- --test-threads=1`：`7 passed`（含 `#[gpui_kit::test]` 覆盖 `200x60` 横向、`26x200` / `64x240` 竖向、空声道、`0 -> 2 -> 6 -> 3 -> 0` 动态声道切换、峰值衰减与 `NaN`/`±Inf`/负电平防御）
- `cargo test -p oak-app --lib panels::program_viewer -- --test-threads=1`：`6 passed`
- `cargo check --workspace --locked` & `cargo test --workspace --no-run --locked`：全部通过
