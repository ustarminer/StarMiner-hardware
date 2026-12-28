<p align="center">
  <picture>
    <source media="(max-width: 1011px)" srcset=".github/readme/boards-phone.svg">
    <source media="(prefers-color-scheme: dark)" srcset=".github/readme/boards-dark.svg">
    <img src=".github/readme/boards-light.svg" alt="Three circuit boards from the back, side by side, drawn from their KiCad files. 601 V1.0, 5 V: 161 places for parts. 601a V1.1, 12 V: 182 places, 21 of them new and golden. 601a V1.2, 12 V: 191 places, 9 of them new and golden.">
  </picture>
</p>

# Ustarminer bitcoin miner boards: open hardware design files

Schematics, KiCad and Gerber files, parts lists and placement data of three bitcoin miner boards, the Ustarminer 601 and 601a. Ustarminer is the new name of StarMiner. All three boards are derivatives of the [Bitaxe Gamma 601](https://github.com/bitaxeorg/bitaxeGamma) by bitaxeorg.

Ustarminer develops the design further: the 601a boards have a 12 V input, their own 5 V converter and a revision divider that the firmware reads. [`CHANGES.md`](CHANGES.md) lists the changes from one revision to the next by reference designator.

Each board comes with the original design files, a KiCad conversion of the PCB, the schematic as PDF, the bill of materials, the Gerber and drill files, and placement data.

The design files are released under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S v2); see [`LICENSE`](LICENSE), [`NOTICE.md`](NOTICE.md) and [`CHANGES.md`](CHANGES.md).

## Take what you need

