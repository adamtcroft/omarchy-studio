# Agent Instructions — `omarchy-studio`

## Start Here (Every Session)

Read these files in order before changing code or opening PRs:

1. `STATUS.md` — current state, active branches/PRs, and exact next step.
2. `GATES.md` — binary pass/fail gates for `v0.1`.
3. `docs/ROADMAP.md` — full three-layer architecture and locked decisions.
4. Open GitHub issues in Milestone `v0.1 — OS Benchmarks + Agentic Studio Splash` (`gh issue list --milestone "v0.1 — OS Benchmarks + Agentic Studio Splash"`).

At the end of every meaningful session, update `STATUS.md` with what landed, verified command/test output, and the exact next step.

---

## Fixed Product Contract (Locked Decisions — 2026-11-27)

1. **v0.1 Showcase Target (Both Tracks Together):**
   - **Track A (OS Layer & Benchmarks):** `omarchy-studio` real-time tuning, `audio-rt.slice` / `studio-ai.slice` core isolation, PipeWire Pro Audio + Waybar HUD, Limine/Btrfs Studio Freeze, and matched RTL/xrun/`cyclictest` benchmarks against macOS CoreAudio and Windows ASIO.
   - **Track B (Agentic Studio Prototype):** `omarchy-studio-ear` (PipeWire tap -> Rust DSP telemetry + Music Flamingo/AF3), `omarchy-audio-mcp` (PipeWire + REAPER/Ardour/Bitwig + hardware mixer controls), and prompt-to-native-CLAP live DSP synthesis (Cmajor / Faust) passing automated audio safety gates.
2. **Windows Plugin Bridging Scope:**
   - **v1 (`x86_64`):** Isolated, version-pinned `omarchy-wine-audio` runtime decoupled from system Wine + `yabridge` wrapper (`omarchy-vst-bridge`) to eliminate Wine 10/11 `#409` regressions.
   - **v1 (`aarch64` / Apple Silicon):** Native ARM64 DAWs (REAPER 7, Ardour 9) + native ARM64 CLAP/LV2 + Cmajor/Faust + **AudioGridder** client for legacy Windows/macOS/iLok/UAD plugins. Do **not** block v1 on FEX + Wine ARM64EC VST3 emulation.
   - **Post-v1 R&D:** AI-assisted native `aarch64` Windows VST bridging (tracked separately, never a v1 blocker).
3. **Distribution & Packaging:**
   - Build and prove everything inside `joshuaswarren/omarchy-studio` first.
   - Keep `packaging/omarchy-studio/PKGBUILD` and `.omarchy/package.json` aligned with `omacom/omarchy-pkgs` conventions (mirroring `omarchy-mac-ml`) so promoting `Install > Audio > Omarchy Studio` is a thin meta-package PR once `GATES.md` passes.
   - Opt-in only: never bloat base Omarchy default images.

---

## Hard Boundaries

- **Never open PRs, issues, or comments in `AsahiLinux` repos** and never depend on `asahi-installer`. All Apple Silicon kernel/platform integration targets `aurora-silicon/linux` (`integration/aurora`), `omacom/omarchy-mac`, `joshuaswarren/omarchy-mlx`, `joshuaswarren/omarchy-ane`, and `omarchy-cluster`.
- **Naming:** Do not call the Apple Silicon ML stack "Local AI" (that name belongs to another Omarchy project). Name concrete components (`omarchy-mlx`, `omarchy-ane-dkms`, on-device ML).
- **Real-Time Audio Isolation:** Audio DSP threads run on Performance cores (`audio-rt.slice`, `SCHED_FIFO`). On-device ML inference and background agents run on Efficiency cores + GPU/ANE (`studio-ai.slice`) or offloaded via `omarchy-cluster`. Any feature that induces xruns at 64 samples @ 48 kHz fails its gate.
- **Public Repo Hygiene:** Never commit private hostnames, private LAN/Tailscale IPs, credentials, internal lane names, or private personal notes. Cite hardware by model name (e.g., `MacBook Pro M2 Max`, `Focusrite Scarlett 4th Gen`, `RME Babyface Pro FS`).

---

## Benchmarks & Evidence Bar

- Every latency, jitter, or DSP claim requires **matched before/after measurements** with the exact command, kernel version, PipeWire version, interface model, sample rate, quantum/buffer size, and raw output committed in `receipts/YYYY-MM-DD-<slug>.md`.
- Never compare mismatched hardware or hide software buffer latency vs. physical loopback Round-Trip Latency (RTL). Always report **measured loopback RTL** alongside buffer math.

---

## PR Review & Merge Rule

- Use feature branches and pull requests for non-trivial changes.
- Merge when: (1) tests and relevant gates in `GATES.md` pass on the current head, (2) a **model distinct from the implementing model** reviews and passes the exact head commit, and (3) there are no latency, xrun, or audio-safety regressions.
- Never wait for human PR review/merge approval on routine code/doc PRs once those three conditions hold.
