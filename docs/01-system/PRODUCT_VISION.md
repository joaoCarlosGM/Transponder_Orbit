---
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
---

# Product vision

Transponder Orbit: offline awareness and complementary risk alerts for vessels using local GNSS and peer-to-peer sub-GHz LoRa; relay/mesh optional and must never add latency to urgent direct alerts. Target initial environment: line-of-sight waterway, about 1 km minimum *design target*, antennas around 1.5 m above water, tests under controlled conditions.

Out-of-scope for B00: claims of certified anti-collision, autonomous steering, guarantee of packet reception, commercial marine navigation integration, nationwide regulatory authorization. Key stakeholders: helmsman, installer, testing engineer, maritime safety specialist and maintainer.

Architecture trade-offs: maximum geographic discovery range vs update rate, collisions in crowded spectrum, standby current, and latency of wake-on-radio.
