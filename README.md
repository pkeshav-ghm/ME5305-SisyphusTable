# Kinetic Sand Table (CoreXY) — ME 5305, Team Mecha 03

**Live Portfolio:** [ME 5305 Project Showcase →](https://pkeshav-ghm.github.io/ME5305-SisyphusTable/)

An electro-mechanical kinetic art platform created for **ME 5305 (Mechatronics)** at Cal Poly (Fall 2026). Beneath a shallow sand tray, a magnet riding on a belt-driven CoreXY carriage guides a steel sphere along continuous paths. A custom **STM32G431RBT6** board (designed in Autodesk Fusion Electronics and fabricated by JLCPCB) coordinates two NEMA 17 steppers, analog knobs, and homing switches.

- **Manual Mode:** Behaves like an Etch A Sketch—two rotary potentiometers command the ball's X and Y coordinates in real time.
- **Pattern Mode:** Executes continuous **spiral, rose, spirograph, and star** trajectories calculated on the fly using the STM32's CORDIC math engine, with a knob to vary drawing speed and a pushbutton to cycle patterns.

**Group Members:** Parthiv Keshav · Aiden Theocheung · Ellie Hintzman

---

## Directory Layout

- `firmware/SisyphusTableV1/` — STM32CubeIDE project workspace (`.ioc`, `Core/`, `Drivers/`, linker script)
  - `Core/Src/main.c` — Top-level FSM, button/switch handling, UART status output
  - `Core/Src/motion.c` — CoreXY kinematics, Bresenham step scheduler, homing routine, CORDIC path generator
  - `Core/Src/pot.c` — ADC acquisition for the X/Y and speed knobs
  - `Core/Inc/motion.h` — Workspace bounds, step timing, and axis direction defines
- `hardware/pcb/` — Rev 1 board package: PDF schematics (`schematic_mcu.pdf`, `schematic_power.pdf`, `schematic_motor_drivers.pdf`), `pcb_layout.pdf`, JLCPCB Gerber `.zip`, BOM, and Fusion Electronics source files
- `hardware/cad/` — Fusion CAD mechanical assembly exports (`.step`)
- `docs/` — GitHub Pages source (`_config.yml`, `index.md`, and `assets/`)

---

## As-Built Hardware & Electrical Setup

| Subsystem | Specification |
| :--- | :--- |
| **Main Board** | Custom Rev 1 PCB (Fusion Electronics → JLCPCB, hand-soldered + reworked) |
| **Microcontroller** | `STM32G431RBT6` running on internal 16 MHz HSI oscillator |
| **Motor Drivers** | 2× BTT `TMC2209 V1.3`, standalone STEP/DIR, 1/8 microstepping (`Vref` ≈ 0.69–0.71 V, ~0.5 A RMS) |
| **Motors** | 2× NEMA 17 (`ANET 42SHDC3025-24B`, 0.9 A rated) |
| **Gantry** | 2-belt CoreXY on an H-shaped metal rod frame, PLA 3D-printed mounts/carriage, GT2 belts & 20-tooth pulleys (**40 steps/mm**, **300 × 300 mm** travel) |
| **Power Input** | 12 V / 5 A center-positive supply (`CUI SDI65-12-UD`) via panel barrel jack & rocker switch |
| **Debug / Flash** | External ST-Link (from a Nucleo board) wired to SWD header `U4` |

### Pin Assignments

| Signal | Pin | Role / Notes |
| :--- | :--- | :--- |
| `STEP_A` / `STEP_B` | `PA5` / `PA6` | Bit-banged step pulse outputs |
| `DIR_A` / `DIR_B` | `PC0` / `PC1` | Stepper direction lines |
| `EN` | `PC2` | Active-low enable (initializes HIGH / motors disabled) |
| `LIMIT_X` / `LIMIT_Y` | `PC9` / `PA8` | Internal pull-up; active-low (`0` when pressed) |
| `SW_MODE` | `PA0` | Manual vs. Pattern toggle |
| `BTN_PATTERN` | `PC7` | Internal pull-up; active-low momentary switch |
| `POT_X` / `POT_Y` | `PA1` / `PB14` | `ADC1_IN2` / `ADC1_IN5` analog inputs |
| `USART2 TX` / `RX` | `PA2` / `PA3` | Debug telemetry (115200 8N1) |
| Heartbeat LED | `PA4` | Firmware liveness indicator |

### Rev 1 Header Connections

| Header | Destination | Silkscreen Order | Notes |
| :--- | :--- | :--- | :--- |
| `J2` | Panel rocker switch + barrel jack | 12 V input | Replaces removed `J1` jack |
| `JP7` / `JP8` | Motor A (`U2`) / Motor B (`U3`) | `2B, 1B, 2A, 1A` | Flip one coil pair to invert motor direction |
| `JP3` / `JP4` | Left pot (X) / Right pot (Y & speed) | `GND, POT X/Y, 3V3` | Center wiper goes to `POT` pin |
| `JP6` / `JP5` | X / Y limit switches | `LIMIT X/Y, GND` | Wire `NO` to signal, `COM` to `GND` |
| `JP2` | Pattern cycle pushbutton | `PATTERN, GND` | Momentary to `GND` |
| `JP1` | Mode toggle switch | `GND, MODE` | Open = Pattern; shorted to `GND` = Manual |
| `U4` | ST-Link SWD | `SWO, RST, SWDIO, GND, SWCLK, 3V3` | Matches Nucleo `CN4` header |
| `JP9` | Serial debug console | `USART TX, USART RX` | Cross TX↔RX to Nucleo `CN3` (115200 baud) |

---

## Build, Flash & Run Instructions

**Toolchain:** STM32CubeIDE `1.18.0`, STM32CubeG4 `V1.6.3`, bundled GNU Arm GCC.

1. Clone this repository and launch STM32CubeIDE.
2. Import via **File → Import → Existing Projects into Workspace** and select `firmware/SisyphusTableV1`.
3. Execute **Project → Clean**, then **Project → Build** (confirm 0 errors).
4. Wire the Nucleo ST-Link to `U4` (`3V3`, `SWCLK`, `GND`, `SWDIO`, `RST`, `SWO`) and remove the Nucleo's on-board ST-Link jumpers.
5. Supply 12 V power and press **Run** (or **Debug**) to flash the board.
6. *(Optional)* View live logs over serial: `screen /dev/tty.usbmodemXXXX 115200` (quit with `Ctrl-A`, `K`, `Y`).

### Startup & Usage
- **Homing:** Flipping the rocker switch starts an automatic homing routine—moves 20 mm off the switches, seeks Y then X with a 3 mm backoff, and zeroes the origin.
- **Manual Mode:** Left knob tracks X; right knob tracks Y.
- **Pattern Mode:** Pushbutton cycles to the next pattern; right knob adjusts speed (**2500–800 µs/step**). Completed patterns advance automatically.
- **Fault Handling:** Triggering a limit switch mid-draw latches a `FAULT` state and cuts motor enable. Cycle power to reset.

### Key Configuration (`Core/Inc/motion.h`)
`STEPS_PER_MM` (`40`) · `TRAVEL_X_MM` / `TRAVEL_Y_MM` (`300`) · `EDGE_MARGIN_MM` (`5`) · `DRAW_STEP_US` / `HOME_STEP_US` · `SWAP_XY`, `INVERT_X`, `INVERT_Y`.

---

## Rev 1 Board Rework Checklist

| Root Cause | Field Fix Applied |
| :--- | :--- |
| Split `"3.3V"` and `"3V3"` net labels left driver logic unpowered | Jumpered `3V3` to both TMC2209 `VDD` pins |
| TMC2209 footprint oriented backward | Seated driver modules rotated 180° in female headers |
| Oblong `J1` barrel-jack slots exported as plated round drill holes in Gerbers, shorting `3V3` to `GND` inside the board | Cut off the `J1` board corner with a Dremel; routed panel jack & rocker switch into `J2` |
| `VDDA` (pin 29) and `VREF+` (pin 28) floating | Added bodge wire from `3V3` to decoupling caps `C13` and `C16` |
| External `J2` power path bypasses fuse `F1` | **Open item:** no inline fuse on Rev 1 (slated for Rev 2) |

For full design rationale, Lab 9/10 summaries, diagrams, and demo clips, see the [ME 5305 Portfolio Page](https://pkeshav-ghm.github.io/ME5305-SisyphusTable/).
