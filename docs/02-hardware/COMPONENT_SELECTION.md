<!--
id: ORB-HW-002
title: "Component selection study"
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

# Component selection study

`ORB-HW-002` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N2](https://img.shields.io/badge/Level-N2-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N2 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Hardware | Engineering | Pending |

---

## Selection matrix (draft)
| Function | Preferred candidate | Alternative | Why | Decision |
|---|---|---|---|---|
| MCU | STM32U083 development platform | STM32L4/Nucleo as bring-up fallback | Low-power resources, RTC, SPI/UART/I²C | pending board availability |
| GNSS | u-blox MAX-M10S breakout | NEO-M9N | Low power; PVT, SOG/COG and timing | pending exact breakout/antenna |
| Heading+attitude | BNO085 genuine breakout | BMI270 + MMC5983MA | Integrated 9-axis fusion lowers initial firmware complexity | pending compass tests |
| LoRa base radio | SX1262 915 MHz +22 dBm module | other SX1262 approved devboards | Lower risk than designing 1 W PA initially | pending RX and RF test |
| LoRa high-power | verified SX1262-based **30 dBm board with external PA** | stay at +22 dBm | 1 W hypothesis; additional consumption, EMC and compliance | on hold |
| Antenna | external tuned 915 MHz ~3 dBi vertical | 5 dBi marine-rated | Boat-mount clearance, wavelength and RF losses | pending VSWR and mounting |
| Energy | protected 18650 with battery holder and qualified charger | LiFePO4 pack | safe prototype power, rechargeable | pending load profile |
| Display/alert | LED + audible buzzer | screen later | rapid controlled test | pending human factors |

### Official references
- GNSS: https://www.u-blox.com/en/product/max-m10-series
- SX1262: https://www.semtech.com/products/wireless-rf/lora-connect/sx1262 (native MAX +22 dBm)
- BNO085: https://www.ceva-ip.com/product/bno-9-axis-imu/
- STM32U083: https://www.st.com/en/microcontrollers-microprocessors/stm32u0-series.html

> 30 dBm transmitter is **not** the SX1262 chip output specification. Compare complete amplified modules and regulatory classification before purchase.
