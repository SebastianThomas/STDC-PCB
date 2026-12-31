# AGENTS.md: STDC PCB

STDC is an open-source, wrist-worn scuba dive computer. This repository holds the KiCad
schematic and PCB. V1 was built and tested for the bachelor thesis *Linear-Exponential
Algorithm-based Open Source Dive Computer* (ETH Zürich, Center for Project-Based Learning,
June 2026), called "the thesis" below.

**We are now working on V2.** Current status, known schematic problems and open questions are in
[OPEN_QUESTIONS.md](OPEN_QUESTIONS.md): read it before design work and keep it up to date. This file holds
only stable facts and decisions.

STDC is a prototype of potentially life-supporting equipment. Do not guess pinouts, ratings or
values: check the datasheet, and say so when something is unverified.

## V2 goals

1. **USB-C replaces Qi charging.** The Qi receiver (BQ51050B, coil L1 and its passives) is gone.
2. **USB-C replaces Bluetooth.** The RN4871 and its level shifters, reset IC, load switch and LED
   are gone. Dive-log download, firmware update and debugging go over USB-C.
3. **Fix the V1 errata** (next section).

### Decisions

- **USB-C carries** charging, firmware update (USB DFU), logs (USB serial) and dive-log download, using only
  the USB 2.0 pair D+/D-.
- **SWD stays on J1** (TC2030 pads) for bring-up, breakpoints and recovery. It is not routed to USB-C:
  `probe-rs` needs a debug probe, and DFU or serial cannot replace it.
- **No button.** S1 was only meant for starting Bluetooth and has been removed. PA1 is free.
- **No USB multiplexer.** The two D+ pins and the two D- pins of the USB-C connector are joined directly.
- **MCU and flash decoupling is deliberately all 4u7** since `36bace0`. Do not revert it; it is to be
  revisited later.
- **Do not reintroduce** Qi or Bluetooth parts.
- **No tiny packages.** No BGA, WLP or DSN parts, no leadless parts below 0.4 mm pitch, and no diodes smaller than
  SOD-323. This is why V2 uses the MAX17260 (U3), TPS22917 (IC1, IC2), BAT54T1G (D4, D5) and the SSOP-8 version
  of the PCA9306 (U9). Do not go back to the V1 parts.
- **Charger: BQ24074 (U4) with power path.** The board runs from USB even with an empty battery. Input limit
  500 mA, charge current 0.49 A.
- **The pack thermistor belongs to the charger only.** Gauge U3 uses its internal temperature sensor (TH tied to
  BATT), so nothing else disturbs the charger's temperature cut-off.
- **+1V8 starts before +3.3V.** EN1 of U5 is fed from +1V8 through R41/C62. While VDD is below 1 V, the STM32L476
  requires VDDUSB (on +3.3V) to stay below VDD + 300 mV. Do not tie EN1 back to SYS_PWR.
- **PA9 gets VBUS only through the divider R36/R37**, which also enables the charger's 500 mA mode. PA9 must stay
  an input without pull resistors.
- **ESD: U15 protects every contact of J4 that is used** (D+, D-, CC1, CC2, VBUS), and the shield goes to GND. J1, J2,
  J3 and the test pads are only reachable with the case open and have no ESD parts.

## V1 errata

Items 1-6 are from the thesis (section 6.1). V2 progress on each is tracked in OPEN_QUESTIONS.md.

| # | V1 problem | Fix for V2 |
|---|---|---|
| 1 | 1.8 V rail sat at 2.3-2.5 V. The I2C level shifter U9 (PCA9306) had VREF2 tied straight to 3.3 V, without the series resistor, which pulled the rail up. | Join VREF2 and EN and feed them through 200k (R31) |
| 2 | Display FFC connector J3 mirrored (34-1 instead of 1-34), so the display could not be connected safely. | Reverse the pin order: *n* becomes 35 - *n* |
| 3 | Bluetooth module could not be powered off and wasted current in surface mode. | Obsolete, module removed |
| 4 | No button to start the Bluetooth task. | Obsolete, module removed |
| 5 | Battery connector J2 (JST S3B-PH-SM4-TB) too large and badly placed. | Smaller connector at the board edge |
| 6 | Display connector and pressure sensor badly placed. | J3 in the middle of the long side, rotated to match the display. IC4 with a clear vertical axis, blocked by neither battery nor display |
| 7 | Fuel gauge U3 had no external I2C pull-ups (found in the V1 PCB netlist, not in the thesis). | 2k2 pull-ups to 1.8 V (R32, R33) |

