# Issue #82: Waveform: compute luma envelopes by image X column

- **关联 Issue**：[Oak #82](https://github.com/OakVideoEditorCommunity/oak/issues/82)
- **提交 PR**：[PR #93](https://github.com/OakVideoEditorCommunity/oak/pull/93)（已于 `2026-11-20` 合入）
- **目标代码**：
  - `crates/oak-app/src/widgets/scopes/math.rs`
  - `crates/oak-app/src/oakui/scopes.rs`
  - `crates/oak-app/src/widgets/scopes/mod.rs`
  - `crates/oak-app/src/panels/program_viewer.rs`
  - `crates/oak-app/src/panels/program_viewer/tests.rs`
- **提交 Commit**：`939c9bf9c fix(scopes): compute waveform luma envelopes by image X column (#82)`

---

## 一、Bug 背景与根因分析

在原实现中，`waveform_envelope(samples: &[f32], columns: usize)` 缺少图像的二维几何尺寸 `(width, height)` 信息，只能将行主序（Row-Major）存储的一维亮度数组 `luma` 机械地切分成 `columns`（默认 `128`）个连续的一维片段，然后对每段求 `(min, max)`。

这在图形学与视频工程上存在本质错误：
1. **将纵轴（Y 行）误当成了横轴（X 列）**：连续切片实际聚合的是连续的水平扫描行，而不是同一水平位置 `X` 跨所有垂直行 `Y` 的像素柱。
2. **典型失效场景**：
   - **上黑下白图像**：前 `128/2` 个输出列全落在上半黑区 `(0, 0)`，后一半全落在下半白区 `(1, 1)`，波形图从左到右呈现错误的“斜坡/阶梯”；而真实视频波形图每一列都应同时覆盖上下半部，全为 `(0, 1)`。
   - **左黑右白图像**：由于每一行都交替出现黑与白，按行连续分段会把黑白混在一起，导致所有列都变成 `(0, 1)`，无法体现画面左右的亮度差异。

---

## 二、核心修改与工程实现

### 1. 纯数学层：`waveform_envelope` 二维 X 列包络计算（`widgets/scopes/math.rs`）
将函数签名升级为：
```rust
pub fn waveform_envelope(
    samples: &[f32],
    width: usize,
    height: usize,
    columns: usize,
) -> Vec<(f32, f32)>
```

核心设计亮点：
- **精确区间映射与防溢出**：对每个输出列 `column ∈ 0..columns`，使用 `u128` 整数定点数比例计算对应的图像水平像素区间 `[x_start, x_end)`：
  ```rust
  let x_start = ((column as u128 * width as u128) / columns as u128) as usize;
  let x_end = (((column as u128 + 1) * width as u128) / columns as u128)
      .max(x_start as u128 + 1)
      .min(width as u128) as usize;
  ```
  - 兼顾**不能整除的宽度**（如 `width = 5, columns = 2` -> `[0..2]` 与 `[2..5]`）；
  - 当图像宽度小于输出列数（如 `width = 2, columns = 4` 或 `1x1` 极小图）时，通过 `.max(x_start + 1).min(width)` 保证每列至少映射到最近邻的 1 个 X 像素，不会出现空切片。
- **缓存友好的行主序扫描**：外层按 `samples.chunks(width).take(height)` 逐行顺序遍历，内层按提前预计算好的 `ranges` 更新各列累加器 `acc[column]`，符合 CPU Cache 空间局部性。
- **叠加 Issue #83 的非有限数与退化边界防御**：
  - 对空帧（`samples.is_empty()`）、零宽高（`width == 0 || height == 0`）、零列数（`columns == 0`）安全返回 `(0.0, 0.0)` 兜底；
  - 对截断短缓冲区（`row.len() < x_end`）通过 `x_end.min(row.len())` 避免越界 Panic；
  - 继承 `sample.is_finite()` 过滤与 `has_finite` 标记，全非法样本列安全回退到 `(0.0, 0.0)`。

### 2. 数据采集与 UI 贯通层（4 个关联文件）
- **`oakui/scopes.rs`**：在 `ScopeData` 中新增 `pub width: u32` 与 `pub height: u32`，并在 `analyze_f32_rgba` 和 `analyze_bgra8` 中写入帧尺寸。
- **`widgets/scopes/mod.rs`**：在 `LumaDataSource` trait 中新增 `fn luma_dimensions(&self) -> (usize, usize)`，并修改 `Waveform::envelope` 传入 `(width, height)` 调用 `waveform_envelope`（保持 `Histogram` 与 `Vectorscope` 行为不变）。
- **`panels/program_viewer.rs`**：在 `ScopeState` 中保存 `width`、`height`，实现 `luma_dimensions()`，并在刷新帧数据时同步更新尺寸。
- **`panels/program_viewer/tests.rs`**：在 `scopes_tab_renders_from_the_current_frame` 中补充 `width` 与 `height` 传递断言。

---

## 三、单测与验证

在 `math.rs` 中将原单测升级为表驱动测试（Table-Driven Tests）`waveform_envelope_by_x_column_cases`，覆盖 **10 组二维与边界用例**（上黑下白、左黑右白、逐列渐变、不可整除宽度、极小图 `2x2`/`1x1`、空帧、零列数、零宽高、截断短缓冲区），并更新了 `waveform_envelope_handles_nan_and_inf` 与 `oakui/scopes.rs` 的 `left_right_split_keeps_waveform_columns_distinct`。

### 本地轻量级单测命令
```cmd
rustc --edition 2024 --test crates\oak-app\src\widgets\scopes\math.rs -o math_test.exe
math_test.exe
del math_test.exe math_test.pdb
```

输出证据：
```text
running 10 tests
test tests::histogram_bins_correctly ... ok
test tests::histogram_clamps_out_of_range ... ok
test tests::histogram_filters_nan_and_inf ... ok
test tests::vectorscope_projection_centers ... ok
test tests::meter_and_decay_nan_and_inf ... ok
test tests::meter_lit_and_peak_decay ... ok
test tests::vectorscope_filters_nan_and_inf ... ok
test tests::histogram_handles_empty_and_zero_bins ... ok
test tests::waveform_envelope_by_x_column_cases ... ok
test tests::waveform_envelope_handles_nan_and_inf ... ok

test result: ok. 10 passed; 0 failed; finished in 0.00s
```

上游 PR 检查与格式化/脚本检查（详见 [PR #93](https://github.com/OakVideoEditorCommunity/oak/pull/93)）：
- `rustc --edition 2024 --test`（`math.rs` 与 `oakui/scopes.rs`）：15/15 全部通过；
- `rustfmt --edition 2024 --check`：全部通过；
- `python tooling/check_sdk_consumers.py`：通过；
- GitHub Actions `CI`（Ubuntu / macOS / Windows）：全部通过。
