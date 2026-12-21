---
layout: default
title: Kinetic Sand Table — ME 5305 Portfolio
---

# Kinetic Sand Table (CoreXY)
**ME 5305 Mechatronics · Cal Poly · Fall 2026 · Team Mecha 03**  
Parthiv Keshav · Aiden Theocheung · Ellie Hintzman

[← Back to GitHub Repository](https://github.com/pkeshav-ghm/ME5305-SisyphusTable)

---

## 1. Concept & System Overview

This project turns standard 3D-printer motion hardware into a desktop piece of kinetic art. A permanent magnet carried beneath a thin sand tray couples with a steel ball on top, tracing smooth paths across a **300 × 300 mm** workspace.

Two operating modes give users both creative control and autonomous display:
- **Manual Mode:** Dual rotary potentiometers act like an Etch A Sketch, mapping analog knob positions directly to X and Y motion.
- **Pattern Mode:** The controller runs continuous geometric paths—**spiral, rose, spirograph, and star**—using a momentary pushbutton to switch patterns and the right knob to tune drawing speed (**2500–800 µs/step**).

---

## 2. Mechanical & Electrical Architecture

### CoreXY Gantry & Frame
We chose a **2-belt CoreXY** arrangement for its belt-tension stability and low moving mass. Two stationary **NEMA 17** steppers (`ANET 42SHDC3025-24B`, 0.9 A rated) drive GT2 belts over 20-tooth pulleys (**40 steps/mm**) to translate the magnetic carriage along an H-shaped metal rod frame. The carriage, motor mounts, and pulley brackets were modeled in **Autodesk Fusion CAD** and **3D printed in PLA**.

### Custom Control Board (Rev 1)
To mirror a 3D-printer controller architecture while keeping wiring compact, we designed a custom PCB in **Autodesk Fusion Electronics**, had it fabricated by **JLCPCB**, and hand-soldered the remaining through-hole and interface hardware.

- **Compute:** `STM32G431RBT6` running on its internal 16 MHz HSI clock.
- **Power:** 12 V / 5 A external supply (`CUI SDI65-12-UD`) switched through a panel-mounted rocker switch and barrel jack.
- **Motor Stage:** Two **BTT TMC2209 V1.3** drivers configured for standalone STEP/DIR control at **1/8 microstepping**, with `Vref` set to **~0.69–0.71 V** (~0.5 A RMS) to balance sand drag torque against thermal limits.

---

## 3. Embedded Firmware (`STM32CubeIDE`)

Written in C with **STM32CubeIDE 1.18.0** (`STM32CubeG4 V1.6.3`), the firmware is divided into three clean modules:

1. **System Controller (`Core/Src/main.c`):** Manages the top-level finite state machine (`HOME`, `MANUAL`, `PATTERN`, `FAULT`), debounces the mode toggle and pattern button, and streams status telemetry over `USART2` at 115200 baud.
2. **Motion & Pattern Engine (`Core/Src/motion.c`):** Handles CoreXY kinematics, Bresenham line stepping via bit-banged GPIO (`PA5` / `PA6`), startup homing (20 mm clearance move, Y then X limit seek with 3 mm backoff), and **CORDIC**-accelerated pattern generation.
3. **Analog Input Driver (`Core/Src/pot.c`):** Polls both potentiometers through `ADC1` (`PA1` / `PB14`).

The stepper enable line (`PC2`, active-low) boots **HIGH** so the motors stay de-energized until initialization is complete. If a limit switch trips while drawing, the FSM latches a `FAULT` state and disables the drivers until the table is power-cycled.

---

## 4. Bring-Up Issues & 20/20 Hindsight

Lab 10 power-on testing surfaced several Rev 1 board issues that shaped our final build and future Rev 2 recommendations:

- **Barrel-Jack Internal Short (`J1`):** When exporting Gerbers for JLCPCB, the oblong through-hole slots on `J1` were converted into overlapping plated round drill holes, cutting into the ground plane and shorting `3V3` to `GND` internally. *Fix:* Cut away that corner of the PCB with a Dremel and wired a panel-mount barrel jack and rocker switch directly to `J2`.
- **Backwards Driver Footprints:** Both TMC2209 footprints were rotated 180° relative to the silkscreen. *Fix:* Installed the driver modules rotated 180° in female headers.
- **Unconnected 3.3 V Nets & Analog References:** Separate `"3.3V"` / `"3V3"` net names left driver logic unpowered, and `VDDA` (pin 29) / `VREF+` (pin 28) were left floating. *Fix:* Added jumper wires from `3V3` to both driver `VDD` pins and to decoupling capacitors `C13` and `C16`.
- **Bypassed Fuse (`F1`):** Routing 12 V input through `J2` bypassed the on-board fuse. *Rev 2 Target:* Re-integrate inline overcurrent protection directly ahead of the main rail, unify net labels, fix the `J1` slot footprint, and correct driver header orientation.

---

## 5. Diagrams & Validation Media

*(Upload your images into `docs/assets/` and update the links/filenames below.)*

- **System Block Diagram:** `![System Block Diagram](assets/block_diagram.png)` — Interconnects between 12 V power, STM32G431 board, TMC2209 drivers, limit switches, and panel controls.
- **PCB Layout & Rev 1 Rework:** `![Rev 1 PCB Layout](assets/pcb_layout.png)` — Highlighting the `J1` cutout, `J2` power input, and TMC2209 headers.
- **Mechanical CAD / H-Frame Gantry:** `![CoreXY Gantry CAD](assets/gantry_cad.png)` — Two-belt routing and 3D-printed PLA mounts.
- **Firmware State Machine:** `![Firmware FSM](assets/fsm_diagram.png)` — Transitions across `HOME`, `MANUAL`, `PATTERN`, and `FAULT`.

### Demonstration Clips
1. **Live Integration Demo:** [Watch Full Demo Video](#) — Power-on homing sequence, Manual vs. Pattern mode switching, and continuous drawing in sand.
2. **Speed & Mode Control:** [Watch Close-Up Clip](#) — Real-time Etch A Sketch–style tracking in Manual mode and knob speed control (2500–800 µs/step) in Pattern mode.

---

[← Back to GitHub Repository](https://github.com/pkeshav-ghm/ME5305-SisyphusTable)
