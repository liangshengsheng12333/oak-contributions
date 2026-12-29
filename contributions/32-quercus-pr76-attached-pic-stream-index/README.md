# Quercus PR #76: Skip `AV_DISPOSITION_ATTACHED_PIC` & Propagate Video Stream Index

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联背景**：`oak-editor#22`（含封面缩略图流的媒体容器兼容）
- **提交 PR**：[quercus-engine PR #76](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/76)（✅ 已合并于 `2026-12-26` UTC / 北京时间 `2026-12-26 16:13`，merge commit `1e92c6648`）
- **改动规模**：`3 files changed, +337 / -4`
- **提交 Commit**：
  - `e1473224d` `fix(codec,task): skip AV_DISPOSITION_ATTACHED_PIC streams in probe and propagate video stream index in render`
- **补丁文件**：[attached-pic-stream-index.patch](attached-pic-stream-index.patch)

---

## 一、背景与动机

排查含内嵌封面/缩略图流（`AV_DISPOSITION_ATTACHED_PIC`，如 DJI 相机视频或带封面音频文件）的媒体容器时，定位出两处关联缺陷：探测阶段把封面流误注册为真实视频流，以及渲染导出阶段硬编码视频 `stream_index = 0`。

## 二、核心改动

1. **探测阶段过滤封面流（`crates/quercus-codec/src/ffmpeg.rs`）**：在 `FFmpegDecoder::probe_file` 中跳过带 `AV_DISPOSITION_ATTACHED_PIC` 标志的流，保留真实视频流原始容器索引，不影响独立静态图片（`.png`/`.jpg`）。
2. **渲染任务传播真实视频流索引（`crates/quercus-task/src/render.rs`）**：新增 `RenderTask::video_stream_index` 并在 `video_montage_in` 与 `build_video_ticket` 中替代硬编码 `0`。
3. **无外部资产的确定性 FFmpeg 内存合成测试**：在 `ffmpeg/tests.rs` 与 `render.rs` 使用内置 `PNG`/`MPEG2VIDEO`/`PCM_S16LE` 动态合成三类测试容器验证探测、解码与非零流索引传播。

## 三、验证证据

- `cargo test -p quercus-codec probe -- --test-threads=1`：`4 passed, 0 failed`
- `cargo test -p quercus-task --lib --test render_test --test import_test --test codecbridge_test`：`87 passed, 0 failed`
