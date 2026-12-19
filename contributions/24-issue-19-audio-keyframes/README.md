# Quercus PR #68 / Issue #19: Clip Audio Keyframe Automation

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **关联 Issue**：[quercus-engine #19](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/19)（同步关闭 [#20](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/20)、[#21](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/21)、[#23](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/23)、[#24](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/24)、[#25](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/25)）
- **提交 PR**：[quercus-engine PR #68](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/68)（✅ 已合并于 `2026-12-18` UTC / 北京时间 `2026-12-19 01:07`，merge commit `877da9af`）
- **改动规模**：`44 files changed, +5561 / -250`（PR 6 个分支提交净变更；合并提交 `877da9af` 另附带维护者共享预热与原子编辑联调）
- **提交 Commit**：
  - `863a53e25` `feat(audio): persist clip audio keyframe tracks (#20)`
  - `bc6769922` `feat(render): carry audio keyframes through montage and IPC (#21)`
  - `43727520f` `feat(audio): evaluate clip automation at absolute sample time (#23)`
  - `095ed9459` `feat(editor): expose undoable clip audio keyframes (#24)`
  - `0356e5682` `test(audio): cover automation across preview and PCM export (#25)`
  - `1c5d0cd1c` `style(render): fix rustfmt comment alignment in procpool tests`
- **补丁文件**：[audio-keyframes.patch](audio-keyframes.patch)

---

## 一、背景与动机

此前引擎仅支持片段静态增益与静态音频效果参数，缺少按时间变化的**片段级音频关键帧自动化**（Clip Audio Automation）闭环。本 PR 复用 `#27`（`#22`）合入的共享 `audio_envelope_at` 求值内核，按 5 个可审阅阶段端到端打通基础片段增益（`audio_gain`）与 `Volume` / `Pan` 效果关键帧的 `.ove` 持久化、渲染票据与跨进程 IPC、绝对采样时间混音求值、可撤销编辑器命令 / C ABI / Rust SDK 以及预览/导出一致性 E2E 回归测试。

---

## 二、核心架构与实现细节

```text
.ove XML (BlockCore::audio_gain_keyframes & ClipAudioEffect::keyframes)
  └─> MontageAudio / MontageClip / MontageAudioEffect
        └─> WireMontageClip / WireMontageAudioEffect (#[serde(default)] + HelloCapsMsg::clip_audio_keyframes)
              └─> eval/audio.rs (round_sample absolute sample grid + audio_envelope_at per output frame)
                    └─> preview_audio / task::render_audio / PCM WAV export (sample-level agreement)
```

1. **持久化模型与 Bezier 求解加固（`quercus-node`，`#20`）**
   - 新增 `BlockCore::audio_gain_keyframes`（`AUDIO_GAIN_INPUT = "audio_gain"`）及按效果实例绑定的 `ClipAudioEffect::keyframes`（避免脆弱的链下标索引），为 `Keyframe` / `KeyframeTrack` 派生 `PartialEq`。
   - 复用 `serializer.rs` 的 `.ove` 关键帧 XML 读写逻辑（`Linear=0, Hold=1, Bezier=2` 与全部 4 个 Bezier 手柄），空轨道保存时省略，旧工程静态参数零破坏兼容。
   - 在 `keyframe.rs` 共享 Bezier 二分求解中补齐停滞检测（`mid == bottom || mid == top`）与 100 次迭代上限，确保极端有限手柄确定性收敛至有限值。
2. **渲染票据与向后兼容 Worker IPC（`quercus-render` / `quercus-task`，`#21`）**
   - 沿 `MontageAudio`、`MontageClip`、`MontageAudioEffect` 透传 `gain_keyframes` 与单效果 `keyframes`。
   - 为 `WireMontageClip` 与 `WireMontageAudioEffect` 增加 `#[serde(default)]` 的 `WireEffectAnimation` 字段，确保旧线协议零破坏往返序列化。
3. **绝对采样网格对齐、保序求值与旧 Worker 降级（`quercus-render`，`#23`）**
   - 在 `eval/audio.rs` 统一输出与源媒体整数采样网格锚定（`round_sample`，含负 `media_in` 有符号前导静音），保证整段渲染与任意非整分数分块（如 NTSC `1001/30000`、`7007/10000`）解码完全一致的源样本并无缝拼接。
   - 逐输出采样帧在绝对序列时刻通过 `audio_envelope_at` 求值基础增益与启用的 `Volume` / `Pan` 自动化，严格保留效果链执行顺序（不跨 `Limiter` / `Ducking` 等非交换效果预乘）、静态快路径与非有限 `f32` 净化守卫。
   - 新增 `HelloCapsMsg::clip_audio_keyframes` 能力协商：含活跃音频关键帧的请求遇到旧 Worker 时优雅降级为内联渲染，杜绝静默退化为静态音频。
4. **可撤销命令、C ABI 边界校验与 Rust SDK（`quercus-engine` / `quercus-engine-rs`，`#24`）**
   - 新增单步可撤销 `upsert_clip_audio_keyframe` 与 `remove_clip_audio_keyframe` 命令（删净最后关键帧自动清理空轨道，撤销完整恢复全部 Bezier 手柄）。
   - 尾部追加 opcode `76`（`UpsertClipAudioKeyframe`）与 `77`（`RemoveClipAudioKeyframe`）及便捷 C ABI 函数 `quercus_editor_upsert_clip_audio_keyframe`、`quercus_editor_remove_clip_audio_keyframe`、Rust SDK 封装与自动生成头文件/文档（`757` 函数）。
   - 严格落实 C ABI 边界失败零变更校验：拦截空/非 UTF-8 `input_id`、采用 `i128` 交叉乘法校验 `Rational` 避免 `i64 -> i32` 约分碰撞、检验有限 `f32` `volume_in` 及范围，并在活跃基础增益自动化存在时拒绝单片段响度归一化。
5. **预览与 PCM 导出全链路 E2E 测试（`quercus-engine-rs`，`#25`）**
   - 在 `crates/quercus-engine-rs/tests/audio_e2e.rs` 新增确定性恒幅立体声 WAV 夹具 E2E 测试，覆盖 SDK 关键帧编辑、`.ove` 存取往返，以及预览、整段 `render_audio`、多块非整边界 `render_audio` 与 PCM WAV 导出回读之间的逐采样一致验证。

---

## 三、改动文件清单（44 files）

| 分类 | 关键文件 | 变更统计 |
| :--- | :--- | :---: |
| 编辑器命令 / C ABI / 预览 / Worker | `quercus-engine/src/editor_commands/audio_keyframes.rs` (`+1383`), `worker/tests.rs` (`+366`), `editor/{.rs,audio.rs}` (`+265/-7`), `editor_dispatch/*` (`+178/-35`), `include/quercus_engine.h`, `preview_*` 等（15 文件） | `+2208 / -44` |
| 音频求值 / 票据 / IPC / Worker 池 | `quercus-render/src/eval/{audio.rs,tests.rs}` (`+1328/-54`), `procpool/{.rs,tests.rs}` (`+239/-14`), `ipc/{.rs,tests.rs}` (`+221/-1`), `ticket/{.rs,tests.rs}` (`+124`), examples & tests（15 文件） | `+1921 / -69` |
| Rust SDK 与音频 E2E | `quercus-engine-rs/tests/audio_e2e.rs` (`+457/-35`), `edit/*` (`+223/-6`), `editor/{audio,params}.rs` (`+148/-11`)（7 文件） | `+828 / -52` |
| 节点模型与 `.ove` 序列化 | `quercus-node/src/block/{.rs,tests.rs}` (`+353/-12`), `keyframe.rs` (`+144/-5`), `serializer.rs` (`+86/-59`)（4 文件） | `+583 / -76` |
| 任务、API 文档与生成器 | `quercus-task/src/render.rs` (`+2`), `docs/c-api/reference.md` (`+18/-8`), `tooling/gen_c_api_docs.py` (`+1/-1`)（3 文件） | `+21 / -9` |

---

## 四、测试与验证证据

- `python tooling/gen_c_header.py --check` & `python tooling/gen_c_api_docs.py --check`（`757` functions）：通过
- `clang -std=c11 -Wall -Wextra -Werror` & `clang++ -std=c++17 -Wall -Wextra -Werror` 头文件语法检查：通过
- `DOCS_RS=1 cargo doc`（`quercus-engine-rs` & `quercus-engine`）：通过
- `cargo test --workspace --all-targets --no-run`：通过
- `cargo test -p quercus-node -- --test-threads=1`：`838 passed; 0 failed`（1 项既有忽略 C++ golden fixture）
- `cargo test -p quercus-render --lib -- --test-threads=1`：`352 passed; 0 failed`
- `cargo test -p quercus-engine --lib -- --test-threads=1`：`359 passed; 0 failed`
- `cargo test -p quercus-engine-rs -- --test-threads=1`：`141` lib + `10` `audio_e2e` 全通过
- `cargo test -p quercus-task --lib -- --test-threads=1`：`50 passed; 0 failed`
