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

## 4. Clamshell Packaging, Size, Weight & Thickness Budget

A folding **clamshell** layout protects the ~7" screen, keyboard, and exposed electronics in a bag while prioritizing compact dimensions, low weight, and a slim closed profile.

### Verified Component Dimensions & Z-Height Drivers
- **Arduino UNO Q PCB:** `68.85 × 53.34 mm` (~25–35 g), `~10.5 mm` overall height (~1.6 mm PCB + ~8.5 mm top female GPIO headers + `<2 mm` bottom components).
- **Arduino UNO Media Carrier (Z-Height Catch):** `68.58 × 53.34 mm` footprint, but stacking it underneath the UNO Q with passthrough headers and 3.5 mm audio jacks pushes vertical stack clearance to **~20–25 mm**—which would force a closed clamshell to **~36–40 mm** thick unless replaced or bypassed.
- **Waveshare `7-DSI-TOUCH-A` (7" 720×1280 IPS):** Active area `155.0 × 88.0 mm`, outer module `189.3 × 120.2 mm`, thickness `9.3 mm` (display driver integrated directly onto the FPC). In a thin lid shell, this builds to a **~11–12 mm lid**.

### Thinness Levers (Targeting ~22–28 mm Closed)
1. **Skip the Full Media Carrier Stack:** Either use a low-profile `JMEDIA`-to-22-pin FPC adapter/custom carrier (~14–15 mm UNO Q stack) **or** choose Display Option 2 (standalone UNO Q at ~10.5 mm + a slim 7" HDMI panel connected via a flat FPC micro-HDMI ribbon).
2. **Low-Profile Keyboard:** Avoid full-height Cherry MX mechanical switches (~18–20 mm tall). Use either a **laptop scissor-switch keyboard module** (~5–6 mm thick) or **Kailh Choc v1 / Choc Mini** low-profile mechanical switches (~11–12 mm total switch+keycap+PCB height).
3. **Flat Internals:** Pair flat **LiPo pouch cells** (~5–6 mm thick) with a stripped-down slim USB-C hub PCB and compact UAC2 DAC PCB rather than thick cylindrical 18650 cells or bulky plastic hub housings.

### Clamshell Mechanical Layout & Hinge Routing
- **UNO Q in the Base (Upper Deck Strip):** Mount the UNO Q horizontally inside a **~55 mm deep rear strip** directly below the hinge and above the keyboard. This keeps the center of gravity low (preventing tip-back when tapping the touchscreen), anchors breadboard wiring firmly on the desk, and places the **8×13 smoked-diffuser LED matrix** immediately below the display like a status bar.
- **Closed Protection & Matrix Peek:** Shutting the lid shields the screen, keyboard, touchpad, GPIO headers, and LED matrix; optionally cut a narrow smoked-acrylic peek window into the lid's front lip (or step the rear UNO strip slightly proud) if you want the 8×13 status matrix visible while folded.
- **Hinge & Cable Routing:** Use laptop friction torque hinges (e.g., ThinkPad/Framework/Southco-style) stiff enough to absorb touchscreen taps without flexing back. Route either the single flexible **22-pin MIPI-DSI FPC ribbon** (Option 1) or a flat **FPC micro-HDMI ribbon + slim 4-wire silicone USB touch cable** (Option 2) in a gentle barrel/S-curve through a hollow hinge channel.

### Two Clamshell Size Classes

| Size Class | Closed Dimensions | Target Weight | Keyboard & Ergonomics | Lid / Screen Fit |
| :--- | :--- | :--- | :--- | :--- |
| **Class 1 — Pocket / Sub-Notebook** | `~205–225 × 140–145 × ~24–28 mm` | `~550–700 g` | ~85 mm deep reduced-pitch (`16–17 mm`) compact keyboard + compact touchpad / TrackPoint below the ~55 mm UNO Q strip | Lid tightly wraps the 7" Waveshare (`189.3 × 120.2 mm`) panel |
| **Class 2 — Full-Pitch Ultracompact** | `~260–285 × 150–160 × ~22–28 mm` | `~700–900 g` | Full **`19 mm` pitch** low-profile scissor or Kailh Choc keyboard (far more comfortable for long freewriting sessions) + wider upper tinkering bay beside the UNO Q | Centers the 7" panel cleanly or scales to an 8"–8.8" screen without enlarging the base |

### Clamshell Concept Renders (With Scale)

Scale props shown alongside each unit: a standard modern smartphone (`~147 × 71 × 8 mm`) and a matte-black ballpoint pen (`~145 mm`).

#### Class 2 — Full-Pitch Ultracompact (Open)
![Class 2 Full-Pitch Ultracompact Clamshell — Open](images/clamshell-class2-open.png)

#### Class 2 — Full-Pitch Ultracompact (Closed Profile)
![Class 2 Full-Pitch Ultracompact Clamshell — Closed Profile](images/clamshell-class2-closed.png)

#### Class 2 — 90s Red Trackball Variant
![Class 2 Clamshell — 90s Red Trackball Variant](images/clamshell-class2-trackball.png)

#### Class 2 — Compact Circular Touchpad Variant (35–40 mm Cirque)
![Class 2 Clamshell — Compact 35-40 mm Circular Touchpad Variant](images/clamshell-class2-mini-touchpad.png)

#### Class 1 — Pocket / Sub-Notebook (Open)
![Class 1 Pocket / Sub-Notebook Clamshell — Open](images/clamshell-class1-pocket-open.png)

### 3-Stage Fabrication Roadmap (Beginner-Friendly Factory Finish)

Getting a clean industrial finish does **not** require hand-cutting sheet metal, routing acrylic, or sanding/painting prints. Use parametric CAD + commercial industrial 3D printing so dimensional precision handles the aesthetics:

- **Parametric CAD + HP MJF PA12 Nylon:** Model the shell in code (**OpenSCAD** or **CadQuery**) driven directly by digital-caliper measurements of off-the-shelf drop-in modules. Order the final enclosure from **JLCPCB** or **PCBWay** in **HP MJF PA12 Nylon (dyed matte black)** (`±0.2 mm` accuracy, fine-grained charcoal finish straight out of the box, typically `~$45–$90` for a clamshell set). Pair with a `~$10` laser-cut `2 mm` matte smoked acrylic LED lens, black **M2.5 hex screws + brass standoffs/heat-set inserts**, and **off-the-shelf laptop friction torque hinges** (never 3D-print friction hinges, as plastic quickly wears sloppy).
- **Stage 1 — Caseless Desk Prototype (Cardboard / Acrylic Backplate, `~$0` shell):** Tape/mount the UNO Q, screen, keyboard, pointer, and audio DAC flat on cardboard or a scrap acrylic sheet first. Prove the Linux stack, synth latency, and daily typing ergonomics—and measure real cable bend radii—before designing a shell.
- **Stage 2 — Cheap Draft Fit-Check Print (PLA):** Print inexpensive PLA test plates or hinge/bezel brackets (local library, makerspace, or a `~$15–$20` draft print) to verify machine-part tolerances, screw alignment, key clearance, and hinge stiffness.
- **Stage 3 — Final MJF PA12 Shell:** Tune any tight CAD tolerances discovered in Stage 2, order the dyed-black MJF PA12 parts + smoked acrylic diffuser, and bolt the already-working electronics straight in with a hex driver.
- **First-Build Clearance Rule:** Leave `~3–5 mm` of grace on Z-height (`~26–30 mm` closed instead of squeezing down to `21 mm`) so off-the-shelf connectors and ribbons clear comfortably without micro-soldering.

---

## 5. Input: Keyboard, Compact Pointers & Synth Control

### Keyboard Transport
- **Wired USB (Preferred for Cyberdeck Ergonomics):**
  - Low-profile scissor-switch or Kailh Choc compact keyboard (40%, 60%, or ortholinear) routed through an internal USB hub.
  - Zero wireless wake latency, no extra batteries to charge, and rock-solid reliability during rapid live-coding or freewriting sessions.
- **Bluetooth (Alternative):**
  - Reduces internal wiring and allows detaching the keyboard, at the expense of wake lag and battery management.

### Compact Pointer Options (Reclaiming Class 2 Space to `~245–260 mm`)
Because the 7" touchscreen and keyboard-first workflows handle most navigation, eliminating or shrinking the base trackpad lets Class 2 drop down to `~245–260 mm` wide or keep a full-width keyboard layout:
- **No Base Touchpad / Pointer At All (`0 mm` extra space — 7" Touchscreen + Keyboard Only):** The simplest build with the fewest parts, fewest chassis cutouts, and narrowest full-pitch footprint (`~245–255 mm`). Works naturally for TTY/TUI writing, live coding, and tapping the 7" lid; the trade-off is reaching up to the screen for fine cursor edits and plugging in a USB mouse when docked to an external monitor.
- **90s Red Trackball (`~25 × 22 mm`):** e.g., **Pimoroni RGB Trackball Breakout** over **I²C/Qwiic** lit glowing red (or a compact optical red trackball module). Delivers unmistakable 90s cyberdeck feel in a tiny footprint and reads cleanly on the STM32U585 Qwiic bus → Linux `uinput` without burning a USB port.
- **Cirque GlidePoint Circle (`35 mm` or `40 mm` diameter):** Watch-face-sized flush matte circular capacitive pad supporting tap-to-click and circular edge scrolling; wires directly over I²C/Qwiic to the STM32 (zero extra USB MCU needed) or via a pre-built USB-C Cirque breakout. Doubles nicely as a miniature **X-Y Kaoss-Pad** filter/FX controller in Synth mode.
- **Azoteq TPS43 (`43 × 40 mm`):** Slim rectangular multi-touch capacitive module if a traditional rectangular pad is desired at roughly half a standard trackpad's footprint.
- **Integrated TrackPoint / Mini-Pad Keyboard (`0 mm` extra deck space):** Drop-in slim keyboard already equipped with a red ThinkPad-style TrackPoint or integrated pointer.

### Expressive Synth Input & Dropping the Touchpad
- **Touchpad vs. 7" Multi-Touch vs. Piezo Pads for Music:**
  - *Capacitive touchpad:* Best as an expressive **X-Y / pressure Kaoss Pad** for continuous filter sweeps and FX modulation—not ideal for crisp velocity drum hits.
  - *7" Multi-touch display:* Ideal for reconfigurable **TouchOSC / Open Stage Control** performance surfaces (multi-faders, step sequencers, X-Y pads, and drum trigger grids).
  - *Genuine finger-drumming:* For true Bela-style sub-millisecond velocity-sensitive drum triggers, plug 2–4 inexpensive **piezo discs or FSR pads** directly into the exposed **STM32U585 analog ADC pins**.
- **Dropping the Touchpad vs. Keeping a Tiny Pointer:** Assuming you keep the **7" capacitive touchscreen** (with a `~$8` matte anti-glare film and automatic software touch-disable during Freewriter mode), **dropping the base touchpad entirely** is completely viable for a keyboard-first deck. A tiny **90s red trackball** or **`35–40 mm` Cirque** stays worthwhile only if you want zero-reach wrist cursor control while typing, an X-Y Kaoss surface below the screen, or built-in mousing when docked to an external display.

---

## 6. Exposed GPIO & Hacking Bay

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

## 7. RF, Networking & Expansion Ports (Recon / Observatory Mode)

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

## 8. Critical UNO Q Hardware Gotchas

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

### 7. Media Carrier Z-Height Impact on Thin Clamshells
- Stacking the official Arduino UNO Media Carrier underneath the UNO Q adds ~20–25 mm of vertical board clearance (versus ~10.5 mm for the standalone UNO Q). For a sub-28 mm slim clamshell, use either a flat `JMEDIA`-to-22-pin FPC breakout or Display Option 2 (HDMI via flat FPC ribbon).
