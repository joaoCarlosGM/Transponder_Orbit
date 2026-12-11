<!--
id: ORB-NAV-006
title: "CPA TCPA collision risk"
version: 0.1.0
status: draft
level: N2
subsystem: navigation
baseline: B00
criticality: medium
author: engineering
reviewer: pending
-->

<sub>TRANSPONDER ORBIT / NAVIGATION</sub>

# CPA TCPA collision risk

`ORB-NAV-006` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N2](https://img.shields.io/badge/Level-N2-blue) ![Criticality: Medium](https://img.shields.io/badge/Criticality-Medium-gray)

**Status:** Draft · **Level:** N2 · **Criticality:** Medium

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Navigation | Engineering | Pending |

---

**Draft model:** Given relative position \(r\) and relative velocity \(v\), \(TCPA=-r\cdot v/\|v\|^2\) when \(\|v\|>\varepsilon\); \(CPA=\|r+v\,TCPA\|\). Clamp to chosen forecast horizon, propagate GNSS uncertainty, reject stale tracks. Heading indicates vessel orientation; COG/SOG define ground velocity. Alert thresholds and validity conditions pending marine domain review.
