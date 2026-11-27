# Project Status & Session Handoff

**Last updated:** 2026-11-27  
**Current Milestone:** `v0.1 — OS Benchmarks + Agentic Studio Splash`  
**Repo:** https://github.com/joshuaswarren/omarchy-studio  
**Distribution state:** Standalone under `joshuaswarren/` (not yet promoted to `omacom/omarchy-pkgs`).

---

## Completed
- 2026-11-27: Completed late-2026 state-of-the-art survey and three-layer architecture roadmap (`docs/ROADMAP.md`).
- 2026-11-27: Locked v1 scope and product decisions (`AGENTS.md`, `GATES.md`).
- 2026-11-27: Bootstrapped public repo, `packaging/omarchy-studio/` template, benchmark harness plan, and Milestone `v0.1` GitHub issues.

## Active Tracks

| Track | Scope | Status | Next Issue / Action |
| :--- | :--- | :--- | :--- |
| **Track A — OS & Benchmarks** | `omarchy-studio` RT tuning, `audio-rt.slice` / `studio-ai.slice`, Waybar HUD, Limine freeze, loopback RTL + `cyclictest` harness | Ready to start | Issue #1 (`omarchy-studio` CLI + RT/PipeWire tuning) & Issue #2 (Benchmark harness) |
| **Track B — Agentic Studio** | `omarchy-studio-ear` PipeWire tap + DSP meters + Music Flamingo, `omarchy-audio-mcp`, Cmajor/Faust prompt-to-CLAP | Ready to start | Issue #5 (`omarchy-studio-ear` tap + Rust DSP telemetry) & Issue #6 (`omarchy-audio-mcp`) |
| **Track C — Software & Bridges** | Isolated `omarchy-wine-audio` (`x86_64`), native `aarch64` CLAP packages, AudioGridder recipes | Queued after v0.1 core | Issue #8 (`omarchy-wine-audio` isolated prefix) |
| **Post-v1 R&D** | AI-assisted native `aarch64` Windows VST bridging | Parked for post-v1 | Tracked in backlog issue; do not block v0.1 |

## Exact Next Step for the Next Session
1. Pick **Issue #1** (OS foundation script + `audio-rt.slice`/`studio-ai.slice` + `rtcqs` automation) and **Issue #2** (reproducible RTL/`cyclictest`/soak benchmark harness) in parallel with **Issue #5** (`omarchy-studio-ear` PipeWire tap + Rust LUFS/spectral/masking engine).
2. Run initial baseline measurements before applying RT tuning so every receipt has a clean matched before/after pair.
3. Update this file and link receipt paths in `receipts/` before ending the session.

## Roadmap review in progress

Captured feedback in [Roadmap review notes](docs/ROADMAP-REVIEW.md), covering VST scope, update safety, native Linux plugin partnerships and licensing, CLAP adoption and migration, an out-of-the-box audio suite, and a simpler default audio setup with Studio controls, interface compatibility, and built-in loopback. The notes also cover MCP support, prompt-to-plugin development, DAW priorities, vendor support, film and TV interchange, and the studio’s intended audience. Verified the open v0.1 milestone issues with `gh issue list --milestone "v0.1 — OS Benchmarks + Agentic Studio Splash"`.

Next review step is to continue through the roadmap and record proposed changes before revising the product decisions.
