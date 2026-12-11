<!--
id: ORB-SYS-001
title: "Product vision"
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

# Product vision

`ORB-SYS-001` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N1](https://img.shields.io/badge/Level-N1-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N1 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| System | Engineering | Pending |

---

Transponder Orbit: offline awareness and complementary risk alerts for vessels using local GNSS and peer-to-peer sub-GHz LoRa; relay/mesh optional and must never add latency to urgent direct alerts. Target initial environment: line-of-sight waterway, about 1 km minimum *design target*, antennas around 1.5 m above water, tests under controlled conditions.

Out-of-scope for B00: claims of certified anti-collision, autonomous steering, guarantee of packet reception, commercial marine navigation integration, nationwide regulatory authorization. Key stakeholders: helmsman, installer, testing engineer, maritime safety specialist and maintainer.

Architecture trade-offs: maximum geographic discovery range vs update rate, collisions in crowded spectrum, standby current, and latency of wake-on-radio.
