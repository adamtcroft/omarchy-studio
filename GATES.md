# Release Gates (`GATES.md`)

Nothing ships as a claimed capability until its gate is green with raw command evidence committed under `receipts/`.

---

## Track A: OS Layer & Benchmarks (`v0.1`)

### A1. Real-Time Readiness (`rtcqs` & `cyclictest`)
- [ ] `rtcqs` reports **100% pass** (0 warnings on audio group/limits, governor, swappiness, inotify, timer frequency, preemptive kernel) on a fresh Omarchy install after enabling `omarchy-studio`.
- [ ] `cyclictest` under synthetic CPU + disk load holds **p99.9 < 100 µs** on `PREEMPT_RT` (`x86_64`) and documents exact baseline vs. tuned numbers on Apple Silicon (`linux-aurora`).

### A2. Measured Loopback Round-Trip Latency (RTL)
- [ ] Physical cable loopback RTL measured with `jack_iodelay` (or equivalent sample-accurate impulse tool) at **48 kHz**, **32 samples** and **64 samples** on at least one class-compliant USB interface.
- [ ] Matched comparison table published on the same interface against **macOS CoreAudio** and/or **Windows ASIO** (including Windows LatencyMon DPC trace if tested on dual-boot `x86_64`).
- [ ] Target: **< 6.5 ms RTL at 64 samples** with **0 xruns**.

### A3. Core Isolation Under AI Load (`audio-rt.slice` vs. `studio-ai.slice`)
- [ ] 10-minute continuous multi-track DAW playback + live monitoring soak at **64 samples @ 48 kHz** while `studio-ai.slice` runs concurrent on-device ML workload (e.g., BS-Roformer stem split or Music Flamingo / LLM inference).
- [ ] Pass bar: **0 PipeWire xruns** throughout the 10-minute soak.

### A4. Studio Freeze & Rollback
- [ ] `omarchy-studio freeze <label>` creates a Limine-bootable Btrfs snapshot and pins audio runtime packages.
- [ ] Verified end-to-end rollback: intentionally break a PipeWire/Wine config, reboot into snapshot, confirm audio stack restored with `/home` session files untouched.

---

## Track B: Agentic Studio Prototype (`v0.1`)

### B1. `omarchy-studio-ear` (Closed-Loop Audio Perception)
- [ ] Zero-copy PipeWire tap captures live DAW master or bus audio without introducing xruns (< 1% CPU on DSP telemetry path).
- [ ] Deterministic Rust/C++ telemetry outputs valid JSON: Integrated/Short-term/Momentary LUFS, True Peak (dBTP), 31-band spectrum, stereo correlation, crest factor, and frequency-masking pairs.
- [ ] Perceptual pass integrates **Music Flamingo** or **Audio Flamingo 3** (running via `omarchy-mlx`, CUDA/ROCm, or `omarchy-cluster`) over a real 30–120s multitrack clip and returns structured mix feedback.

### B2. `omarchy-audio-mcp` (Unified Control Plane)
- [ ] Single local MCP server exposes:
  - PipeWire controls (quantum, sample rate, profile switch, loopback/aggregate wiring, xrun counter).
  - At least one native DAW backend (**REAPER 7** first, then **Ardour 9** / **Bitwig 6**) with full native Undo support.
  - At least one hardware mixer backend (`alsa-scarlett-gui` ALSA controls or `oscmix`).
- [ ] End-to-end closed-loop demo: natural-language mix critique -> `omarchy-studio-ear` reads actual mix -> agent applies real EQ/level automation via MCP -> re-measures LUFS/masking delta -> cleanly undoable in the DAW.

### B3. Prompt-to-Native-CLAP Live DSP Synthesis
- [ ] Agent generates a `.cmajorpatch` or Faust `.dsp` effect from a text prompt, compiles it to a native `.clap` binary for the host architecture (`x86_64` or `aarch64`), and hot-loads it into the DAW.
- [ ] Mandatory automated safety harness passes **before** loading into the live audio graph:
  - 0 NaN / Inf / denormal outputs on impulse, silence, white noise, and +6 dBFS stress inputs.
  - DC offset < -60 dBFS.
  - Parameter sweep produces no digital clicks/zipper spikes above threshold.
  - Single-instance DSP CPU budget < 2% at 64 samples @ 48 kHz.

---

## Packaging Promotion Gate (Before PR to `omacom/omarchy-pkgs`)
- [ ] Track A (A1–A4) and Track B (B1–B3) all green with committed receipts.
- [ ] Clean `makepkg` build of `packaging/omarchy-studio/PKGBUILD` on `x86_64` and `aarch64`.
- [ ] Clean install & uninstall test on stock Omarchy leaving zero stray configs when uninstalled.
