<p align="center">
  <img src="./assets/readme/hero-en.svg" width="100%" alt="Oak Video Editor and Quercus Engine Open-Source Contributions Archive: 26 merged PRs (0 open), 10 audio roadmap issues, and 13 community code reviews">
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
  <a href="#contribution-tracker">26 PR Archives</a> ·
  <a href="#audio-architecture--roadmap-issues">10 Audio Issues</a> ·
  <a href="#community-code-reviews">13 Code Reviews</a> ·
  <a href="#using-archived-patches">Apply Patches</a>
</p>

A personal engineering archive documenting my contributions as an **`OakVideoEditorCommunity` Member** to **[Oak Video Editor](https://github.com/OakVideoEditorCommunity/oak-editor)** and its core engine **[Quercus Engine](https://github.com/OakVideoEditorCommunity/quercus-engine)** (openKylin SIG 163) — complete with standalone `.patch` files, technical write-ups, roadmap proposals, and code reviews.

> In `2026-12`, the upstream application repository moved from [`OakVideoEditorCommunity/oak`](https://github.com/OakVideoEditorCommunity/oak) to [`OakVideoEditorCommunity/oak-editor`](https://github.com/OakVideoEditorCommunity/oak-editor). Merged PRs retain their original links; open PRs `#103` and `#104` were migrated to `oak-editor` as `#3` and `#4`, and audio issues `#99` / `#100` / `#101` correspond to `oak-editor` `#9` / `#8` / `#7`.

---

## Cross-Repo Contribution Map

<p align="center">
  <img src="./assets/readme/architecture-map.svg" width="100%" alt="Cross-repo contribution architecture map connecting 26 merged PRs across Oak Editor GPUI UI, AI tools, CI governance, and Quercus Engine Rust/C ABI/FFmpeg/OpenFX layers along five tracks: Video Scopes, Export Quality, OFX Keyframes, Pro Audio, and CI Governance">
</p>

---

## Engineering Highlights

- **Video Scopes: Math Safety & Zero-Copy Pipeline (`oak#89` / `#93` / `#95`)** — Guarded 5 scope math routines against IEEE 754 `NaN` `.clamp()` bypass and `+Inf` peak lockup; rewrote waveform aggregation from 1D row slices to overflow-safe `u128` 2D X-column envelopes; removed full-frame 4K draw clones via borrowed slices and shared `Arc`.
- **Video Export Quality Control: Engine-to-UI (`quercus#26` ⇄ `oak#96`)** — Extended `EncodingParams` C ABI / XML backward-compatibly with CRF/CQP rate control across 8 FFmpeg software and hardware encoders (x264, x265, SVT-AV1, aom, NVENC, QSV, AMF, VideoToolbox), paired with codec-aware export dialog bounds and 8-locale i18n.
- **OpenFX Keyframes & Engine Hardening (`quercus#28` / `#59` ⇄ `oak#98`)** — Fixed `OfxParameterSuiteV1` C ABI signatures and C shim, bridged ordinary parameters to `NodeCore::KeyframeTrack` and cross-process render IPC snapshots, delivered a `+4,129` LOC Effects panel `Hold/Linear/Bezier` curve drawer with `.ove` persistence tests, and fixed signed FFmpeg PTS diff overflow + `OfxMessageSuite` v1 pointer dispatch (`#59`).
- **Pro Audio Pipeline, BWF Boundaries & AI Audio Levels (`oak#102` / `editor#3` / `#4` / `#29` / `quercus#52` / `#53` / `#60` / `#61` / `#64` / `#68` / `#72` / `#73`)** — Built deterministic E2E audio regression tests that surfaced and fixed 3 export/resampling bugs; unified `audio_dsp` kernels and registered EQ/Compressor/Limiter/Gate/Ducking built-in nodes (`68 → 73`); shipped target-LUFS normalization with true-peak guard and unclipped worker IPC (`#61`), track-level audio effect chains with per-track submix (`#64`), end-to-end clip gain & Volume/Pan keyframe automation (`#68`, closing `#19/#20/#21/#23/#24/#25`), explicit sidechain track routing for Ducking with post-track-FX Kahn topological mixing (`#72`, closing `#50`), BWF large `time_reference` boundary regression tests (`#73`, closing `#2`), timeline Solo UI with 8-locale audio node i18n (`editor#3`), the atomic master-bus editor (`editor#4`), and bounded-chunk streaming `render.get_audio_levels` (`editor#29`).
- **Cross-Repo CI Governance & Hardened AI PR Review (`quercus#56/#57/#58` ⇄ `editor#5/#6/#25`)** — Shipped paired lightweight `pr-preflight` workflows (C ABI drift, C11/C++17 syntax, SDK boundary guard, baseline-aware incremental `rustfmt`, submodule check) and security-hardened Kimi AI PR review workflows with two-stage auth, `main`-only protected environments, zero `pwn-request` surface, SSE streaming timeout protection, and billing audit summaries.

---

## Contribution Tracker

**26 PRs total** (**26 Merged** / **0 Open**), **`+36,614 / -3,349`** lines changed (all merged to `main`). Click any index for the technical write-up and standalone patch.

| # | Repo | Issue | PR | Summary | Diff | Status |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: |
| **[01](contributions/01-issue-83-scopes-nan-inf/README.md)** | `oak` | [#83](https://github.com/OakVideoEditorCommunity/oak/issues/83) | [#89](https://github.com/OakVideoEditorCommunity/oak/pull/89) | Non-finite (`NaN`/`±Inf`) math guards across 5 scope functions + study notes/PDF | `+67 / -4` | ✅ `2026-11-17` |
| **[02](contributions/02-issue-82-waveform-x-column/README.md)** | `oak` | [#82](https://github.com/OakVideoEditorCommunity/oak/issues/82) | [#93](https://github.com/OakVideoEditorCommunity/oak/pull/93) | 2D X-column waveform luma envelopes + 10 table-driven tests + study notes/PDF | `+270 / -53` | ✅ `2026-11-20` |
| **[03](contributions/03-issue-81-scopes-no-clone/README.md)** | `oak` | [#81](https://github.com/OakVideoEditorCommunity/oak/issues/81) | [#95](https://github.com/OakVideoEditorCommunity/oak/pull/95) | Zero-copy `Arc` scopes draw path with `ptr::eq` regression assertions | `+66 / -23` | ✅ `2026-11-24` |
| **[04](contributions/04-quercus-pr26-video-rate-control/README.md)** | `quercus` | [oak#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [#26](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/26) | Export pipeline CRF/CQP rate control across C ABI/XML and 8 FFmpeg encoders | `+737 / -11` | ✅ `2026-11-27` |
| **[05](contributions/05-quercus-pr28-ofx-param-keyframes/README.md)** | `quercus` | [#6](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/6) | [#28](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/28) | OFX ordinary parameter keyframe bridge, C ABI fix, grouped undo & IPC render eval | `+1,994 / -296` | ✅ `2026-11-28` |
| **[06](contributions/06-issue-72-export-video-quality-ui/README.md)** | `oak` | [#72](https://github.com/OakVideoEditorCommunity/oak/issues/72) | [#96](https://github.com/OakVideoEditorCommunity/oak/pull/96) | Export dialog CRF/CQP UI, dynamic codec bounds, 8-locale i18n & GPUI tests | `+475 / -29` | ✅ `2026-11-30` |
| **[07](contributions/07-issue-85-audio-meter-db-scale/README.md)** | `oak` | [#85](https://github.com/OakVideoEditorCommunity/oak/issues/85) | [#102](https://github.com/OakVideoEditorCommunity/oak/pull/102) | Audio meter dBFS math helpers, priority non-overlapping ticks & clipping peak readout | `+727 / -30` | ✅ `2026-12-05` |
| **[08](contributions/08-issue-88-ofx-param-keyframes-ui/README.md)** | `oak` | [#88](https://github.com/OakVideoEditorCommunity/oak/issues/88) | [#98](https://github.com/OakVideoEditorCommunity/oak/pull/98) | Effects panel ordinary keyframe controls, inline curve drawer & `.ove` persistence | `+4,129 / -390` | ✅ `2026-12-05` |
| **[09](contributions/09-quercus-pr52-audio-track-solo/README.md)** | `quercus` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | [#52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52) | Per-track `solo` model, `.ove` XML, C ABI command & unified preview/export mixing | `+734 / -24` | ✅ `2026-12-05` |
| **[10](contributions/10-quercus-pr53-audio-e2e-regression/README.md)** | `quercus` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | [#53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53) | 6 deterministic E2E audio regression tests + 3 export/resampling bug fixes | `+851 / -66` | ✅ `2026-12-05` |
| **[11](contributions/11-issue-100-timeline-audio-solo-ui/README.md)** | `oak-editor` | [#8](https://github.com/OakVideoEditorCommunity/oak-editor/issues/8) *(was [oak#100](https://github.com/OakVideoEditorCommunity/oak/issues/100))* | [#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3) *(was [#103](https://github.com/OakVideoEditorCommunity/oak/pull/103))* | Bump `quercus-engine` to `eec9d68`, wire timeline Solo, 8-locale audio node i18n & audio reset | `+903 / -397` | ✅ `2026-12-18` |
| **[12](contributions/12-issue-99-audio-master-bus-ui/README.md)** | `oak-editor` | [#9](https://github.com/OakVideoEditorCommunity/oak-editor/issues/9) *(was [oak#99](https://github.com/OakVideoEditorCommunity/oak/issues/99))* | [#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4) *(was [#104](https://github.com/OakVideoEditorCommunity/oak/pull/104))* | Ordered master-bus effect chain editor, rollback audio reset & untouched/bypassed clip preservation | `+2,252 / -994` | ✅ `2026-12-19` |
| **[13](contributions/13-quercus-pr56-ci-pr-preflight/README.md)** | `quercus` | — | [#56](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/56) | Lightweight `pr-preflight`: C ABI drift, C11/C++17 header syntax & baseline-aware `rustfmt` | `+308 / -0` | ✅ `2026-12-13` |
| **[14](contributions/14-oak-pr5-ci-pr-preflight/README.md)** | `oak-editor` | — | [#5](https://github.com/OakVideoEditorCommunity/oak-editor/pull/5) | Lightweight `pr-preflight`: SDK boundary, workflow lint, baseline `rustfmt` & submodule advisory | `+463 / -0` | ✅ `2026-12-13` |
| **[15](contributions/15-quercus-pr57-ci-ai-pr-review/README.md)** | `quercus` | — | [#57](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/57) | Kimi AI PR review workflow (two-stage auth, protected env, anti-`pwn-request` & billing audit) | `+1,197 / -0` | ✅ `2026-12-13` |
| **[16](contributions/16-oak-pr6-ci-ai-pr-review/README.md)** | `oak-editor` | — | [#6](https://github.com/OakVideoEditorCommunity/oak-editor/pull/6) | App Kimi AI PR review workflow (SDK boundary, UI concurrency, submodule diff & hardening) | `+1,197 / -0` | ✅ `2026-12-13` |
| **[17](contributions/17-quercus-pr58-ci-ai-review-streaming/README.md)** | `quercus` | — | [#58](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/58) | Stream Kimi SSE responses with idle/budget timeouts & `reasoning_content` stripping | `+122 / -25` | ✅ `2026-12-13` |
| **[18](contributions/18-oak-pr25-ci-ai-review-streaming/README.md)** | `oak-editor` | — | [#25](https://github.com/OakVideoEditorCommunity/oak-editor/pull/25) | Stream Kimi SSE responses in `oak-editor` to eliminate 120s large-PR review timeouts | `+122 / -25` | ✅ `2026-12-13` |
| **[19](contributions/19-quercus-pr59-pts-overflow-ofx-message-v1/README.md)** | `quercus` | — | [#59](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/59) | Prevent signed FFmpeg PTS diff overflow, guard extreme audio positions & fix `OfxMessageSuite` v1 | `+208 / -32` | ✅ `2026-12-14` |
| **[20](contributions/20-quercus-pr60-audio-effect-nodes/README.md)** | `quercus` | [#47](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/47) | [#60](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/60) | Unified `audio_dsp` kernels + register EQ/Compressor/Limiter/Gate/Ducking nodes (`68 → 73`) | `+2,955 / -242` | ✅ `2026-12-14` |
| **[21](contributions/21-quercus-pr61-audio-loudness-normalization/README.md)** | `quercus` | [#48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48) | [#61](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/61) | Target-LUFS loudness normalization with true-peak guard, unclipped worker IPC & C ABI/SDK | `+1,705 / -46` | ✅ `2026-12-15` |
| **[22](contributions/22-quercus-pr64-audio-track-effect-chains/README.md)** | `quercus` | [#49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49) | [#64](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/64) | Track-level audio effect chains: `.ove` persistence, per-track submix, worker gate & 7 C ABI exports | `+3,925 / -219` | ✅ `2026-12-18` |
| **[23](contributions/23-oak-pr29-ai-audio-levels/README.md)** | `oak-editor` | [#7](https://github.com/OakVideoEditorCommunity/oak-editor/issues/7) *(was [oak#101](https://github.com/OakVideoEditorCommunity/oak/issues/101))* | [#29](https://github.com/OakVideoEditorCommunity/oak-editor/pull/29) | Implement `render.get_audio_levels` via `task::render_audio` with 10s bounded streaming & E2E tests | `+1,622 / -110` | ✅ `2026-12-19` |
| **[24](contributions/24-issue-19-audio-keyframes/README.md)** | `quercus` | [#19](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/19) *(closes `#20/#21/#23/#24/#25`)* | [#68](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/68) | Clip gain & Volume/Pan keyframe automation: `.ove`, absolute sample grid, worker gate, C ABI/SDK & E2E | `+5,561 / -250` | ✅ `2026-12-18` |
| **[25](contributions/25-quercus-pr72-audio-ducking-sidechain/README.md)** | `quercus` | [#50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50) | [#72](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/72) | Explicit sidechain track routing for Ducking: `.ove`, Kahn topo mixing, worker gate, 4 C ABI/SDK & E2E | `+3,816 / -83` | ✅ `2026-12-19` |
| **[26](contributions/26-quercus-pr73-bwf-large-time-reference/README.md)** | `quercus` | [#2](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/2) | [#73](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/73) | Table-driven boundary & malformed-input tests for BWF `SourceTime::from_bwf_time_reference` | `+208 / -0` | ✅ `2026-12-19` |

---

## Audio Architecture & Roadmap Issues

Authored **10** prioritized audio roadmap issues across `quercus-engine` and `oak-editor` (**9 Shipped/Merged (7 Closed + 2 PR Merged)** + **1 P2 Roadmap Tracking `#51`**):

| Repo | Issue | Title | Status |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [#45](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/45) | `[Audio][P0]` Support audio track solo and solo/mute mixing semantics | ✅ Closed ([PR #52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52)) |
| `quercus-engine` | [#46](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/46) | `[Audio][P0][Good First Issue]` Add end-to-end audio mixing, resampling, and export consistency tests | ✅ Closed ([PR #53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53)) |
| `quercus-engine` | [#47](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/47) | `[Audio][P1]` Register EQ, Compressor, Limiter, Gate, and Ducking as node-graph effect types | ✅ Closed ([PR #60](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/60)) |
| `quercus-engine` | [#48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48) | `[Audio][P1]` Add loudness normalization based on measured integrated LUFS | ✅ Closed ([PR #61](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/61)) |
| `quercus-engine` | [#49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49) | `[Audio][P1]` Add track-level audio effect chains | ✅ Closed ([PR #64](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/64)) |
| `quercus-engine` | [#50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50) | `[Audio][P1]` Support explicit sidechain track routing for Ducking | ✅ Closed ([PR #72](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/72)) |
| `quercus-engine` | [#51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51) | `[Audio][P2]` Roadmap tracking: submix buses, surround audio, and audio OpenFX evaluation | 🟢 Open |
| `oak-editor` | [#9](https://github.com/OakVideoEditorCommunity/oak-editor/issues/9) *(was [oak#99](https://github.com/OakVideoEditorCommunity/oak/issues/99))* | `[v0.6][Audio]` Expose full master-bus effect chain controls in Audio Properties UI | ✅ PR Merged ([editor#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)) |
| `oak-editor` | [#8](https://github.com/OakVideoEditorCommunity/oak-editor/issues/8) *(was [oak#100](https://github.com/OakVideoEditorCommunity/oak/issues/100))* | `[v0.6][Audio]` Add track solo toggle in timeline UI | ✅ PR Merged ([editor#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)) |
| `oak-editor` | [#7](https://github.com/OakVideoEditorCommunity/oak-editor/issues/7) *(was [oak#101](https://github.com/OakVideoEditorCommunity/oak/issues/101))* | `[AI][Audio]` Implement `render.get_audio_levels` in `oak-ai-tools` using `task::render_audio` | ✅ Closed ([editor#29](https://github.com/OakVideoEditorCommunity/oak-editor/pull/29)) |

---

## Community Code Reviews

Reviewed **13 community PRs** (**13 Merged** / **0 Open**, totaling **32 formal GitHub reviews**) across OpenFX ABI/CUDA/lifecycle, text rendering, batch render queue, and AI Agent infrastructure:

| Repo | PR | Review Scope & Key Findings | PR Status |
| :--- | :--- | :--- | :---: |
| `quercus-engine` | [#30](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/30) | OpenFX ABI-1 / ABI-2 mismatch fixes (caught stack use-after-scope UB in `ofx_message_shim.c`, stale C headers, callback indirection — all adopted) | ✅ Merged |
| `quercus-engine` | [#31](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/31) | Remaining OpenFX ABI contract fixes (caught leftover commit & doc revert, approved after cleanup) | ✅ Merged |
| `quercus-engine` | [#54](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/54) | OpenFX CUDA GPU rendering support (4 review rounds catching cross-render image freeing, 64-bit `_v2` CUDA ABI, Windows `LOAD_LIBRARY_SEARCH_SYSTEM32`, and GL/CUDA mutual exclusion/fallback — all 11 findings fixed & approved) | ✅ Merged |
| `quercus-engine` | [#55](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/55) | OpenFX animation suite, dynamic parameters & advanced track behavior (5 rounds catching process-wide `NodeId` collisions, `PingPong` reverse-segment integral sign, locking/undo regressions; pushed minimal fix `1f9168c` & audited merge reconciliation) | ✅ Merged |
| `quercus-engine` | [#62](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/62) | Text generator clip rendering & font options (3 rounds catching blank nested-sequence multicam preview, verifying UTF-8 char iteration & grouped move fixes before approval) | ✅ Merged |
| `quercus-engine` | [#63](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/63) | OpenFX lifecycle actions (2 rounds catching raw-pointer UAF/UB in `Interact::effect_instance()` and project-save failure; approved after migration to `Weak<RefBox<Instance>>`) | ✅ Merged |
| `quercus-engine` | [#65](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/65) | OFX project metadata propagation & General effect time domains (caught seconds-vs-frames unit mismatch in `OfxTimeLineSuite::active_viewer()` under `FrameClock`; verified & approved) | ✅ Merged |
| `quercus-engine` | [#66](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/66) | OFX random temporal clip access (flagged 3 reachable wrong-output / OOM & host-crash blockers) | ✅ Merged |
| `quercus-engine` | [#67](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/67) | OFX clip timing & original media formats across render jobs (caught unscoped transition clip interval & unit mismatch; verified fix & approved) | ✅ Merged |
| `oak-editor` | [#2](https://github.com/OakVideoEditorCommunity/oak-editor/pull/2) *(was [#94](https://github.com/OakVideoEditorCommunity/oak/pull/94))* | AI agent capabilities (confirm gate, txn, skills) & FFmpeg analysis tools (5 deep static passes catching stranded transaction holders, path security, and real-engine state bugs; converged to 5 production blockers) | ✅ Merged |
| `oak-editor` | [#26](https://github.com/OakVideoEditorCommunity/oak-editor/pull/26) | AI `sequence.set_format` real-backend & undo test coverage (caught syntax/move compile blockers, added in-transaction unknown-sequence check, approved after green 3-OS CI) | ✅ Merged |
| `oak-editor` | [#27](https://github.com/OakVideoEditorCommunity/oak-editor/pull/27) | Batch Render standalone render queue state machine (verified FIFO scheduling, transitions, cancellation, continue-on-failure policy & approved) | ✅ Merged |
| `oak-editor` | [#28](https://github.com/OakVideoEditorCommunity/oak-editor/pull/28) | Text clips & timeline playback fixes (2 rounds flagging unmerged `quercus-engine` submodule pin and verifying debounce snapshot & multitrack audio invalidation fixes) | ✅ Merged |

---

## Using Archived Patches

Archives `02`–`26` ship standard mbox `.patch` files that can be inspected or replayed against their upstream base commits:

```bash
# Inspect diff stats without modifying the working tree
git apply --stat contributions/21-quercus-pr61-audio-loudness-normalization/audio-loudness-normalization.patch

# Replay the commit series cleanly in the target repository
git am contributions/21-quercus-pr61-audio-loudness-normalization/audio-loudness-normalization.patch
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
└── contributions/                                   # 26 self-contained archives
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
    ├── 11-issue-100-timeline-audio-solo-ui/         # [oak-editor #3] Timeline solo, engine sync & 8-locale audio node i18n
    ├── 12-issue-99-audio-master-bus-ui/             # [oak-editor #4] Master-bus chain editor & clip effect preservation
    ├── 13-quercus-pr56-ci-pr-preflight/             # [quercus #56] Engine lightweight PR preflight CI
    ├── 14-oak-pr5-ci-pr-preflight/                  # [oak-editor #5] App lightweight PR preflight & submodule advisory
    ├── 15-quercus-pr57-ci-ai-pr-review/             # [quercus #57] Engine hardened Kimi AI PR review workflow
    ├── 16-oak-pr6-ci-ai-pr-review/                  # [oak-editor #6] App hardened Kimi AI PR review workflow
    ├── 17-quercus-pr58-ci-ai-review-streaming/      # [quercus #58] Engine AI PR review SSE streaming timeout fix
    ├── 18-oak-pr25-ci-ai-review-streaming/          # [oak-editor #25] App AI PR review SSE streaming timeout fix
    ├── 19-quercus-pr59-pts-overflow-ofx-message-v1/ # [quercus #59] FFmpeg PTS overflow & OfxMessageSuite v1 fix
    ├── 20-quercus-pr60-audio-effect-nodes/          # [quercus #60] Unified audio_dsp kernels & 5 built-in effect nodes
    ├── 21-quercus-pr61-audio-loudness-normalization/# [quercus #61] Target-LUFS normalization & unclipped worker IPC
    ├── 22-quercus-pr64-audio-track-effect-chains/   # [quercus #64] Track-level audio effect chains & 7 C ABI exports
    ├── 23-oak-pr29-ai-audio-levels/                 # [oak-editor #29] Streaming render.get_audio_levels AI tool
    ├── 24-issue-19-audio-keyframes/                 # [quercus #68] Clip gain & Volume/Pan keyframe automation (closes #19/#20/#21/#23/#24/#25)
    ├── 25-quercus-pr72-audio-ducking-sidechain/     # [quercus #72] Explicit sidechain track routing for Ducking & 4 C ABI exports (closes #50)
    └── 26-quercus-pr73-bwf-large-time-reference/    # [quercus #73] BWF large time_reference boundary tests (closes #2)
```

</details>

---

<sub>Maintainer: [@liangshengsheng12333](https://github.com/liangshengsheng12333) · License: GPL-3.0</sub>
