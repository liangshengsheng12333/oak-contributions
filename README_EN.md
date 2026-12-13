<p align="center">
  <img src="./assets/readme/hero-en.svg" width="100%" alt="Oak Video Editor and Quercus Engine Open-Source Contributions Archive: 10 merged PRs, 2 open PRs, 10 audio roadmap issues, and 5 core code reviews">
</p>

<p align="center">
  <a href="README.md">中文</a> · <strong>English</strong>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/OakVideoEditorCommunity/oak-editor">Oak Editor (App)</a> ·
  <a href="https://github.com/OakVideoEditorCommunity/quercus-engine">Quercus Engine (Rust)</a> ·
  <a href="https://www.openkylin.top/sig/sig_detail.html?sig_id=163">openKylin SIG 163</a>
</p>

<p align="center">
  <a href="#cross-repo-contribution-map">Architecture Map</a> ·
  <a href="#engineering-highlights">Highlights</a> ·
  <a href="#contribution-tracker">12 PR Archives</a> ·
  <a href="#audio-architecture--roadmap-issues">10 Audio Issues</a> ·
  <a href="#community-code-reviews">Code Reviews</a> ·
  <a href="#using-archived-patches">Apply Patches</a>
</p>

A personal engineering archive documenting my contributions as an **`OakVideoEditorCommunity` Member** to **[Oak Video Editor](https://github.com/OakVideoEditorCommunity/oak-editor)** and its core engine **[Quercus Engine](https://github.com/OakVideoEditorCommunity/quercus-engine)** (openKylin SIG 163) — complete with standalone `.patch` files, technical write-ups, roadmap proposals, and code reviews.

> In `2026-12`, the upstream application repository moved from [`OakVideoEditorCommunity/oak`](https://github.com/OakVideoEditorCommunity/oak) to [`OakVideoEditorCommunity/oak-editor`](https://github.com/OakVideoEditorCommunity/oak-editor). Merged PRs retain their original links; open PRs `#103` and `#104` were migrated to `oak-editor` as `#3` and `#4`.

---

## Cross-Repo Contribution Map

<p align="center">
  <img src="./assets/readme/architecture-map.svg" width="100%" alt="Cross-repo contribution architecture map connecting 12 PRs across Oak Editor GPUI application UI and Quercus Engine Rust/C ABI/FFmpeg/OpenFX layers along four tracks: Video Scopes, Export Quality, OFX Keyframes, and Pro Audio">
</p>

---

## Engineering Highlights

- **Video Scopes: Math Safety & Zero-Copy Pipeline (`#89` / `#93` / `#95`)** — Guarded 5 scope math routines against IEEE 754 `NaN` `.clamp()` bypass and `+Inf` peak lockup; rewrote waveform aggregation from 1D row slices to overflow-safe `u128` 2D X-column envelopes; removed full-frame 4K draw clones via borrowed slices and shared `Arc`.
- **Video Export Quality Control: Engine-to-UI (`quercus#26` ⇄ `oak#96`)** — Extended `EncodingParams` C ABI / XML backward-compatibly with CRF/CQP rate control across 8 FFmpeg software and hardware encoders (x264, x265, SVT-AV1, aom, NVENC, QSV, AMF, VideoToolbox), paired with codec-aware export dialog bounds and 8-locale i18n.
- **OpenFX Ordinary Parameter Keyframes: Full-Stack (`quercus#28` ⇄ `oak#98`)** — Fixed `OfxParameterSuiteV1` C ABI signatures and C shim, bridged ordinary parameters to `NodeCore::KeyframeTrack` and cross-process render IPC snapshots, and delivered a `+4,129` LOC Effects panel `Hold/Linear/Bezier` curve drawer with playback active-edit protection and `.ove` persistence tests.
- **Pro Audio Pipeline & 3 Real Bug Fixes (`oak#102` / `quercus#52` / `quercus#53` ⇄ `editor#3` / `editor#4`)** — Built 6 deterministic E2E audio regression tests that surfaced and fixed export rate/layout override drops, `AV_CHANNEL_ORDER_UNSPEC` mono decode errors, and chunked resampler discontinuities; wired dBFS meters, full-stack track Solo/Mute semantics, and an atomic master-bus effect chain editor.

---

## Contribution Tracker

**12 PRs total** (**10 Merged** + **2 Open**), **`+11,776 / -1,565`** lines changed (`+10,050 / -926` merged). Click any index for the technical write-up and standalone patch.

| # | Repo | Issue | PR | Summary | Diff | Status |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: |
| **[01](contributions/01-issue-83-scopes-nan-inf/README.md)** | `oak` | [#83](https://github.com/OakVideoEditorCommunity/oak/issues/83) | [#89](https://github.com/OakVideoEditorCommunity/oak/pull/89) | Non-finite (`NaN`/`±Inf`) math guards across 5 scope functions + study notes/PDF | `+67 / -4` | ✅ `2026-11-17` |
| **[02](contributions/02-issue-82-waveform-x-column/README.md)** | `oak` | [#82](https://github.com/OakVideoEditorCommunity/oak/issues/82) | [#93](https://github.com/OakVideoEditorCommunity/oak/pull/93) | 2D X-column waveform luma envelopes + 10 table-driven tests + study notes/PDF | `+270 / -53` | ✅ `2026-11-20` |
| **[03](contributions/03-issue-81-scopes-no-clone/README.md)** | `oak` | [#81](https://github.com/OakVideoEditorCommunity/oak/issues/81) | [#95](https://github.com/OakVideoEditorCommunity/oak/pull/95) | Zero-copy `Arc` scopes draw path with `ptr::eq` regression assertions | `+66 / -23` | ✅ `2026-11-24` |
| **[04](contributions/04-quercus-pr26-video-rate-control/README.md)** | `quercus` | [oak#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [#26](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/26) | Export pipeline CRF/CQP rate control across C ABI/XML and 8 FFmpeg encoders | `+737 / -11` | ✅ `2026-11-27` |
| **[05](contributions/05-quercus-pr28-ofx-param-keyframes/README.md)** | `quercus` | [#6](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/6) | [#28](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/28) | OFX ordinary parameter keyframe bridge, C ABI fix, grouped undo & IPC render eval | `+1994 / -296` | ✅ `2026-11-28` |
| **[06](contributions/06-issue-72-export-video-quality-ui/README.md)** | `oak` | [#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [#96](https://github.com/OakVideoEditorCommunity/oak/pull/96) | Export dialog CRF/CQP UI, dynamic codec bounds, 8-locale i18n & GPUI tests | `+475 / -29` | ✅ `2026-11-30` |
| **[07](contributions/07-issue-85-audio-meter-db-scale/README.md)** | `oak` | [#85](https://github.com/OakVideoEditorCommunity/oak/issues/85) | [#102](https://github.com/OakVideoEditorCommunity/oak/pull/102) | Audio meter dBFS math helpers, priority non-overlapping ticks & clipping peak readout | `+727 / -30` | ✅ `2026-12-05` |
| **[08](contributions/08-issue-88-ofx-param-keyframes-ui/README.md)** | `oak` | [#88](https://github.com/OakVideoEditorCommunity/oak/issues/88) | [#98](https://github.com/OakVideoEditorCommunity/oak/pull/98) | Effects panel ordinary keyframe controls, inline curve drawer & `.ove` persistence | `+4129 / -390` | ✅ `2026-12-05` |
| **[09](contributions/09-quercus-pr52-audio-track-solo/README.md)** | `quercus` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | [#52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52) | Per-track `solo` model, `.ove` XML, C ABI command & unified preview/export mixing | `+734 / -24` | ✅ `2026-12-05` |
| **[10](contributions/10-quercus-pr53-audio-e2e-regression/README.md)** | `quercus` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | [#53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53) | 6 deterministic E2E audio regression tests + 3 export/resampling bug fixes | `+851 / -66` | ✅ `2026-12-05` |
| **[11](contributions/11-issue-100-timeline-audio-solo-ui/README.md)** | `oak-editor` | [oak#100](https://github.com/OakVideoEditorCommunity/oak/issues/100) | [#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3) *(was [#103](https://github.com/OakVideoEditorCommunity/oak/pull/103))* | Bump `quercus-engine` to `10295ee`, wire timeline Solo button & stale-audio reset | `+671 / -397` | 🔄 Open |
| **[12](contributions/12-issue-99-audio-master-bus-ui/README.md)** | `oak-editor` | [oak#99](https://github.com/OakVideoEditorCommunity/oak/issues/99) | [#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4) *(was [#104](https://github.com/OakVideoEditorCommunity/oak/pull/104))* | Ordered master-bus effect chain editor (Volume/Pan/EQ/Comp/Limiter/Gate) & undo guard | `+1055 / -242` | 🔄 Open |

---

## Audio Architecture & Roadmap Issues

Authored **10** prioritized audio roadmap issues across `quercus-engine` and `oak` (both P0 engine issues already closed by self-implemented PRs):

| Repo | Issue | Title | Status |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | `[Audio][P0]` Support audio track solo and solo/mute mixing semantics | ✅ Closed ([PR #52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52)) |
| `quercus-engine` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | `[Audio][P0][Good First Issue]` Add end-to-end audio mixing, resampling, and export consistency tests | ✅ Closed ([PR #53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53)) |
| `quercus-engine` | [#47](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/47) | `[Audio][P1]` Register EQ, Compressor, Limiter, Gate, and Ducking as node-graph effect types | 🟢 Open |
| `quercus-engine` | [#48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48) | `[Audio][P1]` Add loudness normalization based on measured integrated LUFS | 🟢 Open |
| `quercus-engine` | [#49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49) | `[Audio][P1]` Add track-level audio effect chains | 🟢 Open |
| `quercus-engine` | [#50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50) | `[Audio][P1]` Support explicit sidechain track routing for Ducking | 🟢 Open |
| `quercus-engine` | [#51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51) | `[Audio][P2]` Roadmap tracking: submix buses, surround audio, and audio OpenFX evaluation | 🟢 Open |
| `oak` | [#99](https://github.com/OakVideoEditorCommunity/oak/issues/99) | `[v0.6][Audio]` Expose full master-bus effect chain controls in Audio Properties UI | 🔄 In Review ([editor#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)) |
| `oak` | [#100](https://github.com/OakVideoEditorCommunity/oak/issues/100) | `[v0.6][Audio]` Add track solo toggle in timeline UI | 🔄 In Review ([editor#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)) |
| `oak` | [#101](https://github.com/OakVideoEditorCommunity/oak/issues/101) | `[AI][Audio]` Implement `render.get_audio_levels` in `oak-ai-tools` using `task::render_audio` | 🟢 Open |

---

## Community Code Reviews

| Repo | PR | Review Scope | PR Status |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [#30](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/30) | OpenFX ABI-1 / ABI-2 mismatch fixes (caught stale C header generation, panic return code, dropped `userdata`, C shim `default`, and shutdown cleanup — all adopted) | ✅ Merged |
| `quercus-engine` | [#31](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/31) | Remaining OpenFX ABI contract fixes | ✅ Merged |
| `quercus-engine` | [#54](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/54) | CUDA GPU rendering support for OpenFX plugins | 🔄 Open |
| `quercus-engine` | [#55](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/55) | OpenFX animation suite, dynamic parameters, and advanced track behavior | 🔄 Open |
| `oak-editor` | [#2](https://github.com/OakVideoEditorCommunity/oak-editor/pull/2) *(was [#94](https://github.com/OakVideoEditorCommunity/oak/pull/94))* | AI agent capabilities (confirm gate, txn, skills) and FFmpeg analysis tools | 🔄 Open |

---

## Using Archived Patches

Archives `02`–`12` ship standard `git format-patch` mbox files that can be inspected or replayed against their upstream base commits:

```bash
# Inspect diff stats without modifying the working tree
git apply --stat contributions/10-quercus-pr53-audio-e2e-regression/audio-e2e-regression.patch

# Replay the commit series cleanly in the target repository
git am contributions/10-quercus-pr53-audio-e2e-regression/audio-e2e-regression.patch
```

<details>
<summary>Show full directory structure</summary>

```text
oak-contributions/
├── README.md                                        # Main Chinese homepage & contribution index
├── README_EN.md                                     # English homepage & contribution tracker
├── assets/readme/                                   # Project-native SVG visual system
│   ├── hero-zh.svg                                  # Chinese hero (NLE monitor + verified stats)
│   ├── hero-en.svg                                  # English hero
│   └── architecture-map.svg                         # Cross-repo engineering contribution map
└── contributions/                                   # 12 self-contained archives
    ├── 01-issue-83-scopes-nan-inf/                  # [oak #89] Non-finite sample safety (+study notes/PDF/source)
    ├── 02-issue-82-waveform-x-column/               # [oak #93] 2D waveform X-column envelopes (+study notes/PDF/source)
    ├── 03-issue-81-scopes-no-clone/                 # [oak #95] Zero-copy scopes draw path
    ├── 04-quercus-pr26-video-rate-control/          # [quercus #26] Engine CRF/CQP rate control
    ├── 05-quercus-pr28-ofx-param-keyframes/         # [quercus #28] Engine OFX parameter keyframes & IPC eval
    ├── 06-issue-72-export-video-quality-ui/         # [oak #96] Export dialog quality UI & 8-locale i18n
    ├── 07-issue-85-audio-meter-db-scale/            # [oak #102] Audio meter dBFS scale & peak readout
    ├── 08-issue-88-ofx-param-keyframes-ui/          # [oak #98] Effects panel keyframes & inline curve drawer
    ├── 09-quercus-pr52-audio-track-solo/            # [quercus #52] Engine track solo & solo/mute semantics
    ├── 10-quercus-pr53-audio-e2e-regression/        # [quercus #53] Audio E2E suite & 3 bug fixes
    ├── 11-issue-100-timeline-audio-solo-ui/         # [oak-editor #3] Timeline solo toggle & engine sync
    └── 12-issue-99-audio-master-bus-ui/             # [oak-editor #4] Full master-bus effect chain editor
```

</details>

---

<sub>Maintainer: [@liangshengsheng12333](https://github.com/liangshengsheng12333) · License: GPL-3.0</sub>
