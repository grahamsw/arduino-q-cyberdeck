# Hardware Architecture

This document captures the hardware capabilities, integration options, and platform-specific constraints of building a cyberdeck around the **Arduino UNO Q (4GB)**.

---

## 1. Core Compute Platform: Arduino UNO Q (4GB, SKU ABX00173)

| Subsystem | Specification | Role in Cyberdeck |
| :--- | :--- | :--- |
| **MPU (Linux Brain)** | Qualcomm Dragonwing QRB2210 — Quad-core 64-bit Arm Cortex-A53 @ 2.0 GHz | Runs Debian Linux, editors, audio engine, CLI tools, and optional micro-LLMs |
| **GPU** | Adreno 702 @ 845 MHz | Hardware display composition and graphics |
| **RAM** | 4 GB LPDDR4X (unified) | Shared across OS, GUI/TUI, synth DSP, and any local AI models |
| **Storage** | 32 GB onboard eMMC | Fast onboard boot/root storage (no microSD required) |
| **MCU (Real-Time Brain)** | STMicroelectronics STM32U585 — Arm Cortex-M33 up to 160 MHz (2 MB Flash, 786 KB SRAM) | Runs Arduino Core on Zephyr RTOS for deterministic GPIO, PWM, ADC, SPI/I²C |
| **Inter-Processor Link** | `arduino-router` (MessagePack-RPC over Unix socket via `Arduino_RouterBridge`) or raw UART (`/dev/ttyHS1` ↔ `Serial1`) | Connects Linux scripts/synths/UI to real-time STM32 sketches |
| **Wireless** | Dual-band Wi-Fi 5 (2.4/5 GHz) + Bluetooth 5.1 | Syncing, remote AI coding agents, or BT peripherals (toggleable off for air-gapped writing) |
| **USB-C Port** | USB 3.1 (role-switching), Power Delivery, DisplayPort Alt-Mode (via ANX7625 MIPI-to-DP bridge) | Single-cable power/hub/display option (see Power & Host Mode gotchas below) |
| **Onboard I/O & UI** | Classic UNO headers, Qwiic I²C port, integrated 8×13 LED matrix, bottom `JMEDIA` & `JMISC` high-speed headers | Exposed hacking bay, modular I²C expansion, and ambient status matrix |

---

## 2. Audio Architecture (Priority: Unrestricted, Low-Latency)

Low-latency, unrestricted stereo audio is a core requirement for this build. That makes the audio subsystem an explicit design driver rather than an afterthought.

### Why Media Carrier Built-in Audio Is *Not* the Primary Synth Stage
- **PMIC-Driven Codec:** Analog jacks on the Arduino UNO Media Carrier are driven over `JMISC` by the Qualcomm **PMIC's integrated audio codec**, not a dedicated pro-audio DAC/codec.
- **Line Out Is Differential Mono:** Critically, the Media Carrier's 3.5 mm **Line Out** TRS jack carries a **differential mono pair (`LINEOUT_P` / `LINEOUT_M`)**, *not* an unbalanced stereo Left/Right signal. Plugging a standard stereo 3.5 mm aux cable into Line Out causes single-channel anomalies or phase cancellation (unbalanced stereo headphone output is only on the CTIA TRRS headset jack).
- **Role in This Build:** Treat any Media Carrier audio jacks strictly as a casual/backup headphone path—not the main synth output.

### Tier 1 (Primary Linux Audio): Dedicated USB Audio Class 2.0 (UAC2) Interface / DAC
- **Hardware:** Use a class-compliant **USB Audio Class 2.0 (UAC2)** stereo DAC or compact 2-in/2-out USB audio interface, either panel-mounted internally to chassis 3.5 mm / 1/4" jacks or connected via an exposed USB port. This guarantees clean, unrestricted stereo line-level output (and optional low-noise audio input).
- **USB Hub Requirement (Isochronous Audio):** Cheap single-TT USB hubs frequently trigger USB isochronous dropouts (`xruns`) when sharing a bus with keyboard/touch HID traffic. Use a quality powered **multi-TT USB 3.x hub** with clean power delivery.
- **Expected Latency & Kernel Path:**
  - On stock Debian using direct **ALSA (`hw:`)** or **PipeWire/JACK (`pw-jack`)** at 64–128 samples @ 48 kHz, expect roughly **~4–8 ms output latency** (~6–12 ms round-trip).
  - For tighter determinism on the quad-core Cortex-A53, Debian supports compiling a custom **`PREEMPT_RT` Linux kernel (`CONFIG_PREEMPT_RT`)** combined with CPU core isolation (`isolcpus`) and IRQ affinity tuning.

