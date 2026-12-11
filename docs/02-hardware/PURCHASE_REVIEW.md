<!--
id: ORB-HW-004
title: "Purchase review and quotation checklist"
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

# Purchase review and quotation checklist

`ORB-HW-004` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N2](https://img.shields.io/badge/Level-N2-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N2 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Hardware | Engineering | Pending |

---

## Before placing an order
1. Define two-node proof-of-concept scope, with exact radio band and RF regulatory conditions.
2. Require seller photos and part-number traceability, genuine MAX-M10S not chip-only listing, GNSS antenna and 1PPS support, supply and logic levels.
3. Require BNO085 breakout with level shifting/rails as appropriate, verify sensor-fusion interface, heading reference and magnetic stability.
4. Select SX1262 board whose **native** Tx rating is +22 dBm; for +30 dBm require PA board diagram, supply current/peak, filtering and report; check Anatel requirements.
5. Compare two independent listings or authorized distributors for each part; record price, date, freight, stock, warranty, board dimensions, interface and datasheet link into `BOM.csv`.
6. Confirm STM32U083 evaluation board can actually be bought; do not order an MCU IC mistaken for a development board.
7. Laboratory power/current monitoring is necessary before optimizing a battery / solar pack.
8. Do not buy/energize battery pack with exposed cells and improvised charger.

## Mercado Livre search URLs (searches, not verified offers)
- MAX-M10S: https://lista.mercadolivre.com.br/max-m10s-gnss
- BNO085: https://lista.mercadolivre.com.br/bno085
- SX1262 915 MHz: https://lista.mercadolivre.com.br/sx1262-915mhz
- STM32U083: https://lista.mercadolivre.com.br/stm32u083
- LoRa 915 MHz antenna: https://lista.mercadolivre.com.br/antena-lora-915mhz

## Review gate
No final unit price or purchase authorization in B00; preserve quote evidence and supply chain records.
