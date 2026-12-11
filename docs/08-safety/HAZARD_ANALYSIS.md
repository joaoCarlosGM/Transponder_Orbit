<!--
id: ORB-SAFE-001
title: "Hazard analysis"
version: 0.1.0
status: draft
level: N2
subsystem: safety
baseline: B00
criticality: high
author: engineering
reviewer: pending
-->

<sub>TRANSPONDER ORBIT / SAFETY</sub>

# Hazard analysis

`ORB-SAFE-001` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N2](https://img.shields.io/badge/Level-N2-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N2 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Safety | Engineering | Pending |

---

| Hazard | Cause | Initial mitigation | Verification |
|---|---|---|---|
| Missed vessel alert | lost packet/CAD window/hidden node | stale peer warning, frequent direct exchange, no certainty from silence | test dense scenario |
| False heading | ferrous hull/engine field | quality flag, calibrate, compare sensor modes | compass test |
| Wrong trajectory | GNSS loss or low-speed COG | UTC/accuracy gate and timeout | GNSS fault test |
| Battery fire | inadequate Li-ion charging | qualified protection and bench current limits | electrical safety review |
| RF interference | illegal/misconfigured transmitter | compliance check + limited-power tests | regulatory review |
