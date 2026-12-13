<p align="center">
  <img src="./assets/readme/hero-zh.svg" width="100%" alt="Oak Video Editor 与 Quercus Engine 开源贡献与工程补丁归档：10 项已合入 PR、2 项在审 PR、10 项音频路线图提案与 5 项核心 Code Review">
</p>

<p align="center">
  <strong>中文</strong> · <a href="README_EN.md">English</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/OakVideoEditorCommunity/oak-editor">Oak Editor (App)</a> ·
  <a href="https://github.com/OakVideoEditorCommunity/quercus-engine">Quercus Engine (Rust)</a> ·
  <a href="https://www.openkylin.top/sig/sig_detail.html?sig_id=163">openKylin SIG 163</a>
</p>

<p align="center">
  <a href="#跨仓贡献地图">贡献地图</a> ·
  <a href="#核心工程突破">工程突破</a> ·
  <a href="#代码贡献追踪表">12 项 PR 归档</a> ·
  <a href="#音频架构与路线图-issues">10 项音频提案</a> ·
  <a href="#社区-code-review-记录">Code Reviews</a> ·
  <a href="#使用归档补丁">使用补丁</a>
</p>

本仓库归档个人作为 **`OakVideoEditorCommunity` 组织成员（Member）** 参与国产开源非线性视频剪辑器 **[Oak Video Editor](https://github.com/OakVideoEditorCommunity/oak-editor)** 及底层引擎 **[Quercus Engine](https://github.com/OakVideoEditorCommunity/quercus-engine)** 的全部跨仓代码 PR、独立可应用 `.patch` 补丁、技术复盘与社区治理记录。

> 上游应用主仓已于 `2026-12` 由 [`OakVideoEditorCommunity/oak`](https://github.com/OakVideoEditorCommunity/oak) 迁移至 [`OakVideoEditorCommunity/oak-editor`](https://github.com/OakVideoEditorCommunity/oak-editor)；历史已合入 PR 保留原仓库链接，原 `#103` / `#104` 已同步迁移为 `oak-editor` 的 `#3` / `#4`。

---

## 跨仓贡献地图

<p align="center">
  <img src="./assets/readme/architecture-map.svg" width="100%" alt="跨仓工程贡献架构图：展示 12 项 PR 如何在 Oak Editor GPUI 应用层与 Quercus Engine Rust/C ABI/FFmpeg/OpenFX 引擎层之间形成示波器、导出质量控制、OFX 关键帧与专业音频四大闭环">
</p>

---

## 核心工程突破

- **视频示波器：算法正确性与零拷贝闭环（`#89` / `#93` / `#95`）** — 用 `is_finite()` 拦截 IEEE 754 下 `.clamp()` 穿透 `NaN` 与 `+Inf` 峰值卡死；将波形图从一维行切片重构为 `u128` 防溢出二维 X 列包络；以 `&[f32]` + `Arc` 共享消除 4K 绘制全帧深拷贝。
- **视频导出质量控制：引擎至 UI 全栈恢复（`quercus#26` ⇄ `oak#96`）** — 尾部兼容扩展 `EncodingParams` C ABI / XML，打通 x264 / x265 / SVT-AV1 / aom / NVENC / QSV / AMF / VideoToolbox 八类编码器 CRF/CQP 映射，并在导出弹窗实现编码器动态边界约束与 8 语言本地化。
- **OpenFX 普通参数关键帧：跨进程求值与曲线抽屉（`quercus#28` ⇄ `oak#98`）** — 修复 `OfxParameterSuiteV1` C ABI 与 C shim，将普通参数桥接至 `NodeCore::KeyframeTrack` 与跨进程 IPC 渲染快照；在 Effects 面板交付 `+4,129` 行内联 `Hold/Linear/Bezier` 曲线抽屉、播放期编辑保护与 `.ove` 持久化测试。
- **专业音频管线：测出并根治 3 个隐藏底层 Bug（`oak#102` / `quercus#52` / `quercus#53` ⇄ `editor#3` / `editor#4`）** — 构建 6 组确定性音频 E2E 回归测试并借此修复导出格式覆盖失效、`AV_CHANNEL_ORDER_UNSPEC` 单声道误判与分块重采样跳变；贯通 dBFS 电平表、音轨 Solo/Mute 全栈语义及完整主总线效果链事务编辑器。

---

## 代码贡献追踪表

共 **12 项有效 PR**（**10 项已合入** + **2 项在审**），累计 **`+11,776 / -1,565`** 行代码变更（已合入 `+10,050 / -926` 行）。点击序号进入完整技术复盘与独立补丁。

| 序号 | 仓库 | Issue | PR | 核心改动 | 规模 | 状态 |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: |
| **[01](contributions/01-issue-83-scopes-nan-inf/README.md)** | `oak` | [#83](https://github.com/OakVideoEditorCommunity/oak/issues/83) | [#89](https://github.com/OakVideoEditorCommunity/oak/pull/89) | 示波器五大数学函数 `NaN` / `±Inf` 防御与边界单测（附课堂笔记与 PDF） | `+67 / -4` | ✅ `2026-11-17` |
| **[02](contributions/02-issue-82-waveform-x-column/README.md)** | `oak` | [#82](https://github.com/OakVideoEditorCommunity/oak/issues/82) | [#93](https://github.com/OakVideoEditorCommunity/oak/pull/93) | 波形图按图像 X 列聚合包络重构与 10 组表驱动单测（附课堂笔记与 PDF） | `+270 / -53` | ✅ `2026-11-20` |
| **[03](contributions/03-issue-81-scopes-no-clone/README.md)** | `oak` | [#81](https://github.com/OakVideoEditorCommunity/oak/issues/81) | [#95](https://github.com/OakVideoEditorCommunity/oak/pull/95) | 示波器 `Arc` 零全帧克隆绘制重构与 `ptr::eq` 回归断言 | `+66 / -23` | ✅ `2026-11-24` |
| **[04](contributions/04-quercus-pr26-video-rate-control/README.md)** | `quercus` | [oak#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [#26](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/26) | 导出管线 CRF/CQP 码率控制 C ABI/XML 扩展与 8 类软硬编码器映射 | `+737 / -11` | ✅ `2026-11-27` |
| **[05](contributions/05-quercus-pr28-ofx-param-keyframes/README.md)** | `quercus` | [#6](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/6) | [#28](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/28) | OFX 普通参数关键帧桥接、C ABI 修复、聚合撤销与跨进程 IPC 渲染求值 | `+1994 / -296` | ✅ `2026-11-28` |
| **[06](contributions/06-issue-72-export-video-quality-ui/README.md)** | `oak` | [#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [#96](https://github.com/OakVideoEditorCommunity/oak/pull/96) | 导出对话框 CRF/CQP 交互恢复、动态上下界约束与 8 语言本地化 | `+475 / -29` | ✅ `2026-11-30` |
| **[07](contributions/07-issue-85-audio-meter-db-scale/README.md)** | `oak` | [#85](https://github.com/OakVideoEditorCommunity/oak/issues/85) | [#102](https://github.com/OakVideoEditorCommunity/oak/pull/102) | 音频电平表 dBFS 数学工具、优先级防重叠刻度与削波峰值读数 | `+727 / -30` | ✅ `2026-12-05` |
| **[08](contributions/08-issue-88-ofx-param-keyframes-ui/README.md)** | `oak` | [#88](https://github.com/OakVideoEditorCommunity/oak/issues/88) | [#98](https://github.com/OakVideoEditorCommunity/oak/pull/98) | Effects 面板普通参数关键帧导航、内联曲线抽屉与 `.ove` 持久化验证 | `+4129 / -390` | ✅ `2026-12-05` |
| **[09](contributions/09-quercus-pr52-audio-track-solo/README.md)** | `quercus` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | [#52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52) | 音轨 `solo` 模型、`.ove` 持久化、C ABI 命令与预览/导出统一混音语义 | `+734 / -24` | ✅ `2026-12-05` |
| **[10](contributions/10-quercus-pr53-audio-e2e-regression/README.md)** | `quercus` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | [#53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53) | 6 组确定性音频 E2E 回归测试套件与 3 个导出/重采样底层 Bug 修复 | `+851 / -66` | ✅ `2026-12-05` |
| **[11](contributions/11-issue-100-timeline-audio-solo-ui/README.md)** | `oak-editor` | [oak#100](https://github.com/OakVideoEditorCommunity/oak/issues/100) | [#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3) *(原 [#103](https://github.com/OakVideoEditorCommunity/oak/pull/103))* | 同步 `quercus-engine` 至 `10295ee`，接入时间轴 Solo 按钮与播放通道轮换 | `+671 / -397` | 🔄 Open |
| **[12](contributions/12-issue-99-audio-master-bus-ui/README.md)** | `oak-editor` | [oak#99](https://github.com/OakVideoEditorCommunity/oak/issues/99) | [#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4) *(原 [#104](https://github.com/OakVideoEditorCommunity/oak/pull/104))* | 主总线完整效果链编辑器（Volume/Pan/EQ/Comp/Limiter/Gate）与原子撤销 | `+1055 / -242` | 🔄 Open |

---

## 音频架构与路线图 Issues

围绕 Oak v0.6 专业音频能力建设，在双仓系统拆解并提交了 **10 项分层工程 Issue**（P0 两项均已自行实现闭环）：

| 仓库 | Issue | 提案主题 | 状态 |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | `[Audio][P0]` Support audio track solo and solo/mute mixing semantics | ✅ Closed ([PR #52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52)) |
| `quercus-engine` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | `[Audio][P0][Good First Issue]` Add end-to-end audio mixing, resampling, and export consistency tests | ✅ Closed ([PR #53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53)) |
| `quercus-engine` | [#47](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/47) | `[Audio][P1]` Register EQ, Compressor, Limiter, Gate, and Ducking as node-graph effect types | 🟢 Open |
| `quercus-engine` | [#48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48) | `[Audio][P1]` Add loudness normalization based on measured integrated LUFS | 🟢 Open |
| `quercus-engine` | [#49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49) | `[Audio][P1]` Add track-level audio effect chains | 🟢 Open |
| `quercus-engine` | [#50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50) | `[Audio][P1]` Support explicit sidechain track routing for Ducking | 🟢 Open |
| `quercus-engine` | [#51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51) | `[Audio][P2]` Roadmap tracking: submix buses, surround audio, and audio OpenFX evaluation | 🟢 Open |
| `oak` | [#99](https://github.com/OakVideoEditorCommunity/oak/issues/99) | `[v0.6][Audio]` Expose full master-bus effect chain controls in Audio Properties UI | 🔄 In Review ([editor#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)) |
| `oak` | [#100](https://github.com/OakVideoEditorCommunity/oak/issues/100) | `[v0.6][Audio]` Add track solo toggle in timeline UI | 🔄 In Review ([editor#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)) |
| `oak` | [#101](https://github.com/OakVideoEditorCommunity/oak/issues/101) | `[AI][Audio]` Implement `render.get_audio_levels` in `oak-ai-tools` using `task::render_audio` | 🟢 Open |

---

## 社区 Code Review 记录

| 仓库 | PR | 审查内容与发现 | PR 状态 |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [#30](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/30) | OpenFX ABI-1 / ABI-2 修复审查（发现 C 头文件陈旧、panic 返回码、`userdata` 透传、C shim `default` 及关闭清理问题，作者全部采纳） | ✅ Merged |
| `quercus-engine` | [#31](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/31) | 剩余 OpenFX ABI 契约不匹配修复审查 | ✅ Merged |
| `quercus-engine` | [#54](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/54) | OpenFX 插件 CUDA GPU 渲染支持审查 | 🔄 Open |
| `quercus-engine` | [#55](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/55) | OpenFX 动画套件、动态参数与高级轨道行为审查 | 🔄 Open |
| `oak-editor` | [#2](https://github.com/OakVideoEditorCommunity/oak-editor/pull/2) *(原 [#94](https://github.com/OakVideoEditorCommunity/oak/pull/94))* | AI Agent 确认门禁/事务/技能系统与 FFmpeg 分析工具审查 | 🔄 Open |

---

## 使用归档补丁

`02`–`12` 均采用标准 `git format-patch` 导出，可在对应上游仓库的基线提交上直接审阅或重放：

```bash
# 查看任意补丁变更统计（无需修改工作区）
git apply --stat contributions/10-quercus-pr53-audio-e2e-regression/audio-e2e-regression.patch

# 在目标仓库中以标准提交形式重放补丁
git am contributions/10-quercus-pr53-audio-e2e-regression/audio-e2e-regression.patch
```

<details>
<summary>展开查看完整目录结构</summary>

```text
oak-contributions/
├── README.md                                        # 中文主页与全量贡献索引
├── README_EN.md                                     # English homepage & contribution tracker
├── assets/readme/                                   # 项目原生 SVG 视觉资产
│   ├── hero-zh.svg                                  # 中文 Hero（NLE 监视器 + 实测指标）
│   ├── hero-en.svg                                  # 英文 Hero
│   └── architecture-map.svg                         # 跨仓贡献架构地图
└── contributions/                                   # 12 项代码贡献独立归档
    ├── 01-issue-83-scopes-nan-inf/                  # [oak #89] 示波器数学非有限数防御 (+课堂笔记/PDF/源码)
    ├── 02-issue-82-waveform-x-column/               # [oak #93] 波形图二维 X 列包络重构 (+课堂笔记/PDF/源码)
    ├── 03-issue-81-scopes-no-clone/                 # [oak #95] 示波器零全帧克隆性能优化
    ├── 04-quercus-pr26-video-rate-control/          # [quercus #26] 引擎视频码率控制 (CRF/CQP)
    ├── 05-quercus-pr28-ofx-param-keyframes/         # [quercus #28] 引擎 OFX 普通参数关键帧与 IPC 求值
    ├── 06-issue-72-export-video-quality-ui/         # [oak #96] 导出对话框视频质量控制 UI 与 8 语言本地化
    ├── 07-issue-85-audio-meter-db-scale/            # [oak #102] 音频电平表 dBFS 刻度与峰值读数
    ├── 08-issue-88-ofx-param-keyframes-ui/          # [oak #98] Effects 面板关键帧与内联曲线抽屉
    ├── 09-quercus-pr52-audio-track-solo/            # [quercus #52] 引擎音轨 Solo 与 Solo/Mute 语义
    ├── 10-quercus-pr53-audio-e2e-regression/        # [quercus #53] 音频 E2E 回归套件与 3 项 Bug 修复
    ├── 11-issue-100-timeline-audio-solo-ui/         # [oak-editor #3] 时间轴 Solo 接线与引擎同步
    └── 12-issue-99-audio-master-bus-ui/             # [oak-editor #4] 主总线完整效果链编辑器
```

</details>

---

<sub>维护者：[@liangshengsheng12333](https://github.com/liangshengsheng12333) · License: GPL-3.0</sub>
