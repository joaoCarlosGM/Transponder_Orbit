<!--
id: ORB-SYS-002
title: "Concept of operations (CONOPS)"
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

# Concept of operations (CONOPS)

`ORB-SYS-002` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N1](https://img.shields.io/badge/Level-N1-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N1 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| System | Engineering | Pending |

---

## Scenarios
1. Vessel powers up: self-test, GNSS fix, sensor quality check, compass installation offset check, battery/radio readiness.
2. No peers: node advertises own timestamped state periodically; radio can inspect channel in receive windows.
3. Another vessel approaches: direct messages independently received, freshness evaluated, relative motion and CPA/TCPA computed; issue *advisory* warning with confidence/time validity.
4. River current: COG and heading differ; do not use heading as velocity vector.
5. Vessel stops/reverses: GNSS COG unreliable at low speed; display heading quality separately.
6. GNSS lost, compass disturbed, peer packets missing, overloaded channel or battery critical: fail visibly, degrade confidence, never infer safety from silence.
7. Device installed arbitrarily: guided bow-alignment calibration and persistent offset, with recalibration after relocation.
8. Network mesh multi-hop: use only for non-urgent context; prioritize local one-hop risk messaging.

## Alerting
Need definition of minimum discovery/refresh rate, audible/visual indicator, operator response, false-positive and missed-detection tolerances before final design. No wake-on-radio setting by itself guarantees prompt delivery.
