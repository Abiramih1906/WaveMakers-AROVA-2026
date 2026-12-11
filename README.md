# WaveMakers — AROVA 2026 Autonomous Twin-Hull Catamaran

[![Competition](https://img.shields.io/badge/AROVA%202026-Autonomous%20Catamaran-00d4ff?style=for-the-badge)](./presentation/WaveMakers_AROVA_2026_Presentation.pptx)
[![Hardware](https://img.shields.io/badge/Hardware-Arduino%20Nano%20%2B%20MPU--6050-10b981?style=for-the-badge)](#-avionics--sensor-fusion-pipeline)
[![Web Serial](https://img.shields.io/badge/Telemetry-Web%20Serial%2050%20Hz-f59e0b?style=for-the-badge)](#-wavemakers-maritime-command-center)
[![Live Demo](https://img.shields.io/badge/Live%20Web%20App-GitHub%20Pages-6366f1?style=for-the-badge)](https://abiramih1906.github.io/WaveMakers-AROVA-2026/)

**Team WaveMakers (Abi, Jabin & Minh)** — End-to-end **wave-piercing twin-hull catamaran** built from Blender CAD and multi-part 3D printing through hydrostatic mass balancing, physical water-tank payload testing, live **50 Hz Arduino Nano + MPU-6050** USB telemetry, and an offline **5-module Maritime Command Center** web app.

<p align="center">
  <img src="./media/wavemakers_hardware_collage.jpg" alt="WaveMakers 3D Printed Catamaran, Water Tank Testing, and Breadboard Circuit" width="900"/>
</p>

---

## Project Highlights

- **Competition Footprint Compliant:** Complete assembly fits strictly inside the `250 × 250 × 250 mm` AROVA envelope (`237.1 × 231.4 × 121.1 mm` including the elevated electronics pedestal).
- **Measured Lightship Mass:** **394 g** calibrated on a digital scale (Port Hull `124 g` | Starboard Hull `131 g` | Deck & Avionics `138 g` — only `7 g` / `1.8%` lateral hull asymmetry).
- **Hydrostatic Buoyancy & Reserve Lift:** `1,326 cm³` total submerged volume (`1,175 g` hull-top lift, `2.3×` reserve buoyancy), backed by **113 1-mm CAD cross-sectional slices** embedded in the web app.
- **Verified Payload Flotation:** Tested stably floating in water carrying **150 g** and **350 g** cargo payloads (**744 g** total displacement) with **27.8 mm** remaining dry freeboard.
- **50 Hz Live Attitude Telemetry:** **Arduino Nano + MPU-6050 (I2C)** streaming Roll & Pitch over USB (`115200 baud`) into Chrome/Edge via the **Web Serial API** (`64 KB` serial buffer + stream auto-recovery).
- **1:100 Baltic Scaling & Digital Twin:** Froude-scaled ($\lambda = 100$) into a `23.6 × 23.1 m` autonomous Baltic survey vessel concept ([`wavemakers_catamaran.design.json`](./digital-twin/wavemakers_catamaran.design.json)).

---

## 3D CAD & Physical Fabrication

Designed in Blender ([`Final_model.blend`](./cad/blender/Final_model.blend)) and 3D printed in color-coded PLA (Black = Port hull, Red = Starboard hull, Blue = Structural outrigger bridge, Charcoal = Elevated `88 × 76 × 30 mm` electronics pedestal):

| File | Description | Extents |
| :--- | :--- | :--- |
| [`cad/blender/Final_model.blend`](./cad/blender/Final_model.blend) | Master Blender CAD assembly (updated with elevated breadboard mount & team markings) | Full scene |
| [`cad/stl/wavemakers_final_assembly.stl`](./cad/stl/wavemakers_final_assembly.stl) | Complete catamaran assembly exported from `Final_model.blend` | `237.1 × 231.4 × 121.1 mm` |
| [`cad/stl/wavemakers_hulls.stl`](./cad/stl/wavemakers_hulls.stl) | Twin wave-piercing pontoons + bilge keels (watertight manifold) | `237.1 × 193.0 × 77.4 mm` |
| [`cad/stl/wavemakers_deck_and_mount.stl`](./cad/stl/wavemakers_deck_and_mount.stl) | Crossbeam deck, `96 × 84 mm` cargo bay, outriggers & elevated stand | `174.0 × 231.4 × 71.6 mm` |
| [`cad/stl/breadboard_mount_88x76x30mm.stl`](./cad/stl/breadboard_mount_88x76x30mm.stl) | Standalone `88 × 76 × 30 mm` breadboard riser pedestal (watertight manifold) | `88.0 × 76.0 × 30.0 mm` |

### Measured Mass & Water-Tank Validation

| Component / Sub-Assembly | Measured Mass | Share |
| :--- | :---: | :---: |
| Port Hull (Black PLA) | `124.0 g` | `31.5%` |
| Starboard Hull (Red PLA) | `131.0 g` | `33.2%` |
| Deck + Arduino Nano + MPU-6050 + Wires + Tape | `138.0 g` | `35.0%` |
| **Total Recorded Lightship Weight** | **`394.0 g`** | `100.0%` |

| Water-Tank Test | Payload | Total Displacement | Result |
| :--- | :---: | :---: | :--- |
| Test 1 (Lightship) | `0 g` | `394 g` | Level baseline flotation, zero water ingress |
| Test 2 (Medium Load) | `150 g` | `544 g` | **FLOATS** (`39.7 mm` draft, `37.7 mm` freeboard) |
| Test 3 (Heavy Cargo) | `350 g` | `744 g` | **FLOATS** (`49.6 mm` draft, `27.8 mm` freeboard) — live telemetry logged |

<p align="center">
  <img src="./media/boat_floating_tank.jpg" alt="WaveMakers Catamaran floating in water test tank" width="440"/>
  &nbsp;&nbsp;
  <img src="./media/boat_with_350g_cargo.jpg" alt="WaveMakers Catamaran loaded with 350g payload" width="440"/>
</p>

---

## Avionics & Sensor Fusion Pipeline

```text
MPU-6050 (6-DOF IMU) ──I2C (0x68)──▶ Arduino Nano (50 Hz Filter) ──USB (115200 baud)──▶ Browser Web Serial API ──▶ Ship Dashboard
```

### I2C Wiring (`MPU-6050` → `Arduino Nano`)

| MPU-6050 Pin | Arduino Nano Pin | Function |
| :---: | :---: | :--- |
| `VCC` | `5V` | Regulated 5V sensor power |
| `GND` | `GND` | Common ground reference |
| `SDA` | `A4` | I2C Serial Data line |
| `SCL` | `A5` | I2C Serial Clock line |

<p align="center">
  <img src="./media/arduino_mpu6050_wiring.jpg" alt="Arduino Nano and MPU-6050 breadboard wiring" width="460"/>
</p>

### Key Hardware & Serial Reliability Fixes
- **Center-of-Gravity Placement:** Elevated above the cargo bay near center ($r \approx 0$) to avoid false centripetal acceleration during turns and keep electronics dry.
- **I2C Startup Recovery:** Handled cold-boot I2C detection hangs during Arduino startup (`0x68`).
- **64 KB Browser Serial Buffer:** Configured `bufferSize: 65536` and continuous stream error recovery in [`index.html`](./index.html) to eliminate browser packet drops at `50 Hz`.

---

## Live Water-Tank Telemetry (`350 g` Payload Demo)

Actual USB Web Serial capture recorded while the vessel floated in the test tank ([`telemetry/live_water_test_telemetry.csv`](./telemetry/live_water_test_telemetry.csv)):
- **Samples:** `721` readings across `14.99 s` (`50 Hz` sampling)
- **Roll Angle:** Mean **`-2.97°`** (`-6.58°` to `+2.01°`) — remained safely inside the `±8.0°` warning limit
- **Pitch Angle:** Mean **`+5.45°`** (`+2.89°` to `+6.95°` bow-up trim)

<p align="center">
  <img src="./telemetry/live_water_test_chart.png" alt="Live MPU-6050 Water Tank Telemetry Chart" width="880"/>
</p>

---

## WaveMakers Maritime Command Center

[`index.html`](./index.html) is a single-file offline web application (**[Open Live on GitHub Pages](https://abiramih1906.github.io/WaveMakers-AROVA-2026/)**) with 5 operational modules:
1. **Cargo & Capacity:** 10 live KPIs, drag-and-drop SVG deck plan, Load Curve chart, and 120-restart Auto-Balance optimizer.
2. **Route Planner:** Plans 10 Baltic & North Sea routes from Turku across 13 salinity zones ($\rho = 1000 + 0.78 \cdot S$), checking Under-Keel Clearance (UKC).
3. **Ship Dashboard:** Live `50 Hz` USB Web Serial telemetry, CSV tank-run replay, 2D Artificial Horizon attitude dial, 15s scrolling Roll/Pitch chart (`±8°` warn / `±15°` alarm), and cargo-shift recommendations.
4. **Compare Hulls:** Side-by-side 11-metric comparison and dual stability curves proving AROVA v2 beats a single monohull.
5. **Validation & Methods:** Compares ruler-measured tank draft against CAD predictions (`<10%` MAPE pass check), documents physics equations, and exports JSON audit snapshots.

---

## Repository Structure

```text
WaveMakers-AROVA-2026/
├── index.html                                  # Live 5-module Maritime Command Center
├── hydro.json                                  # 1-mm hydrostatic cross-section tables
├── cad/
│   ├── blender/Final_model.blend               # Master Blender assembly (with breadboard mount)
│   └── stl/                                    # Print-ready STLs exported from Final_model.blend
├── telemetry/
│   ├── live_water_test_telemetry.csv           # Submitted team tank-test CSV (721 samples, 50 Hz)
│   └── live_water_test_chart.png               # Dual-panel Roll & Pitch plot
├── digital-twin/
│   └── wavemakers_catamaran.design.json        # 1:100 Baltic vessel digital twin
├── presentation/
│   └── WaveMakers_AROVA_2026_Presentation.pptx # Team WaveMakers final presentation deck
└── media/                                      # Build, flotation tank, cargo & wiring photos
```

---

## Run Locally

```bash
git clone https://github.com/Abiramih1906/WaveMakers-AROVA-2026.git
cd WaveMakers-AROVA-2026
python3 -m http.server 8080
# Open http://localhost:8080 in Google Chrome or Microsoft Edge (for Web Serial API)
```

Or open the live deployment directly: **https://abiramih1906.github.io/WaveMakers-AROVA-2026/**

---

## Copyright & License

Copyright (c) 2026 Team WaveMakers (Abirami Hariharan, Mehjabin, and Minh Nhat Hoang). **All rights reserved.**  
Publicly visible for portfolio and demonstration purposes only — see [LICENSE](./LICENSE).
