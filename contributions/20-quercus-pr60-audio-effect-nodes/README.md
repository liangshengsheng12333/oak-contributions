# Quercus PR #60 / Issue #47: Register Built-in Audio Effect Nodes & Unified DSP Kernels

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue**：[quercus-engine #47](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/47)（由本人提出并闭环）
- **提交 PR**：[quercus-engine PR #60](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/60)（已于 `2026-12-14` 合入）
- **改动规模**：`13 files changed, +2955 / -242`
- **提交 Commit**：`ddb74021a` `feat(node): register EQ, Compressor, Limiter, Gate, and Ducking audio effect nodes (#47)`（合并提交 `a41e2214`）
- **补丁文件**：[audio-effect-nodes.patch](audio-effect-nodes.patch)

---

## 一、背景与动机

此前节点工厂仅注册了 `Volume` 与 `Pan` 两个音频节点（全库 68 个内置节点），`Factory::global().find("org.olivevideoeditor.Olive.{eq,compressor,limiter,gate,ducking}")` 全部返回 `None`；同时 EQ / Compressor / Limiter / Gate / Ducking 的数学实现内联散落在 `quercus-render/src/eval/audio.rs` 中，且未对 `NaN`/`±Inf` 样本做前级净化，存在污染 IIR 滤波器与包络状态、甚至穿透 Limiter 天花板的风险。

---

## 二、核心架构与实现细节

```text
crates/quercus-node/src/nodes/
├── audio_dsp.rs     # 共享交错 f32 DSP 内核、参数默认常量、非有限数与乘法溢出守卫
├── eq.rs            # org.olivevideoeditor.Olive.eq
├── compressor.rs    # org.olivevideoeditor.Olive.compressor
├── limiter.rs       # org.olivevideoeditor.Olive.limiter
├── gate.rs          # org.olivevideoeditor.Olive.gate
├── ducking.rs       # org.olivevideoeditor.Olive.ducking
└── mod.rs           # register_all(): 68 -> 73 built-in nodes (Filter: 12 -> 17)
```

```diff
 # crates/quercus-render/src/eval/audio.rs
- inline EQ / Compressor / Limiter / Gate / Ducking math
+ delegate apply_{eq,compressor,limiter,gate,ducking} to quercus_node::nodes::audio_dsp::process_*_interleaved
```

1. **统一可复用音频 DSP 内核（`crates/quercus-node/src/nodes/audio_dsp.rs`, `+993` 行）**
   - 抽离 5 类音频处理器的交错 `f32` DSP 算法与统一默认参数；在进入 IIR 与动态包络状态更新前净化 `NaN` / `±Inf` 样本，并校验 `frames.checked_mul(channels)`、`SampleFormat::Invalid` 与非有限采样率，彻底阻断状态投毒与溢出。
2. **注册 5 个一等公民节点图音频效果（`eq/compressor/limiter/gate/ducking.rs`）**
   - 将引擎内置节点从 `68` 扩展至 `73`（`Filter` 类别从 `12` 增至 `17`），新节点追加在 `multicam` 之后、隐藏端点 `graphinput`/`graphoutput` 之前，保持历史 C++ 菜单索引 `0..65` 零偏移。
3. **单源委托与完整向后兼容（`quercus-render/src/eval/audio.rs`, `quercus-node/src/block.rs`）**
   - 渲染层的静态效果链（`ClipAudioEffect` / `MontageAudioEffect`）直接委托至 `audio_dsp::process_*_interleaved`，消除双份数学实现分叉，同时完整保持既有 `.ove` 序列化兼容；同步更新能力矩阵文档。

---

## 三、改动文件清单（13 files）

| 文件路径 | 变更统计 |
| :--- | :---: |
| `crates/quercus-node/src/nodes/audio_dsp.rs`（新增） | `+993 / -0` |
| `crates/quercus-node/src/nodes/{ducking,compressor,gate,eq,limiter}.rs`（新增 5 文件） | `+1770 / -0` |
| `crates/quercus-render/src/eval/audio.rs` | `+117 / -221` |
| `crates/quercus-node/tests/factory_smoke_test.rs` | `+39 / -0` |
| `crates/quercus-node/src/nodes/mod.rs` & `block.rs` | `+25 / -10` |
| `docs/zh/{engine-capabilities,quercus-capabilities,plan/engine-audio-subtitle-spec}.md` | `+11 / -11` |

---

## 四、测试与验证证据

- `cargo test -p quercus-node -- --test-threads=1`：`804 passed; 0 failed; 1 ignored`（含 38 项新增节点与 DSP 测试及 `factory_smoke_test::find_and_create_audio_effect_nodes`）
- `cargo test -p quercus-render -- --test-threads=1`：`417 passed; 0 failed; 3 ignored`
- `cargo test -p quercus-engine-rs --test audio_e2e -- --test-threads=1`：`6 passed; 0 failed`
- `cargo test --workspace --no-run`、`DOCS_RS=1 cargo doc`、`rustfmt --edition 2021 --check`、`tooling/gen_c_header.py --check`、`tooling/gen_c_api_docs.py --check` 全部通过
