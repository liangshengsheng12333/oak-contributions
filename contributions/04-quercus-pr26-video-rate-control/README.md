# Quercus PR #26: Video Rate Control (CRF / CQP) in Export Pipeline

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue / 联动 PR**：前置引擎支持 [Oak #72](https://github.com/OakVideoEditorCommunity/oak/issues/72) · 应用层联动 [Oak PR #96](../06-issue-72-export-video-quality-ui/README.md)
- **提交 PR**：[quercus-engine PR #26](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/26)（已于 `2026-11-27` 合入）
- **改动规模**：`12 files changed, +737 / -11`
- **提交 Commit**：`d0d33f51f` `feat(codec): add video rate control (CRF/CQP) to export pipeline`
- **补丁文件**：[video-rate-control.patch](video-rate-control.patch)

---

## 一、背景与动机

在 Oak Video Editor 迁移到 Rust/Quercus 引擎后，导出管线仅保留了固定目标码率（Bitrate）控制，缺少恒定质量（CRF）与恒定量化（CQP）导出选项（见 `Oak #72`）。本 PR 在不破坏已有 C ABI 与旧工程 `.ove` XML 兼容性的前提下，在 `quercus-engine` 端全链路打通了视频质量控制参数与 FFmpeg 软/硬件编码器映射。

---

## 二、核心架构与实现细节

### 1. 向后兼容的 ABI 与序列化扩展
- 新增枚举 `VideoRateControl`（`Bitrate = 0`、`Crf = 1`、`Cqp = 2`）与 `video_quality: i32`（`0` 表示编码器默认质量），**严格尾部追加**到 `EncodingParams` 中，保持所有既有 C ABI 字段偏移与零值默认语义不变：
  - `quercus-codec`（`encodingparams.rs`）：支持 XML `<ratecontrol>` / `<quality>` 往返序列化，旧工程缺省时平稳回退至 `Bitrate` / `0`。
  - `quercus-task`（`export.rs`）：导出任务参数透传。
  - `quercus-engine`（`task.rs`、`include/quercus_engine.h`）与 `quercus-engine-rs`（`codec.rs`、`task.rs`）：C ABI 与 Rust SDK 包装同步更新。
  - `docs/c-api/reference.md` 与 `tooling/gen_c_api_docs.py`：同步更新自动生成的 C API 文档。

### 2. FFmpeg 跨编码器码率控制映射（`crates/quercus-codec/src/ffmpeg.rs`）
抽象纯函数 `video_rate_control_plan(encoder_name, rate_control, quality)`，在 `!apply_bitrate` 时显式调用 `encoder.set_bit_rate(0)`，防止 FFmpeg 默认的 `200 kbps` 码率上限误截断 CRF/CQP 编码输出：

| 编码器类别 | 具体编码器 | CRF 映射 | CQP 映射 |
| :--- | :--- | :--- | :--- |
| 软件编码器 | `libx264` / `libx264rgb` / `libx265` | `crf`（`0..=51`） | `qp`（`0..=51`） |
| 软件编码器 | `libsvtav1` | `crf`（`0..=63`） | `qp`（`0..=63`） |
| 软件编码器 | `libaom-av1` | `crf`（`0..=63`, `bit_rate = 0`） | — |
| NVIDIA 硬件 | `*_nvenc` | `rc=vbr` + `cq`（`1..=max_q`，避开 `cq=0` 自动模式） | `rc=constqp` + `qp`（`av1_nvenc` 将 `0..=63` 映射至 `0..=255` qindex） |
| Intel 硬件 | `*_qsv` | `global_quality` | `qscale` |
| AMD 硬件 | `*_amf` | `rc=cqp` + `qp_i`/`qp_p`（含 `av1_amf` `0..=255` 映射） | 同左 |
| Apple 硬件 | `*_videotoolbox` | 反向 `q:v` 映射至 `qscale` | — |
| 不支持编码器 | ProRes / DNxHD / CineForm / MPEG-2 等 | 安全回退默认码率模式，不传递非法私有选项 | 同左 |

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `crates/quercus-codec/src/encodingparams.rs` | `+54 / -0` |
| `crates/quercus-codec/src/encodingparams/tests.rs` | `+38 / -1` |
| `crates/quercus-codec/src/ffmpeg.rs` | `+176 / -3` |
| `crates/quercus-codec/src/ffmpeg/tests.rs` | `+382 / -0` |
| `crates/quercus-engine-rs/src/codec.rs` | `+4 / -0` |
| `crates/quercus-engine-rs/src/task.rs` | `+37 / -0` |
| `crates/quercus-engine/include/quercus_engine.h` | `+10 / -1` |
| `crates/quercus-engine/src/task.rs` | `+4 / -0` |
| `crates/quercus-task/src/export.rs` | `+6 / -0` |
| `crates/quercus-task/tests/export_test.rs` | `+2 / -0` |
| `docs/c-api/reference.md` | `+23 / -5` |
| `tooling/gen_c_api_docs.py` | `+1 / -1` |

---

## 四、测试与验证证据

- `python tooling/gen_c_api_docs.py --check` & `python tooling/gen_c_header.py --check`：通过
- `cargo test -p quercus-codec encodingparams`：`18/18` 通过（C ABI 偏移量、XML 往返、旧 XML 默认值）
- `cargo test -p quercus-codec video_rate_control`：`2/2` 通过（软/硬/回退映射矩阵）
- `cargo test -p quercus-codec h264_crf_and_cqp_quality_controls_file_size`：`1/1` 通过（实测 H.264 AMF/libx264、HEVC libx265、AV1 libaom-av1 真实编码文件体积随质量值单调变化，以及 ProRes 安全回退）
- `cargo test -p quercus-engine --lib task::tests`：`6/6` 通过
- 注：实机运行在 Windows AMD 平台（`h264_amf` + 软件编码器实测）；NVENC / QSV / VideoToolbox 选项基于 `ffmpeg -h encoder=<name>` 与纯映射单测验证，并通过全平台 GitHub Actions CI。
