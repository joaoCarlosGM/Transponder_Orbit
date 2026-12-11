<!--
id: ORB-RF-002
title: "Link budget"
version: 0.1.0
status: draft
level: N2
subsystem: radio-frequency
baseline: B00
criticality: medium
author: engineering
reviewer: pending
-->

<sub>TRANSPONDER ORBIT / RADIO FREQUENCY</sub>

# Link budget

`ORB-RF-002` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N2](https://img.shields.io/badge/Level-N2-blue) ![Criticality: Medium](https://img.shields.io/badge/Criticality-Medium-gray)

**Status:** Draft · **Level:** N2 · **Criticality:** Medium

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Radio frequency | Engineering | Pending |

---

**B00 feasibility formula, NOT measured range:**\n\n\(P_{rx}(dBm)=P_{tx}+G_{tx}+G_{rx}-L_{cables}-L_{propagation}-L_{misc}\).\n\nAt 915 MHz and 1 km, free-space path loss is approximately \(91.7\ dB\). Actual 1.5 m/1.5 m water paths have reflection and fading; measure packet error rate, sensitivity, RSSI/SNR and latency with boat motion and antenna variations. Native SX1262 TX maximum is +22 dBm, not 30 dBm.
