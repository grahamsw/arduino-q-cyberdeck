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
    - Active mode glyph (`WRITE`, `GPIO`, `SYNTH`, `RECON`)
    - Session word-count progress bar during freewriting
    - Wi-Fi online/air-gapped badge
    - Beat clock / step sequencer or VU meter in synth mode
    - RF density bar or packet-activity waterfall in recon mode
- **External Display Workflows:**
  - *Wireless casting on demand (Option 1):* Launch **Miracast / Wi-Fi Direct (`gnome-network-displays`)**, **Chromecast** (Chromium Desktop Cast, `catt`, or `mkchromecast`), or **Sunshine/Moonlight** for external displays without rebooting. Keep casting disabled during ultra-low-buffer audio work to avoid Wi-Fi/encoder jitter.
  - *Wired DP Alt-Mode dock toggle:* Provide a helper script wrapping `arduino-linux-config` to switch the `.dtbo` display profile between internal MIPI-DSI and wired USB-C DisplayPort Alt-Mode across reboots.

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
- **Palm / Accidental Touch Suppression:**
  - Automatically disable touchscreen digitizer input (via compositor rule or `xinput`) when entering Freewriter mode so stray finger brushes never jump the cursor while typing.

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

### Linux Audio Pipeline & Latency Tuning
- **Primary Output (UAC2):** Route audio directly through **ALSA (`hw:`)** or **PipeWire / JACK (`pw-jack`)** into a dedicated **USB Audio Class 2.0 (UAC2)** DAC or 2-in/2-out audio interface feeding external speakers. Avoid Bluetooth audio for live coding or performance due to high latency.
- **Realtime Privileges & Buffers:** Add the user to the `audio` group, configure PAM realtime limits (`rtprio` / `memlock`), and tune period/buffer sizes (64–128 samples @ 48 kHz) for ~4–8 ms output latency (~6–12 ms round-trip) without dropouts. If running anything inside App Lab / Docker containers, explicitly pass `/dev/snd` and audio group permissions into the container.
- **Optional `PREEMPT_RT` Upgrade Path:** If tighter scheduling determinism is wanted on Linux, compile/boot a custom `CONFIG_PREEMPT_RT` Debian kernel with CPU core isolation (`isolcpus`) on 1–2 Cortex-A53 cores plus USB IRQ pinning for the audio interface.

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

### Dual-Brain STM32 Synth Roles ("Control Surface" + "Mini-Bela" DSP)
Because the STM32U585 sits right next to the Linux audio engine, it supports two complementary hardware-synth workflows:

1. **Deterministic Hardware Control Surface:**
   - Plug potentiometers, rotary encoders, faders, or switches into the exposed UNO GPIO / Qwiic bay.
   - Sample them deterministically on the STM32 and stream changes via `arduino-router` (or raw UART) to a lightweight Linux bridge converting values into **OSC / ALSA MIDI** messages for SuperCollider, Pure Data, or ORCA.
   - Mirror clock pulses, active step patterns, or audio levels onto the onboard **8×13 LED matrix**.
2. **Optional Hard Real-Time "Mini-Bela" Audio Coprocessor:**
   - Run bare-metal / Zephyr C++ or **Faust** DSP directly on the **STM32U585** driving an external I²S codec/DAC over hardware **`SAI1` / `SAI2`** for true **sub-2 ms deterministic audio latency**, while using Linux for pattern sequencing, live-coding UI, and preset management over `arduino-router` or raw UART (`/dev/ttyHS1`).

