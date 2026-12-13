# Issue #72: Export Dialog: Restore Video Quality Control (CRF / CQP)

- **所属仓库**：[OakVideoEditorCommunity/oak](https://github.com/OakVideoEditorCommunity/oak)
- **关联 Issue / 联动 PR**：[Oak #72](https://github.com/OakVideoEditorCommunity/oak/issues/72) · 引擎前置 [quercus-engine PR #26](../04-quercus-pr26-video-rate-control/README.md)
- **提交 PR**：[PR #96](https://github.com/OakVideoEditorCommunity/oak/pull/96)（已于 `2026-11-30` 合入）
- **改动规模**：`15 files changed, +475 / -29`
- **提交 Commit**：
  - `4c558a73d` `feat(export): restore video quality control (CRF/CQP) in export dialog (#72)`
  - `8b45bf958` `chore(deps): bump quercus-engine submodule for video rate control`
- **补丁文件**：[export-video-quality-ui.patch](export-video-quality-ui.patch)

---

## 一、背景与动机

在 `quercus-engine#26` 完成引擎侧 CRF / CQP 码率控制与 FFmpeg 映射后，本 PR 在 Oak 桌面端导出对话框中完整恢复视频质量控制交互、按编码器能力动态约束参数范围、多语言本地化以及无头 GPUI 交互回归测试，并同步推进 `quercus-engine` submodule 指针。

---

## 二、核心实现细节

1. **导出配置与引擎参数转发（`crates/oak-app/src/oakui/{engine,renderops}.rs`）**
   - 在 `ExportSettings` 中新增 `rate_control: i32`（`0` = Bitrate、`1` = CRF、`2` = CQP）与 `video_quality: i32`（默认 `23`）。
   - 在 `encoding_params_with_settings` 中将 `video_rate_control` 与 `video_quality` 透传至引擎 `EncodingParams`。
2. **导出对话框交互与动态范围约束（`crates/oak-app/src/dialogs/{export.rs,../dialogs.rs}`, `controls.rs`）**
   - 新增码率控制模式下拉框（`Bitrate` / `CRF` / `CQP`）与质量 `SpinBox`，通过新增的 `SpinBox::set_model` 实现按编码器动态更新数值上下界（H.264/H.265 为 `0..=51`，AV1 为 `0..=63`）。
   - 根据所选模式条件渲染目标码率输入框或质量输入框（附带合法范围提示）。
   - 持久化 `video_codec` 与 `rate_control` 的 `ComboBoxEvent::Selected` 订阅；切换至不支持 CRF/CQP 的编码器（如 ProRes、DNxHD、CineForm、MPEG-2）时自动回退至 `Bitrate` 模式。
3. **8 语言完整本地化（`assets/i18n/{de,en-US,es,fr,ja,pt,ru,zh-CN}.yaml`）**
   - 补齐 `export.rate_control`、`export.rate_control.{bitrate,crf,cqp}`、`export.quality` 词条。
4. **端到端 UI 与参数透传测试（`dialogs/tests.rs`、`renderops.rs`）**
   - 新增 `encoding_params_with_settings_forwards_rate_control_and_quality` 验证 Bitrate/CRF/CQP 与 AV1 `0..=63` 透传。
   - 新增 `export_dialog_rate_control_and_quality_control` 与 `export_codec_quality_capabilities_and_bounds`，驱动真实 `ComboBoxEvent::Selected` 事件、`SpinBox` 钳位及无头 GPUI 渲染。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `crates/oak-app/src/dialogs/export.rs` | `+156 / -27` |
| `crates/oak-app/src/dialogs/tests.rs` | `+170 / -0` |
| `crates/oak-app/src/oakui/renderops.rs` | `+86 / -0` |
| `crates/oak-app/src/oakui/component/controls.rs` | `+11 / -0` |
| `crates/oak-app/src/oakui/engine.rs` | `+7 / -0` |
| `crates/oak-app/src/dialogs.rs` | `+4 / -1` |
| `assets/i18n/{de,en-US,es,fr,ja,pt,ru,zh-CN}.yaml`（8 文件） | 每文件 `+5 / -0` |
| `quercus-engine`（submodule 指针更新） | `+1 / -1` |

---

## 四、测试与验证证据

- `cargo fmt --manifest-path oak/Cargo.toml --all -- --check`：通过
- `cargo test -p oak-app --lib renderops::tests`：`3/3` 通过
- `cargo test -p oak-app --lib export_dialog export_codec_quality i18n`：`16/16` 通过
- `cargo check -p oak-cli`：通过
- GitHub Actions 跨平台全量 CI：通过
