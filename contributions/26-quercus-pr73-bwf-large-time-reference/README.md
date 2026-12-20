# Quercus PR #73 / Issue #2: BWF Large `time_reference` Boundary Tests

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue**：[quercus-engine #2](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/2)
- **提交 PR**：[quercus-engine PR #73](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/73)（✅ 已合并于 `2026-12-19` UTC / 北京时间 `2026-12-19 18:50`，merge commit `f497be6a`）
- **改动规模**：`1 file changed, +208 / -0`
- **提交 Commit**：
  - `5f45b1bb2` `test(codec): add BWF large time_reference boundary tests (#2)`
- **补丁文件**：[bwf-large-time-reference.patch](bwf-large-time-reference.patch)

---

## 一、背景与动机

Broadcast Wave Format（BWF）音频文件的 `time_reference` 字段为无符号 64 位采样计数，在面对超大采样值（如超过 `u32::MAX`、`i64::MAX` 甚至逼近 `u64::MAX`）或非法采样率输入时，时间码分数化简与有理数近似必须杜绝整型溢出、负值回绕与非有限结果。经核验生产解析器 `SourceTime::from_bwf_time_reference` 本身实现健壮、未发现解析 Bug，本 PR 遵循最小改动原则零侵入生产代码，在 `crates/quercus-codec/src/timecodemetadata.rs` 补齐覆盖 `#2` 全部边界条件的表驱动回归测试。

---

## 二、核心覆盖场景

1. **零值与空白裁剪**：覆盖 `44.1 / 48 / 96 kHz` 下的零采样计数及前后空白字符处理。
2. **精确有理数约分**：覆盖 `44.1 / 48 / 96 kHz` 下互质 `i32::MAX` 以及大于 `u32::MAX` 但可精确约分至 `i32::MAX / 1` 的大采样计数。
3. **连分数有限正近似**：覆盖约分后分子超过 `i32::MAX`、但精确秒数仍在 `i32::MAX` 以内的区间，断言结果为有限正值且误差在容差范围内。
4. **超大值确定性饱和（防溢出/负回绕）**：覆盖超过 `i32::MAX` 秒、`i64::MAX`、`i64::MAX + 1`、`u64::MAX - 1` 与 `u64::MAX`，断言无溢出、无负值回绕且确定性饱和至 `i32::MAX / 1`。
5. **畸形输入回归表**：覆盖空串/纯空白、非数字、负数、`u64::MAX + 1` 以及非正采样率（含 `i32::MIN`）。

---

## 三、改动文件清单（1 file）

| 文件 | 变更统计 | 说明 |
| :--- | :---: | :--- |
| `crates/quercus-codec/src/timecodemetadata.rs` | `+208 / -0` | 新增 `SourceTime::from_bwf_time_reference` 5 类表驱动边界与畸形输入回归单测 |

---

## 四、测试与验证证据

- `git diff --check origin/main...HEAD`：通过
- `rustfmt --edition 2021 --check --config skip_children=true -- crates/quercus-codec/src/timecodemetadata.rs`：通过
- `cargo test -p quercus-codec`：`226 passed; 0 failed`
- `cargo test -p quercus-codec --all-targets --no-run`：通过
