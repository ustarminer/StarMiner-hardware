# Modification notice

This notice is given under section 3.3(b) of the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S v2).

The designs in this repository were modified by the Ustarminer (formerly StarMiner) hardware team from the Bitaxe Gamma 601 by bitaxeorg (https://github.com/bitaxeorg/bitaxeGamma). This notice was written on 2026-12-20. The files do not give a date for each design change. The dates in the "Files" lines are taken from file names, document dates or file modification times; they are not necessarily the dates of the design changes.

## Changes relative to the Bitaxe Gamma 601 (upstream)

Changes:

- The 601 and 601a designs are maintained in a different EDA tool from the upstream design: PADS Logic and PADS Layout. The upstream design is in KiCad.
- The 601a V1.1 and 601a V1.2 boards take 12 V DC input. The upstream Gamma 601 takes 5 V DC only.
- The 601a boards have a resistor divider on GPIO6 of the ESP32-S3 module that the firmware reads to identify the hardware revision (see `README.md`).

## 601 V1.0 (folder `601-5V/V1.0`)

- 5 V DC input; the BOM lists a 5 V 6 A wall adapter. The fan connector (J4) is supplied from the input.
- GPIO6 of the ESP32-S3 module is not connected, and the board has no revision divider (firmware ID 601a-0).
- Files: BOM file name dated 2026-12-09; schematic PDF file modification time 2026-03-10.

## 601 V1.0 → 601a V1.1 (folder `601a-12V/V1.1`)

Files: BOM revision dated 2026-09-02 (from its file name); the V1.1 PCB and Gerber files are the ones published in the firmware repository (https://github.com/ustarminer/StarMiner) in June 2026 under `sch/`.

From the schematics, PCB files and BOMs:

- Input changed from 5 V to 12 V. The DC input (J11) still feeds the TPS546D24A power stage (U3) and the fan connector (J4 pin 2) directly.
- Fan changed to a 12 V fan, 40 × 40 × 20 mm; a fan guard is added to the BOM.
- Added the ETA8120S2G step-down converter (U6) with inductor L5, feedback resistors R17 (36.5 kΩ) and R77 (4.99 kΩ), capacitors C21, C29, C41, C44, C54 and C166, and RP27 (100 kΩ, between the input and U6). It generates a new 5 V rail `VCC-5V` from the input. The linear regulators UU1–UU3, header J7, capacitors C17, C23, C32 and C33 and resistors R12, RP5, RP6 and RP9, which were on the input rail in V1.0, are now on `VCC-5V`.
- D21, the Zener diode between the input and ground, changed from BZT52C5V6 (5.6 V) to BZT52C12 (12 V).
- Fan circuit: the pull-up R12 (10 kΩ) on `FAN_PWM` is connected to `VCC-5V` instead of the input and is no longer in the BOM; R16 (5.6 kΩ, pull-up on `FAN_TACH` to 3.3 V) is added to the BOM.
- R20 (10 kΩ, pull-up to 3.3 V on a line between the ESP32-S3 module and header J7) is added to the BOM.
- Added the hardware-revision divider on GPIO6: R18 10 kΩ (to 3.3 V), R19 1 kΩ (to ground) and C42 1 nF (footprint on the PCB and part in the schematic; C42 has no line in the V1.1 BOM). Nominal voltage 300 mV (firmware ID 601a-1).
- CTF2301BMMR is listed in the BOM as an alternative part for U2 (EMC2101-ACZL-TR).
- Reference designators in the BOM: 110 → 124. The PCB grows from 161 to 182 footprints: 21 are added (C21, C22, C28, C29, C41, C42, C43, C44, C54, C59, C166, L5, R17, R18, R19, R20, R21, R77, RP23, RP27, U6) and none is removed. C22, C28, C42, C43, C59, R21 and RP23 have no line in the V1.1 BOM.

## 601a V1.1 → 601a V1.2 (folder `601a-12V/V1.2`)

Files: fabrication package dated 2026-06-18 (from its folder name); schematic PDF file modification time 2026-07-17. The main change is in the capacitors on the input (`VIN`), on the output of the power stage (`VDD`) and on the 5 V and 3.3 V rails: values, voltage ratings, packages and number.

From a reference-by-reference comparison of the two BOMs, with the nets taken from the schematics and the footprints from the PCB files:

- Reference designators in the BOM: 124 → 132.
- 19 capacitors changed value or rating:
  - 8 on `VDD` changed from 47 µF / 16 V (1206) to 22 µF / 6.3 V (0603): CP3, CP9, CP10, CP23, CP24, CP25, CP26, CP27;
  - 3 on `VDD` changed from 22 µF / 25 V (0805) to 22 µF / 6.3 V (0603): CP4, CP8, CP11;
  - 3 on `VIN` changed from 22 µF / 25 V (0805) to 4.7 µF / 25 V (0603): CP16, CP18, CP40;
  - 3 × 10 µF with the voltage rating lowered from 50 V: C2 (on `VIN`) to 25 V, C8 and C36 (on the 3.3 V rail) to 6.3 V;
  - 2 on `VIN` with the voltage rating raised to 25 V: CP6 (2.2 µF, from 16 V) and CP7 (4.7 µF, from 10 V; package 0402 to 0603).
- 12 capacitors added to the BOM: 10 × 22 µF / 6.3 V on `VDD` (CP5, CP12, CP17, CP19, CP20, CP22, CP28, CP29, CP31, CP32) and 2 × 4.7 µF / 10 V on `VCC-5V` (C22, C46). The designators C22, CP12, CP31 and CP32 are already on the V1.1 PCB without a BOM line (CP12 is on `VIN` in V1.1 and on `VDD` in V1.2); the other eight are new footprints on the V1.2 PCB.
- 4 capacitors removed from the BOM: 22 µF / 25 V (C29 and C54 on `VCC-5V`, CP13 and CP14 on `VIN`). Their footprints remain on the V1.2 PCB.
- R19 changed from 1 kΩ to 1.5 kΩ; the revision-divider voltage changes from 300 mV to 430 mV (firmware ID 601a-2). The PCB part type for R19 still reads 1K; the BOM and schematic PDF give 1.5 kΩ / 430 mV.
- The EN/UVLO pin of the power stage U3 (pin 27, with RP1, RP3 and C3) is connected to GPIO10 of the ESP32-S3 module (U4 pin 18); the net is named `PWR_EN`. In V1.1 this pin is not connected to the module.
- Tolerance marking of four 0 Ω resistors (R7, R8, RP32, RP33) changed from 1‰ to 1%.
- The PCB adds a footprint U7 with part type CTF2301BMR (SOP-8). The BOM lists CTF2301BMMR as an alternative for U2 and has no separate line for U7. U7 is connected to the same nets as U2.
- The PCB grows from 182 to 191 footprints: the eight new capacitor footprints and U7 are added, and none is removed.

## 601a-3 and 601a-4

Boards reporting 601a-3 use the V1.1 PCB and boards reporting 601a-4 use the V1.2 PCB, with a higher value of R19. The firmware tells them apart from 601a-1 and 601a-2 by the voltage of the revision divider, which is set by the value of R19 (see `README.md`).