### Tier 2 (Optional "Mini-Bela" Hard Real-Time Audio): STM32U585 `SAI` / I²S Coprocessor
- **Hardware DSP Capability:** The onboard **STM32U585** (160 MHz Arm Cortex-M33 with hardware FPU + DSP extensions, 786 KB SRAM, 2 MB Flash) embeds **two Serial Audio Interfaces (`SAI1` and `SAI2`)** supporting I²S, TDM, PCM, and S/PDIF, plus dual **12-bit DACs** on `A0`/`A1`.
- **Sub-2 ms Deterministic Engine:** Keeping SAI/I²S-capable pins unobstructed in the GPIO bay (configured via a Zephyr `.dts` overlay) allows wiring a compact external I²S DAC or codec breakout—such as a **`PCM5102A`** (stereo line out) or **`WM8731` / `ES8388` / `SGTL5000`** (stereo line/mic I/O; keep I²S wires `<10 cm`)—for true **Bela-like sub-2 ms deterministic audio DSP** on the MCU, controlled from Linux over `arduino-router` or raw UART (`/dev/ttyHS1` ↔ `Serial1`).

---

## 3. Display Architecture (Internal ~7" Touch + External Display)

The Qualcomm QRB2210 has a **single display pipeline** muxed between `JMEDIA` (**MIPI-DSI**) and the onboard `ANX7625` bridge (**USB-C DisplayPort Alt-Mode**). **They cannot drive two screens simultaneously.** Switching between MIPI-DSI and USB-C DisplayPort requires updating the active Device Tree Overlay (`.dtbo`) via `arduino-linux-config` (or Arduino App Lab) and **rebooting**.

With UAC2 audio prioritized, two display layouts fit cleanly:

