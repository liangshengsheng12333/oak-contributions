# Quercus PR #56: Lightweight PR Preflight CI Workflow

- **所属仓库**：[OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **提交 PR**：[quercus-engine PR #56](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/56)（已于 `2026-12-13` 合入）
- **改动规模**：`1 file changed, +308 / -0`
- **提交 Commit**：`8126dfd9a` `ci: add lightweight PR preflight workflow`（合并提交 `a8a0159c`）
- **联动 PR**：应用仓对称实现 [oak-editor PR #5](../14-oak-pr5-ci-pr-preflight/README.md)
- **补丁文件**：[ci-pr-preflight.patch](ci-pr-preflight.patch)

---

## 一、背景与动机

`quercus-engine` 的全量多平台 CI（Linux / macOS / Windows 编译与测试矩阵）耗时较长，若 PR 仅因 C ABI 头文件漂移、C/C++ 头文件语法错误或新增代码格式问题导致失败，贡献者往往需要等待很久才能获得反馈。本 PR 新增轻量级 `.github/workflows/pr-preflight.yml`（`Early PR checks`），与完整 `ci.yml` 并行运行，实现秒级前置门禁。

---

## 二、核心设计与实现细节

1. **C ABI 头文件与文档漂移检查（阻断）**
   - 直接运行 `tooling/gen_c_header.py --check` 与 `tooling/gen_c_api_docs.py --check`，无需等待完整 Rust/FFmpeg 编译即可拦截生成物未同步问题。
2. **C11 / C++17 头文件语法检查（阻断）**
   - 复用 Linux CI 的 `-fsyntax-only` 校验对 `examples/c/hello.c` 进行快速验证，确保导出 C 头文件在 C11 与 C++17 编译器下均合法。
3. **基线感知的增量 `rustfmt` 检查**
   - 自动解析各 crate 的 Rust edition（2021 / 2024），并传入 `--config skip_children=true` 避免连带检查未改动子模块；
   - 对新增或基线原本干净的 `.rs` 文件严格阻断格式回归；对基线已存在历史格式债的文件仅输出非阻断提示，避免业务 PR 混入无关格式化 diff。
4. **`Signed-off-by` DCO 提示（非阻断）与最小权限安全**
   - 通过 Git 原生 trailer 解析非 merge commit 的 `Signed-off-by` 并在 Job Summary 输出提示（对齐 `CLA.md`）。
   - 工作流严格限定最小 `contents: read` 权限与 `persist-credentials: false`。

---

## 三、改动文件清单

| 文件路径 | 变更统计 |
| :--- | :---: |
| `.github/workflows/pr-preflight.yml`（新增） | `+308 / -0` |

---

## 四、验证与落地情况

- 本地针对 `quercus-engine` 与合成 Git 边界用例完成验证，合入后即作为 `quercus-engine` 常驻前置门禁服务后续全部 PR（含 `#59`、`#60`、`#61`、`#64` 及社区 OpenFX PR）。
