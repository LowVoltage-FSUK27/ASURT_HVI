# ASURT High Voltage Indicator (HVI) - Hardware

**ASU Racing Team (ASURT) | Formula Student Electric | FSUK 2026 / FSUK 2027**

This repository contains the Altium Designer schematic, 2-layer PCB layout, manufacturing Gerbers, and DRC reports for the **High Voltage Indicator (HVI_V2)** safety circuit. The board provides a hard-wired, software-free visual indication whenever hazardous Tractive System (TS) voltage is present at the vehicle side of the Accumulator Isolation Relays (AIRs), powered exclusively from the TS DC link.

---

## Table of Contents
- [System Overview](#system-overview)
- [FSUK 2026 Rule Compliance](#fsuk-2026-rule-compliance)
- [Schematic](#schematic)
- [Circuit Architecture](#circuit-architecture)
- [PCB Layout](#pcb-layout)
- [Connector Pinouts](#connector-pinouts)
- [Key Components](#key-components)
- [PCB Specifications and DRC](#pcb-specifications-and-drc)
- [Repository Structure](#repository-structure)

---

## System Overview

| Parameter | Specification |
| --- | --- |
| **Classification** | Safety Circuit (TSAC Voltage Indicator) |
| **Control Type** | 100% Hard-wired (No MCU / No Software) |
| **Power Source** | Directly and exclusively supplied from TS (vehicle side of AIRs) |
| **Input Voltage Rating** | Up to 600 VDC max TS (VIPer06HSTR internal MOSFET rated to 800 V; input cap rated to 630 V) |
| **Startup Threshold** | 25 V typ / 45 V max (`VDRAIN_START` of VIPer06HSTR), well below 60 VDC |
| **Internal Bus Regulation** | ~12.2 V (`VIPER06HSTR` 115 kHz non-isolated HV buck) |
| **Galvanic Isolation Stage** | `H1212S-2WR3` isolated 12 V-to-12 V DC-DC converter |
| **Indicator Outputs** | On-board red LED (`D6`) + external 12 V indicator header (`J3`) |
| **Board Dimensions** | 80.6 mm x 69.3 mm (2-layer FR-4, 0 DRC violations) |
| **Design Credits** | Zeyad Sherif, Belal Hassan, Mohamed Abduljalil (based on a design by Rootthecause) |

---

## FSUK 2026 Rule Compliance

The circuit and PCB layout are designed against the **Formula Student UK (FSUK) 2026 Rules**:

| Rule | Requirement Summary | Design Implementation |
| --- | --- | --- |
| **EV5.4.7** | Prominent indicator (voltmeter or red LED visible in bright sunlight) must illuminate continuously whenever voltage > min(60 VDC, half nominal TS voltage) is present at the vehicle side of the AIRs. | Powered from `DC_Link+` / `DC_Link-` on the vehicle side of the AIRs. The `VIPER06HSTR` initiates startup at 25 V typ (45 V max), driving the on-board red LED (`D6`) and external high-brightness TSAC red indicator via `J3` continuously well before 60 VDC. |
| **EV5.4.8** | Indicator must be clearly visible while disconnecting the TSAC from the vehicle and clearly marked `"Voltage Indicator"`. | External indicator header `J3` (`HVI_PWR` / `HVI_GND`) drives the chassis/TSAC-mounted indicator positioned for visibility during disconnection and labeled per rule requirements. |
| **EV5.4.9** | Must be hard-wired electronics without software control, directly and solely supplied by the TS from the vehicle side of the AIRs, working even when the TSAC is disconnected from LVS or removed from the vehicle. | Fully analog/power-electronic design with zero microcontrollers or LVS connections. All power is harvested directly from `J2` (`DC_Link+`) and `J1` (`DC_Link-`). |
| **EV4.1.1 / EV4.1.2 / EV4.1.3** | Max TS voltage 600 VDC; all TS components and TS-connected inputs must be rated for max TS voltage and operating temperature. | Input bulk capacitor `C1` (220 nF / 630 V), switching IC `U1` (`VIPER06HSTR`, 800 V avalanche-rugged MOSFET), and freewheeling/bias diodes `D1`/`D3` (`US3MC`, 1000 V) and `D2` (`VS-E7FX0212-M3/I`, 1200 V) all exceed the 600 VDC system ceiling. |
| **EV3.2.1 - EV3.2.5** | Overcurrent protection required on all electrical systems, DC-rated for max system voltage and non-programmable in TS. | Inline cartridge fuse mounted across fuse clips `F2` and `F1` on the `DC_Link+` input, followed by three parallel 270 ohm resistors (`R1`-`R3`, 90 ohm equivalent) for inrush/surge current limiting. |
| **EV1.2.1 / EV4.3.1** | Galvanic isolation between TS and LV (>= 500 ohm/V insulation resistance; AC RMS 1-min test voltage > max(3 x V_TS_max, 750 V); working voltage > V_TS_max). | Isolated DC-DC stage `J4` (`H1212S-2WR3`) separates the TS-referenced buck converter from the isolated `LV` indicator output (`J3`). *(Verify component isolation datasheet grade against vehicle max TS voltage prior to scrutineering.)* |
| **EV4.3.6 (Table 4)** | Clear `"TS"` and `"LV"` PCB region markings and spacing outline meeting Table 4 (for 300-600 VDC: >= 3.0 mm clearance, >= 20 mm uncoated / >= 4.0 mm conformal-coated creepage; cutouts >= 1.5 mm wide). | Top silkscreen explicitly marks `TS`, `HV` (with warning symbol), and `LV` zones. Two milled PCB isolation slots (`34.8 mm x 4.0 mm` and `4.05 mm x 11.6 mm`, marked `4mm <->`) physically separate the `LV` corner around `J3`/`J4` from the TS domain; conformal coating must be applied to meet Table 4 coated creepage (4.0 mm). |
| **EV4.3.7 / IN3.2.1 / IN4.1.1** | Spare PCB must be available for electrical scrutineering; insulation resistance >= 500 ohm/V tested at 250 V or 500 V. | Manufacturing Gerbers and drill files are included in `Project Outputs for ASURT_High_Voltage_Indicator/` for spare board fabrication and scrutineering verification. |

---

## Schematic

![ASURT HVI Schematic](docs/images/schematic.png)

---

## Circuit Architecture

1. **HV Input Protection and Surge Limiting (`J1`, `J2`, `F1`, `F2`, `R1`-`R3`, `C1`)**
   - `DC_Link+` enters via `J2` (`874270202`), passes through an inline DC-rated cartridge fuse held by clips `F2` and `F1`, and feeds three parallel 270 ohm 1206 resistors (`R1`, `R2`, `R3`, 90 ohm net) to limit turn-on inrush current into the HV filter capacitor `C1` (220 nF, 630 V).
   - `DC_Link-` enters via `J1` (`874270202`) and serves as the HV return reference.

2. **High-Voltage Buck Stage (`U1`, `L1`, `L2`, `D1`-`D5`, `C2`-`C6`)**
   - Built around the STMicroelectronics **`VIPER06HSTR`** offline converter (800 V internal MOSFET, 115 kHz fixed switching frequency, 0.35 A typical drain current limit, 8.5 ms soft-start, and 160 degC thermal shutdown).
   - Two series 4.7 mH inductors (`L1` + `L2` = 9.4 mH, Bourns `SRR1208-472KL`) and freewheeling diode `D3` (`US3MC`, 1000 V) step the HV DC link down to a regulated rail smoothed by `C5` and `C6` (2 x 47 uF).
   - Feedback divider `R5` (27 kOhm) and `R6` (10 kOhm) against the internal `VREF_FB = 3.3 V` reference regulates `+Vin` to:
     `V_out = 3.3 V * (1 + 27 kOhm / 10 kOhm) = 12.21 V`
   - Loop compensation is set by `R4` (1 kOhm) and `C4` (22 nF) on `COMP`. Self-biasing for `VDD` is supplied via `D1` (`US3MC`) and `C2` (2.2 uF), with `D2` (`VS-E7FX0212-M3/I`) and `C3` (100 nF) forming the feedback reference clamp.
   - `D5` (`P6SMB13AT3G`, 13 V TVS) protects the regulated 12 V bus from overvoltage transients, and blue LED `D4` (`R9 = 4.7 kOhm`) gives local TS-side power-good indication during bench testing.

3. **Galvanic Isolation and Indicator Output (`J4`, `C7`, `D6`, `R7`, `R8`, `J3`)**
   - `J4` (`H1212S-2WR3`) transfers the 12 V rail across the physical PCB isolation barrier (4.0 mm milled slots) to the isolated `LV` zone (`HVI_PWR` / `HVI_GND`), decoupled by `C7` (10 uF).
   - On-board red LED `D6` is driven through `R8` (680 ohm, ~15 mA).
   - `R7` (0 ohm jumper) routes the isolated 12 V supply to `J3` (`S2B-XH-A(LF)(SN)`) for the external TSAC voltage indicator LED.

---

## PCB Layout

| Top View | Bottom View (Mirrored) |
| --- | --- |
| ![HVI PCB Top View](docs/images/pcb_top.png) | ![HVI PCB Bottom View](docs/images/pcb_bottom.png) |

---

## Connector Pinouts

| Connector | Part Number | Domain | Pin 1 | Pin 2 | Function |
| --- | --- | --- | --- | --- | --- |
| **J1** | Molex `874270202` | TS (HV) | `DC_Link-` | `DC_Link-` | Tractive System DC Link Negative (vehicle side of AIRs) |
| **J2** | Molex `874270202` | TS (HV) | `DC_Link+` | `DC_Link+` | Tractive System DC Link Positive (vehicle side of AIRs) |
| **J3** | JST `S2B-XH-A(LF)(SN)` | LV (Isolated) | `HVI_PWR` (+12 V iso) | `HVI_GND` (iso GND) | External TSAC Red Voltage Indicator Output |

---

## Key Components

| Designator | Part / Value | Role |
| --- | --- | --- |
| `U1` | `VIPER06HSTR` (SSOP-10) | 800 V, 115 kHz HV offline buck converter IC |
| `J4` | `H1212S-2WR3` | Isolated 12 V-to-12 V DC-DC converter across TS/LV barrier |
| `F1`, `F2` | `01220083Z` | Inline cartridge fuse clips (`DC_Link+` overcurrent protection) |
| `R1`-`R3` | 3 x 270 ohm (parallel = 90 ohm) | HV input inrush / surge limiting resistors |
| `C1` | 220 nF / 630 V | HV DC link input filter capacitor |
| `L1`, `L2` | 2 x 4.7 mH (`SRR1208-472KL`) | Buck converter series power inductors (9.4 mH total) |
| `D1`, `D3` | `US3MC` (1000 V, 3 A ultrafast) | VDD bias diode (`D1`) and buck freewheeling diode (`D3`) |
| `D2` | `VS-E7FX0212-M3/I` (1200 V) | Feedback reference clamp diode |
| `D5` | `P6SMB13AT3G` (13 V TVS) | Overvoltage protection clamp on `+Vin` bus |
| `R5`, `R6` | 27 kOhm / 10 kOhm | Output voltage feedback divider (~12.2 V regulation) |
| `C5`, `C6` | 2 x 47 uF | Regulated 12 V rail bulk filter capacitors |
| `D4`, `D6` | Blue LED (`R9 = 4.7 kOhm`), Red LED (`R8 = 680 ohm`) | TS-side status LED (`D4`) and isolated HVI red LED (`D6`) |

---

## PCB Specifications and DRC

- **Layers:** 2-layer PCB (Top Layer, Bottom Layer), 1 oz (1.4 mil) copper
- **Dimensions:** `80.6 mm x 69.3 mm` (`3175 mil x 2728 mil`)
- **Mounting Holes:** 4 x 3.4 mm non-plated corner holes (M3)
- **Isolation Cutouts:** Two milled board slots (`34.8 mm x 4.0 mm` horizontal and `4.05 mm x 11.6 mm` vertical) isolating the `LV` output zone from the `TS` domain
- **Altium DRC Status:** **0 Rule Violations** (`Project Outputs for ASURT_High_Voltage_Indicator/Design Rule Check - ASURT_High_Voltage_Indicator_PCB.drc`)

---

## Repository Structure

```text
ASURT_HVI/
├── ASURT_High_Voltage_Indicator.PrjPcb               # Altium Designer project
├── ASURT_High_Voltage_Indicator_SCH.SchDoc           # Schematic source
├── ASURT_High_Voltage_Indicator_PCB.PcbDoc           # 2-layer PCB layout
├── DS_viper06.pdf                                    # ST VIPER06 datasheet
├── B_S-2WR3.pdf                                      # Isolated DC-DC reference datasheet
├── Libraries/                                        # Component footprints & symbols
├── Project Outputs for ASURT_High_Voltage_Indicator/ # Gerbers, NC drills, DRC report
└── docs/images/                                      # Rendered schematic & PCB views
```