### Option 1 (Recommended for Cleanest USB Audio Bus): Media Carrier (DSI Only) + Waveshare `7-DSI-TOUCH-A` + Wireless / Reboot-Dock External Display
- **Internal Panel:** **Waveshare `7-DSI-TOUCH-A`** (7" IPS, 720×1280 hardware resolution, capacitive touch) plugged into the UNO Media Carrier's 22-pin FPC `DISPLAY` port.
  - *Handling note:* Connect or disconnect the 22-pin FPC ribbon only while the UNO Q is **completely unpowered**.
- **Audio Bus Advantage:** Both video and I²C touch run over the single MIPI-DSI FPC ribbon, leaving **zero display conversion and zero USB touch polling traffic** on the USB-C bus—the USB hub is reserved strictly for keyboard, touchpad, and UAC2 audio.
- **External Display (No Reboot — Wireless):** Stream/cast the desktop on demand over Wi-Fi via **Miracast / Wi-Fi Direct (`gnome-network-displays`)**, **Chromecast** (Chromium Desktop Cast / `catt` / `mkchromecast`), or **Sunshine/Moonlight** / VNC.
  - *Audio note:* Wireless casting adds CPU encoding and Wi-Fi interrupt load, so disable casting whenever running minimum-buffer low-latency audio.
- **External Display (Wired — Desk Dock):** Toggle the display profile via `arduino-linux-config` and reboot to bring up native **USB-C DisplayPort Alt-Mode** on an external monitor (internal 7" DSI sleeps).

### Option 2: USB-C PD Hub (HDMI Out) + Internal 2-Way HDMI Switch / External Port (No Media Carrier)
- **Topology:** Route USB-C DisplayPort Alt-Mode → HDMI into either an internal 7" HDMI/USB touchscreen or an external HDMI port via a compact physical **2-way HDMI switch** (or accessible HDMI pass-through).
- **Pros:** Eliminates the Media Carrier's cost and stack height; allows **zero-reboot, zero-wireless-overhead** switching to a wired external monitor.
- **Trade-offs:** More internal cable bulk inside the chassis, and **UAC2 audio shares the USB-C hub** with USB touch digitizer polling, HID input, and DP Alt-Mode (easily within USB 3.1 bandwidth, provided the hub is multi-TT and well-powered to prevent audio xruns).

---

## 4. Input: Keyboard & Touchpad

- **Wired USB (Preferred for Cyberdeck Ergonomics):**
  - Compact mechanical keyboard (40%, 60%, or ortholinear) + standalone USB trackpad module (e.g., Cirque GlidePoint or compact OEM touchpad) routed through an internal USB hub.
  - Zero wireless wake latency, no extra batteries to charge, and rock-solid reliability during rapid live-coding or freewriting sessions.
- **Bluetooth (Alternative):**
  - Reduces internal wiring and allows detaching the keyboard, at the expense of wake lag and battery management.

---

## 5. Exposed GPIO & Hacking Bay

To make hardware tinkering natural without tearing down the cyberdeck:

- **Recessed Top/Side Bay:** Keep the UNO Q top headers, Qwiic port, and 8×13 LED matrix accessible through a clean chassis cutout, ideally paired with a small captive mini-breadboard tray and Qwiic daisy-chain slot. Preserve clear access to `SAI1`/`SAI2` pins if planning external STM32 I²S codec experiments.
- **Physical Cyberdeck Controls via GPIO:** Dedicate 1–2 pins (or a Qwiic module) to tactile hardware controls such as:
  - **Mode toggle / rotary switch** (Freewriter ↔ GPIO Lab ↔ Synth ↔ Recon)
  - **Hardware Wi-Fi / radio kill switch** (triggers `rfkill block wifi` on Linux for distraction-free writing)
- **Synth Control Surface:** Exposed analog pins and digital/Qwiic inputs can host plug-in potentiometers, rotary encoders, or arcade buttons read by the STM32 and streamed to the synth engine.

### Exposing the Onboard 8×13 LED Matrix

![Concept render of recessed Arduino UNO Q bay with smoked-diffuser 8x13 LED matrix](images/led-matrix-bay-concept.png)

- **Board Geometry Advantage:** The UNO Q's **8×13 blue SMD LED matrix** (104 PWM-dimmable pixels driven by the STM32U585) sits nearly flush on the top PCB face (~1 mm tall), whereas the two flanking female Arduino UNO GPIO header strips stand ~8.5 mm tall. Bringing the enclosure bezel flush with the top of those GPIO headers naturally creates a **~7.5 mm vertical pocket** right over the LED matrix.
- **Recommended Method — Flush Smoked Diffuser + 3D-Printed 8×13 Pixel Baffle:**
  - Fill that ~7.5 mm pocket with a thin, dark 3D-printed **8×13 egg-crate light baffle** topped with a flush **1.5–2 mm matte smoked acrylic (PMMA) lens**.
  - Prevents optical bleed between adjacent SMD LEDs, tames harsh night-time glare during Freewriter mode (on top of STM32 PWM dimming), seals exposed PCB pads from stray jumper leads, and sits clean/stealthy when powered off.
- **Thermal Clearance:** Keep machined ventilation slots (or a low-profile heatsink cutout) adjacent to the LED window over the Qualcomm QRB2210 SoC so the covered diffuser pocket does not trap processor heat.
- **Alternative Mounts:**
  - *Angled Shoulder / Visor Mount (30–45°):* Tilts the UNO Q bay toward eye level beside the 7" display (pairs naturally with the short 22-pin FPC ribbon when using Option 1 MIPI-DSI).
  - *Clear / Smoked Skeleton Window:* A single laser-cut polycarbonate window spanning the center of the board for a raw exposed-PCB look (simpler to fabricate, though without per-pixel baffle separation).

---

## 6. RF, Networking & Expansion Ports (Recon / Observatory Mode)

To support passive wireless observation and defensive LAN/IoT auditing cleanly without compromising the core cyberdeck enclosure:

### Onboard Wireless (`WCBN3536A` — Wi-Fi 5 + Bluetooth 5.1)
- **Bluetooth / BLE:** Works out of the box on Debian (`BlueZ`, `btmon`, `bleak`, `Kismet`) for passive BLE advertisement scanning and device/vendor beacon inspection.
- **Wi-Fi Monitor Mode Restriction:** Standard managed-mode AP scanning (`iw`, `nmcli`) works natively, **but raw 802.11 monitor mode** (needed to passively capture probe requests and management frames) is generally unsupported/restricted on stock Qualcomm mobile Wi-Fi drivers (`Operation not supported`).

### Accessible USB Expansion (Plan Into Enclosure Early)
Reserve at least **one externally accessible USB port** on the cyberdeck's powered hub so network/RF hardware can plug in cleanly when needed:
- **Monitor-Mode USB Wi-Fi Adapter:** Choose chipsets with mainline in-kernel ARM64 Debian drivers—such as **MediaTek `MT7612U`** (`mt76x2u`, dual-band) or **`MT7921U`** (`mt7921u`)—to avoid brittle out-of-tree Realtek DKMS driver builds. Optional future upgrade: mount a compact USB Wi-Fi module internally wired to a bulkhead SMA antenna jack.
- **Compact USB Gigabit Ethernet Dongle:** Enables direct wired patching into home routers/switches or isolated IoT test VLANs for authorized audits.
- **Optional Receive-Only `RTL-SDR` Dongle:** Supports passive ISM-band (`433` / `868` / `915 MHz`) telemetry decoding via `rtl_433` (weather sensors, TPMS, smart utility meters) for purely passive RF awareness.

---

## 7. Critical UNO Q Hardware Gotchas

Design power distribution, audio routing, and the GPIO bay around these board-specific behaviors from day one:

### 1. Power Input vs. USB-C Host Mode (`VIN` Caveat)
- **Cleanest setup (USB-C PD Hub):** Powering the UNO Q through a **USB-C PD passthrough hub** connected to a stable USB-C PD power bank or wall supply (≥5V/3A; 30W–65W PD recommended when driving display + hub + peripherals) allows USB-C Host mode to negotiate automatically.
- **`VIN` (7–24V) setup caveat:** If you power the board via `VIN` from a raw battery pack instead of USB-C, the PMIC/USB controller does **not** detect USB-C power at boot, disables the 5V VBUS output on the USB-C port, and defaults to **Device mode** (`lsusb` appears empty).
  - To use USB peripherals while powered via `VIN`, you must **both**:
    1. Force USB Host mode (by bridging the designated pins on the `JCTL` header—**strictly 1.8V logic; never apply 3.3V or 5V**—or via a boot-time systemd/software override), **and**
    2. Use an **externally powered USB hub** so downstream devices do not depend on UNO Q VBUS.

### 2. Mixed Voltage Domains (Protect Your Pins)
- **Top UNO Headers (STM32U585):** **3.3V logic**. Most digital pins are 5V-tolerant, **but analog input pins (`A0`–`A5`) are NOT 5V-tolerant** (max ~3.6V).
- **Bottom High-Speed Headers (`JMEDIA` / `JMISC` / `JCTL`):** **1.8V logic** on MPU pins (`JMISC` mixes 3.3V MCU and 1.8V MPU domains).
- **Mitigation:** Clearly silk-screen or label `3.3V LOGIC (ANALOG NOT 5V TOLERANT)` on the cyberdeck's exposed GPIO bay bezel.

### 3. Power Headroom for Display & Audio
- Under-voltage causes DSI screen initialization failures, backlight flicker, or sudden brownouts when compiling sketches or running audio DSP. Budget for a **5V/3A minimum rail** (or 30W+ USB-C PD passthrough) with clean power filtering if sharing battery power with an audio DAC/amp stage.

### 4. Media Carrier Line Out Is Differential Mono
- Never wire a standard unbalanced stereo aux cable into the Media Carrier's 3.5 mm **Line Out** TRS jack expecting stereo audio—it carries a single balanced mono signal (`LINEOUT_P` / `LINEOUT_M`). Use a dedicated UAC2 USB audio interface/DAC (or STM32 I²S DAC) for primary stereo synthesis.

### 5. USB Hub Quality for Isochronous Audio
- Do not route a UAC2 audio interface behind a cheap single-TT USB hub shared with keyboards, touchscreens, or storage—use a quality powered **multi-TT USB 3.x hub** to avoid audio buffer dropouts (`xruns`).

### 6. Onboard Wi-Fi Monitor Mode Restriction (`WCBN3536A`)
- Do not assume the built-in Wi-Fi chipset can enter raw 802.11 monitor mode. Use an external mainline-supported USB Wi-Fi dongle (e.g., `MT7612U` or `MT7921U`) whenever passive Wi-Fi frame or probe-request capture is required.
