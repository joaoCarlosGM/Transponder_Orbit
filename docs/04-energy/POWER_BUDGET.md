<!--
id: ORB-PWR-001
title: "Power budget"
version: 0.1.0
status: draft
level: N2
subsystem: energy
baseline: B00
criticality: medium
author: engineering
reviewer: pending
-->

<sub>TRANSPONDER ORBIT / ENERGY</sub>

# Power budget

`ORB-PWR-001` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N2](https://img.shields.io/badge/Level-N2-blue) ![Criticality: Medium](https://img.shields.io/badge/Criticality-Medium-gray)

**Status:** Draft · **Level:** N2 · **Criticality:** Medium

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Energy | Engineering | Pending |

---

**Draft calculation framework, no measured currents.**

\(I_{avg}=\sum_i I_i t_i/T\), and nominal run time \(t \approx C_{usable}/I_{avg}\) under defined temperature, conversion efficiency and battery discharge limits. Measure GNSS acquisition/tracking; BNO085 modes; MCU run/sleep; SX1262 TX at +14/+22 dBm; receive, CAD and sleep; regulator idle; HMI; worst-case bursts. Estimate battery sizing only after current profiles. 30 dBm external-PA mode is separate and may be much more costly energetically.
