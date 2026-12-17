# Cengaver Rover — Body Controller PCB

4-layer embedded control & power distribution board (`90.04 mm × 99.55 mm`) designed in **KiCad** for the **IZTECH (İYTE) Rover Team — Cengaver Rover** platform.

![Isometric 3D Render](renders/rover-body-iso.png)

## System Overview

The board serves as the central body-subsystem controller bridging the main onboard computer (NVIDIA Jetson Nano) with actuators, lighting, thermal management, and telemetry sensors over a deterministic **CAN FD** bus.

| Subsystem | Implementation |
| :--- | :--- |
| **MCU** | STMicroelectronics **STM32G474RET6** (LQFP-64, 170 MHz Cortex-M4, FPU, CORDIC, FMAC, HRTIM) |
| **Stackup & Dimensions** | **4-Layer PCB** (`F.Cu` / `In1.Cu GND` / `In2.Cu Power` / `B.Cu`), `90.04 mm × 99.55 mm` |
| **Input Protection** | XT60 24–28 VDC input, **SMBJ30A** TVS (`D8`), **DMP4065S-7** P-MOSFET reverse polarity (`Q4`), SMD fuse (`F1`) |
| **Power Stages** | **TPS5430DDA** (`28V → 5V`, 3A Buck), **SPX1117M3-L-3-3** (`5V → 3.3V` LDO), **AL8843Q** (40V/3A Buck LED driver) |
| **Stepper Control** | Dual **TMC2209 SilentStepStick** sockets (`U1`, `U2`) for 360° camera pan-tilt actuation |
| **CAN FD Backbone** | **TCAN1044DRQ1** (`U8`, 3.3V VIO) with `60 Ω + 60 Ω + 4.7 nF` **split termination** (`R11`, `R12`, `C13`) |
| **Sensors & I/O** | **Adafruit BNO055** 9-DOF IMU (`U11`), **RPLidar A1M8** UART interface, I2C bus, opto-isolated outputs (`U4–U6`), SWD (`J13`) |

## 3D Views

| Top View | Bottom View |
| :---: | :---: |
| ![Top View](renders/rover-body-top.png) | ![Bottom View](renders/rover-body-bottom.png) |

## Design Highlights

- **4-Layer EMI/SI Discipline:** Dedicated uninterrupted `In1.Cu` ground reference plane and `In2.Cu` split power plane (`+24V` / `+3.3V`), with `0402` decoupling capacitors placed directly beneath `U9` on `B.Cu`.
- **CAN FD Split Termination:** Dual `60 Ω` (`1%`) resistors with a `4.7 nF` common-mode capacitor to `GND` stabilize $V_{com}$ and attenuate high-frequency motor switching noise.
- **High-Current Input Protection:** Low-loss P-MOSFET reverse-polarity protection paired with unidirectional TVS clamping against inductive battery spikes.

## Repository Contents

- `rover-body-karti.kicad_sch` & `28V-5V-SMPS.kicad_sch` — KiCad hierarchical schematics
- `rover-body-karti.kicad_pcb` — 4-layer PCB layout with local `3dmodels/`
- `renders/` — High-resolution 3D raytraced views (`top`, `bottom`, `iso`)
- `schema.pdf`, `pcb.pdf` — Exported schematic and layout PDFs
- `*.gbr`, `*.drl`, `rover-body-karti_BOM.xlsx` — Manufacturing Gerbers, drill files, and BOM