### Touch & Expressive Performance Surfaces
- **7" Multi-Touch Synth UIs (`Open Stage Control`):** Run **Open Stage Control** locally on Debian (or Pure Data touch GUIs) for reconfigurable TouchOSC-style multi-fader banks, X-Y Kaoss pads, step sequencers, and trigger grids speaking native OSC directly to SuperCollider, Pure Data, or ORCA.
- **Compact Touchpad as X-Y FX Pad:** If using a capacitive pad (e.g., Cirque `35/40 mm` or Azoteq `TPS43`), optionally switch it in Synth mode from mouse pointer to raw `X/Y/pressure` OSC output for real-time filter/FX sweeps (while using the 7" touchscreen or a 90s red trackball for navigation).
- **Velocity-Sensitive Drum/Trigger Pads on STM32:** For genuine finger-drumming, plug 2–4 cheap **piezo discs or FSR pads** into the exposed **STM32U585 analog ADC pins** for true sub-millisecond velocity-sensitive triggers routed to Linux OSC/MIDI or STM32 DSP.

---

## 5. Mode 4: Network & RF Observatory ("Cyber / Recon Mode")

### Vision & Ethical Guardrails ("For Good")
Inspired by the terminal aesthetic of *The Matrix Reloaded* (where Trinity runs `nmap` and an SSH exploit in a real split-pane terminal) and critical-engineering art like **Julian Oliver's *Transparency Grenade***, this mode makes invisible wireless chatter and insecure network services tangible—strictly for privacy awareness, education, and hardening your own devices:

- **Passive RF Observation (Listen-Only):** Read public broadcast metadata only—no packet injection, no deauthentication attacks, and no decryption or capture of private payloads.
- **Privacy-Respecting Demo Mode:** When demonstrating ambient RF leakage in public spaces, hash or truncate MAC addresses and aggregate counts/categories (e.g., *"14 BLE trackers / 22 phone beacons / 3 open Wi-Fi APs"*) rather than logging or displaying raw identifiers.
- **Active Auditing (Authorized Networks Only):** Restrict port scans, service probing, and vulnerability checks strictly to networks you own or have explicit permission to test (e.g., your home IoT VLAN or an isolated lab router).

### Passive RF & Ambient Airspace Stack
- **`Kismet`:** Unified passive observer combining Bluetooth/BLE (via the onboard BT 5.1 chip), 802.11 Wi-Fi frames (with an optional external `MT7612U`/`MT7921U` monitor-mode adapter), and optional receive-only `RTL-SDR` (`rtl_433`) ISM telemetry.
- **Custom Terminal HUD (`tmux` + Python `Textual` / `Rich`):** Green/amber monochrome split-pane terminal dashboard displaying:
  - Anonymized BLE broadcast activity (Apple Continuity/FindMy pings, wearables, trackers, vendor OUIs, RSSI proximity bars)
  - Wi-Fi posture summary (Open/WEP vs. WPA2/WPA3 networks, channel congestion, hidden SSIDs)
  - Local LAN chatter on connected networks (**mDNS / Bonjour** via `avahi-browse`, **SSDP / UPnP**, and **ARP** announcements)

### Active Defensive Auditing & IoT Hygiene (Authorized Networks Only)
- **`nmap` + `arp-scan`:** Fast host discovery, port/service version fingerprinting (`-sV`), and defensive scripts (`--script vuln`) to surface common home/IoT misconfigurations:
  - Unencrypted management/shell protocols (Telnet, plain HTTP, FTP)
  - Exposed UPnP port-forwarding services or unauthenticated SMB shares
  - Weak TLS/ciphers (`testssl.sh`) or default IoT web admin panels
  - Optional targeted **Nuclei** defensive templates paired with plain-English remediation checklists
- **Genuine Terminal Diagnostics:** **`termshark`** / `tshark` (live packet inspection), **`bandwhich`** (per-process socket bandwidth), **`trippy`** / `mtr` (path/latency tracing), and **`wavemon`** (Wi-Fi signal/SNR monitor) for authentic terminal visuals backed by real utility.

### Cross-Mode Synergy (LED Matrix & "Sonic Recon")
- **8×13 LED Matrix RF HUD:** Stream live anonymized BLE/Wi-Fi density bars or packet-arrival waterfalls from Linux to the STM32 over `arduino-router`.
- **Mode 3 + Mode 4 Crossover ("Sonic Recon"):** Route anonymized ambient wireless/mDNS event pulses over OSC into **SuperCollider** or **Pure Data** to sonify the invisible RF activity in a room—turning the cyberdeck into a generative ambient instrument driven by local wireless weather.
