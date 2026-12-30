<p align="center">
  <img src="./assets/readme/hero-en.svg" width="100%" alt="Oak Video Editor, Quercus Engine, and Oak Website Open-Source Contributions Archive: 39 PRs (37 merged, 2 open), 10 audio roadmap issues, and 21 community code reviews (40 formal reviews)">
</p>

<p align="center">
  <a href="README.md">中文</a> · <strong>English</strong>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/OakVideoEditorCommunity/oak-editor">Oak Editor (App)</a> ·
  <a href="https://github.com/OakVideoEditorCommunity/quercus-engine">Quercus Engine (Rust)</a> ·
  <a href="https://github.com/OakVideoEditorCommunity/oak-website">Oak Website (Go)</a> ·
  <a href="https://www.openkylin.top/sig/sig_detail.html?sig_id=163">openKylin SIG 163</a>
</p>

<p align="center">
  <a href="#cross-repo-contribution-map">Architecture Map</a> ·
  <a href="#engineering-highlights">Highlights</a> ·
  <a href="#contribution-tracker">39 PR Archives</a> ·
  <a href="#audio-architecture--roadmap-issues">10 Audio Issues</a> ·
  <a href="#community-code-reviews">21 Code Reviews</a> ·
  <a href="#companion-org-repositories">Companion Repos</a> ·
  <a href="#using-archived-patches">Apply Patches</a>
</p>

