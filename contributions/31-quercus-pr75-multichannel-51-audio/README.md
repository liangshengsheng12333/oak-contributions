# Quercus PR #75: Multichannel 5.1 Sequence Audio Params, Preview & BS.1770-4 Loudness

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue**：[quercus-engine #51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51)
- **提交 PR**：[quercus-engine PR #75](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/75)（🟡 在审中，创建于 `2026-12-20`）
- **改动规模**：`19 files changed, +958 / -63`
- **提交 Commit**：
  - `1a979abce` `feat(audio): support multichannel 5.1 sequence audio params, preview, BS.1770-4 loudness, and E2E verification`
- **补丁文件**：[multichannel-51-audio.patch](multichannel-51-audio.patch)

---

## 一、背景与动机

针对 `#51` 路线图追踪的多声道 / 5.1 环绕声缺口，打通序列音频参数配置、非硬编码立体声的预览/导出继承、多声道声像保留、ITU-R BS.1770-4 声道加权响度测量与端到端回归验证。

## 二、核心改动

1. **序列音频参数 C ABI & Rust SDK**：新增 `quercus_sequence_audio_params` / `quercus_sequence_set_audio_params`（C ABI `787 → 789`，严格校验非空指针、`sample_rate > 0`、`channel_layout != 0` 与 bit 63）及 `CHANNEL_LAYOUT_MONO/STEREO/5POINT1/5POINT1_BACK/7POINT1` 常量。
2. **多声道预览与导出参数继承**：`PreviewSession::request_audio` 改为查询序列或源素材真实采样率与声道布局；对齐导出器在零值时的参数继承逻辑。
3. **多声道 Pan 与 BS.1770-4 响度加权**：修复 `PanNode` 与动画声像保留单声道直通及环绕声道（`ch 2..`）；新增 `measure_loudness_with_layout`，按 FFmpeg 声道掩码执行 BS.1770-4 加权（LFE 排除出 LUFS 计算但保留真峰值测量、环绕声道加权 `1.41`）。
4. **5.1 全链路 E2E 测试**：在 `audio_e2e.rs` 新增 `0x60F`（5.1 side）与 `0x3F`（5.1 back）预览/渲染/WAV & 5.1 AAC 导出、`.ove` 往返、上下混、效果链与 LFE 响度归一化测试。

## 三、验证证据

- `python tooling/gen_c_header.py --check` & `gen_c_api_docs.py --check`：通过
- `quercus-node::pan`（11/11）、`quercus-render::audio`（42/42）、`audio_e2e`（15/15）等全部通过
