# Arduino UNO Q Cyberdeck

Architecture, design considerations, and build notes for a modular cyberdeck centered on the **Arduino UNO Q (4GB)**.

## Project Goal

Build a self-contained, tactile cyberdeck around the Arduino UNO Q (4GB) featuring:

- **~7" touchscreen**, **keyboard**, and **touchpad**
- **Exposed GPIO bay** for hands-on electronics projects, with on-deck scripting and AI-assisted development
- **Live-coding synthesizer** outputting to external speakers (with optional hardware/GPIO controllers)
- **Distraction-free freewriter / typewriter** (primary use case) with plain-text persistence and optional lightweight local or remote AI assistance for proofing and planning
- **Network & RF observatory ("cyber / recon mode")** — terminal-first passive Wi-Fi/Bluetooth ambient data visualization and defensive network/IoT auditing on authorized networks

## Why the Arduino UNO Q (4GB)?

The **Arduino UNO Q (4GB, SKU ABX00173)** pairs two distinct processors on a classic Arduino UNO footprint:

- **Linux MPU:** Qualcomm Dragonwing QRB2210 (quad-core 64-bit Arm Cortex-A53 @ 2.0 GHz, Adreno 702 GPU @ 845 MHz), **4 GB LPDDR4X RAM**, **32 GB onboard eMMC**, Wi-Fi 5, and Bluetooth 5.1 running **Debian Linux**.
- **Real-Time MCU:** STMicroelectronics STM32U585 (Arm Cortex-M33 @ up to 160 MHz, 2 MB Flash, 786 KB SRAM) running **Arduino Core on Zephyr RTOS**.
- **Built-in Extras:** Internal RPC bridge (`arduino-router`), exposed UNO GPIO headers, **Qwiic** I²C connector, and an integrated **8×13 LED matrix**.

This "dual-brain" layout lets the deck run a full Linux writing/audio/coding environment while keeping deterministic real-time GPIO control right on the deck.

## Documentation Index

- [Hardware Architecture](docs/hardware-architecture.md) — Core specs, display/audio integration paths, input choices, exposed GPIO bay design, and UNO Q–specific hardware gotchas.
- [Software & Modes](docs/software-and-modes.md) — Appliance-style Debian OS layout, the four primary operating modes (Freewriter, GPIO Lab, Live-Coding Synth, Network & RF Observatory), and the 4 GB RAM AI strategy.
- [Open Questions](docs/open-questions.md) — Decisions still to lock down before ordering parts and designing the enclosure.

## Project Status

**Phase:** Initial architecture & design documentation. Hardware BOM, enclosure CAD, and provisioning scripts are pending decisions in [Open Questions](docs/open-questions.md).
