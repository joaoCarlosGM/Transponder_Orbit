<!--
id: ORB-HW-003
title: "Preliminary bill of materials (BOM)"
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

# Preliminary bill of materials (BOM)

`ORB-HW-003` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N2](https://img.shields.io/badge/Level-N2-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N2 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Hardware | Engineering | Pending |

---

## Purchasing rule
**Quantities are provisional for two equivalent bench prototypes**, excluding shipping, customs, taxes and spares unless specified. Prices are intentionally **TBD**, not unverifiable online quotes. See [CSV](BOM.csv) and [purchase review](PURCHASE_REVIEW.md). Do not buy cells/chargers or transmit RF until safety and regulatory review.

| Item | Candidate | Quantity | Approval | Buying note |
|---|---|---:|---|---|
| GNSS receiver breakout | u-blox MAX-M10S, antenna/PPS breakout | 2 | review | Check genuine IC and voltage |
| GNSS antennas | 1.575 GHz active/passive to match breakout | 2 | review | Antenna bias and RF connector |
| 9-axis sensor boards | BNO085 | 2 | review | Check authenticity, calibration and magnetics |
| MCU evaluation boards | STM32U083 or alternate verified MCU carrier | 2 | review | Check availability of target peripherals |
| LoRa 915 MHz transceiver | SX1262 +22 dBm board | 2 | review | Recommended base-power validation |
| LoRa antennas | 915 MHz 3 dBi vertical | 2 | review | VSWR, length, mounting and gain |
| RF coax/adapters | SMA/U.FL matched 50 ohm | 2 sets | review | Minimize cable loss |
| Bench power supply | current-limited laboratory supply | 1 | review | May use existing lab unit |
| Current monitor | power profiler / multimeter or INA219/INA226 breakout | 1-2 | review | Sampling speed vs TX bursts |
| Battery holder and protection | protected 18650 system / verified BMS | 2 | hold | No bare unprotected cell |
| Charger | Li-ion charger for cell chemistry with protections | 2 | hold | No direct charging from unregulated solar |
| Regulators | low-Iq regulated power modules | 2 sets | review | Measure losses |
| Indicators | LED/buzzer/buttons | 2 sets | review | Advisory only |
| Enclosure | prototype splash-resistant housing | 2 | review | IP67 to be demonstrated |
| Mounting accessories | brackets, seals, cable glands | 2 sets | review | Do not put compass by magnets |
| Optional 30 dBm modules | SX1262 + external PA validated | 2 | hold | Only after initial RF and regulatory review |
| Optional panel | solar panel + proper charge controller | 2 | hold | No power design yet |

No approved final budget yet. Current decision: compare quotes and datasheets first; acquire **2 radio/GNSS/MCU/IMU sets** for meaningful paired experiments.
