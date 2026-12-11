<!--
id: ORB-HW-001
title: "Hardware architecture"
version: 0.1.0
status: draft
level: N2
subsystem: hardware
baseline: B00
criticality: high
author: engineering
reviewer: pending
-->

<sub>TRANSPONDER ORBIT / HARDWARE</sub>

# Hardware architecture

`ORB-HW-001` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N2](https://img.shields.io/badge/Level-N2-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N2 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Hardware | Engineering | Pending |

---

## Candidate blocks
- Main controller: STM32U083 (confirm suitable breakout/evaluation board). Low-power MCU, not necessarily a ready-made devboard.
- GNSS: u-blox MAX-M10S on tested carrier board with RF antenna, power interface, PPS exposed.
- Orientation: BNO085 carrier providing 9-axis sensor fusion; verify genuine part, voltage, interface and reporting calibration; alternative BMI270 + MMC5983MA requires own tilt-compensated fusion.
- Radio: Semtech SX1262 +22 dBm native, 915 MHz-capable module; +30 dBm option requires integrated external PA/filtered RF design.
- Power: protected single-cell Li-ion bench supply / battery and proper charger, separate 3.3 V and any 1.8 V domains if board requires. Current sensing. Switchable rails and brown-out.
- HMI: indicator buzzer/LED prototype, not sole navigation alert system.

## Preliminary harness
MCU SPI for LoRa with DIO1, BUSY, NSS, NRST, RF switch controls as required; UART for GNSS and PPS timer capture; I²C/SPI for IMU; I²C for power monitor if used. Validate GPIO level and pin allocation on selected MCU board, no assumed pinouts.

## Open interfaces
GNSS antenna bias and active antenna supply; RF connector SMA/U.FL and impedance; RF front-end matching, power amplifier harmonic filter, antenna switching; battery protection; enclosure ingress; compass mounting distance from power traces and magnets.
