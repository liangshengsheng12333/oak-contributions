# Quercus PR #77: Single-Layer Submix Group Buses, Routing, IPC v2 & C ABI

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue**：[quercus-engine #51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51)
- **提交 PR**：[quercus-engine PR #77](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/77)（🟡 在审中，创建于 `2026-12-20`）
- **改动规模**：`26 files changed, +3,458 / -83`
- **提交 Commit**：
  - `5ca8a4698` `feat(audio): add single-layer submix group buses, routing, IPC v2, C ABI, and Rust SDK`
- **补丁文件**：[audio-submix-group-buses.patch](audio-submix-group-buses.patch)

---

## 一、背景与动机

落实 `#51` 第三阶段音频架构规划中的单层子混音/编组总线（Submix / Group Buses）能力，贯穿工程模型、`.ove` 持久化、预览/导出渲染管线、跨进程 Worker IPC v2、可撤销编辑命令、C ABI 与 Rust SDK。

## 二、核心改动

1. **节点模型与 `.ove` 向后兼容持久化（`quercus-node`）**：在 `SequenceBehavior` 新增 `AudioSubmixBus`（`gain`/`pan`/`muted`/`solo`/`audio_effects`），在 `TrackBehavior` 新增 `audio_submix: Option<u32>`；仅在非空时写出 `<audio_submixes>`/`<audio_submix>`，扩展深拷贝侧链引用重映射与子总线 Mute/Solo 真值表。
2. **渲染管线、预览/导出一致性与 Worker IPC v2（`quercus-render` / `quercus-task` / `quercus-engine`）**：分组音轨求值至独立子总线缓冲（严格防止与主总线双重混音），支持单声道/5.1 声像保留、有序子总线效果链（含无环显式侧链 Ducking）与 `track_preroll`；新增增量式 Protocol v2 字段与 `audio_submix_buses` 能力协商（旧 Worker 自动内联降级）。
3. **原子撤销命令、16 项 C ABI 与 Rust SDK**：新增 `editor_commands/submix_audio.rs`（删除总线时原子解除音轨路由并支持单步恢复），导出 `QuercusAudioSubmixInfo` 及 16 项 C ABI 与安全 `EditorSession` 封装，并再生头文件与参考文档。

## 三、验证证据

- `cargo test -p quercus-node --lib`：`751 passed`；`--test serializer_test`：`15 passed`
- `cargo test -p quercus-render --lib`：`391 passed`
- `cargo test -p quercus-engine --lib`（含真实跨进程 `quercus-worker` 集成测试）与 `audio_e2e`（`14 passed`）：全部通过
