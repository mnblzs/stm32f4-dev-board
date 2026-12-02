# STM32F4 Development Board 7.0.1

[简体中文](README.md) | **English**

An early STM32F407 development board for the 2025 season infantry robot. The power section uses an ME3121 and AMS1117; CAN communication uses the SN65HVD232D. The original project description mentions soft-start, overvoltage protection and reverse-polarity protection; refer to the project schematic for actual connections and component parameters.

## 1. Main Functions and Hardware

| Item | Configuration / purpose |
| --- | --- |
| MCU | STM32F407 |
| Power devices | ME3121, AMS1117 |
| CAN transceiver | SN65HVD232D |
| Project revision | 7.0.1 |

### Schematic Component and Connector Index

| Ref. | Project annotation |
| --- | --- |
| U35 | Library part number STM32F405RGT6 |
| U27 | ME3121AM6G, power conversion device |
| U29 | AMS1117-3.3, regulator |
| U18, U19 | SN65HVD232D, CAN transceivers |
| X22, X25 | Labelled CAN1, GH125 2-pin |
| X23, X24 | Labelled CAN2, GH125 2-pin |
| CN5–CN9 | GH125-S04DCA-00, 4-pin |
| X20, X21 | GH125-S03DCA-00, 3-pin |
| U37, U38 | XT30U-F |
| USB1 | TYPE-C 16PIN 2MD(073) |

**Version discrepancy that must be checked before replication:** the original project description states STM32F407, but in this exported project U35 carries the library part number STM32F405RGT6, and the same reference designator has multiple symbol units. The hand-entered value of X1 is 25 MHz while its library part number is ECS-260-18-33-JGN-TR. Re-verify footprints, clock configuration and firmware against the actual MCU, oscillator and connections; do not order parts based on the project title alone.

## 2. Files

- [Full EasyEDA Pro project](hardware/stm32F4%E5%BC%80%E5%8F%91%E6%9D%BF7.0.1.epro2): schematics, PCB and associated design resources.
- [Original open-source project](https://oshwhub.com/donnan/bu-bing-kai-fa-ban-7-0-1): original description and platform attachments.
- [Schematic component index](docs/hardware-guide.md): part numbers and hand-entered values by reference designator.
- [Component list CSV](hardware/component-list.csv): for filtering and checking purchasing information.
- [LICENSE](LICENSE): full CERN-OHL-S v2 license text.

The project was exported from EasyEDA Pro 4.1.97 in .epro2 format. Import the project file in the Pro edition to view the schematic and PCB. Web-page attachments are not part of the .epro2 export; they remain available from the original project link above.

## Repository Structure

```text
stm32f4-dev-board/
├── README.md                          # Project documentation (Chinese)
├── README_EN.md                       # English README (this file)
├── LICENSE                            # CERN-OHL-S-2.0 license text
├── NOTICE                             # Copyright, license notice and sources
├── SHA256SUMS                         # Checksums for design files
├── docs/
│   └── hardware-guide.md              # Component index by ref (part no. / value / LCSC no.)
└── hardware/
    ├── component-list.csv             # Component list exported from EasyEDA
    └── stm32F4开发板7.0.1.epro2        # EasyEDA Pro project (schematic + PCB)
```

`docs/` holds reading material; `hardware/` holds the project and BOM that can be imported and ordered directly. Verify checksums with `sha256sum -c SHA256SUMS`.

## 3. Replication and Use

1. Import the project and check the schematic, PCB revision, part numbers and footprints.
2. Verify supply polarity, signal levels and connector orientation against schematic pin numbers; do not rely on wire colour or photos alone.
3. Run ERC and DRC before fabrication; review board outline, hole positions and manufacturing parameters.
4. After assembly, check for shorts and component orientation first; confirm the supply is correct before connecting external equipment and validating functions one by one.

For first power-up, use a current-limited supply and check the power rails, reset, download interface and CAN communication in sequence. The presence of protection circuits does not mean their thresholds, response time or overall board reliability have been verified.

### Recommended Debug Records

Record the PCB revision, actual MCU and oscillator, supply voltage, firmware version, wiring photos and test results. When reporting problems, include reference designators, reproduction steps and expected/observed behaviour.

### File and Verification Status

This release covers project archiving, component attribute cleanup and documentation. No standalone Gerbers, schematic PDF or full board test report is included; export manufacturing files from the EDA tool after reviewing the project. No physical power-up, accuracy, communication or protection testing was performed for this release.

## 4. Open Source License

Copyright (C) 2026 mnblzs（东南）

The original design files and accompanying documentation in this project that the author is entitled to license are released under the **CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S-2.0)**. The full text is in [LICENSE](LICENSE). Source location: this repository and the original project link above.

Use, study, modification, manufacturing and commercial use are permitted under the license. When redistributing source files or related products, retain notices, provide the applicable complete source, and meet the modification-notice and strong-reciprocity requirements; the license text governs the exact conditions.

Third-party code, component libraries, footprints, models, markings and reference designs remain subject to their own licenses and are not automatically relicensed by this repository's adoption of CERN-OHL-S v2. Existing third-party notices must be preserved.

## 5. Project Notes and Scope of Use

This is an early personal learning and practice project, shared here mainly as hardware design files and functional documentation. Given the experience level at the time, the circuit design, component selection, file annotations and documentation may contain oversights; comments and corrections are welcome.

Functional descriptions explain hardware structure and design intent. They do not represent verification of whole-board performance, reliability or fitness for a particular application. Nominal device values and design settings are not measured specifications, and the released project does not imply production readiness. Before replicating, modifying or using it in a real product, verify it against the actual load and environment.

To the extent permitted by applicable law, the project is provided "as is"; warranty and liability limitations are governed by the CERN-OHL-S v2 text and applicable law.

## 6. Discussion and Acknowledgements

Some design ideas drew on publicly shared community solutions; thanks to the authors. The original project did not list specific reference links — verifiable sources are welcome so they can be added.

If a reference is missing, a statement is inappropriate, or ownership is in question, please point to the specific file and source so it can be checked and corrected promptly. Issues, suggestions and ideas for discussion are welcome via GitHub Issues.

## Related Repositories

Other hardware projects in the same series share the same structure, license and organization:

- [`gh125-cable-tester`](https://github.com/mnblzs/gh125-cable-tester) — GH125 harness continuity and pinout test fixture (TP4059 charging, GH125 connector matrix)
- [`mt6835-magnetic-encoder`](https://github.com/mnblzs/mt6835-magnetic-encoder) — RM25 engineering robot MT6835 magnetic encoder module (STM32F103 acquisition, CAN output)
- [`usb3-redriver-pi3eqx7502`](https://github.com/mnblzs/usb3-redriver-pi3eqx7502) — USB 3.0 long-cable repeater board (PI3EQX7502, DIP-switch EQ / DE)
- [`solar-car-hardware`](https://github.com/mnblzs/solar-car-hardware) — 2024 solar car three-board solution (CN3305 charging / supercapacitor storage / TPS63070 + DRV8837 control board)
