# Quercus PR #28 / Issue #6: Bridge Ordinary OFX Parameters to Node Keyframes & Time-Based Evaluation

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue / 联动 PR**：[quercus-engine #6](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/6) · 应用层联动 [Oak PR #98](../08-issue-88-ofx-param-keyframes-ui/README.md)
- **提交 PR**：[quercus-engine PR #28](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/28)（已于 `2026-11-28` 合入）
- **改动规模**：`25 files changed, +1994 / -296`
- **提交 Commit**：`c19981ad8` `feat(ofx): bridge ordinary parameters to node keyframes and time-based evaluation (#6)`
- **补丁文件**：[ofx-param-keyframes-engine.patch](ofx-param-keyframes-engine.patch)

---

## 一、背景与动机

OpenFX 插件生态中，普通可动画参数（`Double*`、`Integer*`、`RGB`、`RGBA`）需要能够通过 `OfxParameterSuiteV1` 读写关键帧，并在视频渲染（含跨进程 Worker IPC 渲染）时按当前渲染时间戳精确求值。此前引擎层仅支持静态参数或独立的 `OfxParametricParameterSuite`，尚未将普通 OFX 参数桥接到 `NodeCore::KeyframeTrack`，且存在若干 C ABI 签名与栈输出缓冲区覆盖风险。

---

## 二、核心架构与实现细节

### 1. OpenFX 参数套件 ABI 修复与关键帧全套接口（`crates/quercus-ofx-plugin`）
- **C ABI 签名与安全修复**：
  - 修正 `OfxParameterSuiteV1` 签名：`paramGetNumKeys` / `paramGetKeyTime` 的计数/索引类型改为 `c_uint`、`paramCopy` 修正为 4 参数（含 `*const OfxRangeD`）、`paramEditBegin` 修正为 2 参数；为 `OfxRangeD` / `OfxRectD` / `RenderScale` 补齐 `#[repr(C)]`。
  - 在 `cbits/ofx_param_shim.c` 中透传 `time` 参数，并保证调用失败时不破坏调用方输出缓冲区。
- **时间与关键帧桥接（`src/node.rs`、`src/suites/param.rs`、`src/param.rs`）**：
  - 新增 `ofx_time_to_rational`（拦截非有限时间或 `Rational::NULL` 溢出）、`find_key_index_at`、`read_keyframe_track`、`read_value_at_time` 及可撤销关键帧/拷贝命令。
  - 完整实现 `paramGetNumKeys`、`paramGetKeyTime`、`paramGetKeyIndex`、`paramGetValueAtTime`、`paramSetValueAtTime`、`paramDeleteKey`、`paramDeleteAllKeys`、`paramCopy`、`paramEditBegin`、`paramEditEnd`，绑定节点时直连 `KeyframeTrack`（`NodeCore::value_at`）。
  - 保持 `paramGetDerivative` / `paramGetIntegral` 返回 `kOfxStatErrMissingHostFeature`，保持普通关键帧与 `OfxParametricParameterSuite` 独立，并排除 `TYPE_STRCHOICE` 等不可动画类型（`P_ANIMATES = false`）。

### 2. 编辑块聚合撤销（`crates/quercus-undo` + `instance.rs`）
- 在 `quercus-undo/src/global.rs` 中新增 `push_pre_executed`，使 `paramEditBegin` / `paramEditEnd` 区间内已实际执行的批量参数操作以**单一复合撤销命令**入栈，避免重复触发 `redo()`。

### 3. 渲染管线与跨进程 IPC 关键帧快照透传（`quercus-node` / `quercus-render` / `quercus-engine` / `quercus-ofx-plugin`）
- 将 `KeyframeTrack` 快照（`animations`）贯通 `PluginJobPayload` → `JobSpec::Plugin` → `OfxJobMsg`（新增 `WireKeyframe` / `WireEffectAnimation`，带 `time_den == 0` 守卫）→ `RenderJob` → `AnimationSnapshotGuard`（`render_animation_override`），确保后台渲染进程在任意渲染时间戳下的参数求值与 `paramGetValueAtTime` 严格一致。

---

## 三、改动文件清单（25 files）

| 所属 Crate | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| `quercus-ofx-plugin` | `cbits/ofx_param_shim.c`, `src/{node,param,instance,render_driver,node_factory}.rs`, `src/suites/param.rs` + 单测/E2E 测试 | `+1759 / -288` |
| `quercus-render` | `src/{eval,ipc,ofxhost}.rs` + `eval/job_hooks.rs`, `eval/tests.rs`, `ipc/tests.rs` | `+153 / -2` |
| `quercus-engine-rs` | `src/editor/workflow.rs` | `+90 / -0` |
| `quercus-undo` | `src/global.rs` | `+56 / -6` |
| `quercus-node` | `src/nodes/plugin.rs` | `+9 / -0` |
| `quercus-engine` | `src/worker/ofx_host.rs`, `ofx_host/tests.rs`, `process_tests.rs` | `+8 / -0` |

---

## 四、测试与验证证据

- `cargo fmt --all -- --check`：通过
- `python tooling/gen_c_header.py --check` & `python tooling/gen_c_api_docs.py --check`：通过
- `cargo test --workspace --no-run`：全工作区编译通过
- `cargo test -p quercus-undo`：通过（`9` lib + `5` `edge_coverage_test` + `15` `undo_safe_test`）
- `cargo test -p quercus-node`：`694` lib + 集成测试通过
- `cargo test -p quercus-render`：`330` lib + 集成测试通过
- `cargo test -p quercus-ofx-plugin`：`suites::param` (`14`)、`instance::tests` (`13`)、`node::tests` (`5`)、`render_driver::tests` (`22`) 全部通过；使用真实编译 `quercus_test_plugin.dll` 执行 `suites_test` (`10`) 与 `node_e2e_test` (`6`) 全部通过
- `cargo test -p quercus-engine-rs workflow -- --test-threads=1`：`2` 通过
