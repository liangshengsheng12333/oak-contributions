# Quercus PR #59: Prevent FFmpeg PTS Diff Overflow & Return True v1 OfxMessageSuite

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **提交 PR**：[quercus-engine PR #59](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/59)（已于 `2026-12-14` 合入）
- **改动规模**：`3 files changed, +208 / -32`
- **提交 Commit**：
  - `adbd5de0a` `fix(codec,ofx): prevent PTS diff overflow and return v1 OfxMessageSuite`
  - `b4341b3e6` `fix(codec): check extreme audio sample positions`
  - 合并提交：`7f9fd83e`
- **补丁文件**：[pts-overflow-ofx-message-v1.patch](pts-overflow-ofx-message-v1.patch)

---

## 一、背景与动机

在审查与联调 `oak-editor#3` 的 `quercus-engine` submodule 更新时，暴露出两处隐藏在解码器与 OpenFX 宿主套件中的缺陷：
1. `crates/quercus-codec/src/ffmpeg.rs` 中多处时间差比较直接采用有符号减法 `(pts - cursor).abs()`、`(b - a).abs()`、`(got - target_ts).abs()`，当遇到极端 PTS（如 `i64::MIN` 或异号极值）时触发有符号整型溢出；
2. `crates/quercus-ofx-plugin/src/suites/mod.rs` 在响应插件请求 `fetch_suite("OfxMessageSuite", 1)` 时错误返回了 `message::suite_v2()` 指针，而原有测试只断言 `is_some()` 导致版本错配漏检。

---

## 二、核心修复细节

```diff
 # crates/quercus-codec/src/ffmpeg.rs
- (pts - cursor).abs() <= max_drift
+ resolve_audio_frame_start(next_sample, pts_sample, start_sample, sample_rate)
+   max_drift = (sample_rate as i64 / 20).max(256) as u64
+   pts.abs_diff(cursor) <= max_drift

- (b - a).abs()          # frame_interval_ts -> Option<i64>
+ b.abs_diff(a)          # frame_interval_ts -> Option<u64>

- (got - target_ts).abs() > gap
+ got.abs_diff(target_ts) > gap

 # crates/quercus-ofx-plugin/src/suites/mod.rs
- ("OfxMessageSuite", 1) => ptr(message::suite_v2()),
+ ("OfxMessageSuite", 1) => ptr(message::suite_v1()),
```

1. **无溢出 PTS 差值与极端音频采样位置防护（`quercus-codec/src/ffmpeg.rs`）**
   - 抽取可单测的 `resolve_audio_frame_start`，全量改用 `abs_diff`（`u64`）消除 `i64` 减法与 `.abs()` 溢出；将 `frame_interval_ts` 返回类型升级为 `Option<u64>`；在 `b4341b3e6` 进一步补齐极端音频采样位置检查，避免饱和/溢出引发错误重锚定。
2. **修复 `OfxMessageSuite` v1 版本指针分派（`quercus-ofx-plugin/src/suites/mod.rs`）**
   - 对 `("OfxMessageSuite", 1)` 准确返回 `message::suite_v1()`，并新增 `fetch_suite_message_version_pointer_identity` 断言 `ptr::eq` 精确匹配 v1/v2 且 `!ptr::eq(v1, v2)`。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `crates/quercus-codec/src/ffmpeg/tests.rs` | `+121 / -0` |
| `crates/quercus-codec/src/ffmpeg.rs` | `+72 / -31` |
| `crates/quercus-ofx-plugin/src/suites/mod.rs` | `+15 / -1` |

---

## 四、测试与验证证据

- `cargo test -p quercus-codec resolve_audio_frame_start`：`1 passed; 0 failed`（覆盖 `i64::MIN`、`i64::MAX`、异号极值、`±max_drift` 边界与非正采样率钳制）
- `cargo test -p quercus-codec frame_interval_ts_edges`：`1 passed; 0 failed`（覆盖 `i64::MIN + 1` vs `i64::MAX` -> `Some(u64::MAX - 1)`）
- `cargo test -p quercus-ofx-plugin fetch_suite`：`3 passed; 0 failed` + `suites_test` `1 passed; 0 failed`
- `cargo test --workspace --no-run`、`tooling/gen_c_header.py --check`、`tooling/gen_c_api_docs.py --check` 与 `rustfmt --edition 2021 --check` 全部通过
