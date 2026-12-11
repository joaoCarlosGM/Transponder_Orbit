<!--
id: ORB-SYS-004
title: "System architecture (SAD)"
version: 0.1.0
status: draft
level: N1
subsystem: system
baseline: B00
criticality: high
author: engineering
reviewer: pending
-->

<sub>TRANSPONDER ORBIT / SYSTEM</sub>

# System architecture (SAD)

`ORB-SYS-004` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N1](https://img.shields.io/badge/Level-N1-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N1 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| System | Engineering | Pending |

---

## Functional chain
`GNSS MAX-M10S -> timestamped position/SOG/COG -> STM32U083 -> radio SX1262 candidate (+22 dBm native) -> direct peers`.
`BNO085 9-axis candidate -> heading / roll / pitch + magnetic quality -> STM32U083`.
`STM32U083 -> track filtering -> CPA/TCPA -> advisory HMI`.
`Battery / protected charger / regulators -> all subsystems`.

## Partition
MCU: state machine, timestamping, watchdog and radio SPI driver. GNSS: UART plus optional 1PPS; IMU: I²C or SPI interface to validate; radio: SPI, BUSY, RESET, DIO1 IRQ and antenna switch / PA controls if used. Storage of calibration offset + version and integrity. Future mesh relays kept outside critical one-hop timing path.

## Interfaces (draft)
| Producer | Consumer | Data | Physical |
|---|---|---|---|
| GNSS | MCU | position, UTC, SOG, COG, accuracy | UART + optional PPS |
| 9-axis IMU | MCU | heading estimate, rotation, quality | I²C/SPI, check chosen breakout |
| MCU | LoRa radio | framed time-tagged states, ack/status as applicable | SPI + GPIO |
| MCU | HMI | quality and advisory alarms | GPIO/display/TBD |

## Safety caveats
No assumption that radio CAD/periodic listen guarantees immediate packet detection. Peer discovery requires a medium access strategy, congestion analysis, prioritization and real-world validation. GNSS alone supplies *course over ground*, not stationary bow heading. Absolute magnetic heading may be unreliable on ferrous or powered boats.
