<p align="center">
  <img src="./assets/readme/hero-zh.svg" width="100%" alt="Oak Video Editor、Quercus Engine 与 Oak Website 开源贡献与工程补丁归档：39 项有效 PR（37 项已合入、2 项在审）、10 项音频路线图提案与 21 个 PR / 40 次社区 Code Review">
</p>

<p align="center">
  <strong>中文</strong> · <a href="README_EN.md">English</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/OakVideoEditorCommunity/oak-editor">Oak Editor (App)</a> ·
  <a href="https://github.com/OakVideoEditorCommunity/quercus-engine">Quercus Engine (Rust)</a> ·
  <a href="https://github.com/OakVideoEditorCommunity/oak-website">Oak Website (Go)</a> ·
  <a href="https://www.openkylin.top/sig/sig_detail.html?sig_id=163">openKylin SIG 163</a>
</p>

<p align="center">
  <a href="#跨仓贡献地图">贡献地图</a> ·
  <a href="#核心工程突破">工程突破</a> ·
  <a href="#代码贡献追踪表">39 项 PR 归档</a> ·
  <a href="#音频架构与路线图-issues">10 项音频提案</a> ·
  <a href="#社区-code-review-记录">21 项 Code Reviews</a> ·
  <a href="#组织配套仓库">配套仓库</a> ·
  <a href="#使用归档补丁">使用补丁</a>
</p>

