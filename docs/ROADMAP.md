# Omarchy Studio — Architecture & Phased Roadmap

**Date:** 2026-11-27  
**Scope:** State-of-the-art survey and full-stack blueprint across the **OS**, **Software**, and **Agentic** layers for making Omarchy the clear best OS for pro audio and music production on `x86_64`, Apple Silicon (`aarch64`), and future Omarchy targets.

---

## 1. The Thesis: Why the Throne Is Open

macOS has owned pro audio for twenty years on two pillars: zero-config CoreAudio and Apple Silicon silence. Windows holds the rest on raw ASIO speed and legacy VST coverage. Both incumbents have accumulated structural rot:

| Dimension | macOS (Tahoe 26.x / CoreAudio) | Windows 11 (ASIO / WASAPI) | Stock Linux (DIY Arch/Ubuntu) | **Omarchy Studio (Target)** |
| :--- | :--- | :--- | :--- | :--- |
| **OS Update Safety** | Annual plugin/AU breakage (Tahoe 26.x broke Native Access, UAD PolyMax state, Logic bounces); pros stay 1 OS behind | Forced updates, telemetry, driver churn | Rolling updates break Wine/yabridge (#409) | **Limine + Btrfs "Studio Freeze"** — atomic pre-update snapshots & 1-reboot rollback with `/home` intact |
| **Latency & Jitter** | 3.8–5.0 ms RTL (32 smp) / 4.8–6.5 ms (64 smp) @ 48 kHz; E-core migration bugs | 3.5–4.5 ms RTL (RME ASIO), ruined by **>1000 µs DPC spikes** (`nvlddmkm.sys`, Realtek NIC, `ACPI.sys`) | 4.8–7.0 ms (32 smp) / 6.5–9.5 ms (64 smp); requires manual `rtcqs` / WirePlumber / kernel tuning | **Mainline `PREEMPT_RT` + P-core cpuset pinning** — deterministic <100 µs kernel jitter, zero DPC roulette |
| **Routing & Multi-Client** | CoreAudio Aggregate Devices; needs paid Loopback/BlackHole for app routing | ASIO locks device to 1 app; clunky virtual cables | PipeWire can do everything, hidden behind CLI/config files | **Zero-config PipeWire Pro Audio** + 1-click Aggregate Devices, virtual loopbacks, AES67/PTP, Waybar quantum/xrun HUD |
| **Plugin Ecosystem** | Gold standard (AU/VST3/CLAP), but Apple breaks kexts/DriverKit | Gold standard (VST3/AAX/CLAP) | Native CLAP/LV2 + fragile Wine/yabridge; ARM64 VST3 bridging broken | **Native CLAP/LV2 + isolated pinned Wine runtime (`x86_64`) + AudioGridder (`aarch64`/DRM) + live agent-compiled CLAP** |
| **AI & Agentic Studio** | Cloud-gated Apple Intelligence; sandboxed DAWs; no OS-level audio graph API | Copilot bloat stealing CPU/DPC; no native DAW bus | Scattered Python scripts; "blind" MCP servers | **First-class closed-loop Agentic Studio** — PipeWire audio tap + on-device Music Flamingo/BS-Roformer/LAION-CLAP + unified MCP + prompt-to-CLAP DSP |

**Strategic Reality:** Omarchy will not beat macOS by merely chasing legacy iLok/UAD plugin parity. It wins by achieving **boring, bulletproof parity at the OS layer**, **honest zero-drama curation at the Software layer**, and an **unfair leapfrog at the Agentic layer** that Apple's sandbox and Microsoft's DPC-ridden stack cannot replicate.

---

## 2. Locked Product Decisions (2026-11-27)

1. **v1 Windows VST Strategy:** Isolated, version-pinned `omarchy-wine-audio` + `yabridge` on `x86_64`; native ARM64 CLAP/LV2 + Cmajor/Faust + AudioGridder on Apple Silicon. AI-assisted native `aarch64` Windows VST bridging is tracked as a **post-v1 R&D** track, not a v1 blocker.
2. **v0.1 Showcase Target:** Ship **OS benchmarks + Agentic Studio prototype together** as the initial public proof point.
3. **Distribution Model:** Prove everything under `joshuaswarren/omarchy-studio` first, then submit a thin opt-in meta-package + menu entry to `omacom/omarchy-pkgs` (`Install > Audio > Omarchy Studio`), mirroring `omarchy-mac-ml`.

---

## 3. State of the Art Summary (Late 2026)

### OS & Kernel
- **Mainline `CONFIG_PREEMPT_RT` (Linux 6.12–6.18+):** Upstream on both `x86_64` and `ARM64`, holding worst-case `cyclictest` bounds under **100 µs** (vs. 15–30 ms spikes on generic desktop kernels).
- **`PREEMPT_RT` vs. `sched_ext` (`scx_lavd`):** `PREEMPT_RT` + `SCHED_FIFO` (`rt.prio = 88`) wins deterministic 32–64 sample studio tracking; `scx_lavd` wins hybrid desktop/gaming workloads at 128–256 samples.
- **PipeWire Pro Audio + AES67/PTP + MIDI 2.0:** `pipewire-jack` handles ~95% of studio workloads, PipeWire ships native AES67 synchronized via `linuxptp`, and modern kernels support MIDI 2.0 UMP natively.
- **Hardware Panels:** `alsa-scarlett-gui` (Focusrite Control parity) and `oscmix` (RME TotalMix replacement over USB MIDI/SysEx/OSC) unlock class-compliant pro hardware; UAD Apollo SHARC DSP remains a proprietary wall best served via AudioGridder.

### DAWs, Formats & Bridging
- **Native Linux DAWs:** REAPER 7 (native Wayland rollout via WDL/SWELL, `x86_64` + `aarch64`, full CLAP), Bitwig Studio 6 (first-class CLAP/PipeWire, `x86_64` AVX2), Ardour 9 (Piano Roll, Clip/Cue recording, Region FX, Perceptual Analyzer, `x86_64` + `aarch64`), Studio One Pro 7 Linux (native Wayland, ARA, Atmos).
- **Open Standards:** **CLAP** (MIT, thread-pool, polyphonic modulation) and **`.dawproject`** (Bitwig, Studio One, Cubase 14+, REAPER via Moss ProjectConverter).
- **The `yabridge#409` Fracture:** Wine 9.22–11.x `win32u`/Wayland changes broke VST GUI embedding; isolating a pinned Wine runtime strictly for audio solves rolling-release breakage permanently.

### Agentic & On-Device Audio ML
- **DAW MCP Servers (`Reaper-MCP`, `ardour-mcp`, `daw-mcp`)** all suffer from the **Blind Agent Problem**: they control session metadata without hearing the rendered audio.
- **Audio Perception Models:** **NVIDIA Audio Flamingo 3** and **Music Flamingo** (Qwen2.5-7B + AF-Whisper, up to 10-minute audio context, theory-aware CoT + GRPO) plus **Qwen2.5-Omni** give local agents real musical ears.
- **On-Device Audio Models:** **BS-Roformer** (SOTA stem separation), **Neural Amp Modeler (NAM)** (zero-latency amp capture), **LAION-CLAP** (local semantic sample search), **ACE-Step 1.5** / **YuE2** (opt-in offline generative sketchpads), accelerated via **`omarchy-mlx`** (`mlx-audio`), CUDA/ROCm, and **`audio.cpp`**.
- **Agent-Authored DSP:** **Cmajor** (LLVM JIT `.cmajorpatch` -> CLAP), **Faust (`faust2clap`)**, and **Rust `nih-plug`** allow agents to synthesize, test, compile, and hot-load native real-time CLAP plugins on both `x86_64` and `aarch64`.

---

## 4. Architecture

```mermaid
flowchart TB
    subgraph L3["Layer 3: Agentic Studio Layer (E-Cores + GPU / omarchy-mlx / ANE / omarchy-cluster)"]
        Agent["Studio Copilot Agent (Voice / Text / TUI)"]
        Ear["omarchy-studio-ear (DSP Meters + Music Flamingo / AF3)"]
        MCP["omarchy-audio-mcp (PipeWire + DAW + MIDI 2.0 + Hardware Mixers)"]
        DSPGen["Live CLAP Synthesizer (Cmajor / Faust / nih-plug)"]
        MLSvc["On-Device ML Services (BS-Roformer, LAION-CLAP Index, NAM, ACE-Step 1.5)"]
    end

    subgraph L2["Layer 2: Software Layer (Opinionated Native + Isolated Bridges)"]
        DAW["Native DAWs (REAPER 7 Wayland, Bitwig 6, Ardour 9, Studio One 7)"]
        NativePlug["Native CLAP / LV2 / NAM + Hot-Loaded Cmajor Plugins"]
        Bridge["Isolated Bridges: omarchy-wine-audio + yabridge (x86_64) | AudioGridder (aarch64/DRM)"]
        HwCtl["Hardware Control Hub (alsa-scarlett-gui, oscmix, qpwgraph, omarchy-audio-tuner)"]
    end

    subgraph L1["Layer 1: OS Layer (P-Cores Only, Hard Real-Time)"]
        PW["PipeWire Pro Audio + WirePlumber Rules + AES67/PTP + MIDI 2.0"]
        RT["Mainline PREEMPT_RT (x86_64 / linux-aurora) + cpuset Core Isolation + rtirq"]
        Snap["Limine + Btrfs Studio Freeze Snapshots + Hyprland Studio Rules"]
    end

    Agent <--> MCP
    Ear --> Agent
    Agent --> DSPGen
    Agent <--> MLSvc
    DSPGen --> NativePlug
    MCP <--> DAW
    MCP <--> PW
    MCP <--> HwCtl
    DAW <--> NativePlug
    DAW <--> Bridge
    DAW <--> PW
    PW -- "Zero-copy tap" --> Ear
    PW <--> RT
    RT --- Snap
```

---

## 5. Phased Execution Plan

### Phase 1 — `v0.1` Splash: OS Benchmarks + Agentic Studio Prototype
- `omarchy-studio` CLI + RT/PipeWire/Hyprland/Waybar HUD + `audio-rt.slice`/`studio-ai.slice` core partitioning + Limine Btrfs freeze.
- Reproducible loopback RTL, `cyclictest`, and 10-min audio+AI load soak benchmark suite (`benchmarks/` + `receipts/`).
- `omarchy-studio-ear` (PipeWire zero-copy tap + Rust DSP meters + Music Flamingo/AF3), `omarchy-audio-mcp` (PipeWire + REAPER 7 + hardware mixer), and prompt-to-CLAP Cmajor/Faust synthesis with safety harness.

### Phase 2 — `v0.2` Zero-Drama Plugin & Ecosystem Parity
- Isolated pinned `omarchy-wine-audio` + `omarchy-vst-bridge` (`x86_64`) with automated CI GUI smoke tests.
- Native `aarch64` CLAP/LV2 builds for top open-source plugins (`zl-equalizer`, `airwindows-consolidated`, `neural-amp-modeler`, `cardinal`, `surge-xt`).
- AudioGridder client/host recipes, `.dawproject` conversion tooling, and AutoEq/REW monitor-bus calibration in `omarchy-audio-tuner`.
- Thin meta-package PR to `omacom/omarchy-pkgs` (`Install > Audio > Omarchy Studio`).

### Phase 3 — `v0.3` Full On-Device Studio Services
- `omarchy-sample-index` (LAION-CLAP semantic sample daemon wired into launcher + MCP).
- `omarchy-stems` (BS-Roformer + neural audio-to-MIDI straight into DAW tracks).
- `omarchy-audio-doctor` (autonomous xrun/IRQ/bridge root-cause agent with Btrfs pre-snapshots).
- `omarchy-cluster` studio offload (silent fanless Apple Silicon tracking laptop offloading heavy ML to studio LAN nodes).

### Phase 4 — Post-v1 R&D
- AI-assisted native `aarch64` Windows VST bridging (FEX + Wine ARM64EC / low-latency IPC bridge) without regressing real-time tracking stability.
- Opt-in private generative sketchpad (`ACE-Step 1.5` / `YuE2`).
