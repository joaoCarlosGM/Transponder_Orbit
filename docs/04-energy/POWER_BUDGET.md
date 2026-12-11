---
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
---

# Power budget

**Draft calculation framework, no measured currents.**

\(I_{avg}=\sum_i I_i t_i/T\), and nominal run time \(t \approx C_{usable}/I_{avg}\) under defined temperature, conversion efficiency and battery discharge limits. Measure GNSS acquisition/tracking; BNO085 modes; MCU run/sleep; SX1262 TX at +14/+22 dBm; receive, CAD and sleep; regulator idle; HMI; worst-case bursts. Estimate battery sizing only after current profiles. 30 dBm external-PA mode is separate and may be much more costly energetically.
