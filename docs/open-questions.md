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

## 3. Audio Architecture
- **Status:** Direction Set (Low-Latency Priority)
- **Decision:** Prioritize unrestricted, low-latency stereo audio over a dedicated **USB Audio Class 2.0 (UAC2)** interface on Linux (with a `PREEMPT_RT` kernel upgrade path), while keeping **STM32U585 `SAI1`/`SAI2`** accessible in the GPIO bay for optional Bela-style sub-2 ms I²S DSP. Explicitly avoid relying on the Media Carrier's PMIC-driven differential-mono Line Out as the primary synth stage.
- **Remaining Sub-Decision:**
  - **Internal panel-mounted UAC2 DAC board** (cleanest integrated chassis jacks, stereo out) vs. **compact 2-in/2-out USB audio interface** (adds low-noise stereo/instrument inputs alongside stereo outputs).

## 4. Display & External Monitor Strategy
- **Status:** Direction Set (External Display Required; Wireless Acceptable)
- **Options:**
  - **Option 1 (Cleanest USB Audio Bus):** **Arduino UNO Media Carrier** (for MIPI-DSI only) + **Waveshare `7-DSI-TOUCH-A`** + **wireless casting** (Miracast / Chromecast / Sunshine) for on-the-fly external screens + optional `arduino-linux-config` reboot into wired USB-C DP Alt-Mode when docked.
  - **Option 2 (Zero-Reboot Wired External Display):** Powered multi-TT USB-C PD hub (HDMI out) + **2-way HDMI switch** to a 7" HDMI/USB touchscreen or external monitor (eliminates the Media Carrier, shares USB hub with UAC2 audio).

## 5. Keyboard & Touchpad Hardware
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **Wired USB mechanical (40% / 60% / ortholinear) + standalone USB trackpad** (e.g., Cirque GlidePoint or compact touchpad module) — zero wake lag, no secondary batteries.
  - **Bluetooth keyboard/trackpad** — fewer internal cables, accepts wireless wake latency and separate charging.

## 6. Freewriter / Typewriter UX
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **Terminal-first TUI:** Boot straight into tmux / Neovim (`zen-mode`) or WordGrinder; ultra-fast, minimal RAM, pure typewriter feel.
  - **Touch-friendly GUI:** Minimal compositor + GUI Markdown editor for easier touch navigation alongside keyboard use.

## 7. Live-Coding Synth Stack
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **SuperCollider + Renardo / FoxDot** (Python pattern language)
  - **SuperCollider + TidalCycles**
  - **ORCA + Pure Data / FluidSynth / SuperCollider** (TUI sequencer + lean DSP)
  - **Pure Data / ChucK** standalone
  - **STM32U585 `SAI` + I²S Codec ("Mini-Bela")** running bare-metal/Zephyr C++ or Faust DSP controlled from Linux
  - **Sonic Pi** (evaluate 4 GB RAM footprint carefully)

## 8. External AI Topology (For Coding Agents & Deep Editing)
- **Status:** Open
- **Decision:** TBD
- **Options:**
  - **Cloud APIs** (e.g., Claude Code / Gemini CLI / OpenCode over Wi-Fi)
  - **Home workstation over Tailscale** (offloads large local LLMs like Ollama/vLLM to desktop GPU)
  - **Strictly offline-first** (Harper/Vale deterministic proofing + on-demand `llama.cpp` 0.5B–1.5B micro-model only)

## 9. Network & RF Observatory Expansion Scope
- **Status:** Deferred (Future Mode — Port Budget Noted)
- **Decision:** TBD
- **Options:**
  - **External USB port only (lightest):** Keep one accessible USB port on the chassis hub to plug in a mainline monitor-mode Wi-Fi dongle (`MT7612U` / `MT7921U`), USB Ethernet, or receive-only `RTL-SDR` only when needed.
  - **Built-in cyberdeck RF bay:** Mount a compact internal monitor-mode Wi-Fi module wired to an external SMA antenna jack on the enclosure.
