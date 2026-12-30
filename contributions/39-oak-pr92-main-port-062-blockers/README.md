# Oak Editor PR #92: Forward-Port 0.6.2 Locate Media Persistence, Windows PDB Exclusion & Debian/openKylin CD Packaging to `main`

- **所属仓库**：[OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)（目标分支 `main`）
- **上游来源 PR**：[oak-editor PR #90](https://github.com/OakVideoEditorCommunity/oak-editor/pull/90)（前向移植 `release/v0.6` 中尚未合入 `main` 的 3 组修复；`#67` 改动此前已通过 `e6e8fcd89` 集成至 `main`）
- **提交 PR**：[oak-editor PR #92](https://github.com/OakVideoEditorCommunity/oak-editor/pull/92)（✅ 已合并于 `2026-12-29` UTC / 北京时间 `2026-12-30 00:31`，merge commit `500bd8b8a`）
- **改动规模**：`8 files changed, +323 / -46`
- **提交 Commits**：
  - `d2f5bb884` `Fix Locate Media persistence on local SQLite libraries and unsaved copies`
  - `03406e153` `Exclude Windows PDBs and align Debian/openKylin CD packaging`
- **补丁文件**：[oak-main-port-062-blockers.patch](oak-main-port-062-blockers.patch)

---

## 一、背景与动机

`oak-editor#90` 合入 `release/v0.6` 清零 `0.6.2` 发版阻塞后，`main` 分支（`0.7.0-rc1`）仍缺少其中三项关键修复：本地 SQLite 媒体库与未保存副本的 Locate Media 持久化及异常防崩溃、Windows NSIS 安装包剔除 `.pdb` 调试符号，以及 openKylin / Debian `.deb` 打包与 `quercus-speech` 集成加固。本 PR 在保留 `main` 分支既有 `folderId`/`fileId`、`MissingCompositionMedia` 合成媒体重定位流程与 `0.7.0-rc1` 版本号的前提下，完成上述三项修复的前向移植。

---

## 二、核心改动

1. **Locate Media 持久化路由与防重入/异常处理（`MediaPaths.cs`、`ProjectDocument.cs`、`ProjectSettings.cs`、`MediaPathsTests.cs`）**
   - 在 `dotnet/Oak.Application/MediaPaths.cs` 新增 `MediaRelocationMode` 与 `MediaPaths.RelocationMode(...)`，并在 `dotnet/Oak.UnitTests/MediaPathsTests.cs` 补齐单元测试。
   - 更新 `ProjectDocument.RelocatePathPrefix` 调用 `EnsureChangeAllowed()` 与 `RecordChange()`，保证文档修订号与自动保存监听保持一致。
   - 为 `ProjectSettings` 的 Locate Media 按钮与 `LocateMedia(...)` 增加重入锁、窗口关闭/文档失效守卫与界面可见异常提示，按 `PathMapping`、`LibraryCommit`（`SaveLive()`）、`SaveCopy`（`document.Save()`）与 `WorkingCopyOnly`（非抛出提示）分流持久化，同时完整保留 `main` 的 `MediaBrowser`/`ProjectBin` 单文件/目录选择及 `MissingCompositionMedia` 流程。
2. **Windows NSIS 安装包排除 `.pdb`（`dotnet/package/windows/make.sh`、`dotnet/package/windows/test.sh`）**
   - 在 `make.sh` 跳过 `*.pdb` / `*.PDB` 并断言暂存目录零 PDB 残留，在 `test.sh` 补齐对应回归断言，同时保持 `main` 的 `0.7.0-rc1` 版本元数据不变。
3. **Debian / openKylin CD 打包与 `quercus-speech` 集成对齐（`.github/workflows/cd.yml`、`tooling/package/build-deb.sh`）**
   - 在 `.github/workflows/cd.yml` 的 `openkylin` 任务构建、测试并 `cmake --install` `quercus-speech`，打包后自动校验 `.deb` 元数据与内容。
   - 同步加固 `tooling/package/build-deb.sh`：`libquercus_speech.so` 打包、原生二进制 `strip`、单次调用 `dpkg-shlibdeps` + `dlopen` 运行时依赖合并、补齐 `copyright`、`DEBIAN/md5sums`、`Installed-Size`、`Homepage`、维护者邮箱、`Conflicts`/`Replaces: oak-editor-nativeaot`、`assets/app-icon.png` 回退、移除废弃 `/usr/share/oak/{i18n,icons}`，以及 `libggml0-backend-vulkan` Recommends。

---

## 三、验证证据

- 本地验证：`bash dotnet/package/windows/test.sh`（`exit 0`）、`bash -n` 校验全部修改脚本及 `cd.yml` shell 步骤、`yaml.safe_load` 校验 `.github/workflows/cd.yml`、全文件 LF 换行校验及 `git diff --check upstream/main..HEAD` 全部通过。
- 上游 GitHub Actions 全平台托管 CI（`.NET` 构建、单元测试、Windows/Linux 打包脚本校验）验证通过并合入 `main`。
