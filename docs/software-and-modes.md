# Software & Operating Modes

The cyberdeck runs **Debian Linux** on the Qualcomm QRB2210 MPU (4 GB RAM, 32 GB eMMC) alongside **Arduino Core on Zephyr RTOS** on the STM32U585 MCU. Because 4 GB of unified RAM is tight once a GUI, audio server, compiler, or AI tooling are running simultaneously, the system works best as a **mode-focused appliance** rather than a heavy general-purpose desktop.

---

## 1. Base OS & Appliance Shell

- **Minimal Window Manager / TTY-First Architecture:**
  - Prefer a lean tiling compositor/WM (e.g., Sway, Wayfire, i3/Openbox) or pure Linux TTY + tmux for text modes so idle RAM stays well under ~500 MB.
  - Touch support still works cleanly in lightweight Wayland/X11 compositors for mode switching, synth UIs, or file picking.
- **Mode Switcher:**
  - A simple launcher script bound to a dedicated key chord (or read from a physical GPIO toggle/rotary switch on the STM32 via `arduino-router`) that cleanly swaps foreground apps and starts/stops heavy background services (like the audio server or local LLM server) so modes don't compete for RAM.
- **Onboard 8×13 LED Matrix as Ambient HUD:**
  - Drive the integrated 8×13 LED matrix from the STM32 to reflect live system state without cluttering the 7" screen:
    - Active mode glyph (`WRITE`, `GPIO`, `SYNTH`)
    - Session word-count progress bar during freewriting
    - Wi-Fi online/air-gapped badge
    - Beat clock / step sequencer or VU meter in synth mode

---

## 2. Mode 1: Freewriter / Distraction-Free Typewriter (Primary Use)

### Core Typewriter Experience
- **Distraction-Free Editors:**
  - *Terminal-first (lowest RAM, instant launch):* **Neovim** (with `zen-mode.nvim` / `goyo`) or **WordGrinder** running fullscreen on a clean monospace font.
  - *Touch-friendly GUI alternative:* A lightweight Markdown/text editor (e.g., FocusWriter or a minimal GTK/Qt editor) if touch text selection and visual menus are desired.
- **Local-First Persistence:**
  - Drafts stored as plain Markdown / `.txt` files with automatic background local **Git** snapshots (versioned history even offline).
  - Optional sync (Syncthing or `git push`) only when Wi-Fi is deliberately enabled.
- **True Offline Toggle:**
  - Wire a physical toggle switch to GPIO that invokes `rfkill block wifi` (and updates the 8×13 LED matrix) so the cyberdeck becomes a pure, air-gapped typewriter at the flick of a switch.

### AI Proofing & Planning Strategy (4 GB RAM Reality Check)
The Qualcomm QRB2210 is a quad-core Cortex-A53. Mainstream inference tools run **CPU-bound** here (GPU acceleration via Adreno 702 is limited/experimental for standard GGUF runtimes). That creates a clear split between what should run locally vs. externally:

1. **Instant Offline Proofreading (No LLM Needed):**
   - Use deterministic local tooling—**Harper** (`harper-ls`) or **Vale** + `aspell`—for real-time spelling, grammar, and style linting. It runs instantaneously in tens of megabytes of RAM with minimal battery draw.
2. **On-Demand Offline Micro-LLM (Light Planning & Brainstorming):**
   - Run **`llama.cpp`** (`llama-server` on demand, lighter on memory than Ollama) with **Q4-quantized 0.5B–1.5B parameter models** (e.g., **Qwen 0.5B–1.5B**, **Gemma 3 1B**, **SmolLM2-135M/360M/1.7B**).
   - Expect roughly human reading speed for tokens/sec. Ideal for offline outline prompts, rubber-ducking plot/structure ideas, or quick phrasing suggestions—**not** intended for autonomous deep edits or coding.
   - Start/stop on demand rather than keeping loaded continuously so synth and IDE modes keep full RAM headroom.
