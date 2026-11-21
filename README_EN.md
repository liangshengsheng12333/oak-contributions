# Oak Video Editor (openKylin SIG 163) Contributions & Patches

[中文说明](README.md) | [English]

[![Oak Upstream](https://img.shields.io/badge/Upstream-OakVideoEditorCommunity%2Foak-blue)](https://github.com/OakVideoEditorCommunity/oak)
[![Rust](https://img.shields.io/badge/Rust-1.85%2B-orange?logo=rust)](https://www.rust-lang.org/)
[![License](https://img.shields.io/badge/License-GPL--3.0-green.svg)](https://www.gnu.org/licenses/gpl-3.0)

A personal archive of contributions, bug fixes, standalone patches, and unit test implementations for [Oak Video Editor](https://github.com/OakVideoEditorCommunity/oak) (openKylin SIG 163).

---

## 📌 Contribution Tracker

| Index | Target Issue | Pull Request | Component | Description | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **01** | [#83 Scopes: handle NaN and infinite samples safely](https://github.com/OakVideoEditorCommunity/oak/issues/83) | [PR #89](https://github.com/OakVideoEditorCommunity/oak/pull/89) | `oak-app::scopes::math` | Added non-finite (`NaN`, `±Inf`) float defenses across 5 scope math functions; addressed `.clamp()` bypass under IEEE 754; added 4 boundary unit tests (10/10 passed). | ✅ Merged |
| **02** | [#82 Waveform: compute luma envelopes by image X column](https://github.com/OakVideoEditorCommunity/oak/issues/82) | [PR #93](https://github.com/OakVideoEditorCommunity/oak/pull/93) | `oak-app::scopes` & `program_viewer` | Fixed waveform luma aggregation to group vertically by image X column instead of 1D row slices; used `u128` overflow-safe range mapping and cache-friendly row-major scanning; propagated dimensions through `ScopeData` & `LumaDataSource` with 10 table-driven tests (15/15 passed). | ✅ Merged |

---

## 📁 Directory Structure

```text
oak-contributions/
├── README.md                           # Main Chinese documentation & tracker
├── README_EN.md                        # English documentation
└── contributions/                      # Contribution details
    ├── 01-issue-83-scopes-nan-inf/     # Issue #83: Non-finite sample safety
    │   ├── README.md                   # Technical breakdown & test notes
    │   ├── 课堂笔记_IEEE754与示波器数学防御.md # In-depth study notes (Markdown)
    │   ├── 课堂笔记_IEEE754与示波器数学防御.pdf # Typeset study notes archive (A4 PDF)
    │   ├── math.rs                     # Updated implementation & unit tests
    │   └── scopes-nan-inf.patch        # Standalone Git patch
    └── 02-issue-82-waveform-x-column/  # Issue #82: 2D waveform X-column envelopes
        ├── README.md                   # Technical breakdown & test notes
        ├── 课堂笔记_二维图像坐标映射与波形图X列包络算法.md # In-depth study notes (Markdown)
        ├── 课堂笔记_二维图像坐标映射与波形图X列包络算法.pdf # Typeset study notes archive (A4 PDF)
        ├── math.rs                     # Updated implementation & table-driven tests
        └── waveform-x-column.patch     # Standalone Git patch
```

---

## 🔗 References

- **Upstream Repository**: [OakVideoEditorCommunity/oak](https://github.com/OakVideoEditorCommunity/oak)
- **openKylin SIG 163**: [OakVideoEditor SIG Detail](https://www.openkylin.top/sig/sig_detail.html?sig_id=163)
- **Maintainer**: [@liangshengsheng12333](https://github.com/liangshengsheng12333)
