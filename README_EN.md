# Oak Video Editor (openKylin SIG 163) Contributions & Patches

[中文说明](README.md) | [English]

[![Oak Editor](https://img.shields.io/badge/App-OakVideoEditorCommunity%2Foak--editor-blue)](https://github.com/OakVideoEditorCommunity/oak-editor)
[![Quercus Engine](https://img.shields.io/badge/Engine-OakVideoEditorCommunity%2Fquercus--engine-teal)](https://github.com/OakVideoEditorCommunity/quercus-engine)
[![Rust](https://img.shields.io/badge/Rust-1.85%2B-orange?logo=rust)](https://www.rust-lang.org/)
[![License](https://img.shields.io/badge/License-GPL--3.0-green.svg)](https://www.gnu.org/licenses/gpl-3.0)

A personal engineering archive of contributions, standalone Git patches, technical write-ups, roadmap proposals, and code reviews for **[Oak Video Editor](https://github.com/OakVideoEditorCommunity/oak-editor)** and its core engine **[Quercus Engine](https://github.com/OakVideoEditorCommunity/quercus-engine)** (openKylin SIG 163).

> **Repository Migration Note**: In `2026-12`, the upstream application repository moved from [`OakVideoEditorCommunity/oak`](https://github.com/OakVideoEditorCommunity/oak) to [`OakVideoEditorCommunity/oak-editor`](https://github.com/OakVideoEditorCommunity/oak-editor). Previously merged PRs retain their original links; open PRs `#103` and `#104` were migrated to `oak-editor` as `#3` and `#4`.

---

## 📊 Overview

- **Community Role**: Organization Member (`OakVideoEditorCommunity`)
- **Code Contributions (12 PRs)**: **10 Merged** + **2 Open** across both the application (`oak` / `oak-editor`, 8 PRs) and core engine (`quercus-engine`, 4 PRs), totaling **`+11,776 / -1,565`** lines changed (`+10,050 / -926` merged).
- **Four Engineering Tracks**:
  1. **Video Scopes Math & Zero-Copy Optimization** (IEEE 754 non-finite safety, 2D X-column waveform envelopes, `Arc` zero-clone draw path)
  2. **End-to-End Video Export Quality Control (CRF / CQP)** (FFmpeg software/hardware rate-control mapping in `quercus-engine` + dynamic export dialog UI & 8-locale i18n in `oak`)
  3. **Full-Stack OpenFX Ordinary Parameter Keyframes** (`OfxParameterSuiteV1` C ABI fixes, cross-process IPC snapshot evaluation + Effects panel curve drawer & single-step undo)
  4. **Professional Audio Pipeline & Mixing UX** (dBFS meter scale & peak readout, full-stack track Solo/Mute semantics, deterministic E2E audio regression suite fixing 3 export/resampling bugs, full master-bus effect chain UI)
- **Community Planning & Reviews**: Authored **10** structured audio architecture & roadmap issues (2 already closed by self-implemented PRs) and reviewed **5** core community PRs (OpenFX ABI/CUDA/animation suites and AI agent tooling).

---

## 📌 Contribution Tracker

| Index | Repo | Target Issue | Pull Request | Component | Highlights | Diff Stats | Status |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **[01](contributions/01-issue-83-scopes-nan-inf/README.md)** | `oak` | [#83](https://github.com/OakVideoEditorCommunity/oak/issues/83) | [PR #89](https://github.com/OakVideoEditorCommunity/oak/pull/89) | `oak-app::scopes::math` | Added `is_finite()` defenses across 5 scope math functions to block IEEE 754 `NaN` `.clamp()` bypass and `+Inf` peak lockup; added 4 boundary unit tests (10/10 passed). | `+67 / -4` | ✅ Merged (`2026-11-17`) |
| **[02](contributions/02-issue-82-waveform-x-column/README.md)** | `oak` | [#82](https://github.com/OakVideoEditorCommunity/oak/issues/82) | [PR #93](https://github.com/OakVideoEditorCommunity/oak/pull/93) | `oak-app::scopes` & `program_viewer` | Fixed waveform luma aggregation to group by image X column instead of 1D row slices; added `u128` overflow-safe range mapping, row-major cache-friendly scanning, and 10 table-driven tests (15/15 passed). | `+270 / -53` | ✅ Merged (`2026-11-20`) |
| **[03](contributions/03-issue-81-scopes-no-clone/README.md)** | `oak` | [#81](https://github.com/OakVideoEditorCommunity/oak/issues/81) | [PR #95](https://github.com/OakVideoEditorCommunity/oak/pull/95) | `oak-app::scopes` & `program_viewer` | Switched scope data source traits to borrowed slices and shared `Arc<Vec<_>>` in `ScopeState`, eliminating full-frame copies on draw and paused redraws with `Arc::ptr_eq` / `ptr::eq` assertions. | `+66 / -23` | ✅ Merged (`2026-11-24`) |
| **[04](contributions/04-quercus-pr26-video-rate-control/README.md)** | `quercus-engine` | Refs [oak#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [PR #26](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/26) | `quercus-codec` / `task` / `engine` | Tail-appended backward-compatible `VideoRateControl` (Bitrate/CRF/CQP) and `video_quality` across C ABI/XML/SDK; mapped options across x264/x265/SVT-AV1/aom/NVENC/QSV/AMF/VideoToolbox with safe fallback. | `+737 / -11` | ✅ Merged (`2026-11-27`) |
| **[05](contributions/05-quercus-pr28-ofx-param-keyframes/README.md)** | `quercus-engine` | [#6](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/6) | [PR #28](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/28) | `quercus-ofx-plugin` / `render` / `undo` | Fixed `OfxParameterSuiteV1` C ABI signatures and C shim; bridged ordinary animatable params to `NodeCore::KeyframeTrack`, added grouped pre-executed undo, and propagated keyframe snapshots over render IPC. | `+1994 / -296` | ✅ Merged (`2026-11-28`) |
| **[06](contributions/06-issue-72-export-video-quality-ui/README.md)** | `oak` | [#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [PR #96](https://github.com/OakVideoEditorCommunity/oak/pull/96) | `oak-app::dialogs::export` & `i18n` | Restored Bitrate/CRF/CQP selector and dynamic-bounds Quality `SpinBox` (H.264/265 `0..=51`, AV1 `0..=63`, automatic Bitrate fallback for unsupported codecs), 8-locale i18n, and headless GPUI tests. | `+475 / -29` | ✅ Merged (`2026-11-30`) |
| **[07](contributions/07-issue-85-audio-meter-db-scale/README.md)** | `oak` | [#85](https://github.com/OakVideoEditorCommunity/oak/issues/85) | [PR #102](https://github.com/OakVideoEditorCommunity/oak/pull/102) | `oak-app::widgets::audio_meter` | Added reusable dBFS conversion/formatting helpers, priority-ordered non-overlapping scale ticks (horizontal & 26px vertical), and clipping-aware numeric peak readouts with 7 GPUI tests. | `+727 / -30` | ✅ Merged (`2026-12-05`) |
| **[08](contributions/08-issue-88-ofx-param-keyframes-ui/README.md)** | `oak` | [#88](https://github.com/OakVideoEditorCommunity/oak/issues/88) | [PR #98](https://github.com/OakVideoEditorCommunity/oak/pull/98) | `oak-app::panels::ofx_params` & `curve_editor` | Exposed ordinary parameter `[<][◆][>]` keyframe controls and inline `Hold/Linear/Bezier` curve drawer in Effects panel with playback active-edit protection, single-step undo, and `.ove` persistence tests (51 tests). | `+4129 / -390` | ✅ Merged (`2026-12-05`) |
| **[09](contributions/09-quercus-pr52-audio-track-solo/README.md)** | `quercus-engine` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | [PR #52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52) | `quercus-node` / `task` / `engine` | Added per-track `solo` state, `.ove` XML persistence, undoable `SetTrackSolo` C ABI/SDK command, and unified NLE solo/mute precedence across preview, offline audio render, and export. | `+734 / -24` | ✅ Merged (`2026-12-05`) |
| **[10](contributions/10-quercus-pr53-audio-e2e-regression/README.md)** | `quercus-engine` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | [PR #53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53) | `quercus-engine-rs` / `codec` / `task` | Built 6 deterministic Phase-1 E2E audio regression tests and fixed 3 surfaced bugs: export rate/layout override forwarding, `AV_CHANNEL_ORDER_UNSPEC` mono decode, and chunked resampler continuity/EOF flush. | `+851 / -66` | ✅ Merged (`2026-12-05`) |
| **[11](contributions/11-issue-100-timeline-audio-solo-ui/README.md)** | `oak-editor` | [oak#100](https://github.com/OakVideoEditorCommunity/oak/issues/100) | [PR #3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)<br>*(was [oak#103](https://github.com/OakVideoEditorCommunity/oak/pull/103))* | `oak-app::widgets::timeline` & `oakui::real` | Bumped `quercus-engine` to `10295ee`, wired timeline `"S"` toggle to undoable `SetTrackSolo`, added `reset_program_audio` channel rotation to drop stale mixes, and dimmed unsoloed audio tracks. | `+671 / -397` | 🔄 Open |
| **[12](contributions/12-issue-99-audio-master-bus-ui/README.md)** | `oak-editor` | [oak#99](https://github.com/OakVideoEditorCommunity/oak/issues/99) | [PR #4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)<br>*(was [oak#104](https://github.com/OakVideoEditorCommunity/oak/pull/104))* | `oak-app::dialogs::audio` & `app::modal` | Replaced limiter-only master bus UI with an ordered effect chain editor (Volume/Pan/EQ/Compressor/Limiter/Gate), added `SpinBox::value_on_commit`, dirty-checking, and atomic `AudioUndoGuard` commit/rollback. | `+1055 / -242` | 🔄 Open |

---

## 🗺️ Audio Architecture & Roadmap Issues (10 Authored)

| Repo | Issue | Title | Status |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | `[Audio][P0]` Support audio track solo and solo/mute mixing semantics | ✅ Closed ([PR #52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52)) |
| `quercus-engine` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | `[Audio][P0][Good First Issue]` Add end-to-end audio mixing, resampling, and export consistency tests | ✅ Closed ([PR #53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53)) |
| `quercus-engine` | [#47](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/47) | `[Audio][P1]` Register EQ, Compressor, Limiter, Gate, and Ducking as node-graph effect types | 🟢 Open |
| `quercus-engine` | [#48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48) | `[Audio][P1]` Add loudness normalization based on measured integrated LUFS | 🟢 Open |
| `quercus-engine` | [#49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49) | `[Audio][P1]` Add track-level audio effect chains | 🟢 Open |
| `quercus-engine` | [#50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50) | `[Audio][P1]` Support explicit sidechain track routing for Ducking | 🟢 Open |
| `quercus-engine` | [#51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51) | `[Audio][P2]` Roadmap tracking: submix buses, surround audio, and audio OpenFX evaluation | 🟢 Open |
| `oak` | [#99](https://github.com/OakVideoEditorCommunity/oak/issues/99) | `[v0.6][Audio]` Expose full master-bus effect chain controls in Audio Properties UI | 🔄 In Review ([oak-editor#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)) |
| `oak` | [#100](https://github.com/OakVideoEditorCommunity/oak/issues/100) | `[v0.6][Audio]` Add track solo toggle in timeline UI | 🔄 In Review ([oak-editor#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)) |
| `oak` | [#101](https://github.com/OakVideoEditorCommunity/oak/issues/101) | `[AI][Audio]` Implement `render.get_audio_levels` in `oak-ai-tools` using `task::render_audio` | 🟢 Open |

---

## 🔍 Community Code Reviews (5 Core PRs)

| Repo | Pull Request | Review Scope | PR Status |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [PR #30](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/30) | OpenFX ABI-1 / ABI-2 mismatch fixes (caught stale C header generation, panic return code, dropped `userdata`, C shim `default`, and shutdown cleanup — all adopted) | ✅ Merged |
| `quercus-engine` | [PR #31](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/31) | Remaining OpenFX ABI mismatch fixes | ✅ Merged |
| `quercus-engine` | [PR #54](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/54) | CUDA GPU rendering support for OpenFX plugins | 🔄 Open |
| `quercus-engine` | [PR #55](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/55) | OpenFX animation suite, dynamic parameters, and advanced track behavior | 🔄 Open |
| `oak-editor` | [PR #2](https://github.com/OakVideoEditorCommunity/oak-editor/pull/2) *(was [oak#94](https://github.com/OakVideoEditorCommunity/oak/pull/94))* | AI agent capabilities (confirm gate, txn, skills) and FFmpeg analysis tools | 🔄 Open |

---

## 📁 Directory Structure

```text
oak-contributions/
├── README.md                                        # Main Chinese documentation & full contribution index
├── README_EN.md                                     # English documentation & contribution tracker
└── contributions/                                   # 12 self-contained archives (write-ups + Git patches)
    ├── 01-issue-83-scopes-nan-inf/                  # [oak #89] Non-finite sample safety (+study notes/PDF/source)
    ├── 02-issue-82-waveform-x-column/               # [oak #93] 2D waveform X-column envelopes (+study notes/PDF/source)
    ├── 03-issue-81-scopes-no-clone/                 # [oak #95] Zero-copy scopes draw path
    ├── 04-quercus-pr26-video-rate-control/          # [quercus #26] Engine video rate control (CRF/CQP) & FFmpeg mapping
    ├── 05-quercus-pr28-ofx-param-keyframes/         # [quercus #28] Engine OFX parameter keyframes & IPC render eval
    ├── 06-issue-72-export-video-quality-ui/         # [oak #96] Export dialog quality control UI & 8-locale i18n
    ├── 07-issue-85-audio-meter-db-scale/            # [oak #102] Audio meter dBFS scale labels & numeric peak readout
    ├── 08-issue-88-ofx-param-keyframes-ui/          # [oak #98] Effects panel parameter keyframes & inline curve drawer
    ├── 09-quercus-pr52-audio-track-solo/            # [quercus #52] Engine audio track solo & solo/mute mixing semantics
    ├── 10-quercus-pr53-audio-e2e-regression/        # [quercus #53] Audio E2E regression suite & 3 export/resampling fixes
    ├── 11-issue-100-timeline-audio-solo-ui/         # [oak-editor #3] Timeline solo toggle wiring & engine submodule sync
    └── 12-issue-99-audio-master-bus-ui/             # [oak-editor #4] Full master-bus effect chain editor in Audio Properties
```

---

## 🔗 References

- **Upstream App Repository (New)**: [OakVideoEditorCommunity/oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor) (Legacy: [OakVideoEditorCommunity/oak](https://github.com/OakVideoEditorCommunity/oak))
- **Core Nonlinear Editing Engine**: [OakVideoEditorCommunity/quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)
- **openKylin SIG 163**: [OakVideoEditor SIG Detail](https://www.openkylin.top/sig/sig_detail.html?sig_id=163)
- **Maintainer**: [@liangshengsheng12333](https://github.com/liangshengsheng12333)
