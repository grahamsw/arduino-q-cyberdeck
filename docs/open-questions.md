# Open Questions & Design Decisions

Track architectural decisions here before finalizing the Bill of Materials (BOM), enclosure CAD, and OS provisioning scripts.

---

## 1. Form Factor & Enclosure
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **Clamshell laptop:** Hinged ~7" screen, protected when closed, compact footprint.
  - **Chunky wedge / slab:** Fixed-angle ~7" screen above keyboard (classic TRS-80 Model 100 / cyberdeck silhouette), very sturdy for typing and GPIO tinkering.
  - **Pelican / rugged case:** Built into a hard shell with generous internal room for batteries, speakers, and breakout bays.

## 2. Power Strategy
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **Portable battery (USB-C PD power bank):** Simplest integration; avoids `VIN` host-mode/VBUS workarounds if feeding a USB-C PD passthrough hub.
  - **Internal LiPo/Li-ion pack + BMS -> `VIN` (7–24V) or 5V/3A buck:** Cleaner internal battery build, requires forcing USB-C Host mode (`JCTL` jumper or systemd override) + externally powered USB hub if powering via `VIN`.
  - **Mostly desk-tethered (wall USB-C PD PSU):** Maximum power headroom with zero battery weight.

## 3. Display & Audio Hardware Path
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **Path A (Recommended):** Official **Arduino UNO Media Carrier** + **Waveshare `7-DSI-TOUCH-A`** (7" IPS capacitive touch via single FPC ribbon) + built-in 3.5 mm Line Out.
  - **Path B:** Powered USB-C PD hub + generic 7" HDMI/USB touchscreen + class-compliant USB-C audio DAC/interface.

## 4. Keyboard & Touchpad Hardware
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **Wired USB mechanical (40% / 60% / ortholinear) + standalone USB trackpad** (e.g., Cirque GlidePoint or compact touchpad module) — zero wake lag, no secondary batteries.
  - **Bluetooth keyboard/trackpad** — fewer internal cables, accepts wireless wake latency and separate charging.

## 5. Freewriter / Typewriter UX
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **Terminal-first TUI:** Boot straight into tmux / Neovim (`zen-mode`) or WordGrinder; ultra-fast, minimal RAM, pure typewriter feel.
  - **Touch-friendly GUI:** Minimal compositor + GUI Markdown editor for easier touch navigation alongside keyboard use.

## 6. Live-Coding Synth Stack
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **SuperCollider + Renardo / FoxDot** (Python pattern language)
  - **SuperCollider + TidalCycles**
  - **ORCA + Pure Data / FluidSynth / SuperCollider** (TUI sequencer + lean DSP)
  - **Pure Data / ChucK** standalone
  - **Sonic Pi** (evaluate 4 GB RAM footprint carefully)

## 7. External AI Topology (For Coding Agents & Deep Editing)
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **Cloud APIs** (e.g., Claude Code / Gemini CLI / OpenCode over Wi-Fi)
  - **Home workstation over Tailscale** (offloads large local LLMs like Ollama/vLLM to desktop GPU)
  - **Strictly offline-first** (Harper/Vale deterministic proofing + on-demand `llama.cpp` 0.5B–1.5B micro-model only)