Other V1 measurements, at 3.7 V:

- Idle: 5 mA, dominated by the always-on Bluetooth module and its LED. With the MCU active: about
  9 mA with only the dive LED on, 12.5 mA with both status LEDs on. LEDs are a real part of the budget.
- Display on: about 0.51 W. Estimated life on 2200 mAh: 14.9 h diving, 18 days in surface mode.
- The 3.3 V, 2.5 V and 17 V rails, SWD, the pressure sensor and the flash worked. A full Bluetooth
  connection never did.

## Requirements to preserve

- Waterproof to more than 4 bar absolute (30 m), with deeper as a goal. The sensor is rated to 30 bar.
- At least two 90-minute dives per charge, including log download, plus surface-interval tracking.
  The RTC must keep running between dives.
- Full-colour OLED of at least 1.8", readable in sunlight and in low visibility.
- Wrist-sized. V1 is 38 x 48 mm.
- Hand-solderable: paste, tweezers and hotplate. See "No tiny packages" above. Passives are 0402.

**Enclosure consequence of USB-C:** the thesis relied on wireless charging and data so the case never
had to be opened, with the pressure sensor as the only penetration. A USB-C port adds a second one.
It needs a sealing concept (pressure-rated receptacle, sealed cap or similar) before the connector
and its placement are final.

## Architecture

| Sheet | File | Contents |
|---|---|---|
| Root | `STDC.kicad_sch` | MCU U1, LSE crystal X1, SWD pads J1, UART test pads |
| Power+Battery | `power_battery.kicad_sch` | Battery connector J2, protection U2/Q1/Q2, USB-C J4 with ESD array U15, charger U4, gauge U3 with sense resistor R42, buck U5, LEDs |
| Display | `display.kicad_sch` | FFC J3, load switches IC1/IC2, 2.5 V LDO U6, 17 V boost IC3 |
| Pressure Sensor | `pressure_sensor.kicad_sch` | MS5849-30BA IC4, level shifting U7/U8/U9 |
| Flash | `flash.kicad_sch` | 4 MB SPI NOR IC5 |

`bluetooth_module.kicad_sch` is a V1 leftover and not part of the hierarchy.

### Power tree

```
Battery (1S Li-ion, 3.0-4.2 V, NTC on the middle pin of J2)
  -> DW01A + 2x AO3400A protection (low side)
  -> BATT+ -> R42 (10 mOhm, measured by gauge U3) -> BATT_CHG -> BQ24074 (U4) BAT
USB-C VBUS (5 V) -> BQ24074 (U4) IN
BQ24074 OUT = SYS_PWR (4.4 V on USB, otherwise battery voltage)
  -> PAM2306AYPKE -> +1V8   (starts first: MCU, flash, display I/O)
  |               -> +3.3V  (enabled from +1V8: pressure sensor, LEDs, VDDUSB)
  |                    -> IC1 (DISPLAY_EN) -> DISPLAY_3V3 -> MCP1700 -> DISPLAY_VCI (2.5 V)
  -> IC2 (DISPLAY_EN) -> DISPLAY_BATT_PWR -> R1200N001A -> DISPLAY_VCC (17 V)
```

Charge and discharge current both pass R42, so the gauge counts both. Parts on SYS_PWR must tolerate 4.5 V.

The MCU runs at **1.8 V**. Anything on 3.3 V or 5 V needs level shifting or a checked 5 V-tolerant pin. While the MCU
is unpowered, its FT and TT pins tolerate at most 4.0 V. PA3 (debug UART RX) is a TT pin: use a 1.8 V UART adapter.

### MCU pins (STM32L476RGT, LQFP-64)

