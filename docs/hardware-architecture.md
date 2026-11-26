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

## 2. Display & Audio Integration: Two Paths

Because the UNO Q has a single MIPI-DSI pipeline (which either drives `JMEDIA` directly or feeds the onboard ANX7625 USB-C DisplayPort Alt-Mode bridge), there are two clean ways to wire a ~7" touchscreen and external speaker audio.

### Path A (Recommended): Arduino UNO Media Carrier + 7" MIPI-DSI Touchscreen

- **Carrier Board:** Official **Arduino UNO Media Carrier**, which mates to the bottom `JMEDIA` and `JMISC` high-speed headers.
- **Display:** **Waveshare `7-DSI-TOUCH-A`** (7" IPS, 720×1280 hardware resolution, capacitive touch) — officially supported via a single 22-pin FPC ribbon cable carrying both video and touch.
  - *Handling note:* Only connect or disconnect the 22-pin FPC display cable while the UNO Q is **completely unpowered**. Display selection/activation is managed through Arduino App Lab or `arduino-linux-config`.
- **Audio:** The Media Carrier provides **three 3.5 mm jacks** directly on the board:
  - Dedicated **Line Out** (ideal for connecting powered external speakers or a portable mixer/amp)
  - Headphone / Ear Out
  - CTIA headset mic/phones jack
- **GPIO Accessibility:** Mounting the carrier underneath leaves the entire top **UNO GPIO header**, **Qwiic connector**, and **8×13 LED matrix** fully exposed on top.
- **Trade-off:** Enabling the onboard MIPI-DSI display disables DisplayPort Alt-Mode over the USB-C port (single shared DSI pipeline). For a self-contained cyberdeck, this is usually an easy trade.

### Path B: Powered USB-C PD Hub + 7" HDMI/USB Touchscreen + USB Audio DAC

- **Display:** Any generic 7" HDMI display with a USB touch digitizer, connected through a USB-C hub with HDMI + USB-C PD passthrough.
- **Audio:** A class-compliant **USB-C / USB-A Audio DAC or interface** for speaker output (and optional audio/line input).
- **Pros:** Broad panel choice; easy to swap in a studio-grade low-latency audio interface for synth work; leaves bottom `JMEDIA`/`JMISC` headers unused.
- **Cons:** Significantly more internal cable bulk (USB-C hub, HDMI cable, USB touch cable, USB audio dongle) inside a compact ~7" enclosure.

---

## 3. Input: Keyboard & Touchpad

- **Wired USB (Preferred for Cyberdeck Ergonomics):**
  - Compact mechanical keyboard (40%, 60%, or ortholinear) + standalone USB trackpad module (e.g., Cirque GlidePoint or compact OEM touchpad) routed through an internal USB hub.
  - Zero wireless wake latency, no extra batteries to charge, and rock-solid reliability during rapid live-coding or freewriting sessions.
- **Bluetooth (Alternative):**
  - Reduces internal wiring and allows detaching the keyboard, at the expense of wake lag and battery management.

---

## 4. Exposed GPIO & Hacking Bay

To make hardware tinkering natural without tearing down the cyberdeck:

- **Recessed Top/Side Bay:** Keep the UNO Q top headers, Qwiic port, and 8×13 LED matrix accessible through a clean chassis cutout, ideally paired with a small captive mini-breadboard tray and Qwiic daisy-chain slot.
- **Physical Cyberdeck Controls via GPIO:** Dedicate 1–2 pins (or a Qwiic module) to tactile hardware controls such as:
  - **Mode toggle / rotary switch** (Freewriter ↔ GPIO Lab ↔ Synth)
  - **Hardware Wi-Fi / radio kill switch** (triggers `rfkill block wifi` on Linux for distraction-free writing)
- **Synth Control Surface:** Exposed analog pins and digital/Qwiic inputs can host plug-in potentiometers, rotary encoders, or arcade buttons read by the STM32 and streamed to the synth engine.

---

## 5. Critical UNO Q Hardware Gotchas

Design power distribution and the GPIO bay around these board-specific behaviors from day one:

### 1. Power Input vs. USB-C Host Mode (`VIN` Caveat)
- **Cleanest setup (USB-C PD Hub):** Powering the UNO Q through a **USB-C PD passthrough hub** connected to a stable USB-C PD power bank or wall supply (≥5V/3A; 30W–65W PD recommended when driving display + hub + peripherals) allows USB-C Host mode to negotiate automatically.
- **`VIN` (7–24V) setup caveat:** If you power the board via `VIN` from a raw battery pack instead of USB-C, the PMIC/USB controller does **not** detect USB-C power at boot, disables the 5V VBUS output on the USB-C port, and defaults to **Device mode** (`lsusb` appears empty).
  - To use USB peripherals while powered via `VIN`, you must **both**:
    1. Force USB Host mode (by bridging the designated pins on the `JCTL` header—**strictly 1.8V logic; never apply 3.3V or 5V**—or via a boot-time systemd/software override), **and**
    2. Use an **externally powered USB hub** so downstream devices do not depend on UNO Q VBUS.

### 2. Mixed Voltage Domains (Protect Your Pins)
- **Top UNO Headers (STM32U585):** **3.3V logic**. Most digital pins are 5V-tolerant, **but analog input pins are NOT 5V-tolerant**.
- **Bottom High-Speed Headers (`JMEDIA` / `JMISC` / `JCTL`):** **1.8V logic**.
- **Mitigation:** Clearly silk-screen or label `3.3V LOGIC (ANALOG NOT 5V TOLERANT)` on the cyberdeck's exposed GPIO bay bezel.

### 3. Power Headroom for Display & Audio
- Under-voltage causes DSI screen initialization failures, backlight flicker, or sudden brownouts when compiling sketches or running audio DSP. Budget for a **5V/3A minimum rail** (or 30W+ USB-C PD passthrough) with clean power filtering if sharing battery power with an audio amp/speaker stage.