A personal engineering archive documenting my contributions as an **`OakVideoEditorCommunity` Member** across **[Oak Video Editor](https://github.com/OakVideoEditorCommunity/oak-editor)**, **[Quercus Engine](https://github.com/OakVideoEditorCommunity/quercus-engine)**, and **[Oak Website](https://github.com/OakVideoEditorCommunity/oak-website)** (openKylin SIG 163) — complete with standalone `.patch` files, technical write-ups, roadmap proposals, companion repositories, and code reviews (updated `2026-12-30`).

> In `2026-12`, the upstream application repository moved from [`OakVideoEditorCommunity/oak`](https://github.com/OakVideoEditorCommunity/oak) to [`OakVideoEditorCommunity/oak-editor`](https://github.com/OakVideoEditorCommunity/oak-editor). Merged PRs retain their original links; open PRs `#103` and `#104` were migrated to `oak-editor` as `#3` and `#4`, and audio issues `#99` / `#100` / `#101` correspond to `oak-editor` `#9` / `#8` / `#7`.

---

## Cross-Repo Contribution Map

<p align="center">
  <img src="./assets/readme/architecture-map.svg" width="100%" alt="Cross-repo contribution architecture map connecting 39 PRs (37 merged, 2 open) across Oak Editor UI, AI tools, CI & release engineering, Oak Website Go service, and Quercus Engine Rust/C ABI/FFmpeg/OpenFX layers along six engineering tracks">
</p>

---

## Engineering Highlights

- **Video Scopes: Math Safety & Zero-Copy Pipeline (`oak#89` / `#93` / `#95`)** — Guarded 5 scope math routines against IEEE 754 `NaN` `.clamp()` bypass and `+Inf` peak lockup; rewrote waveform aggregation from 1D row slices to overflow-safe `u128` 2D X-column envelopes; removed full-frame 4K draw clones via borrowed slices and shared `Arc`.
- **Video Export Quality Control: Engine-to-UI (`quercus#26` ⇄ `oak#96`)** — Extended `EncodingParams` C ABI / XML backward-compatibly with CRF/CQP rate control across 8 FFmpeg software and hardware encoders (x264, x265, SVT-AV1, aom, NVENC, QSV, AMF, VideoToolbox), paired with codec-aware export dialog bounds and 8-locale i18n.
- **OpenFX Keyframes & Engine Hardening (`quercus#28` / `#59` ⇄ `oak#98`)** — Fixed `OfxParameterSuiteV1` C ABI signatures and C shim, bridged ordinary parameters to `NodeCore::KeyframeTrack` and cross-process render IPC snapshots, delivered a `+4,129` LOC Effects panel `Hold/Linear/Bezier` curve drawer with `.ove` persistence tests, and fixed signed FFmpeg PTS diff overflow + `OfxMessageSuite` v1 pointer dispatch (`#59`).
- **Pro Audio Pipeline, Multichannel/Submix Architecture & AI Audio Levels (Merged: `oak#102` / `editor#3` / `#4` / `#29` / `#63` / `#64` / `#65` / `quercus#52` / `#53` / `#60` / `#61` / `#64` / `#68` / `#72` / `#73` / `#74` / `#76`; Open: `quercus#75` / `#77`)** — Built deterministic E2E audio regression tests that surfaced and fixed 3 export/resampling bugs; unified `audio_dsp` kernels and registered EQ/Compressor/Limiter/Gate/Ducking built-in nodes (`68 → 73`); shipped full-stack target-LUFS normalization with true-peak guard (`#61` ⇄ `editor#64`), track-level audio effect chains (`#64` ⇄ `editor#65`), clip gain & Volume/Pan keyframe automation plus read-only snapshot C ABI/SDK (`#68` / `#74`), explicit sidechain Ducking with Kahn topological mixing (`#72` ⇄ `editor#63`), BWF large `time_reference` tests (`#73`), `AV_DISPOSITION_ATTACHED_PIC` probe/stream-index fixes (`#76`), timeline Solo UI (`editor#3`), atomic master-bus editor (`editor#4`), and streaming `render.get_audio_levels` (`editor#29`); actively advancing 5.1 surround & BS.1770-4 loudness weighting and single-layer submix group buses (`quercus#75/#77`).
- **Timeline Editing Hardening & `0.6.2` Release Blockers (`quercus#78` / `#82` ⇄ `editor#90` / `#92` Merged)** — Decoupled multicam AFV auto-mute from user audio disable via runtime-only `afv_muted`, preserved exact `Rational` clipboard bounds with atomic cross-FPS collapse rejection, switched retimed/reversed roll, slide, and ripple trim to `media_in_for_range` with lossless undo snapshots (`#78`), and preserved relative lane offsets with upfront locked-lane validation on retargeted multi-track paste (`#82`); on `release/v0.6` (`editor#90`), fixed Locate Media crashes on local SQLite libraries and unsaved copies, enforced 16 KiB/64 KiB AI endpoint/settings limits and context layout fixes, aligned reversed precision-edit contracts with `quercus#78`, stripped ~216 MiB PDBs from Windows installers, and aligned openKylin/Debian `.deb` + `quercus-speech` CD packaging, then forward-ported the Locate Media persistence, Windows PDB exclusion, and Debian/openKylin CD packaging fixes onto `main` (`editor#92`).
- **Cross-Repo CI Governance & Hardened AI PR Review (`quercus#56/#57/#58` ⇄ `editor#5/#6/#25`)** — Shipped paired lightweight `pr-preflight` workflows (C ABI drift, C11/C++17 syntax, SDK boundary guard, baseline-aware incremental `rustfmt`, submodule check) and security-hardened Kimi AI PR review workflows with two-stage auth, `main`-only protected environments, zero `pwn-request` surface, SSE streaming timeout protection, and billing audit summaries.
- **Official Website & Release Service Hardening + UX (`oak-website#1` & `#2` Merged)** — Preserved all desktop-hardcoded contracts (`/download`, `/bug-report`, `/api/v1/update/latest`); `#1` fixed DB-first release startup preserving UUIDs/R2 keys, R2 cache invalidation, soft-removal preserving `download_logs`, legacy `varchar(255)` validation, and `/admin` token safety; `#2` added the real 0.5 desktop screenshot showcase, architecture/format badges with strict 64-bit OS highlighting, download stats, 4 verified community channels, and bilingual `canonical`/`hreflang`/OpenGraph SEO (green Postgres 16 + `-race` CI).

---

## Contribution Tracker

**39 PRs total** (**37 Merged** / **2 Open**), **`+50,513 / -4,215`** lines changed (**`+46,097 / -4,069`** merged across 37 PRs; **`+4,416 / -146`** open across 2 PRs). Click any index for the technical write-up and standalone patch.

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
| **[27](contributions/27-oak-pr63-audio-ducking-sidechain-ui/README.md)** | `oak-editor` | [quercus#50](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/50) | [#63](https://github.com/OakVideoEditorCommunity/oak-editor/pull/63) | Audio Properties clip Ducking explicit sidechain track picker, atomic commit & 8-locale i18n | `+1,490 / -28` | ✅ `2026-12-24` |
| **[28](contributions/28-oak-pr64-audio-loudness-normalization-ui/README.md)** | `oak-editor` | [quercus#48](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/48) | [#64](https://github.com/OakVideoEditorCommunity/oak-editor/pull/64) | Dedicated target-LUFS & true-peak loudness normalization dialog (presets, Measure readout, 8 locales) | `+1,702 / -8` | ✅ `2026-12-27` |
| **[29](contributions/29-oak-pr65-audio-track-effect-chains-ui/README.md)** | `oak-editor` | [quercus#49](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/49) | [#65](https://github.com/OakVideoEditorCommunity/oak-editor/pull/65) | Track-level audio effect chains modal & track Ducking sidechain routing (multi-track staged drafts) | `+2,320 / -18` | ✅ `2026-12-27` |
| **[30](contributions/30-quercus-pr74-audio-keyframe-snapshots/README.md)** | `quercus` | — | [#74](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/74) | Read-only clip audio keyframe snapshots via C ABI (`787→788`) & safe Rust SDK | `+464 / -30` | ✅ `2026-12-26` |
| **[31](contributions/31-quercus-pr75-multichannel-51-audio/README.md)** | `quercus` | [#51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51) | [#75](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/75) | Multichannel 5.1 sequence audio params C ABI/SDK, preview, BS.1770-4 loudness weighting & E2E | `+958 / -63` | 🟡 Open |
| **[32](contributions/32-quercus-pr76-attached-pic-stream-index/README.md)** | `quercus` | — | [#76](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/76) | Skip `AV_DISPOSITION_ATTACHED_PIC` cover-art streams in probe & propagate video stream index in render | `+337 / -4` | ✅ `2026-12-26` |
| **[33](contributions/33-quercus-pr77-audio-submix-group-buses/README.md)** | `quercus` | [#51](https://github.com/OakVideoEditorCommunity/quercus-engine/issues/51) | [#77](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/77) | Single-layer submix group buses: `.ove`, zero double-mix render, Worker IPC v2, 16 C ABI exports & E2E | `+3,458 / -83` | 🟡 Open |
| **[34](contributions/34-website-pr1-reliability-and-repo-links/README.md)** | `oak-website` | — | [#1](https://github.com/OakVideoEditorCommunity/oak-website/pull/1) | DB-first release persistence, R2 cache invalidation, soft-removal, `varchar(255)` validation & repo links | `+607 / -67` | ✅ `2026-12-22` |
| **[35](contributions/35-website-pr2-showcase-download-ux-seo/README.md)** | `oak-website` | — | [#2](https://github.com/OakVideoEditorCommunity/oak-website/pull/2) | Homepage 0.5 screenshot showcase, download badges/strict 64-bit hints/stats, community links & SEO | `+581 / -44` | ✅ `2026-12-23` |
| **[36](contributions/36-quercus-pr78-multicam-afv-clipboard-retimed-edits/README.md)** | `quercus` | — | [#78](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/78) | Multicam AFV mute decoupling, rational cross-FPS clipboard validation & retimed/reversed roll/slide/trim fixes | `+894 / -302` | ✅ `2026-12-25` |
| **[37](contributions/37-quercus-pr82-multitrack-paste-lane-offsets/README.md)** | `quercus` | — | [#82](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/82) | Preserve relative lane offsets on retargeted multi-track paste, upfront lock checks & invalid `target_track` rejection | `+196 / -23` | ✅ `2026-12-25` |
| **[38](contributions/38-oak-pr90-062-release-blockers-and-packaging/README.md)** | `oak-editor` | — | [#90](https://github.com/OakVideoEditorCommunity/oak-editor/pull/90) | `0.6.2` release blockers: Locate Media crash, AI limits/layout, reversed precision edits & Win/openKylin CD packaging | `+569 / -150` | ✅ `2026-12-28` |
| **[39](contributions/39-oak-pr92-main-port-062-blockers/README.md)** | `oak-editor` | — | [#92](https://github.com/OakVideoEditorCommunity/oak-editor/pull/92) | Forward-port `0.6.2` Locate Media persistence, Windows PDB exclusion & Debian/openKylin CD packaging fixes to `main` | `+323 / -46` | ✅ `2026-12-29` |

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

Reviewed **21 community PRs** (**17 Merged** / **4 Closed after fixes adopted**, totaling **40 formal GitHub reviews** deduplicating migrated `oak#94` → `oak-editor#2`) across OpenFX ABI/CUDA/lifecycle, decode caching, CI security, text rendering, batch render queue, and AI Agent infrastructure:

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
| `quercus-engine` | [#80](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/80) | Layered playback decode cache scaling (verified bounded adaptive sizing with zero blockers, `APPROVED` with non-blocking planar LRU byte-budget follow-up) | ✅ Merged |
| `oak-editor` | [#2](https://github.com/OakVideoEditorCommunity/oak-editor/pull/2) *(was [#94](https://github.com/OakVideoEditorCommunity/oak/pull/94))* | AI agent capabilities (confirm gate, txn, skills) & FFmpeg analysis tools (5 deep static passes catching stranded transaction holders, path security, and real-engine state bugs; converged to 5 production blockers) | ✅ Merged |
| `oak-editor` | [#26](https://github.com/OakVideoEditorCommunity/oak-editor/pull/26) | AI `sequence.set_format` real-backend & undo test coverage (caught syntax/move compile blockers, added in-transaction unknown-sequence check, approved after green 3-OS CI) | ✅ Merged |
| `oak-editor` | [#27](https://github.com/OakVideoEditorCommunity/oak-editor/pull/27) | Batch Render standalone render queue state machine (verified FIFO scheduling, transitions, cancellation, continue-on-failure policy & approved) | ✅ Merged |
| `oak-editor` | [#28](https://github.com/OakVideoEditorCommunity/oak-editor/pull/28) | Text clips & timeline playback fixes (2 rounds flagging unmerged `quercus-engine` submodule pin and verifying debounce snapshot & multitrack audio invalidation fixes) | ✅ Merged |
| `oak-editor` | [#62](https://github.com/OakVideoEditorCommunity/oak-editor/pull/62) | AI release hardening & queued-send visibility (`CHANGES_REQUESTED`, caught 2 data-loss paths in orphan staging cleanup & hidden-panel queued-edit rollback plus MCP `tools/list` schema-load panic — all reproduced & fixed before merge) | ✅ Merged |
| `oak-editor` | [#74](https://github.com/OakVideoEditorCommunity/oak-editor/pull/74) | Responses API providers & ChatGPT OAuth sign-in (`CHANGES_REQUESTED`, caught `ChatGptLogin.SignOutAsync` failing to clear local credentials when offline/revoked/corrupted — fixed by author before branch reorganization) | ⚪ Closed |
| `oak-editor` | [#75](https://github.com/OakVideoEditorCommunity/oak-editor/pull/75) | Document C# methods & decisions across 435 files (`COMMENTED`, programmatically verified `+3,759 / -0` comment-only XML validity and flagged 5 inaccurate comments — all corrected by author) | ⚪ Closed |
| `oak-editor` | [#76](https://github.com/OakVideoEditorCommunity/oak-editor/pull/76) | Reset assistant timeout on streaming progress (verified linked CTS bounds, cancellation vs timeout separation, SSE keepalive handling & dual-protocol unit tests — `APPROVED`) | ✅ Merged |
| `oak-editor` | [#77](https://github.com/OakVideoEditorCommunity/oak-editor/pull/77) | Configure assistant frame & tool batch limits (`CHANGES_REQUESTED`, caught missing `WireJson` on Responses/OAuth serialization triggering false `requestBudget` rejections — fixed with regression test) | ⚪ Closed |
| `oak-editor` | [#78](https://github.com/OakVideoEditorCommunity/oak-editor/pull/78) | Folder tree import, project root filter & PostgreSQL project duplication (`CHANGES_REQUESTED`, caught `FileAttributes.ReparsePoint` skipping Windows OneDrive/cloud placeholders — both blockers fixed by author) | ⚪ Closed |
| `oak-editor` | [#79](https://github.com/OakVideoEditorCommunity/oak-editor/pull/79) | Run AI review after successful PR Preflight (verified `workflow_run` default-branch checkout, zero script injection, dual fork/bot isolation & `head_sha` re-validation — `APPROVED`) | ✅ Merged |

---

## Companion Org Repositories

Beyond cross-repo PRs and code reviews, authored and maintained 2 companion repositories under `OakVideoEditorCommunity`:

- **[OakVideoEditorCommunity/oak-pr-review](https://github.com/OakVideoEditorCommunity/oak-pr-review)** — Tailored PR review, local pre-push CI gate, and English PR drafting agent skill for Oak Video Editor and Quercus Engine.
- **[OakVideoEditorCommunity/openkylin-v3-dep-audit](https://github.com/OakVideoEditorCommunity/openkylin-v3-dep-audit)** — openKylin V3.0 (`huanghe`) dependency integrity empirical audit dataset and reproducible verification scripts.

---

## Using Archived Patches

Archives `02`–`39` ship standard mbox `.patch` files that can be inspected or replayed against their upstream base commits:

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
└── contributions/                                   # 39 self-contained archives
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
    ├── 26-quercus-pr73-bwf-large-time-reference/    # [quercus #73] BWF large time_reference boundary tests (closes #2)
    ├── 27-oak-pr63-audio-ducking-sidechain-ui/      # [oak-editor #63] Audio Properties clip Ducking sidechain routing UI
    ├── 28-oak-pr64-audio-loudness-normalization-ui/ # [oak-editor #64] Target-LUFS & true-peak loudness normalization dialog
    ├── 29-oak-pr65-audio-track-effect-chains-ui/    # [oak-editor #65] Track-level audio effect chains & Ducking sidechain UI
    ├── 30-quercus-pr74-audio-keyframe-snapshots/    # [quercus #74] Read-only clip audio keyframe snapshots (C ABI & SDK)
    ├── 31-quercus-pr75-multichannel-51-audio/       # [quercus #75] Multichannel 5.1 audio params, preview & BS.1770-4 loudness
    ├── 32-quercus-pr76-attached-pic-stream-index/   # [quercus #76] Skip AV_DISPOSITION_ATTACHED_PIC & propagate video stream index
    ├── 33-quercus-pr77-audio-submix-group-buses/    # [quercus #77] Single-layer submix group buses, IPC v2 & 16 C ABI exports
    ├── 34-website-pr1-reliability-and-repo-links/   # [oak-website #1] Website DB-first release sync, R2 cache & security hardening
    ├── 35-website-pr2-showcase-download-ux-seo/     # [oak-website #2] Website screenshot showcase, download UX, community & SEO
    ├── 36-quercus-pr78-multicam-afv-clipboard-retimed-edits/ # [quercus #78] Multicam AFV mute, cross-FPS clipboard & retimed roll/slide fixes
    ├── 37-quercus-pr82-multitrack-paste-lane-offsets/        # [quercus #82] Retargeted multi-track paste relative lane offsets & lock checks
    ├── 38-oak-pr90-062-release-blockers-and-packaging/       # [oak-editor #90] 0.6.2 release blockers & Win/openKylin CD packaging hardening
    └── 39-oak-pr92-main-port-062-blockers/                   # [oak-editor #92] Forward-port 0.6.2 Locate Media & Win/openKylin CD fixes to main
```

</details>

---

<sub>Maintainer: [@liangshengsheng12333](https://github.com/liangshengsheng12333) · License: GPL-3.0</sub>