| Function | Pins |
|---|---|
| Display SPI1 | PA4 CS, PA5 SCK, PA7 MOSI, PB0 D/C, PC4 RST, PC5 DISPLAY_EN |
| Flash SPI2 | PB12 CS, PB13 SCK, PB14 MISO, PB15 MOSI |
| Pressure sensor I2C1 | PB6 SCL, PB7 SDA, PB5 INT, PB8 level-shifter enable |
| Fuel gauge I2C3 | PC0 SCL, PC1 SDA |
| Status LEDs (active low) | PC8 blue, PC9 red |
| USB | PA11 D-, PA12 D+, PA9 VBUS sense (`USB_VBUS_SENSE`, divided) |
| Debug UART | PA2 TX, PA3 RX (V1 used PA9 TX, PA10 RX) |
| SWD (J1, TC2030) | PA13 SWDIO, PA14 SWCLK, PB3 SWO, PB4 JTRST |
| LSE 32.768 kHz | PC14, PC15 |

Pin changes also need a firmware change. The firmware (`STDC-STM32-rs`: Rust, RTIC, `stm32l4xx-hal`)
and the algorithms (`STDC-thalmann`) live in separate repositories. V1 firmware is flashed, debugged
and logged with `probe-rs` over SWD through J1.

## Working with the KiCad files

- KiCad **9.0** (last used: 9.0.7). Do not save in a newer file format without asking.
- Do not change design files (`*.kicad_sch`, `*.kicad_pcb`, `*.kicad_pro`, library tables, `libs/`) unless
  the user asked for that change. Check `git status` first and keep uncommitted work.
- KiCad must not have the project open while files are edited from outside (look for `~*.lck`); it would
  overwrite the edit.
- Prefer small text edits. Keep tabs, UUIDs, `instances` blocks and the embedded `lib_symbols` intact, and
  never reformat a whole file. For larger rewiring or layout, give the user steps for the GUI.
- Schematic changes reach the PCB only through *Update PCB from Schematic* (F8) in the GUI.
- Keep reference designators stable, and do not reuse those of removed V1 parts for something unrelated: the
  thesis and the V1 BOM refer to them.
- Project parts live in `libs/<part>/` and are registered in `sym-lib-table` and `fp-lib-table` with
  `${KIPRJMOD}` paths. Add symbol, footprint and 3D model together, and check the footprint against the
  datasheet drawing.
- `libs/` still contains parts V2 no longer uses (BQ51050B, Qi coils, RN4871, BQ26221, SWT0220 switch, MAX17262,
  TPS22916, RB522ES). Ask before deleting.
- `STDC-output/` and `STDC-output.zip` are the V1 fabrication files. Do not overwrite them; export V2
  elsewhere. `*.csv` is ignored by git, so `STDC.csv` (the V1 BOM export) is not tracked.

### Checks

`kicad-cli` is not on the PATH on macOS. Write reports outside the repository:

```bash
KICAD=/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli
$KICAD sch erc --severity-all --format json -o /tmp/stdc-erc.json STDC.kicad_sch
$KICAD pcb drc --severity-all --schematic-parity --format json -o /tmp/stdc-drc.json STDC.kicad_pcb
$KICAD sch export netlist --format kicadxml -o /tmp/stdc-netlist.xml STDC.kicad_sch
$KICAD sch export pdf -o /tmp/stdc.pdf STDC.kicad_sch
```

After a schematic change, run ERC and compare the netlist with the one from before: only the intended nets
should differ. ERC alone is not enough: a reversed load switch shows up only as a generic pin-type error.

### PCB rules

- Four layers, 1.6 mm: F.Cu components and routing, In1.Cu GND, In2.Cu routing and power, B.Cu GND.
- Net classes (track / clearance, mm): Default 0.15 / 0.12, FinePitch 0.1 / 0.1, Power 0.3 / 0.2, Charging
  Power 0.5 / 0.2.
- The board minimums (0.15 mm track, 0.12 mm clearance) are stricter than the FinePitch class. Confirm the
  manufacturer's limits before relying on it.
- Follow the datasheet layouts for U5, IC3 and U4. Keep the switching loops of U5 and IC3 away from IC4, X1 and the
  USB pair.
- Place U15 right next to J4, before anything else on those lines. Its channels may be swapped for routing.
- Connect U3's CSN and CSPH directly to the pads of R42 (Kelvin connection).
- U4 is a linear charger and gets warm: keep its thermal vias and give it copper on GND.

## Git

- Remote: `SebastianThomas/STDC-PCB`, default branch `main`.
- Commit or push only when asked. Keep schematic, layout and library changes in separate commits where
  practical, and name the affected sheet or reference designators in the message.
