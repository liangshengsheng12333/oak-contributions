# Quercus PR #64 / Issue #49: Track-Level Audio Effect Chains

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue**：[quercus-engine #49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49)（由本人提出）
- **提交 PR**：[quercus-engine PR #64](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/64)（✅ 已合并于 `2026-12-18` UTC / 北京时间 `2026-12-19 01:07`，merge commit `92c92d60`；初提于 `2026-12-15`）
- **改动规模**：`29 files changed, +3925 / -219`
- **提交 Commit**：
  - `b3549cf25` `feat(audio): add track-level audio effect chains (#49)`
  - `ad6835f02` `fix(audio): borrow track effect queries under lock and validate XML IDs`
  - `81db97f2f` `Merge origin/main into feat/audio-track-effects-49`
  - `047b81b61` `Merge origin/main into feat/audio-track-effects-49`
- **补丁文件**：[audio-track-effect-chains.patch](audio-track-effect-chains.patch)

---

## 一、背景与动机

此前引擎仅支持片段级效果（`BlockCore::audio_effects`）与序列主总线效果（`AUDIO_BUS_EFFECTS_SETTING`），缺失中间的**音轨级子混音与轨道效果链层**（例如在整条人声轨上统一挂 EQ + Compressor + Gate），也缺乏对应的 `.ove` 持久化、可撤销命令、C ABI/SDK 与隔离 Worker IPC 协议。

---

## 二、核心架构与实现细节

```text
Clip samples -> Clip effects -> Track submix buffer -> Track effects -> Sequence accumulator -> Master-bus effects -> Delivery clamp
```

```text
quercus-node
├── block.rs   # shared pub(crate) save_audio_effects / load_audio_effects XML helpers
└── track.rs   # TrackBehavior::audio_effects: Vec<ClipAudioEffect> + duplicate() + .ove <audio_effects>

quercus-render
├── ticket.rs      # AudioTrackBus { clip_start, clip_end, effects }, AudioTicketParams::track_buses
├── eval/audio.rs  # per-track submix + track chain execution (zero-alloc fast path when inactive) + non-finite guard
├── ipc.rs         # WireAudioTrackBus, AudioTicketSpec::track_buses, HelloCapsMsg::track_audio_effects (#[serde(default)])
└── procpool.rs    # serialize track_buses + post/pump legacy-worker capability gate (inline fallback)

quercus-task / quercus-engine / quercus-engine-rs
├── render.rs & preview_audio.rs    # collect AudioTrackBus per audible audio track
├── worker/mod.rs                   # advertise track_audio_effects & deserialize track_buses with bounds clamp
├── editor_commands/track_audio.rs  # audio-track-only CRUD + Vec<ClipAudioEffect>-scoped undo/redo
├── editor/audio.rs                 # 7 C ABI exports reusing QuercusClipAudioEffectInfo (751 -> 758 functions)
└── quercus-engine-rs/editor/audio.rs # TrackAudioEffect alias + 5 EditorSession methods + shared param reader
```

1. **模型与 `.ove` 向后兼容持久化（`quercus-node`）**
   - 抽取共享 `save_audio_effects` / `load_audio_effects` XML 助手，为 `TrackBehavior` 增加 `audio_effects: Vec<ClipAudioEffect>` 与 `duplicate()` 支持；空轨道链省略 `<audio_effects>`，旧工程自动默认空链，并在命令/C ABI 边界拒绝超长（`>= 128` 字节）或含 NUL 的 `type_id`。
2. **逐轨子混音渲染、零分配快路径与 Worker 能力降级（`quercus-render`, `quercus-task`）**
   - 引入 `AudioTrackBus` 与 `track_buses`；当无激活轨道效果时保持零额外分配快路径；轨道链输出附加非有限数净化保护。
   - 在 `HelloCapsMsg::track_audio_effects` 与 `procpool` `post`/`pump` 路径实现旧 Worker 能力门控，平滑降级为内联渲染，不破坏 `MontageClip` / `WireMontageClip` 现有结构。
   - 统一贯穿实时预览、`task::render_audio`、`ExportTask`、`measure_loudness` 与 `normalize_loudness`，同时保持 `render_clip_audio` 独立隔离。
3. **可撤销轨道效果命令、7 项 C ABI 与 Rust SDK（`quercus-engine`, `quercus-engine-rs`）**
   - 新增仅限音频轨生效的 CRUD 可撤销命令；复用既有 `QuercusClipAudioEffectInfo` 导出 7 个新增 C ABI 函数（`751 -> 758`）及 5 个 `EditorSession` 方法，在 `ad6835f02` 中加固锁内借用查询与 XML ID 校验，并同步头文件与 API 文档。

---

## 三、改动文件清单（29 files）

| 分类 | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| C ABI / 命令 / 预览 / Worker | `quercus-engine/src/editor/audio.rs` (`+776`), `editor_commands/{track_audio,tests/tracks}.rs` (`+666`), `worker/{mod,procpool_integration,tests}.rs` (`+317/-2`), `preview_audio.rs` (`+153/-8`) | `+1912 / -10` |
| 渲染与 Worker IPC | `quercus-render/src/{eval/audio,eval/tests,procpool,procpool/tests,ipc,ipc/tests,ticket}.rs` | `+1061 / -78` |
| Rust SDK 与 E2E | `quercus-engine-rs/src/editor{,.rs,/audio.rs}` (`+375/-68`), `tests/audio_e2e.rs` (`+200`) | `+575 / -68` |
| 节点模型与任务 | `quercus-node/src/{block,track}.rs` & `tests/serializer_test.rs` (`+196/-33`), `quercus-task/src/render{,.rs,/tests.rs}` (`+124/-10`) | `+320 / -43` |
| 头文件与文档 | `include/quercus_engine.h`, `docs/c-api/reference.md`, `docs/zh/*.md`, `tooling/gen_c_api_docs.py` | `+57 / -20` |

---

## 四、测试与验证证据

- `cargo test -p quercus-node -- --test-threads=1`：`735` 单元 + `72` 集成全通过（含 `track_audio_effects_roundtrip_and_legacy_defaults`）
- `cargo test -p quercus-render -- --test-threads=1`：`344` 单元 + `85` 集成全通过（含 8 项 `track_bus_*` / 非有限 DSP、wire 兼容与 `post`/`pump` 降级测试）
- `cargo test -p quercus-task -- --test-threads=1`：`51` 单元 + `88` 集成全通过（含 `build_audio_ticket_collects_track_buses_and_respects_audibility`）
- `cargo test -p quercus-engine -- --test-threads=1`：`346` 单元 + `2` doctest 全通过（含 `track_audio_effects_*`、`MaybeUninit` FFI 与 `worker::tests::render_audio_ticket_to_slot_with_track_buses_matches_inline` 真 WAV + wire + shm 误差 `< 1e-6`）
- `cargo test -p quercus-engine-rs -- --test-threads=1`：`141` 单元 + `9` `audio_e2e` 全通过
- `cargo build --workspace`、`cargo test --workspace --no-run`、`gen_c_header.py --check`、`gen_c_api_docs.py --check`、`clang -std=c11 -Werror`、`clang++ -std=c++17 -Werror`、`DOCS_RS=1 cargo doc` 与 `pr-preflight` `rustfmt` 全部通过
