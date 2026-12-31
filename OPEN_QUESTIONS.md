# STDC V2: status and open questions

This is the working list for V2 and is expected to change. Stable facts and decisions are in
[AGENTS.md](AGENTS.md). When something here is settled, delete it, and add the decision to AGENTS.md if
it will matter later.

Last checked: 2026-12-31, on branch `v2-usb-c`.

## Status

- Schematic: V2 apart from the items below. ERC reports 13 findings: 11 on J4 (10 unused pins, no footprint), J3 pin MP2,
  and one harmless naming warning (`Pressure_EN_3V3_R` / `VREF_3V3`).
- PCB: `STDC.kicad_pcb` is still the V1 layout. DRC reports 28 violations (26 are Power-class clearances)
  and 188 schematic-parity differences.
- `6453ebe`: V1 plus the first V2 edits (R31, R32, R33, S1, J3 pin order).
- `36bace0`: MCU and flash decoupling changed to 4u7, C8 and R30 removed, IC2 input and output
  swapped by mistake.
- Branch `v2-usb-c`: Bluetooth sheet and Qi charger removed, USB-C J4 added with CC pull-downs R34/R35 and joined
  D+/D- pairs, VDDUSB on +3.3V with C58, debug UART moved to PA2/PA3, USB nets on PA9/PA11/PA12, S1 removed,
  sheet titles added, IC2 corrected (matches the V1 PCB again).
- Same branch: charger U4, ESD array U15, VBUS divider R36/R37, +3.3V enabled from +1V8 (R41/C62), and larger
  packages for U3 (now MAX17260 with sense resistor R42), IC1, IC2, D4, D5 and U9. C14 raised to 470n, as the
  MAX17260 datasheet asks. New symbol in `libs/MAX17260SETD/`.
- Same branch: C65 (100n) on NRST, to be placed at U1 pin 7, and R43 (100k), which holds `Pressure_EN` low while
  the MCU is in reset.

### V1 errata

Numbers refer to the table in AGENTS.md.

| # | Schematic | PCB |
|---|---|---|
| 1 Level shifter U9 | Done (R31) | Open |
| 2 Display connector J3 | Done | Open |
| 3 Bluetooth power | Done, module removed | Remove parts |
| 4 Button | Done, S1 removed again | Never placed |
| 5 Battery connector J2 | Open | Open |
| 6 Placement of J3 and IC4 | n/a | Open |
| 7 Gauge I2C pull-ups | Done (R32, R33) | Open |

## To fix in the schematic

1. **J4 has no footprint** and uses the full 24-pin symbol. A 16-pin USB 2.0 receptacle is enough and easier
   to solder. It would also clear the ERC errors for the unused RX, TX and SBU pins. Waits for the sealing concept.
2. J3 pin MP2 is unconnected. Tie it down or mark it no-connect like MP1.

## Open questions

### Charger: checks before ordering

- **Does the battery pack have a 10k NTC** (103AT type) on the middle pin? U4 does not charge without one. If there is
  none, fit 10k from `TS_CTRL` to GND, which also gives up the temperature cut-off (0 to 50 degC).
- **Pack capacity:** the thesis says 2200 mAh, the firmware 3000 mAh. The charge current (0.49 A) and the safety timer
  (9 h) suit both, but the gauge needs the right value.
- D1 (orange) is lit while charging, as in V1. Leave out D1 and R6 if it is not wanted.

### Power-up: measure on the first board

- +1V8 must be above 1 V before +3.3V starts to rise. Calculated delay R41 x C62 = 10 ms. The PAM2306 datasheet gives no
  soft-start time, so measure it with a battery and with USB alone.
- Power-down: ST allows up to 1 mJ into the MCU while VDD falls first. The +3.3V capacitors hold about 0.08 mJ.

### Firmware changes needed for V2

- PA9 is now an input for VBUS sensing (V1 used it as UART TX). No pull resistors.
- Gauge: same I2C address and the same ModelGauge m5 EZ family, so the driver should carry over. Compare the
  registers it uses with the MAX17260 datasheet; that was not done yet. `R_SENSE_INTERNAL_MOHM` changes from 7 to 10,
  and `TERM_CURRENT_MA` from 100 to about 50. The current scaling of variant `R` already fits 10 mOhm. Check that the
  internal temperature sensor is selected and battery-removal detection is off, because TH is tied to BATT.
- The internal pull-ups on PC0 and PC1 can go, since R32 and R33 are fitted.

### Display VSL diodes

D4 and D5 are now BAT54T1G, chosen to match the reference diode RB480K (at most 0.45 V at 10 mA). The onsemi datasheet
table was not checked directly; distributors list 0.35 to 0.4 V. Compare the display contrast with V1.

### Sealing the USB-C port

Pressure-rated receptacle, sealed cap, or something else? This decides the connector part and its position,
so it blocks the layout.

### Entering DFU without a button

With S1 gone and BOOT0 tied low through R2, only firmware can start the bootloader. Is SWD through J1 enough
as the recovery path, or should BOOT0 get a test pad? Check AN2606 for the STM32L476 boot pattern.

### USB clock

There is no HSE crystal. Confirm that the MSI locked to the 32.768 kHz LSE is accurate enough for USB, and
that the ROM bootloader works with it.

### Decoupling (revisit later)

`36bace0` deliberately replaced the 10n/100n/1u capacitors on the MCU and flash (C3-C7, C57) with 4u7 and
dropped C8. The reasoning: small values add little on a small board. That is plausible for parts in the same
0402 package, where mounting inductance dominates at high frequency. Before layout, check:

- every supply pin still has a capacitor right next to it, including VDDA and the newly used VDDUSB;
- U5 (PAM2306) tolerates the larger load: nominal capacitance on +1V8 rose from about 22 uF to 49 uF;
- the result against ST's recommendation and the flash datasheet.

### Smaller points

- J1 pin 3 goes to PB4 (JTRST). The usual TC2030 SWD cable has nRESET there. Connect NRST instead, so the probe can
  reset a hung MCU? Check the cable's pinout.
- IC4 is the second part that reaches outside the case. Check how its metal cap should be grounded against ESD.
- Smaller battery connector to replace J2. It must keep three pins for the thermistor.
- L3 (2u2) saturation current, an existing TODO on the sheet.
- U5: Diodes lists an end-of-life notice for at least one PAM2306 variant. Check the PAM2306AYPKE.
- IC5 is drawn as W25Q32JWSNIQ, but the V1 BOM ordered IS25WJ032F-JNLE. U2 was ordered as DW01-EV. Which
  parts does V2 use?
- Stackup: V1 had GND on layers 2 and 4 to shield the Qi coil. That reason is gone. Keep it or change it?
- Add a net class for the USB pair.
- Delete `bluetooth_module.kicad_sch` and the unused parts in `libs/`?