3. **Optional Deep Editing / Planning (Online):**
   - When connected, a hotkey or CLI helper can pass a draft section to an external cloud LLM API or a larger local model hosted on a home workstation over Tailscale.

---

## 3. Mode 2: GPIO Lab & On-Deck Scripting (+ AI Agents)

### Native Dual-Brain Development Workflow
- **Write, Compile & Flash On-Deck:**
  - Use **`arduino-cli`** directly in the terminal (or **Arduino App Lab** when a graphical flow is helpful) to compile C++ sketches and flash the STM32U585 directly from Debian—no separate laptop needed.
- **Linux ↔ STM32 Bridge:**
  - Standard App Lab / dual-brain projects split into an STM32 sketch (`sketch.ino`) and a Linux Python script (`main.py`) communicating over **`Arduino_RouterBridge`** (powered by the background `arduino-router` MessagePack-RPC daemon over Unix sockets).
  - For bare-metal custom protocols (e.g., ultra-low-latency custom binary streams), `arduino-router` can be stopped to communicate directly over raw UART (`/dev/ttyHS1` ↔ `Serial1`).

### AI Coding Agents Strategy
- **Use External AI (Cloud API or Home LAN Server), Not Tiny Local Models:**
  - Sub-1.5B local models struggle with Zephyr/STM32 C++, hardware pin constraints, and debugging RPC/wiring issues.
  - Instead, run a lightweight **terminal AI coding agent** directly on the cyberdeck (e.g., **Claude Code**, **Gemini CLI**, **OpenCode**, or **Aider**) pointed at a cloud API or a larger home Ollama/vLLM box over **Tailscale**.
  - Because inference happens remotely, the cyberdeck stays cool and responsive while the agent directly inspects local files, edits `.ino` and `.py` scripts, executes `arduino-cli compile` / upload commands, and reads hardware output.

---

## 4. Mode 3: Live-Coding Synth (External Speakers)

### Audio Pipeline
- Configure **PipeWire** (with `pipewire-jack`) or **JACK** with realtime audio scheduling (`rtprio`, `memlock`) outputting to either the **Arduino UNO Media Carrier 3.5 mm Line Out** (Path A) or a **USB-C Audio DAC** (Path B) feeding powered external speakers.

### Lightweight ARM64 Live-Coding Stacks (4 GB Friendly)
Choose engines that run natively without bloated browser/Electron overhead:

- **SuperCollider (`scsynth` / `sclang`) + Renardo / FoxDot (Python):**
  - Clean, battle-tested synthesis server paired with expressive Python live coding (aligns well with Python scripting used elsewhere on the deck).
- **SuperCollider + TidalCycles:**
  - Classic pattern-driven live coding via TidalCycles (Haskell/editor integration) driving `SuperDirt` on `scsynth`.
- **ORCA (2D TUI Sequencer):**
  - Tiny footprint, quintessential cyberdeck aesthetic; drives SuperCollider, **Pure Data (`pd`)**, or **FluidSynth** via MIDI/OSC.
- **Pure Data (`pd`) or ChucK:**
  - Very low CPU/RAM overhead for custom synth patches and procedural DSP.
- *Caveat on heavier stacks:* Browser-based live coders (e.g., Strudel in Chromium) or full GUI **Sonic Pi** consume noticeably more RAM on 4 GB; test carefully or swap audio-only modes cleanly if using them.

### Dual-Brain Hardware Synth Advantage
Because the STM32U585 sits right next to the Linux audio engine:
- Plug potentiometers, rotary encoders, faders, or switches into the exposed UNO GPIO / Qwiic bay.
- Sample them deterministically on the STM32 and stream changes via `arduino-router` (or raw UART) to a lightweight Linux bridge converting values into **OSC / ALSA MIDI** messages for SuperCollider, Pure Data, or ORCA.
- Mirror clock pulses, active step patterns, or audio levels onto the onboard **8×13 LED matrix**.
