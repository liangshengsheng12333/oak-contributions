# Oak Video Editor (openKylin SIG 163) 开源贡献与补丁归档

[中文说明] | [English](README_EN.md)

[![Oak Editor](https://img.shields.io/badge/App-OakVideoEditorCommunity%2Foak--editor-blue)](https://github.com/OakVideoEditorCommunity/oak-editor)
[![Quercus Engine](https://img.shields.io/badge/Engine-OakVideoEditorCommunity%2Fquercus--engine-teal)](https://github.com/OakVideoEditorCommunity/quercus-engine)
[![Rust](https://img.shields.io/badge/Rust-1.85%2B-orange?logo=rust)](https://www.rust-lang.org/)
[![License](https://img.shields.io/badge/License-GPL--3.0-green.svg)](https://www.gnu.org/licenses/gpl-3.0)

本仓库用于系统归档与展示参与 **[Oak Video Editor](https://github.com/OakVideoEditorCommunity/oak-editor)** 及其底层引擎 **[Quercus Engine](https://github.com/OakVideoEditorCommunity/quercus-engine)**（国产开源非线性视频剪辑系统，openKylin SIG 163）的全部个人开源贡献，涵盖跨仓代码 PR、独立可应用 Git 补丁、技术复盘、音频架构路线图提案与社区 Code Review 记录。

> **仓库迁移说明**：上游应用主仓已于 `2026-12` 从 [`OakVideoEditorCommunity/oak`](https://github.com/OakVideoEditorCommunity/oak) 迁移至 [`OakVideoEditorCommunity/oak-editor`](https://github.com/OakVideoEditorCommunity/oak-editor)。历史已合入 PR 保留原仓库链接，待合入的 `#103` / `#104` 已同步迁移为 `oak-editor` 的 `#3` / `#4`。

---

## 📊 贡献总览 (Overview)

- **社区身份**：`OakVideoEditorCommunity` 组织成员（Member）
- **代码贡献（12 项 PR）**：**10 项已合入（Merged）** + **2 项待审（Open）**，横跨应用层（`oak` / `oak-editor`，8 项）与引擎层（`quercus-engine`，4 项），累计 **`+11,776 / -1,565`** 行代码变更（已合入 `+10,050 / -926` 行）
- **四大技术主线**：
  1. **视频示波器算法与零拷贝优化**（IEEE 754 非有限数防线、波形图二维 X 列包络重构、`Arc` 零全帧克隆）
  2. **视频导出质量控制全栈恢复**（`quercus-engine` FFmpeg 软/硬编码器 CRF/CQP 映射 + `oak` 导出对话框交互与 8 语言本地化）
  3. **OpenFX 普通参数关键帧端到端贯通**（`OfxParameterSuiteV1` C ABI 修复、跨进程 IPC 关键帧快照求值 + Effects 面板曲线抽屉与撤销事务）
  4. **专业音频管线与混音工作流**（dBFS 电平表、音轨 Solo/Mute 全栈语义、E2E 回归测试及 3 个重采样/导出 Bug 修复、主总线完整效果链 UI）
- **社区治理与协作**：提出 **10 项** 音频架构与 v0.6 路线图 Issue（2 项已自行闭环）；深度参与 **5 项** 核心 PR Code Review（涵盖 OpenFX ABI/CUDA/动画套件与 AI Agent 工具）。

---

## 📌 代码贡献追踪表 (Contribution Tracker)

| 序号 | 仓库 | 关联 Issue | Pull Request | 核心模块 | 核心改动与技术亮点 | 改动规模 | 状态 |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **[01](contributions/01-issue-83-scopes-nan-inf/README.md)** | `oak` | [#83](https://github.com/OakVideoEditorCommunity/oak/issues/83) | [PR #89](https://github.com/OakVideoEditorCommunity/oak/pull/89) | `oak-app::scopes::math` | 为示波器五大数学函数建立 `is_finite()` 非有限数防线，解决 IEEE 754 下 `.clamp()` 穿透 `NaN` 与 `+Inf` 峰值卡死问题，补充 4 组边界单测（10/10 通过） | `+67 / -4` | ✅ Merged (`2026-11-17`) |
| **[02](contributions/02-issue-82-waveform-x-column/README.md)** | `oak` | [#82](https://github.com/OakVideoEditorCommunity/oak/issues/82) | [PR #93](https://github.com/OakVideoEditorCommunity/oak/pull/93) | `oak-app::scopes` & `program_viewer` | 修复波形图按一维行片段而非图像 X 列聚合亮度的本质缺陷；引入 `u128` 防溢出区间映射与行主序 Cache 友好扫描，贯通帧尺寸并补充 10 组表驱动单测（15/15 通过） | `+270 / -53` | ✅ Merged (`2026-11-20`) |
| **[03](contributions/03-issue-81-scopes-no-clone/README.md)** | `oak` | [#81](https://github.com/OakVideoEditorCommunity/oak/issues/81) | [PR #95](https://github.com/OakVideoEditorCommunity/oak/pull/95) | `oak-app::scopes` & `program_viewer` | 将示波器数据源 Trait 改为零拷贝借用切片、`ScopeState` 直接共享 `Arc<Vec<_>>`，消除 4K 帧绘制与暂停重绘时的全帧克隆，并以 `Arc::ptr_eq` / `ptr::eq` 锁定回归 | `+66 / -23` | ✅ Merged (`2026-11-24`) |
| **[04](contributions/04-quercus-pr26-video-rate-control/README.md)** | `quercus-engine` | 联动 [oak#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [PR #26](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/26) | `quercus-codec` / `task` / `engine` | 在导出管线尾部兼容扩展 `VideoRateControl`（Bitrate/CRF/CQP）与 `video_quality` C ABI/XML；实现 x264/x265/SVT-AV1/aom/NVENC/QSV/AMF/VideoToolbox 映射与安全回退 | `+737 / -11` | ✅ Merged (`2026-11-27`) |
| **[05](contributions/05-quercus-pr28-ofx-param-keyframes/README.md)** | `quercus-engine` | [#6](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/6) | [PR #28](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/28) | `quercus-ofx-plugin` / `render` / `undo` | 修复 `OfxParameterSuiteV1` C ABI 签名与 C shim；将普通可动画参数桥接至 `NodeCore::KeyframeTrack`、支持编辑块聚合撤销，并打通跨进程 IPC 渲染关键帧快照求值 | `+1994 / -296` | ✅ Merged (`2026-11-28`) |
| **[06](contributions/06-issue-72-export-video-quality-ui/README.md)** | `oak` | [#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [PR #96](https://github.com/OakVideoEditorCommunity/oak/pull/96) | `oak-app::dialogs::export` & `i18n` | 在导出对话框恢复 Bitrate/CRF/CQP 选择与按编码器动态约束范围的 Quality `SpinBox`（H.264/265 `0..=51`、AV1 `0..=63`、不支持编码器自动回退）、补齐 8 语言翻译与无头 GPUI 测试 | `+475 / -29` | ✅ Merged (`2026-11-30`) |
| **[07](contributions/07-issue-85-audio-meter-db-scale/README.md)** | `oak` | [#85](https://github.com/OakVideoEditorCommunity/oak/issues/85) | [PR #102](https://github.com/OakVideoEditorCommunity/oak/pull/102) | `oak-app::widgets::audio_meter` | 新增可复用 dBFS 数学/格式化工具、优先级防重叠刻度排布（兼容 26px 紧凑竖条与横条）及削波告警峰值数字读数，补齐 7 组 GPUI 渲染与异常输入测试 | `+727 / -30` | ✅ Merged (`2026-12-05`) |
| **[08](contributions/08-issue-88-ofx-param-keyframes-ui/README.md)** | `oak` | [#88](https://github.com/OakVideoEditorCommunity/oak/issues/88) | [PR #98](https://github.com/OakVideoEditorCommunity/oak/pull/98) | `oak-app::panels::ofx_params` & `curve_editor` | 在 Effects 面板全量开放普通参数关键帧 `[<][◆][>]` 导航、内联 `Hold/Linear/Bezier` 曲线抽屉、播放期活动编辑保护、单步撤销事务与 `.ove` 持久化验证（51 项核心单测全绿） | `+4129 / -390` | ✅ Merged (`2026-12-05`) |
| **[09](contributions/09-quercus-pr52-audio-track-solo/README.md)** | `quercus-engine` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | [PR #52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52) | `quercus-node` / `task` / `engine` | 实现音轨 `solo` 模型、`.ove` 向后兼容持久化、C ABI `SetTrackSolo` 可撤销命令与标准 NLE Solo/Mute 优先级混音（预览、离线渲染与导出完全一致） | `+734 / -24` | ✅ Merged (`2026-12-05`) |
| **[10](contributions/10-quercus-pr53-audio-e2e-regression/README.md)** | `quercus-engine` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | [PR #53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53) | `quercus-engine-rs` / `codec` / `task` | 构建 6 组确定性音频 E2E 回归套件（增益/声像/淡入淡出/44.1k↔48k/单双声道/WAV&M4A 一致性），并借此发现且修复导出格式覆盖、UNSPEC 单声道误判、重采样分块跳变 3 个真实 Bug | `+851 / -66` | ✅ Merged (`2026-12-05`) |
| **[11](contributions/11-issue-100-timeline-audio-solo-ui/README.md)** | `oak-editor` | [oak#100](https://github.com/OakVideoEditorCommunity/oak/issues/100) | [PR #3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)<br>*(原 [oak#103](https://github.com/OakVideoEditorCommunity/oak/pull/103))* | `oak-app::widgets::timeline` & `oakui::real` | 升级 `quercus-engine` 至 `10295ee`，将时间轴轨道头 `"S"` 按钮接入可撤销 `SetTrackSolo`，增加 `reset_program_audio` 通道轮换防过期混音回放，并为隐式静音音轨添加置灰视觉反馈 | `+671 / -397` | 🔄 Open |
| **[12](contributions/12-issue-99-audio-master-bus-ui/README.md)** | `oak-editor` | [oak#99](https://github.com/OakVideoEditorCommunity/oak/issues/99) | [PR #4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)<br>*(原 [oak#104](https://github.com/OakVideoEditorCommunity/oak/pull/104))* | `oak-app::dialogs::audio` & `app::modal` | 将主总线从单 Limiter 升级为完整有序效果链编辑器（Volume/Pan/EQ/Compressor/Limiter/Gate），新增 `SpinBox::value_on_commit`、片段脏检测与 `AudioUndoGuard` 原子事务回滚 | `+1055 / -242` | 🔄 Open |

---

## 🗺️ 社区架构提案与路线图 Issues (10 项)

围绕 Oak v0.6 专业音频体系建设，在引擎与应用双仓系统拆解并提交了 10 个分层工程 Issue（P0 / P1 / P2）：

| 仓库 | Issue | 主题与目标 | 状态 |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | `[Audio][P0]` Support audio track solo and solo/mute mixing semantics | ✅ Closed（[PR #52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52)） |
| `quercus-engine` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | `[Audio][P0][Good First Issue]` Add end-to-end audio mixing, resampling, and export consistency tests | ✅ Closed（[PR #53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53)） |
| `quercus-engine` | [#47](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/47) | `[Audio][P1]` Register EQ, Compressor, Limiter, Gate, and Ducking as node-graph effect types | 🟢 Open |
| `quercus-engine` | [#48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48) | `[Audio][P1]` Add loudness normalization based on measured integrated LUFS | 🟢 Open |
| `quercus-engine` | [#49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49) | `[Audio][P1]` Add track-level audio effect chains | 🟢 Open |
| `quercus-engine` | [#50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50) | `[Audio][P1]` Support explicit sidechain track routing for Ducking | 🟢 Open |
| `quercus-engine` | [#51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51) | `[Audio][P2]` Roadmap tracking: submix buses, surround audio, and audio OpenFX evaluation | 🟢 Open |
| `oak` | [#99](https://github.com/OakVideoEditorCommunity/oak/issues/99) | `[v0.6][Audio]` Expose full master-bus effect chain controls in Audio Properties UI | 🔄 In Review（[oak-editor#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)） |
| `oak` | [#100](https://github.com/OakVideoEditorCommunity/oak/issues/100) | `[v0.6][Audio]` Add track solo toggle in timeline UI | 🔄 In Review（[oak-editor#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)） |
| `oak` | [#101](https://github.com/OakVideoEditorCommunity/oak/issues/101) | `[AI][Audio]` Implement `render.get_audio_levels` in `oak-ai-tools` using `task::render_audio` | 🟢 Open |

---

## 🔍 社区 Code Review 参与记录 (5 项核心 PR)

作为 `OakVideoEditorCommunity` 成员，持续参与引擎与前端核心 PR 审查：

| 仓库 | Pull Request | 审查主题 | PR 状态 |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [PR #30](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/30) | OpenFX ABI-1 / ABI-2 不匹配修复（指出头文件生成同步、panic 返回码、`userdata` 透传、C shim `default` 及关闭清理等问题，作者全部采纳） | ✅ Merged |
| `quercus-engine` | [PR #31](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/31) | 剩余 OpenFX ABI 契约修复审查 | ✅ Merged |
| `quercus-engine` | [PR #54](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/54) | OpenFX 插件 CUDA GPU 渲染支持审查 | 🔄 Open |
| `quercus-engine` | [PR #55](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/55) | OpenFX 动画套件、动态参数与高级轨道行为审查 | 🔄 Open |
| `oak-editor` | [PR #2](https://github.com/OakVideoEditorCommunity/oak-editor/pull/2) *(原 [oak#94](https://github.com/OakVideoEditorCommunity/oak/pull/94))* | AI Agent 事务/确认门禁/技能系统与 FFmpeg 分析工具审查 | 🔄 Open |

---

## 📁 目录结构

```text
oak-contributions/
├── README.md                                        # 中文主页说明、总览与全量贡献索引
├── README_EN.md                                     # English documentation & contribution tracker
└── contributions/                                   # 12 项代码贡献独立归档（含复盘与标准 Patch）
    ├── 01-issue-83-scopes-nan-inf/                  # [oak #89] 示波器数学非有限数防御 (+课堂笔记/PDF/源码)
    ├── 02-issue-82-waveform-x-column/               # [oak #93] 波形图二维 X 列包络重构 (+课堂笔记/PDF/源码)
    ├── 03-issue-81-scopes-no-clone/                 # [oak #95] 示波器零全帧克隆性能优化
    ├── 04-quercus-pr26-video-rate-control/          # [quercus #26] 引擎视频码率控制 (CRF/CQP) 与 FFmpeg 映射
    ├── 05-quercus-pr28-ofx-param-keyframes/         # [quercus #28] 引擎 OFX 普通参数关键帧与 IPC 时间求值
    ├── 06-issue-72-export-video-quality-ui/         # [oak #96] 导出对话框视频质量控制 UI 与 8 语言本地化
    ├── 07-issue-85-audio-meter-db-scale/            # [oak #102] 音频电平表 dBFS 刻度与峰值数字读数
    ├── 08-issue-88-ofx-param-keyframes-ui/          # [oak #98] Effects 面板普通参数关键帧与内联曲线抽屉
    ├── 09-quercus-pr52-audio-track-solo/            # [quercus #52] 引擎音轨 Solo 与 Solo/Mute 混音语义
    ├── 10-quercus-pr53-audio-e2e-regression/        # [quercus #53] 音频 E2E 回归测试套件与 3 项重采样/导出修复
    ├── 11-issue-100-timeline-audio-solo-ui/         # [oak-editor #3] 时间轴音轨 Solo 按钮接线与引擎同步
    └── 12-issue-99-audio-master-bus-ui/             # [oak-editor #4] Audio Properties 完整主总线效果链编辑器
```

---

## 🔗 相关项目与链接

- **上游应用主仓库（新）**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)（原仓库：[OakVideoEditorCommunity/oak](https://github.com/OakVideoEditorCommunity/oak)）
- **底层非线性剪辑引擎**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **openKylin 官方 SIG 163**：[OakVideoEditor SIG 详情](https://www.openkylin.top/sig/sig_detail.html?sig_id=163)
- **维护者 GitHub**：[@liangshengsheng12333](https://github.com/liangshengsheng12333)
