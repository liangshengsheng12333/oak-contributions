# Quercus PR #82: Preserve Relative Lane Offsets When Retargeting Multi-Track Paste

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **提交 PR**：[quercus-engine PR #82](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/82)（✅ 已合并于 `2026-12-25` UTC / 北京时间 `2026-12-25 13:43`，merge commit `a11d42a28`）
- **改动规模**：`3 files changed, +196 / -23`
- **提交 Commit**：
  - `0e945f2bb` `Preserve relative lane offsets when retargeting multi-track paste`
- **补丁文件**：[multitrack-paste-lane-offsets.patch](multitrack-paste-lane-offsets.patch)

---

## 一、背景与动机

此前在执行带目标音轨/视频轨重定向的粘贴（普通粘贴、插入粘贴及剪切后粘贴）时，`retarget_clipboard` 会把剪贴板中同一媒体类型的所有片段全部压平到同一个 `track_index`，导致多轨复制的后续轨道片段静默覆盖前面轨道的片段，同时非法非零 `target_track` 标识会在分发层静默回退为 `NodeId::INVALID`。

---

## 二、核心改动

1. **保持多轨相对轨道偏移与前置原子校验（`crates/quercus-engine/src/editor_commands/edit_menu.rs`）**
   - 在 `retarget_clipboard` 中以剪贴板内同类型最低源轨 `min_index` 锚定到目标轨道 `target_index`，按 `target_index + (item.track_index - min_index)` 保留原有相对轨距；其他媒体类型与会话剪贴板原件保持不变。
   - 在粘贴命令实际执行前校验目标轨道以及每一条平移后的目标子轨均存在、未溢出且未锁定，彻底避免下游 `.min(last)` 静默钳位导致多轨碰撞。
2. **拒绝非法目标轨道标识（`crates/quercus-engine/src/editor_dispatch/execute.rs`）**
   - 将非零但无效的 `target_track` 直接报错拒绝，不再静默降级为 `NodeId::INVALID`。
3. **多轨粘贴回归测试矩阵（`crates/quercus-engine/src/editor_commands/tests/edit_menu.rs`）**
   - 新增 `+155` 行回归测试，覆盖多轨普通粘贴与插入粘贴、撤销/重做、目标轨道数不足、次级目标轨道锁定、索引溢出及侧链路由保护场景。

---

## 三、验证证据

- `rustfmt --edition 2024 --check`（改动文件）：通过
- `python tooling/gen_c_header.py --check` & `python tooling/gen_c_api_docs.py --check`：通过
- `cargo test --workspace --no-run`：通过
- `cargo test -p quercus-engine --lib editor_commands::tests::edit_menu -- --test-threads=1`：`11 passed, 0 failed`
- `cargo test -p quercus-engine-rs --lib edit:: -- --test-threads=1`：`5 passed, 0 failed`
