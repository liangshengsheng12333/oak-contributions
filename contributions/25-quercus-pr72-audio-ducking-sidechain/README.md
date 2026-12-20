# Quercus PR #72 / Issue #50: Explicit Sidechain Track Routing for Ducking

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue**：[quercus-engine #50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50)（由本人提出并闭环）
- **提交 PR**：[quercus-engine PR #72](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/72)（✅ 已合并于 `2026-12-19` UTC / 北京时间 `2026-12-19 18:50`，merge commit `e9b76a52`）
- **改动规模**：`30 files changed, +3816 / -83`
- **提交 Commit**：
  - `77e6a947f` `feat(audio): support explicit sidechain track routing for ducking (#50)`
  - `94fd93bfa` `style(task): preserve rustfmt line break in render.rs`
- **补丁文件**：[audio-ducking-sidechain.patch](audio-ducking-sidechain.patch)

---

## 一、背景与动机

此前内置 `Ducking` 效果只能依赖序列混音累加器作为隐式触发源，无法显式指定某条特定音轨（例如人声轨 A1）去压低目标音轨（例如背景音乐轨 A2），当存在多条轨道或需要反向顺序路由（后轨触发前轨闪避）时无法满足专业剪辑需求。本 PR 在保持 `sidechain_track == None` 向后兼容旧序列累加器回退语义的前提下，端到端打通显式侧链音轨路由的 `.ove` 持久化、渲染票据与 Worker IPC、Kahn 拓扑排序混音求值、可撤销命令、C ABI 与 Rust SDK 及预览/导出一致性 E2E 回归测试。

---

## 二、核心架构与实现细节

```text
.ove XML (ClipAudioEffect::sidechain_track: Option<NodeId>)
  └─> resolve_audio_track_buses() (preview_audio & RenderTask shared)
        └─> MontageAudioEffect::sidechain (AudioSidechainSource::{Track(usize), Silent})
              └─> WireMontageAudioEffect::sidechain_track (#[serde(default)] + HelloCapsMsg::sidechain_ducking)
                    └─> mix_audio_montage (Post-track-FX Kahn topological order + Reverse(idx) tie-breaking)
                          └─> preview_audio / task::render_audio / PCM export (sample-level parity)
```

1. **持久化模型、深拷贝重映射与撤销恢复（`quercus-node`）**
   - 在 `ClipAudioEffect` 新增可选字段 `sidechain_track: Option<NodeId>`，`.ove` XML 仅在 `Some` 时序列化（`None` 时省略，零破坏兼容旧工程）。
   - 在 `resolve_timeline_refs` 与 `Project::deep_copy()` 中自动重映射侧链 `NodeId`，并在删除音轨后撤销时完整保留侧链引用；扩展 `audible_tracks_with_history()` 以同时保留音轨 preroll 回看窗口与轨道 ID。
2. **渲染票据、跨进程 IPC 与旧 Worker 能力降级（`quercus-render` / `quercus-task` / `quercus-engine`）**
   - 新增 `AudioSidechainSource::{Track(usize), Silent}` 与共享 `resolve_audio_track_buses()`（预览与 `RenderTask` 复用）：采用可听轨路由语义，当目标侧链轨被静音、非 Solo 或已删除时确定性解析为 `Silent`，避免静默回退至旧累加器。
   - 在 `WireMontageAudioEffect` 增量扩展 `#[serde(default)]` `sidechain_track` 字段，并新增 `HelloCapsMsg::sidechain_ducking` 能力位与 `clip_audio_keyframes` 协同协商，旧 Worker 自动降级为内联渲染。
3. **后置效果拓扑排序混音引擎（`quercus-render/src/eval/audio.rs`）**
   - 在 `mix_audio_montage` 中对显式侧链闪避采用后置音轨效果（Post-track-FX）的 Kahn 拓扑排序与确定性 `Reverse(idx)` 平局打破顺序，支持反向轨道顺序触发；按消费者引用计数及时释放检测缓冲。
   - 对环路依赖、自引用与越界索引采用确定性静音回退；与片段音频关键帧自动化（PR `#68`）及非有限样本净化完整互通，未启用显式侧链时保持零开销快路径。
4. **可撤销命令、零拷贝查询、C ABI 与 Rust SDK（`quercus-engine` / `quercus-engine-rs`）**
   - 新增 4 项可撤销命令，通过零拷贝借用查询（`with_track_audio_effects` / `audio_track_effects_ref`）与 `push_prepared` 消除不必要克隆。
   - 尾部新增 4 个 C ABI 函数（`775 → 779`，零 POD 结构体变更），同步补充 Rust SDK `TrackAudioEffect` 安全封装并重新生成 `quercus_engine.h` 与 `docs/c-api/reference.md`。
5. **全链路单元、IPC、共享内存 Worker 与 E2E 测试**
   - 覆盖 `.ove` 往返、IPC 线协议、共享内存 `WorkerSession`、关键帧源轨驱动反向顺序闪避互通，以及预览与导出的逐采样一致 E2E 回归测试。

---

## 三、改动文件清单（30 files）

| 分类 | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| 编辑器命令 / C ABI / 预览 / Worker | `quercus-engine/src/editor/audio.rs` (`+453`), `worker/{procpool_integration,tests,mod}.rs` (`+391`), `editor_commands/{tests/tracks,track_audio,multicam}.rs` (`+417/-2`), `preview_audio.rs` (`+129/-7`), `include/quercus_engine.h` (`+5/-1`)（9 文件） | `+1395 / -10` |
| 音频混音 / 票据 / IPC / Worker 池 | `quercus-render/src/eval/{audio,tests}.rs` (`+925/-23`), `procpool/{.rs,tests.rs}` (`+179/-4`), `ticket.rs` (`+169/-4`), `ipc/{.rs,tests.rs}` (`+94/-2`)（7 文件） | `+1367 / -33` |
| Rust SDK 与音频 E2E | `quercus-engine-rs/tests/audio_e2e.rs` (`+341`), `src/editor/audio.rs` (`+165/-1`)（2 文件） | `+506 / -1` |
| 节点模型与 `.ove` 序列化 | `quercus-node/tests/serializer_test.rs` (`+274`), `project.rs` (`+41`), `block.rs` (`+16/-7`), `serializer.rs` (`+10`), `track.rs` (`+9/-7`)（5 文件） | `+350 / -14` |
| 任务渲染、API 文档与规格 | `quercus-task/src/render/{.rs,tests.rs}` (`+166/-9`), `docs/c-api/reference.md` (`+24/-8`), `docs/zh/*.md` (`+7/-7`), `tooling/gen_c_api_docs.py` (`+1/-1`)（7 文件） | `+198 / -25` |

---

## 四、测试与验证证据

- `git diff --check origin/main...HEAD` & 24 个改动 `.rs` 文件 `rustfmt --check`（`blocking=0`）：通过
- `python tooling/gen_c_header.py --check` & `python tooling/gen_c_api_docs.py --check`（`779` functions）：通过
- `clang -std=c11 -Wall -Wextra -Werror` & `clang++ -std=c++17 -Wall -Wextra -Werror` on `examples/c/hello.c`：通过
- `cargo test --workspace --all-targets --no-run`：通过
- 单元与集成测试全绿：`quercus-node --lib`（747 passed）、`serializer_test`（15 passed）、`quercus-task --lib`（52 passed）、`quercus-render --lib`（386 passed）、`quercus-engine --lib`（381 passed）、`quercus-engine-rs`（142 lib + 13 `audio_e2e` passed）