| | 601 V1.0, 5 V | 601a V1.1, 12 V | 601a V1.2, 12 V |
|---|---|---|---|
| **Look at the board** | [KiCad board](601-5V/V1.0/kicad/601-5V_V1.0.kicad_pcb) | [KiCad board](601a-12V/V1.1/kicad/601a-12V_V1.1.kicad_pcb) | [KiCad board](601a-12V/V1.2/kicad/601a-12V_V1.2.kicad_pcb) |
| **Read the schematic** | [PDF, 4 pages](601-5V/V1.0/schematic.pdf) | [PDF, 4 pages](601a-12V/V1.1/schematic.pdf) | [PDF, 4 pages](601a-12V/V1.2/schematic.pdf) |
| **Have it made** | [Gerber and drill files](601-5V/V1.0/gerbers) | [Gerber and drill files](601a-12V/V1.1/gerbers) | [Gerber and drill files](601a-12V/V1.2/gerbers) |
| **Buy the parts** | [parts list](601-5V/V1.0/bom.csv) | [parts list](601a-12V/V1.1/bom.csv) | [parts list](601a-12V/V1.2/bom.csv) |
| **Place the parts** | [positions](601-5V/V1.0/position.csv) | [positions](601a-12V/V1.1/position.csv) | [positions](601a-12V/V1.2/position.csv) |
| **Change the design** | [original files](601-5V/V1.0/native) | [original files](601a-12V/V1.1/native) | [original files](601a-12V/V1.2/native) |
| **Read the board settings** ([only to read](#notes-on-the-files)) |  | [board settings](601a-12V/V1.1/config-601a.cvs) | [board settings](601a-12V/V1.2/config-601a.cvs) |

## Open it in two minutes

1. Take the files:

   ```sh
   git clone https://github.com/ustarminer/StarMiner-hardware.git
   ```

2. Get [KiCad 10](https://www.kicad.org/download/).
3. Open `601a-12V/V1.2/kicad/601a-12V_V1.2.kicad_pcb` in its PCB Editor. `Alt+3` shows the board in 3D.

Without KiCad: the schematics are PDF files, and [the board page](https://ustarminer.github.io/board/) shows each sheet of the board in your browser.

## Order boards

- **At any board factory:** send the `gerbers/` folder of the board that you want. Four copper layers, 100 × 56.5 mm, finest track 0.1 mm, smallest hole 0.2 mm; [here are the other numbers](#pcb-fabrication-data). Tell the factory that the edge of the board and the four 3.2 mm holes for the cooler are drawn in `Drill.pho`.
- **From the maker of the miner:** Ustarminer supplies [bare boards, boards with their parts, and the parts](https://getbitcoinminer.pages.dev/parts/board/), and can make [a board that you have changed](https://getbitcoinminer.pages.dev/make/), from ten of a kind.
- **Before the first power-on:** the cooler goes on first, and the [safety note](#safety-note) says which power supply fits.

If you pass boards on, give the design files with them, or say where they are, with your changes if you made any: the licence asks for it, and the next person can go on from there.

Around the boards: [the firmware](https://github.com/ustarminer/StarMiner) · [the miner in 3D](https://ustarminer.github.io) · [the film](https://ustarminer.github.io/film/) · [repair](https://satsmith.github.io/repair/) · [get one](https://getbitcoinminer.pages.dev)

<details>
<summary>Contents</summary>

- [Take what you need](#take-what-you-need)
- [Open it in two minutes](#open-it-in-two-minutes)
- [Order boards](#order-boards)
- [Boards at a glance](#boards-at-a-glance)
- [Power architecture](#power-architecture)
- [Main components](#main-components)
- [Hardware revision detection](#hardware-revision-detection)
- [PCB fabrication data](#pcb-fabrication-data)
- [Repository layout](#repository-layout)
- [Files in each board folder](#files-in-each-board-folder)
- [How to open the files](#how-to-open-the-files)
- [Notes on the files](#notes-on-the-files)
- [Checks on the published files](#checks-on-the-published-files)
- [Files published in June 2026](#files-published-in-june-2026)
- [Licence](#licence)

</details>

## Boards at a glance

| | 601 V1.0 | 601a V1.1 | 601a V1.2 |
|---|---|---|---|
| Folder | `601-5V/V1.0/` | `601a-12V/V1.1/` | `601a-12V/V1.2/` |
| Input voltage | 5 V DC | 12 V DC | 12 V DC |
| ASIC | BM1370 (U5) | BM1370 (U5) | BM1370 (U5) |
| Core supply | TPS546D24A power stage (U3) | TPS546D24A power stage (U3) | TPS546D24A power stage (U3) |
| Controller | ESP32-S3 module (U4) | ESP32-S3 module (U4) | ESP32-S3 module (U4) |
| 5 V rail | the input | ETA8120 step-down converter (U6) | ETA8120 step-down converter (U6) |
| Fan connector (J4) | supplied from the input, 5 V | supplied from the input, 12 V | supplied from the input, 12 V |
| Zener diode on the input (D21) | BZT52C5V6, 5.6 V | BZT52C12, 12 V | BZT52C12, 12 V |
| Revision divider on GPIO6 | none | R18 10 kΩ, R19 1 kΩ: 300 mV | R18 10 kΩ, R19 1.5 kΩ: 430 mV |
| `PWR_EN` line from the module to the power stage | no | no | yes |
| Firmware hardware ID | 601a-0 | 601a-1; 601a-3 with a higher value of R19 | 601a-2; 601a-4 with a higher value of R19 |
| PCB | 4 layers, 100 × 56.5 mm | 4 layers, 100 × 56.5 mm | 4 layers, 100 × 56.5 mm |
| Footprints on the PCB | 161 | 182 | 191 |
| Reference designators in the BOM | 110 | 124 | 132 |
| Design tool | PADS Logic, PADS Layout | PADS Logic, PADS Layout | PADS Logic, PADS Layout |

```mermaid
flowchart LR
    G["Bitaxe Gamma 601 (upstream), 5 V"] --> A["601 V1.0, 5 V"]
    A -->|"12 V input, 5 V converter, revision divider"| B["601a V1.1, 12 V"]
    B -->|"capacitor changes, PWR_EN, R19"| C["601a V1.2, 12 V"]
```

## Power architecture

The original Bitaxe Gamma 601 takes 5 V DC. The 601 V1.0 board in this repository is also a 5 V design. The 601a V1.1 and V1.2 boards take 12 V DC.

601 V1.0, 5 V input:

```mermaid
flowchart LR
    J11["J11: DC input, 5 V"] --> U3["U3: TPS546D24A power stage"]
    U3 --> VDD["VDD: core supply of the BM1370 (U5)"]
    J11 --> J4["J4: fan connector"]
    J11 --> REG["UU1, UU2, UU3: linear regulators"]
    REG --> IO["VDDIO_0V8, VDDIO_1V2, VCC_3V3"]
```

601a V1.1 and V1.2, 12 V input:

```mermaid
flowchart LR
    J11["J11: DC input, 12 V"] --> U3["U3: TPS546D24A power stage"]
    U3 --> VDD["VDD: core supply of the BM1370 (U5)"]
    J11 --> J4["J4: fan connector, 12 V fan"]
    J11 --> U6["U6: ETA8120 step-down converter"]
    U6 --> V5["VCC-5V: 5 V rail"]
    V5 --> REG["UU1, UU2, UU3: linear regulators"]
    REG --> IO["VDDIO_0V8, VDDIO_1V2, VCC_3V3"]
```

### 12 V input

The changes from the 5 V design, as shown by the schematics and BOMs (details in `CHANGES.md`):

- The DC input (connector J11, the same DC050 barrel connector as on V1.0) feeds the TPS546D24A power stage (U3) and the fan connector directly, as on V1.0, but now at 12 V.
- The Zener diode between the input and ground (D21) is changed from a 5.6 V type (BZT52C5V6) to a 12 V type (BZT52C12).
- A new step-down converter, ETA8120 (U6, with inductor L5), makes a separate 5 V rail (`VCC-5V`) from the 12 V input. The three linear regulators UU1–UU3 (DS8572N-08 and DS8562-12/-33 in the BOM), the 6-pin header J7 and the other loads that were on the input rail in V1.0 are moved to this 5 V rail.
- The fan is a 12 V fan (40 × 40 × 20 mm in the BOM), because the fan connector is supplied from the input.
- The firmware configuration for the TPS546 is set for a 12 V input (`config-601a.cvs`: turn-on 11.0 V, turn-off 10.5 V, input over-voltage fault 14.0 V, `nominal_voltage` 12).

At the same power, the input current is lower at 12 V: for a load of about 20 W, the input current is about 4 A at 5 V and about 1.7 A at 12 V.

### Safety note

12 V boards, 12 V fans, 12 V power supplies and 12 V board configurations must not be mixed with 5 V Gamma boards. The original Bitaxe Gamma is 5 V only, and 5 V and 12 V power supplies often use the same plug. A 12 V supply connected to a 5 V board can damage it. Do not load a 12 V board configuration (such as `config-601a.cvs`) onto a 5 V board.

## Main components

The part numbers are taken from the BOMs and the connections from the schematics.

| Reference | Part in the BOM | Function |
|---|---|---|
| U5 | BM1370 | ASIC |
| U3, LP1 | TPS546D24ARVFR; 0.3 µH inductor | step-down power stage for the core supply of the ASIC (`VDD`), on the I2C bus |
| U4 | ESPS3-32-N16R8 (ESP32-S3 Wi-Fi module) | controller |
| U2 | EMC2101-ACZL-TR; on the 12 V boards, CTF2301BMMR is listed as an alternative | fan controller on the I2C bus (`FAN_PWM`, `FAN_TACH`) |
| U1 | SN74AVC4T774PWR | level translator between the 3.3 V signals of the module (`TXD`, `RXD`, `RST`) and the 1.2 V signals of the ASIC (`CI`, `RO`, `RST_N`) |
| UU1, UU2, UU3 | DS8572N-08S5, DS8562-12S5, DS8562-33S5 | linear regulators for `VDDIO_0V8`, `VDDIO_1V2` and `VCC_3V3` |
| X1 | 25 MHz oscillator (JCL25M12A20) | clock source, supplied from `VDDIO_1V2` |
| U6, L5 | ETA8120S2G; 4.7 µH inductor (12 V boards) | step-down converter for the 5 V rail (`VCC-5V`) |
| D21 | BZT52C5V6 (5 V board), BZT52C12 (12 V boards) | Zener diode between the input and ground |
| J11 | DC050-2.5 barrel connector | DC input |
| J4 | 4-pin header, 2.54 mm | fan connector (ground, supply, `FAN_TACH`, `FAN_PWM`) |
| J5 | USB Type-C connector | USB data lines (`DP`, `DM`) |
| K1, K2 | push buttons | `EN` and `BOOT` of the module |

## Hardware revision detection

The Ustarminer firmware identifies the hardware revision by reading the voltage of a resistor divider on GPIO6 of the ESP32-S3 module (R18 from 3.3 V, R19 to ground, C42 on the divider node). The nominal voltage is 3.3 V × R19 / (R18 + R19). Up to 250 mV, or without a stable reading, the revision number is 0. Above 250 mV, the firmware converts the voltage to a revision number in bands of 100 mV. It reports the number after the board name, for example `601a-2`. R18 is 10 kΩ, and the revision is set by the value of R19.

| Reported ID | Voltage on GPIO6 | Nominal R19 for this band (R18 = 10 kΩ) | PCB | Folder |
|---|---|---|---|---|
| 601a-0 | 0–250 mV, or no stable reading | no divider | 601 V1.0 | `601-5V/V1.0/` |
| 601a-1 | 251–350 mV | 0.83–1.18 kΩ | 601a V1.1 | `601a-12V/V1.1/` |
| 601a-2 | 351–450 mV | 1.20–1.57 kΩ | 601a V1.2 | `601a-12V/V1.2/` |
| 601a-3 | 451–550 mV | 1.59–2.00 kΩ | 601a V1.1 | `601a-12V/V1.1/` |
| 601a-4 | 551–650 mV | 2.01–2.45 kΩ | 601a V1.2 | `601a-12V/V1.2/` |

The R19 ranges are calculated from the formula above. The BOMs in this repository give R19 = 1 kΩ for V1.1 (300 mV, reported as 601a-1) and R19 = 1.5 kΩ for V1.2 (430 mV, reported as 601a-2). Boards that report 601a-3 and 601a-4 use the same two PCBs with a higher value of R19. The 601 V1.0 PCB has no divider (GPIO6 is not connected), and the firmware reports it as 601a-0.

## PCB fabrication data

Fabrication parameters, the same for all three boards. The layer count, the board size and the Gerber format can also be read from the Gerber and KiCad files.

| Parameter | 601 V1.0, 601a V1.1, 601a V1.2 |
|---|---|
| Copper layers | 4 (Top, GND, POWER, Bottom) |
| Board size | 100 × 56.5 mm |
| Base material | TG150 laminate (KB) |
| Solder mask colour | matte black |
| Vias covered with solder mask | covered completely, with no exposed copper |
| Panel | the Gerber files contain a single board; the factory puts several on one panel |
| Gerber format | RS-274-X, inches, produced by PADS |

The stack-up stored in the PADS files (and therefore in the KiCad conversions) has a total thickness of about 1.53 mm.

## Repository layout

```
README.md           this file
CHANGES.md          modification notice (CERN-OHL-S v2, section 3.3)
NOTICE.md           origin, licence and attribution notices
LICENSE             text of the CERN-OHL-S v2
SHA256SUMS          SHA-256 checksums of the files
.github/readme/     the picture at the top of this page
.gitattributes      turns off line-ending conversion in Git, so that the files stay byte-identical
601-5V/
    V1.0/           601 V1.0, 5 V input
601a-12V/
    V1.1/           601a V1.1, 12 V input
    V1.2/           601a V1.2, 12 V input
```

Each board folder has the same layout:

```
native/             original PADS files (.sch, .pcb) and their ASCII exports (.txt, .asc)
kicad/              PCB converted to KiCad 10 (.kicad_pcb)
gerbers/            Gerber and drill files with the PADS reports
schematic.pdf       schematic, 4 pages
bom.csv             bill of materials
position.csv        component placement
config-601a.cvs     board configuration for the firmware (12 V boards)
```

## Files in each board folder

| Path | Content | 601-5V V1.0 | 601a-12V V1.1 | 601a-12V V1.2 |
|---|---|---|---|---|
| `native/*.sch`, `native/*.pcb` | Original design files as provided by the designer, unchanged (PADS Logic schematic, PADS Layout PCB) | 2 files | 2 files | 2 files |
| `native/*.txt`, `native/*.asc` | Schematic as PADS Logic ASCII (`.txt`) and PCB as PADS ASCII (`.asc`) | 2 files | 2 files | 2 files |
| `kicad/` | PCB converted to KiCad 10 format (`.kicad_pcb`), with a note on the conversion | 2 files | 2 files | 2 files |
| `schematic.pdf` | Schematic, printed from the original design | 4 pages | 4 pages | 4 pages |
| `bom.csv` | Bill of materials with alternative parts, converted from the designer's spreadsheet | 110 designators | 124 designators | 132 designators |
| `gerbers/` | Gerber and drill files from the designer's fabrication package, with the PADS aperture and drill reports | 25 files | 25 files | 25 files |
| `position.csv` | Component placement, generated from the KiCad board | 161 footprints | 182 footprints | 191 footprints |
| `config-601a.cvs` | Board configuration file for the firmware (12 V settings for the TPS546 power stage) | | 1 file | 1 file |

The `gerbers/` folder has the same file names for all three boards:

| File | Content |
|---|---|
| `Routing-Top.pho`, `Routing-GND.pho`, `Routing-POWER.pho`, `Routing-Bottom.pho` | the four copper layers |
| `Solder-Top.pho`, `Solder-Bottom.pho` | solder mask |
| `Paste-Top.pho`, `Paste-Bottom.pho` | solder paste |
| `Silkscreen-Top.pho`, `Silkscreen-Bottom.pho` | silkscreen |
| `Drill.pho` | drill drawing |
| `NC Drill.drl`, `NC Drill.lst`, `NC Drill.rep` | NC drill data, drill listing and drill report |
| `*.rep` (one for each `.pho` file) | aperture report for the Gerber file of the same name |

## How to open the files

- PCB: KiCad 10 can import the PADS ASCII files (`native/*.asc`) of all three boards (File > Import > Non-KiCad Board File). The files in `kicad/` are the result of this import with KiCad 10.0.8. They are conversions for viewing and for further work in KiCad; the original files and the Gerbers are the reference for manufacturing. The KiCad files contain all footprints used on the boards.
- Schematic: the schematics are provided as PDF, as the original PADS Logic files (`native/*.sch`) and as PADS Logic ASCII text (`native/*.txt`).
- Gerbers: any Gerber viewer (for example KiCad's GerbView). The Gerbers (`.pho`) are RS-274-X in inches, produced by PADS.

## Notes on the files

- `bom.csv`: UTF-8 CSV with the original columns. Column headings and descriptions are in Chinese, as in the source spreadsheet. The columns are: item number, material name, specification (value, package, part number, manufacturer), quantity, reference designators. The sheet lists the assembly levels one after another, ending with the parts of the surface-mount assembly, and the item numbers start again at each level. Within a level, rows with the same item number are alternatives for the same positions. A sourcing note and the name of the PCB fabricator were removed from the specification column; nothing else was changed.
- `position.csv` was exported with `kicad-cli pcb export pos` from the converted KiCad board in `kicad/`; compare it with the Gerbers before using it for assembly. The `Val` column shows the part type names from the PCB file; use `bom.csv` for values (for example, R19 on V1.2 is listed as 1.5 kΩ in the BOM, while the PCB part type still reads 1K).
- `config-601a.cvs` is the same file as `config-601a.cvs` on the `601a` branch of the firmware repository. It is here to read: the build of the firmware makes settings of its own. Please do not write this file to your miner. It switches on the test of the production line, which waits for a test tool on USB.
- `native/*.asc` and `native/*.txt` are ASCII exports from PADS. The values of the library source-path attributes (`Source_Path`, `Source Path`, `Translator.Source.FileName`), which held file paths of the part libraries, were cleared in these exports; nothing else was changed.
- Gerber `.rep` and `.lst` files are aperture and drill reports produced by PADS together with the Gerber files.
- The V1.1 PCB files (`.pcb`, `.asc`) and the V1.1 Gerber files (`.pho`) carry the job name `bitaxeGamma601_V1.0.pcb` in their headers. The revision text on the board itself reads `V1.1`.

## Checks on the published files

- Every reference designator in the three BOMs has a footprint with the same designator on the PCB of that revision.
- The PADS ASCII exports in `native/` were imported again with KiCad 10.0.8 (`kicad-cli pcb import`); the result matches the boards in `kicad/` (161, 182 and 191 footprints).
- `CHANGES.md` was written from a comparison of the three revisions: reference by reference in the BOMs, pin by pin in the schematic netlists and footprint by footprint on the PCBs.
- The V1.1 `.pcb` file and the 25 files in the V1.1 `gerbers/` folder are byte-identical to the files published in June 2026.
- `LICENSE` is byte-identical to the licence file of the upstream repository.
- `SHA256SUMS` lists the SHA-256 checksums of the other files in this repository. To verify a copy, run `sha256sum -c SHA256SUMS` in the top folder.

## Files published in June 2026

The design files published in June 2026 under `sch/` in the firmware repository (https://github.com/ustarminer/StarMiner) belong to the board in `601a-12V/V1.1/`. The June `.pcb` file is byte-identical to `601a-12V/V1.1/native/bitaxeGamma601_V1.1.pcb`, and the June Gerber files match `601a-12V/V1.1/gerbers/`. The June schematic PDFs do not show the hardware-revision divider; the June `.sch` file and `601a-12V/V1.1/schematic.pdf` both include it.

## Licence

The hardware design files in this repository are licensed under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S v2). The full text is in `LICENSE`. The files are provided as is, without any warranty; see sections 6.1 and 6.2 of the licence.

Source location: https://github.com/ustarminer/StarMiner-hardware

## Maintainer

A question about a file, or is something missing? [Open an issue](https://github.com/ustarminer/StarMiner-hardware/issues/new/choose).

<img src="https://github.com/satsmith.png?size=40" width="20" height="20" alt=""> Maintained by [SatSmith](https://github.com/satsmith) for Ustarminer · [satsmith.github.io](https://satsmith.github.io)
