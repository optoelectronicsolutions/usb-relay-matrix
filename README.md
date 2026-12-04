# 4-to-1 Isolated USB Relay Matrix Dev Kit

A hackable, open-source 4-to-1 (or 1-to-4) isolated relay multiplexer designed for test benches, automated characterization setups, and electronics labs. Designed as a budget-friendly, modular alternative to commercial switching matrices, this board lets you route four separate devices to a single instrument—or one source to four different tools—with complete physical isolation between inactive channels.

## Hardware Features

- **True 1-of-4 Isolated Switching:** Built around three Omron G6SK-2-DC5V dual-coil latching DPDT relays. Only one channel (`D1`–`D4`) is connected to the common port (`O`) at a time, switching both `+` and `-` lines together while keeping all unselected channels physically disconnected.
- **Bidirectional & Passive Signal Path:** Works seamlessly as a 4-to-1 multiplexer or 1-to-4 demultiplexer using 3 GHz-rated RF connectors on all five ports.
- **Latching Relay Architecture:** Relays are pulsed for just 50 ms per switch and draw zero holding current once latched, eliminating continuous coil heat and minimizing power draw.
- **RP2040 Controller:** Powered by a Seeed Studio XIAO RP2040 microcontroller running CircuitPython.
- **Dual Control & Visual Feedback:** Switch channels manually via the hardware-debounced onboard tactile button or automate over USB serial, with four onboard LEDs (`LED1`–`LED4`) indicating the active channel.

## Quick Start Setup (CircuitPython)

If your RP2040 is not pre-flashed, or you want to reset it, follow these steps:

1. **Install CircuitPython:**
   - Hold the `BOOT` button on the XIAO RP2040 and plug it into your PC via USB.
   - A drive named `RPI-RP2` will appear.
   - Download the latest CircuitPython `.uf2` file for the Seeed XIAO RP2040 from the official CircuitPython website.
   - Drag and drop the `.uf2` file onto the `RPI-RP2` drive. The board will reboot and appear as a `CIRCUITPY` drive.

2. **Load the Code:**
   - Download the `code.py` script from the `/Code/` directory of this repository.
   - Drag `code.py` directly onto the `CIRCUITPY` drive.

3. **Control:**
   - Press the onboard physical button to cycle through channels (`O1` → `O2` → `O3` → `O4`).
   - Control via USB serial (115200 baud, newline-terminated) by sending:
     - `O1`, `O2`, `O3`, or `O4` — Select the corresponding channel (returns `OK:O1`–`OK:O4`).
     - `STATUS` (or `?`) — Query the currently active channel (returns `ACTIVE:O1`–`ACTIVE:O4`).

## ⚠️ Important Disclaimers

**Development & Educational Notice:** This kit is an educational development and prototyping component designed for experimental use, benchtop testing, and maker projects. It is a starting point for automated signal routing, not a finished, certified consumer or industrial instrument.

**LOW-VOLTAGE SIGNAL SWITCHING ONLY (NOT FOR MAINS OR SAFETY ISOLATION):** This device uses Omron G6SK-2-DC5V signal relays rated for low-level loads only (max **2 A / 30 VDC** resistive, **60 W**). **It must NOT be used with mains AC (120V/240V), high-voltage sources, medical equipment, or as a safety-rated galvanic isolation barrier.** Cold switching (disabling or reducing source output before switching channels) is recommended to maximize relay contact life. Always verify your signal voltages and currents are within safe limits before connecting equipment. Hardware and code are provided open-source "AS-IS" without warranties of any kind.
