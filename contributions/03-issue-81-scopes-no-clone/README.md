# Issue #81: Scopes: avoid cloning full-frame samples on draw

- **所属仓库**：[OakVideoEditorCommunity/oak](https://github.com/OakVideoEditorCommunity/oak)
- **关联 Issue**：[Oak #81](https://github.com/OakVideoEditorCommunity/oak/issues/81)
- **提交 PR**：[PR #95](https://github.com/OakVideoEditorCommunity/oak/pull/95)（已于 `2026-11-24` 合入）
- **改动规模**：`3 files changed, +66 / -23`
- **提交 Commit**：
  - `c511afdad` `perf(scopes): avoid cloning full-frame samples on draw (#81)`
  - `0b63c6e28` `test(scopes): read mock sources via Host widget entities`
- **补丁文件**：[scopes-no-clone.patch](scopes-no-clone.patch)

---

## 一、性能瓶颈与根因分析

原示波器渲染管线存在两层不必要的全帧数据拷贝：

1. **数据源 Trait 强制返回拥有权 `Vec`**：`LumaDataSource::luma_samples(&self)` 与 `ChromaDataSource::chroma_samples(&self)` 签名返回 `Vec<f32>` / `Vec<(f32, f32)>`，导致每次 `Histogram::bins`、`Waveform::envelope`、`Vectorscope::points` 绘制读取样本时都触发整帧 `clone()`。
2. **`ScopeState` 更新时重复深拷贝**：`ProgramViewerPanel` 中的 `ScopeState` 直接持有 `Vec` 字段，在接收到引擎传来的 `ScopeData`（内部已是 `Arc<Vec<_>>`）时仍执行 `(*scope.luma).clone()` 与 `(*scope.chroma).clone()`。

对于 4K（3840×2160 ≈ 829 万像素）视频帧，单帧亮度与色度数组就达数十 MB；播放及暂停重绘路径上的反复全帧克隆会造成明显的堆内存抖动与主线程掉帧。

---

## 二、零拷贝重构方案

1. **Trait 接口改为借用切片（`crates/oak-app/src/widgets/scopes/mod.rs`）**
   - 将 `LumaDataSource::luma_samples(&self)` 改为返回 `&[f32]`，`ChromaDataSource::chroma_samples(&self)` 改为返回 `&[(f32, f32)]`。
   - 同步更新 `Histogram::bins`、`Waveform::envelope`、`Vectorscope::points` 以及 `MockLuma` / `MockChroma` 测试数据源，直接借用底层切片计算。
   - 在 `scopes_render_from_mock_data` 测试中通过 Host widget entities 读取数据源，并以 `std::ptr::eq` 断言返回切片地址与原始缓冲区完全一致。
2. **`ScopeState` 直接共享 `Arc` 句柄（`crates/oak-app/src/panels/program_viewer.rs`）**
   - 将 `ScopeState` 的 `luma` / `chroma` 字段类型改为 `Arc<Vec<f32>>` / `Arc<Vec<(f32, f32)>>`，刷新帧数据时仅增加引用计数（`Arc::clone`），不再深拷贝像素缓冲区。
   - 在 `LumaDataSource` / `ChromaDataSource` 实现中直接返回 `&self.luma` / `&self.chroma`，实现播放更新与暂停重绘全程零全帧拷贝。
3. **指针级复用断言（`crates/oak-app/src/panels/program_viewer/tests.rs`）**
   - 扩展 `scopes_tab_renders_from_the_current_frame`，断言 `ScopeState` 与引擎 `ScopeData` 满足 `Arc::ptr_eq`，校验切片 `ptr::eq` 身份一致，并验证暂停态多次重绘复用同一块底层缓冲区。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `crates/oak-app/src/widgets/scopes/mod.rs` | `+17 / -10` |
| `crates/oak-app/src/panels/program_viewer.rs` | `+13 / -12` |
| `crates/oak-app/src/panels/program_viewer/tests.rs` | `+36 / -1` |

---

## 四、测试与验证证据

- `rustfmt --edition 2024 --check`（全部改动文件）：通过
- `python tooling/check_sdk_consumers.py`：通过
- `rustc --edition 2024 --test crates/oak-app/src/widgets/scopes/math.rs`：`10/10` 通过
- GitHub Actions 跨平台全量 `cargo test` CI：全部通过