本仓库归档个人作为 **`OakVideoEditorCommunity` 组织成员（Member）** 参与国产开源非线性视频剪辑器 **[Oak Video Editor](https://github.com/OakVideoEditorCommunity/oak-editor)**、底层引擎 **[Quercus Engine](https://github.com/OakVideoEditorCommunity/quercus-engine)** 与官方网站/发布服务 **[Oak Website](https://github.com/OakVideoEditorCommunity/oak-website)** 的全部跨仓代码 PR、独立可应用 `.patch` 补丁、技术复盘、配套工具仓与社区治理记录（更新至 `2026-12-30`）。

> 上游应用主仓已于 `2026-12` 由 [`OakVideoEditorCommunity/oak`](https://github.com/OakVideoEditorCommunity/oak) 迁移至 [`OakVideoEditorCommunity/oak-editor`](https://github.com/OakVideoEditorCommunity/oak-editor)；历史已合入 PR 保留原仓库链接，原 `#103` / `#104` 已同步迁移为 `oak-editor` 的 `#3` / `#4`，原音频 Issue `#99` / `#100` / `#101` 对应迁移为 `oak-editor` 的 `#9` / `#8` / `#7`。

---

## 跨仓贡献地图

<p align="center">
  <img src="./assets/readme/architecture-map.svg" width="100%" alt="跨仓工程贡献架构图：展示 39 项有效 PR（37 项已合入、2 项在审）如何在 Oak Editor 应用层、AI 工具层、CI 与发版治理层、Oak Website 服务层与 Quercus Engine Rust/C ABI/FFmpeg/OpenFX 引擎层之间形成六大工程闭环">
</p>

---

## 核心工程突破

- **视频示波器：算法正确性与零拷贝闭环（`oak#89` / `#93` / `#95`）** — 用 `is_finite()` 拦截 IEEE 754 下 `.clamp()` 穿透 `NaN` 与 `+Inf` 峰值卡死；将波形图从一维行切片重构为 `u128` 防溢出二维 X 列包络；以 `&[f32]` + `Arc` 共享消除 4K 绘制全帧深拷贝。
- **视频导出质量控制：引擎至 UI 全栈恢复（`quercus#26` ⇄ `oak#96`）** — 尾部兼容扩展 `EncodingParams` C ABI / XML，打通 x264 / x265 / SVT-AV1 / aom / NVENC / QSV / AMF / VideoToolbox 八类编码器 CRF/CQP 映射，并在导出弹窗实现编码器动态边界约束与 8 语言本地化。
- **OpenFX 关键帧与底层健壮性：跨进程求值、曲线抽屉与 ABI 修复（`quercus#28` / `#59` ⇄ `oak#98`）** — 修复 `OfxParameterSuiteV1` C ABI 与 C shim，将普通参数桥接至 `NodeCore::KeyframeTrack` 与跨进程 IPC 渲染快照；在 Effects 面板交付 `+4,129` 行内联 `Hold/Linear/Bezier` 曲线抽屉与 `.ove` 持久化验证；并在 `#59` 修复 FFmpeg PTS 差值有符号溢出与 `OfxMessageSuite` v1 版本指针误分派。
- **专业音频管线、多声道/子总线架构与 AI 电平分析（已合入 `oak#102` / `editor#3` / `#4` / `#29` / `#63` / `#64` / `#65` / `quercus#52` / `#53` / `#60` / `#61` / `#64` / `#68` / `#72` / `#73` / `#74` / `#76`；在审 `quercus#75` / `#77`）** — 构建确定性音频 E2E 回归测试并根治 3 个隐藏导出/重采样 Bug；抽离统一 `audio_dsp` 内核并将 EQ/Compressor/Limiter/Gate/Ducking 注册为内置节点（`68 → 73`）；全栈落地目标 LUFS + 真峰值保护归一化（`#61` ⇄ `editor#64`）、音轨级效果链与逐轨子混音（`#64` ⇄ `editor#65`）、片段增益与 Volume/Pan 关键帧自动化及只读快照 ABI（`#68` / `#74`）、显式侧链音轨路由 Ducking 与后置效果 Kahn 拓扑混音（`#72` ⇄ `editor#63`）、BWF 大 `time_reference` 边界测试（`#73`）、封面流 `AV_DISPOSITION_ATTACHED_PIC` 探测与视频流索引修复（`#76`），以及应用层时间轴 Solo、主总线原子事务编辑器与 10s 有界分块流式 AI 电平工具（`editor#3/#4/#29`）；并继续推进 5.1 环绕声与 BS.1770-4 加权响度、单层子混音编组总线（`quercus#75/#77`）。
- **时间轴剪辑健壮性与 0.6.2 发版阻塞清零（`quercus#78` / `#82` ⇄ `editor#90` / `#92` 均已合入）** — 引擎侧用运行期 `afv_muted` 解耦多机位 AFV 与用户手动静音，保留分数帧剪贴板精确 `Rational` 区间并原子拒绝跨帧率坍缩与非法多轨目标，采用 `media_in_for_range` 修复变速/倒放 Roll/Slide/Ripple Trim 漂移（`#78`），在多轨重定向粘贴中保留相对轨距并前置校验锁轨（`#82`）；应用侧合入 `release/v0.6` 发版阻塞修复（`editor#90`）并将 Locate Media 持久化、Windows 剔除 PDB 与 openKylin `.deb`/`quercus-speech` CD 打包前向移植至 `main`（`editor#92`）。
- **跨仓 CI 工程治理与 AI PR Review 安全基建（`quercus#56/#57/#58` ⇄ `editor#5/#6/#25`）** — 在引擎与应用双仓同步落地轻量 `pr-preflight`（C ABI 漂移/C11&C++17 语法/SDK 边界/基线感知增量 `rustfmt`/submodule 探测）与两阶段鉴权、`main`-only 受保护环境、防 `pwn-request`、SSE 流式防超时及 Token 计费审计的 Kimi AI PR Review 工作流。
- **官网与发布分发服务加固及双语体验升级（`oak-website#1` / `#2` 均已合入）** — 保持 `/download`、`/bug-report`、`/api/v1/update/latest` 桌面端硬编码契约零破坏；PR #1 完成 DB 优先启动保留 UUID/R2 键、R2 缓存自动失效、撤回资产软下架、旧表 `varchar(255)` 校验与 `/admin` 表单安全加固；PR #2 交付首页 0.5 实机桌面展区、下载页架构/格式标签与严格 64 位客户端推荐、4 社区渠道与双语 `canonical`/`hreflang`/OpenGraph SEO（全套 Postgres 16 + `-race` CI 全绿）。

---

## 代码贡献追踪表

共 **39 项有效 PR**（**37 项已合入** / **2 项在审**），累计 **`+50,513 / -4,215`** 行代码变更（其中已合入 37 项 **`+46,097 / -4,069`** 行，在审 2 项 **`+4,416 / -146`** 行）。点击序号进入完整技术复盘与独立补丁。

| 序号 | 仓库 | Issue | PR | 核心改动 | 规模 | 状态 |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: |
| **[01](contributions/01-issue-83-scopes-nan-inf/README.md)** | `oak` | [#83](https://github.com/OakVideoEditorCommunity/oak/issues/83) | [#89](https://github.com/OakVideoEditorCommunity/oak/pull/89) | 示波器五大数学函数 `NaN` / `±Inf` 防御与边界单测（附课堂笔记与 PDF） | `+67 / -4` | ✅ `2026-11-17` |
| **[02](contributions/02-issue-82-waveform-x-column/README.md)** | `oak` | [#82](https://github.com/OakVideoEditorCommunity/oak/issues/82) | [#93](https://github.com/OakVideoEditorCommunity/oak/pull/93) | 波形图按图像 X 列聚合包络重构与 10 组表驱动单测（附课堂笔记与 PDF） | `+270 / -53` | ✅ `2026-11-20` |
| **[03](contributions/03-issue-81-scopes-no-clone/README.md)** | `oak` | [#81](https://github.com/OakVideoEditorCommunity/oak/issues/81) | [#95](https://github.com/OakVideoEditorCommunity/oak/pull/95) | 示波器 `Arc` 零全帧克隆绘制重构与 `ptr::eq` 回归断言 | `+66 / -23` | ✅ `2026-11-24` |
| **[04](contributions/04-quercus-pr26-video-rate-control/README.md)** | `quercus` | [oak#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [#26](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/26) | 导出管线 CRF/CQP 码率控制 C ABI/XML 扩展与 8 类软硬编码器映射 | `+737 / -11` | ✅ `2026-11-27` |
| **[05](contributions/05-quercus-pr28-ofx-param-keyframes/README.md)** | `quercus` | [#6](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/6) | [#28](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/28) | OFX 普通参数关键帧桥接、C ABI 修复、聚合撤销与跨进程 IPC 渲染求值 | `+1,994 / -296` | ✅ `2026-11-28` |
| **[06](contributions/06-issue-72-export-video-quality-ui/README.md)** | `oak` | [#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [#96](https://github.com/OakVideoEditorCommunity/oak/pull/96) | 导出对话框 CRF/CQP 交互恢复、动态上下界约束与 8 语言本地化 | `+475 / -29` | ✅ `2026-11-30` |
| **[07](contributions/07-issue-85-audio-meter-db-scale/README.md)** | `oak` | [#85](https://github.com/OakVideoEditorCommunity/oak/issues/85) | [#102](https://github.com/OakVideoEditorCommunity/oak/pull/102) | 音频电平表 dBFS 数学工具、优先级防重叠刻度与削波峰值读数 | `+727 / -30` | ✅ `2026-12-05` |
| **[08](contributions/08-issue-88-ofx-param-keyframes-ui/README.md)** | `oak` | [#88](https://github.com/OakVideoEditorCommunity/oak/issues/88) | [#98](https://github.com/OakVideoEditorCommunity/oak/pull/98) | Effects 面板普通参数关键帧导航、内联曲线抽屉与 `.ove` 持久化验证 | `+4,129 / -390` | ✅ `2026-12-05` |
| **[09](contributions/09-quercus-pr52-audio-track-solo/README.md)** | `quercus` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | [#52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52) | 音轨 `solo` 模型、`.ove` 持久化、C ABI 命令与预览/导出统一混音语义 | `+734 / -24` | ✅ `2026-12-05` |
| **[10](contributions/10-quercus-pr53-audio-e2e-regression/README.md)** | `quercus` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | [#53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53) | 6 组确定性音频 E2E 回归测试套件与 3 个导出/重采样底层 Bug 修复 | `+851 / -66` | ✅ `2026-12-05` |
| **[11](contributions/11-issue-100-timeline-audio-solo-ui/README.md)** | `oak-editor` | [#8](https://github.com/OakVideoEditorCommunity/oak-editor/issues/8) *(原 [oak#100](https://github.com/OakVideoEditorCommunity/oak/issues/100))* | [#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3) *(原 [#103](https://github.com/OakVideoEditorCommunity/oak/pull/103))* | 同步 `quercus-engine` 至 `eec9d68`、时间轴 Solo 接线、8 语言音频节点翻译与通道轮换 | `+903 / -397` | ✅ `2026-12-18` |
| **[12](contributions/12-issue-99-audio-master-bus-ui/README.md)** | `oak-editor` | [#9](https://github.com/OakVideoEditorCommunity/oak-editor/issues/9) *(原 [oak#99](https://github.com/OakVideoEditorCommunity/oak/issues/99))* | [#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4) *(原 [#104](https://github.com/OakVideoEditorCommunity/oak/pull/104))* | 主总线完整效果链编辑器、原子撤销回滚失效保护与未改动/旁路片段效果保留 | `+2,252 / -994` | ✅ `2026-12-19` |
| **[13](contributions/13-quercus-pr56-ci-pr-preflight/README.md)** | `quercus` | — | [#56](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/56) | 引擎轻量 `pr-preflight`：C ABI 漂移、C11/C++17 语法与基线感知增量 `rustfmt` | `+308 / -0` | ✅ `2026-12-13` |
| **[14](contributions/14-oak-pr5-ci-pr-preflight/README.md)** | `oak-editor` | — | [#5](https://github.com/OakVideoEditorCommunity/oak-editor/pull/5) | 应用轻量 `pr-preflight`：SDK 边界、Workflow 校验、增量 `rustfmt` 与 submodule 探测 | `+463 / -0` | ✅ `2026-12-13` |
| **[15](contributions/15-quercus-pr57-ci-ai-pr-review/README.md)** | `quercus` | — | [#57](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/57) | Kimi AI PR Review 工作流（两阶段鉴权、受保护环境、防 `pwn-request` 与账单审计） | `+1,197 / -0` | ✅ `2026-12-13` |
| **[16](contributions/16-oak-pr6-ci-ai-pr-review/README.md)** | `oak-editor` | — | [#6](https://github.com/OakVideoEditorCommunity/oak-editor/pull/6) | 应用仓 Kimi AI PR Review 工作流（SDK 边界/并发/submodule 定制规则与安全加固） | `+1,197 / -0` | ✅ `2026-12-13` |
| **[17](contributions/17-quercus-pr58-ci-ai-review-streaming/README.md)** | `quercus` | — | [#58](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/58) | AI PR Review 切换 SSE 流式读取、空闲/总预算超时分层与 `reasoning_content` 剥离 | `+122 / -25` | ✅ `2026-12-13` |
| **[18](contributions/18-oak-pr25-ci-ai-review-streaming/README.md)** | `oak-editor` | — | [#25](https://github.com/OakVideoEditorCommunity/oak-editor/pull/25) | 应用仓 AI PR Review 切换 SSE 流式消费，消除大 PR 审阅 120s 首字节超时 | `+122 / -25` | ✅ `2026-12-13` |
| **[19](contributions/19-quercus-pr59-pts-overflow-ofx-message-v1/README.md)** | `quercus` | — | [#59](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/59) | 修复 FFmpeg PTS 差值有符号溢出、极端音频采样检查与 `OfxMessageSuite` v1 分派 | `+208 / -32` | ✅ `2026-12-14` |
| **[20](contributions/20-quercus-pr60-audio-effect-nodes/README.md)** | `quercus` | [#47](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/47) | [#60](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/60) | 抽离统一 `audio_dsp` 内核并注册 EQ/Compressor/Limiter/Gate/Ducking 节点（`68→73`） | `+2,955 / -242` | ✅ `2026-12-14` |
| **[21](contributions/21-quercus-pr61-audio-loudness-normalization/README.md)** | `quercus` | [#48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48) | [#61](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/61) | 目标 LUFS + 真峰值保护响度归一化、未削波 Worker IPC 能力协商与 C ABI/SDK | `+1,705 / -46` | ✅ `2026-12-15` |
| **[22](contributions/22-quercus-pr64-audio-track-effect-chains/README.md)** | `quercus` | [#49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49) | [#64](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/64) | 音轨级音频效果链：`.ove` 持久化、逐轨子混音、Worker 降级、7 项 C ABI 与 E2E | `+3,925 / -219` | ✅ `2026-12-18` |
| **[23](contributions/23-oak-pr29-ai-audio-levels/README.md)** | `oak-editor` | [#7](https://github.com/OakVideoEditorCommunity/oak-editor/issues/7) *(原 [oak#101](https://github.com/OakVideoEditorCommunity/oak/issues/101))* | [#29](https://github.com/OakVideoEditorCommunity/oak-editor/pull/29) | 基于 `task::render_audio` 实现 `render.get_audio_levels`、10s 有界流式分块与真实引擎 E2E | `+1,622 / -110` | ✅ `2026-12-19` |
| **[24](contributions/24-issue-19-audio-keyframes/README.md)** | `quercus` | [#19](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/19) *(并关 `#20/#21/#23/#24/#25`)* | [#68](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/68) | 片段增益与 Volume/Pan 关键帧自动化：`.ove`、绝对采样网格、IPC 降级、C ABI/SDK 与 E2E | `+5,561 / -250` | ✅ `2026-12-18` |
| **[25](contributions/25-quercus-pr72-audio-ducking-sidechain/README.md)** | `quercus` | [#50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50) | [#72](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/72) | 显式侧链音轨路由 Ducking：`.ove` 持久化、Kahn 拓扑混音、Worker 降级、4 项 C ABI/SDK 与 E2E | `+3,816 / -83` | ✅ `2026-12-19` |
| **[26](contributions/26-quercus-pr73-bwf-large-time-reference/README.md)** | `quercus` | [#2](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/2) | [#73](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/73) | BWF `SourceTime::from_bwf_time_reference` 大采样计数与畸形输入表驱动边界回归测试 | `+208 / -0` | ✅ `2026-12-19` |
| **[27](contributions/27-oak-pr63-audio-ducking-sidechain-ui/README.md)** | `oak-editor` | [quercus#50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50) | [#63](https://github.com/OakVideoEditorCommunity/oak-editor/pull/63) | Audio Properties 片段 Ducking 显式侧链音轨路由选择、原子提交与 8 语言本地化 | `+1,490 / -28` | ✅ `2026-12-24` |
| **[28](contributions/28-oak-pr64-audio-loudness-normalization-ui/README.md)** | `oak-editor` | [quercus#48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48) | [#64](https://github.com/OakVideoEditorCommunity/oak-editor/pull/64) | 独立响度归一化弹窗（主总线/片段作用域、4 行业预设、真峰值上限、Measure 实测与 8 语言） | `+1,702 / -8` | ✅ `2026-12-27` |
| **[29](contributions/29-oak-pr65-audio-track-effect-chains-ui/README.md)** | `oak-editor` | [quercus#49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49) | [#65](https://github.com/OakVideoEditorCommunity/oak-editor/pull/65) | 音轨级音频效果链弹窗与音轨 Ducking 侧链路由（多轨草稿原子提交、右键/菜单双入口与 8 语言） | `+2,320 / -18` | ✅ `2026-12-27` |
| **[30](contributions/30-quercus-pr74-audio-keyframe-snapshots/README.md)** | `quercus` | — | [#74](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/74) | 片段音频关键帧只读快照 C ABI（`787→788`）与安全 Rust SDK（补齐 `#68` 只读面） | `+464 / -30` | ✅ `2026-12-26` |
| **[31](contributions/31-quercus-pr75-multichannel-51-audio/README.md)** | `quercus` | [#51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51) | [#75](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/75) | 多声道 5.1 序列音频参数 C ABI/SDK、非硬编码立体声预览、BS.1770-4 加权响度与 E2E | `+958 / -63` | 🟡 Open |
| **[32](contributions/32-quercus-pr76-attached-pic-stream-index/README.md)** | `quercus` | — | [#76](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/76) | FFmpeg 探测跳过 `AV_DISPOSITION_ATTACHED_PIC` 封面流并在渲染任务传播真实视频流索引 | `+337 / -4` | ✅ `2026-12-26` |
| **[33](contributions/33-quercus-pr77-audio-submix-group-buses/README.md)** | `quercus` | [#51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51) | [#77](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/77) | 单层子混音编组总线：`.ove`、零双重混音渲染、Worker IPC v2 降级、16 项 C ABI 与 E2E | `+3,458 / -83` | 🟡 Open |
| **[34](contributions/34-website-pr1-reliability-and-repo-links/README.md)** | `oak-website` | — | [#1](https://github.com/OakVideoEditorCommunity/oak-website/pull/1) | 官网发布同步 DB 优先持久化、R2 缓存失效、软下架、`varchar(255)` 校验、`/admin` 安全与仓库分流 | `+607 / -67` | ✅ `2026-12-22` |
| **[35](contributions/35-website-pr2-showcase-download-ux-seo/README.md)** | `oak-website` | — | [#2](https://github.com/OakVideoEditorCommunity/oak-website/pull/2) | 官网首页 0.5 实机截图展区、下载页标签/严格 64 位客户端推荐/下载统计、4 社区渠道与双语 SEO | `+581 / -44` | ✅ `2026-12-23` |
| **[36](contributions/36-quercus-pr78-multicam-afv-clipboard-retimed-edits/README.md)** | `quercus` | — | [#78](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/78) | 多机位 AFV 静音状态解耦、跨帧率剪贴板 `Rational` 精确校验与变速/倒放 Roll/Slide/Trim 修复 | `+894 / -302` | ✅ `2026-12-25` |
| **[37](contributions/37-quercus-pr82-multitrack-paste-lane-offsets/README.md)** | `quercus` | — | [#82](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/82) | 多轨重定向粘贴保留相对轨距、前置锁定/越界校验与非法 `target_track` 拒绝 | `+196 / -23` | ✅ `2026-12-25` |
| **[38](contributions/38-oak-pr90-062-release-blockers-and-packaging/README.md)** | `oak-editor` | — | [#90](https://github.com/OakVideoEditorCommunity/oak-editor/pull/90) | `0.6.2` 发版阻塞清零：Locate Media 崩溃、AI 限额/布局、倒放修剪对齐与 Win/openKylin CD 打包 | `+569 / -150` | ✅ `2026-12-28` |
| **[39](contributions/39-oak-pr92-main-port-062-blockers/README.md)** | `oak-editor` | — | [#92](https://github.com/OakVideoEditorCommunity/oak-editor/pull/92) | 将 `0.6.2` 的 Locate Media 持久化、Windows 剔除 PDB 与 Debian/openKylin CD 打包修复前向移植至 `main` | `+323 / -46` | ✅ `2026-12-29` |

---

## 音频架构与路线图 Issues

围绕 Oak v0.6 专业音频能力建设，在双仓系统拆解并提交了 **10 项分层工程 Issue**（**9 项已交付/合入（7 项已闭环 + 2 项关联 PR 已合入）** + **1 项 P2 路线图跟踪 `#51`**）：

| 仓库 | Issue | 提案主题 | 状态 |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | `[Audio][P0]` Support audio track solo and solo/mute mixing semantics | ✅ Closed ([PR #52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52)) |
| `quercus-engine` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | `[Audio][P0][Good First Issue]` Add end-to-end audio mixing, resampling, and export consistency tests | ✅ Closed ([PR #53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53)) |
| `quercus-engine` | [#47](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/47) | `[Audio][P1]` Register EQ, Compressor, Limiter, Gate, and Ducking as node-graph effect types | ✅ Closed ([PR #60](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/60)) |
| `quercus-engine` | [#48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48) | `[Audio][P1]` Add loudness normalization based on measured integrated LUFS | ✅ Closed ([PR #61](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/61)) |
| `quercus-engine` | [#49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49) | `[Audio][P1]` Add track-level audio effect chains | ✅ Closed ([PR #64](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/64)) |
| `quercus-engine` | [#50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50) | `[Audio][P1]` Support explicit sidechain track routing for Ducking | ✅ Closed ([PR #72](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/72)) |
| `quercus-engine` | [#51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51) | `[Audio][P2]` Roadmap tracking: submix buses, surround audio, and audio OpenFX evaluation | 🟢 Open |
| `oak-editor` | [#9](https://github.com/OakVideoEditorCommunity/oak-editor/issues/9) *(原 [oak#99](https://github.com/OakVideoEditorCommunity/oak/issues/99))* | `[v0.6][Audio]` Expose full master-bus effect chain controls in Audio Properties UI | ✅ PR Merged ([editor#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)) |
| `oak-editor` | [#8](https://github.com/OakVideoEditorCommunity/oak-editor/issues/8) *(原 [oak#100](https://github.com/OakVideoEditorCommunity/oak/issues/100))* | `[v0.6][Audio]` Add track solo toggle in timeline UI | ✅ PR Merged ([editor#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)) |
| `oak-editor` | [#7](https://github.com/OakVideoEditorCommunity/oak-editor/issues/7) *(原 [oak#101](https://github.com/OakVideoEditorCommunity/oak/issues/101))* | `[AI][Audio]` Implement `render.get_audio_levels` in `oak-ai-tools` using `task::render_audio` | ✅ Closed ([editor#29](https://github.com/OakVideoEditorCommunity/oak-editor/pull/29)) |

---

## 社区 Code Review 记录

累计深度参与审查 **21 个社区 PR**（**17 个已合入** / **4 个在作者采纳修复后关闭**，共计 **40 次**正式 GitHub Review 提交，已按迁移关系合并 `oak#94` → `oak-editor#2`），持续把关 OpenFX 内存/ABI 安全、CUDA 渲染生命周期、解码缓存、CI 安全与 AI Agent 事务与数据安全：

| 仓库 | PR | 审查内容与核心发现 | PR 状态 |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [#30](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/30) | OpenFX ABI-1 / ABI-2 修复审查（拦截 `ofx_message_shim.c` 栈悬垂 UB、C 头文件陈旧、回调双解引用等问题，作者全部采纳） | ✅ Merged |
| `quercus-engine` | [#31](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/31) | 剩余 OpenFX ABI 契约不匹配修复审查（识别误带历史提交与文档回退并推动清理后 `APPROVED`） | ✅ Merged |
| `quercus-engine` | [#54](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/54) | OpenFX 插件 CUDA GPU 渲染支持（4 轮深审，拦截跨渲染误释图像、64 位 `_v2` 符号 ABI、Windows `LOAD_LIBRARY_SEARCH_SYSTEM32`、GL/CUDA 互斥与回退等 11 项问题直至全绿 `APPROVED`） | ✅ Merged |
| `quercus-engine` | [#55](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/55) | OpenFX 动画套件、动态参数与高级轨道行为（5 轮跟进审查，拦截全局 `NodeId` 绑定冲突、`PingPong` 反向积分符号与锁/撤销回归，补提 `1f9168c` 修复镜像同步并审计合并冲突） | ✅ Merged |
| `quercus-engine` | [#62](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/62) | 文本生成器片段渲染与字体选项（3 轮审查，拦截嵌套序列多机位预览黑屏，复核非 ASCII UTF-8 字符迭代与分组移动修复后 `APPROVED`） | ✅ Merged |
| `quercus-engine` | [#63](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/63) | OpenFX 生命周期动作（2 轮审查，拦截 `Interact::effect_instance()` 裸指针 UAF/UB 与保存路径失败，推动改用 `Weak<RefBox<Instance>>` 后 `APPROVED`） | ✅ Merged |
| `quercus-engine` | [#65](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/65) | OpenFX 项目元数据传递与 General 效果时间域协商（拦截 `OfxTimeLineSuite::active_viewer()` 在 `FrameClock` 下的秒/帧单位错配，复核修复与单测后 `APPROVED`） | ✅ Merged |
| `quercus-engine` | [#66](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/66) | OpenFX 随机时间轴片段访问（拦截 3 处可达输出错误及 OOM/宿主崩溃阻塞项） | ✅ Merged |
| `quercus-engine` | [#67](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/67) | OFX 片段时间与原始媒体格式跨渲染任务传递（拦截转场侧插件区间作用域未保存/恢复等 2 处错配，复核回归测试后 `APPROVED`） | ✅ Merged |
| `quercus-engine` | [#80](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/80) | 分层播放解码缓存自适应扩容（核验有界容量伸缩无阻塞缺陷后 `APPROVED`，并提出 `DecodeService::lru_insert` 平面纹理字节预算非阻塞跟进建议） | ✅ Merged |
| `oak-editor` | [#2](https://github.com/OakVideoEditorCommunity/oak-editor/pull/2) *(原 [#94](https://github.com/OakVideoEditorCommunity/oak/pull/94))* | AI Agent 确认门禁/事务/技能系统与 FFmpeg 分析工具（5 轮持续静态审查，拦截事务持有者泄漏、路径安全与真实引擎状态正确性缺陷，并按社区准则收敛至 5 项生产阻塞项） | ✅ Merged |
| `oak-editor` | [#26](https://github.com/OakVideoEditorCommunity/oak-editor/pull/26) | AI `sequence.set_format` 真实后端与撤销测试覆盖（首轮拦截语法/所有权编译错误并建议补齐事务内未知序列拒绝用例，全平台 CI 绿灯后 `APPROVED`） | ✅ Merged |
| `oak-editor` | [#27](https://github.com/OakVideoEditorCommunity/oak-editor/pull/27) | Batch Render 独立渲染队列状态机（核验状态转移、FIFO 调度、取消与失败继续语义后 `APPROVED` 并给非阻塞断言建议） | ✅ Merged |
| `oak-editor` | [#28](https://github.com/OakVideoEditorCommunity/oak-editor/pull/28) | 文本片段与时间轴播放修复（2 轮审查，拦截 submodule 指向未合入引擎提交，复核防抖快照与多轨音频失效修复） | ✅ Merged |
| `oak-editor` | [#62](https://github.com/OakVideoEditorCommunity/oak-editor/pull/62) | AI 发布稳定性与排队发送加固（`CHANGES_REQUESTED`，拦截暂存清理误删无关文件/恢复备份、关面板后排队编辑误回滚手动操作 2 处数据丢失路径及 MCP `tools/list` schema 加载失败 panic，作者全部复现修复后合入） | ✅ Merged |
| `oak-editor` | [#74](https://github.com/OakVideoEditorCommunity/oak-editor/pull/74) | Responses API 提供商与 ChatGPT OAuth 登录（`CHANGES_REQUESTED`，拦截 `ChatGptLogin.SignOutAsync` 在离线/吊销失败/配置损坏时无法清除本地凭据等阻塞项，作者采纳修复后随分支重组关闭） | ⚪ Closed |
| `oak-editor` | [#75](https://github.com/OakVideoEditorCommunity/oak-editor/pull/75) | C# 435 文件方法与决策文档注释（`COMMENTED`，程序化核验 `+3,759 / -0` 零代码改动与 XML 合法性，识别 5 处与实现不符注释，作者全部修正） | ⚪ Closed |
| `oak-editor` | [#76](https://github.com/OakVideoEditorCommunity/oak-editor/pull/76) | AI 流式响应进度重置空闲超时（核验 linked CTS 边界、取消与超时分离、SSE keepalive 不重置计时及双协议单测后 `APPROVED`） | ✅ Merged |
| `oak-editor` | [#77](https://github.com/OakVideoEditorCommunity/oak-editor/pull/77) | AI 帧数与工具批次限额配置（`CHANGES_REQUESTED`，拦截 Responses API/OAuth 序列化漏用 `WireJson` 导致合法图片批次触发 `requestBudget` 误拒，作者采纳修复并补回归测试） | ⚪ Closed |
| `oak-editor` | [#78](https://github.com/OakVideoEditorCommunity/oak-editor/pull/78) | 文件夹树导入、项目根过滤与 PostgreSQL 远程项目复制（`CHANGES_REQUESTED`，拦截 `FileAttributes.ReparsePoint` 误跳过 Windows OneDrive/云占位目录等 2 项阻塞缺陷，作者采纳修复） | ⚪ Closed |
| `oak-editor` | [#79](https://github.com/OakVideoEditorCommunity/oak-editor/pull/79) | PR Preflight 通过后级联触发 AI PR Review（核验 `workflow_run` 默认分支隔离、零脚本注入、双重 fork/bot 隔离与 `head_sha` 全链路校验后 `APPROVED`） | ✅ Merged |

---

## 组织配套仓库

除上述跨仓 PR 与 Code Review 外，还在 `OakVideoEditorCommunity` 组织下创建并维护了 2 个配套工程仓库：

- **[OakVideoEditorCommunity/oak-pr-review](https://github.com/OakVideoEditorCommunity/oak-pr-review)** — 面向 Oak Editor 与 Quercus Engine 定制的 PR 审查规范、推送前本地 CI 门禁与英文 PR 撰稿 Agent Skill。
- **[OakVideoEditorCommunity/openkylin-v3-dep-audit](https://github.com/OakVideoEditorCommunity/openkylin-v3-dep-audit)** — openKylin V3.0（huanghe）依赖完整性实证审计数据集与可复现验证脚本。

---

## 使用归档补丁

`02`–`39` 均提供标准 mbox 格式 `.patch` 补丁，可在对应上游仓库的基线提交上直接审阅或重放：

```bash
# 查看任意补丁变更统计（无需修改工作区）
git apply --stat contributions/21-quercus-pr61-audio-loudness-normalization/audio-loudness-normalization.patch

# 在目标仓库中以标准提交形式重放补丁
git am contributions/21-quercus-pr61-audio-loudness-normalization/audio-loudness-normalization.patch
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
└── contributions/                                   # 39 项代码贡献独立归档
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
    ├── 11-issue-100-timeline-audio-solo-ui/         # [oak-editor #3] 时间轴 Solo 接线、引擎同步与 8 语言音频节点翻译
    ├── 12-issue-99-audio-master-bus-ui/             # [oak-editor #4] 主总线完整效果链编辑器与未改动/旁路片段保护
    ├── 13-quercus-pr56-ci-pr-preflight/             # [quercus #56] 引擎轻量 PR Preflight 门禁工作流
    ├── 14-oak-pr5-ci-pr-preflight/                  # [oak-editor #5] 应用轻量 PR Preflight 门禁与 submodule 探测
    ├── 15-quercus-pr57-ci-ai-pr-review/             # [quercus #57] 引擎 Kimi AI PR Review 安全加固工作流
    ├── 16-oak-pr6-ci-ai-pr-review/                  # [oak-editor #6] 应用 Kimi AI PR Review 安全加固工作流
    ├── 17-quercus-pr58-ci-ai-review-streaming/      # [quercus #58] 引擎 AI PR Review SSE 流式防超时改造
    ├── 18-oak-pr25-ci-ai-review-streaming/          # [oak-editor #25] 应用 AI PR Review SSE 流式防超时改造
    ├── 19-quercus-pr59-pts-overflow-ofx-message-v1/ # [quercus #59] FFmpeg PTS 差值防溢出与 OfxMessageSuite v1 修复
    ├── 20-quercus-pr60-audio-effect-nodes/          # [quercus #60] 统一 audio_dsp 内核与 5 个内置音频效果节点
    ├── 21-quercus-pr61-audio-loudness-normalization/# [quercus #61] 目标 LUFS + 真峰值保护响度归一化与未削波 IPC
    ├── 22-quercus-pr64-audio-track-effect-chains/   # [quercus #64] 音轨级音频效果链、逐轨子混音与 7 项 C ABI
    ├── 23-oak-pr29-ai-audio-levels/                 # [oak-editor #29] AI 工具 render.get_audio_levels 流式分块实现
    ├── 24-issue-19-audio-keyframes/                 # [quercus #68] 片段增益与 Volume/Pan 关键帧自动化 (关闭 #19/#20/#21/#23/#24/#25)
    ├── 25-quercus-pr72-audio-ducking-sidechain/     # [quercus #72] 显式侧链音轨路由 Ducking、Kahn 拓扑混音与 4 项 C ABI (关闭 #50)
    ├── 26-quercus-pr73-bwf-large-time-reference/    # [quercus #73] BWF 大 time_reference 边界回归测试 (关闭 #2)
    ├── 27-oak-pr63-audio-ducking-sidechain-ui/      # [oak-editor #63] Audio Properties 片段 Ducking 显式侧链音轨 UI
    ├── 28-oak-pr64-audio-loudness-normalization-ui/ # [oak-editor #64] 目标 LUFS 与真峰值响度归一化专用弹窗
    ├── 29-oak-pr65-audio-track-effect-chains-ui/    # [oak-editor #65] 音轨级音频效果链与音轨 Ducking 侧链路由 UI
    ├── 30-quercus-pr74-audio-keyframe-snapshots/    # [quercus #74] 片段音频关键帧只读快照 C ABI 与 Rust SDK
    ├── 31-quercus-pr75-multichannel-51-audio/       # [quercus #75] 5.1 多声道序列音频参数、预览与 BS.1770-4 加权响度
    ├── 32-quercus-pr76-attached-pic-stream-index/   # [quercus #76] 跳过 AV_DISPOSITION_ATTACHED_PIC 封面流与视频流索引传播
    ├── 33-quercus-pr77-audio-submix-group-buses/    # [quercus #77] 单层子混音编组总线、Worker IPC v2 与 16 项 C ABI
    ├── 34-website-pr1-reliability-and-repo-links/   # [oak-website #1] 官网发布同步持久化、R2 缓存失效、安全与仓库分流
    ├── 35-website-pr2-showcase-download-ux-seo/     # [oak-website #2] 官网实机展区、下载页体验、社区渠道与双语 SEO
    ├── 36-quercus-pr78-multicam-afv-clipboard-retimed-edits/ # [quercus #78] 多机位 AFV 静音、跨帧率剪贴板与变速 Roll/Slide 修复
    ├── 37-quercus-pr82-multitrack-paste-lane-offsets/        # [quercus #82] 多轨重定向粘贴相对轨距保留与锁轨校验
    ├── 38-oak-pr90-062-release-blockers-and-packaging/       # [oak-editor #90] 0.6.2 发版阻塞修复与 Win/openKylin CD 打包加固
    └── 39-oak-pr92-main-port-062-blockers/                   # [oak-editor #92] 前向移植 0.6.2 Locate Media 与 Win/openKylin CD 修复至 main
```

</details>

---

<sub>维护者：[@liangshengsheng12333](https://github.com/liangshengsheng12333) · License: GPL-3.0</sub>
