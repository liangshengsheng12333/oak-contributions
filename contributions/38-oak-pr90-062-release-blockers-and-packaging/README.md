# Oak Editor PR #90: Fix 0.6.2 Release Blockers (Locate Media Crash, AI Limits/Layout, Reversed Edits & CD Packaging)

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)（目标分支 `release/v0.6`）
- **关联引擎 PR**：[quercus-engine PR #78](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/78)（`PrecisionEdit.cs` 与引擎 `media_in_for_range` 契约对齐）
- **提交 PR**：[oak-editor PR #90](https://github.com/OakVideoEditorCommunity/oak-editor/pull/90)（✅ 已合并于 `2026-12-28` UTC / 北京时间 `2026-12-29 00:33`，merge commit `83162ba3d`）
- **改动规模**：`19 files changed, +569 / -150`
- **提交 Commits**：
  - `dd1641e5f` `Fix AI endpoint/history guard, AI context layout, off-grid copy, and reversed precision edit`
  - `ef0ec1dd4` `Fix Locate Media crash on local SQLite libraries and unsaved copies`
  - `18a1d8e48` `Exclude Windows PDBs and align Debian/openKylin CD packaging`
  - `c5f3f1084` `Update Windows installer script test and install openKylin speech bridge`
- **补丁文件**：[oak-062-release-blockers-and-packaging.patch](oak-062-release-blockers-and-packaging.patch)

---

## 一、背景与动机

在 `0.6.2`（`release/v0.6`）发版实测中，暴露出四类阻断级缺陷：本地 SQLite 媒体库与未保存副本执行“定位媒体（Locate Media）”直接触发异常崩溃、超长 AI Endpoint 触发 NativeAOT `0xC0000409` 快速失败与展开上下文裁剪按钮、倒放片段精密修剪与 `quercus-engine#78` 出现双重 `media_in` 偏移，以及 Windows 安装包误打入 `~216 MiB` 未压缩 PDB、openKylin `.deb` 缺少 `quercus-speech` 桥接库与合规元数据。本 PR 一次性收口上述全部发版阻塞项。

---

## 二、核心改动

1. **Locate Media 存储生命周期与防崩溃加固（`MediaPaths.cs`、`ProjectDocument.cs`、`ProjectSettings.cs`、`MediaPathsTests.cs`）**
   - `ProjectDocument.RelocatePathPrefix` 改为修改前调用 `EnsureChangeAllowed()`、成功后才调用 `RecordChange()`，正确递增 `Revision` 以触发 `LibraryAutosave` 检查点。
   - 新增 `MediaPaths.RelocationMode` 显式拆分 4 种存储模式：`PathMapping`（远程 PostgreSQL）、`LibraryCommit`（本地 SQLite，先排空 OpenFX 预览再 `await SaveLive()`）、`SaveCopy`（已保存 `.ove`）与 `WorkingCopyOnly`（未保存副本更新内存路径并提示另存，不再抛出 `"Save a new copy first"`）。
   - 在 `ProjectSettings.LocateMedia` 增加防重入锁、跨 `await` 的 `windowClosed || document == null` 守卫及完整异常捕获，避免 `async void` 事件处理器直接击穿进程。
2. **AI 凭据/历史防崩溃、上下文布局修复、离格剪贴板保护与倒放精密编辑对齐（`AiSettings.cs`、`Assistant*.cs`、`WorkspaceChecks.cs`、`MenuEdits.cs`、`PrecisionEdit.cs`）**
   - 在 `Assistant.ResolveEndpoint` 强制校验 `AbsoluteUri <= 16 KiB` UTF-8 字节上限，在 `AiSettingsStore.Save` 落盘前校验序列化 JSON `<= 64 KiB`，并在 `ShowChatHistory` / `RestoreLatestAsync` 兜底捕获历史读写异常。
   - 将 `modeToggles`、`generationDestination`、`contextToggle` 移出上下文 `ScrollViewer` 固定显示，消除展开上下文时 `Autonomous edit` 被裁剪的问题，并补齐 `WorkspaceChecks.cs` 布局断言。
   - 配套 `quercus-engine#78` 在 `PrecisionEdit.cs` 中对倒放尾裁/左滚/左滑改用 `TailOffset` 前置检查，并将倒放 Ripple Head 调整为 `RippleTrimClip -> SlipClip`，消除双重偏移与负 `media_in`；在 `MenuEdits.cs` 恢复 Copy/Duplicate/Nest 的 `IntegralSelection` 校验同时保持拖拽移动支持分数帧。
3. **Windows 安装包瘦身与 Debian/openKylin CD 打包对齐（`dotnet/package/windows/{make,test}.sh`、`tooling/package/build-deb.sh`、`.github/workflows/cd.yml`）**
   - `windows/make.sh` 使用 `mktemp -d` + `trap` 隔离暂存目录，跳过并校验排除 `*.[Pp][Dd][Bb]`（移除约 `216 MiB` 未压缩符号文件），同步更新 `windows/test.sh`。
   - `.github/workflows/cd.yml` 在 `openkylin` 任务完整构建、测试并 `cmake --install` 激活 `INSTALL_RPATH "$ORIGIN"` 安装 `quercus-speech`，增加打包后自动化断言（`copyright`、`md5sums`、`Conflicts/Replaces`、`libquercus_speech.so`、`libggml0-backend-vulkan`）。
   - `build-deb.sh` 打包 `libquercus_speech.so`、对原生 Rust/C++ 二进制执行 `strip --strip-unneeded`、去重合并 `dpkg-shlibdeps` 与运行时 `dlopen` 依赖、补齐 `Conflicts/Replaces: oak-editor-nativeaot` / `DEBIAN/md5sums` / `copyright` / `Installed-Size` / `Homepage` / `512x512` 图标，清理废弃 `/usr/share/oak` 目录并将失效的 `libggml-vulkan` 修正为 `libggml0-backend-vulkan`。

---

## 三、验证证据

- 本地验证：`bash dotnet/package/windows/test.sh`（`exit 0`）、`bash -n` 校验全部 `.sh` 与 `cd.yml` 脚本步骤（`exit 0`）、`yaml.safe_load` 校验 `.github/workflows/cd.yml`、`git diff --check` 与纯 LF 行尾检查全部通过。
- 上游 GitHub Actions 全平台 CI（`.NET` 构建与单元测试、`WorkspaceChecks`、Windows NSIS 打包与 openKylin/Debian `.deb` 构建）验证通过并合入 `release/v0.6`。
