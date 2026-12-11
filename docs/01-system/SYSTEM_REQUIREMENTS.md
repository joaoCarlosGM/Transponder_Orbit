<!--
id: ORB-SYS-003
title: "System requirements (SyRS)"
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

# System requirements (SyRS)

`ORB-SYS-003` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N1](https://img.shields.io/badge/Level-N1-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N1 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| System | Engineering | Pending |

---

Each value below is provisional until SRR. Priority: M=must, S=should. Verification T=test, A=analysis, I=inspection.

| ID | Requirement | Priority | Verify | Status |
|---|---|---|---|---|
| REQ-NAV-001 | Provide UTC timestamp, GNSS latitude/longitude and fix/accuracy flags. | M | T | draft |
| REQ-NAV-002 | Provide SOG and COG with stale/low-speed validity handling. | M | T | draft |
| REQ-NAV-003 | Estimate bow heading even while stationary; support arbitrary rigid installation via alignment calibration, inclination compensation, declination and magnetic anomaly detection. | M | T | draft |
| REQ-NAV-004 | Time-tag and qualify fusion results; do not mask missing sensor measurements. | M | T | draft |
| REQ-RF-001 | Demonstrate bidirectional direct radio exchange at >=1 km LOS with both antennas nominally 1.5 m above water under defined test conditions; PER threshold TBD. | M | T | draft |
| REQ-RF-002 | Periodically discover peers, avoiding sustained hidden-node misses; latency percentile, maximum outage and crowding assumptions TBD. | M | T | draft |
| REQ-RF-003 | Report packet age and losses; never treat peer silence as no traffic. | M | T | draft |
| REQ-RF-004 | Set transmission power and channel policy only within applicable Brazilian regulation; do not assume 30 dBm is allowed. | M | I | draft |
| REQ-NET-001 | Safety-related proximity data must be exchanged directly; mesh forwarding must not be required. | M | T | draft |
| REQ-COL-001 | Estimate relative closest-point-of-approach (CPA) and time-to-CPA (TCPA) from fresh position/velocity with uncertainty and quality gates. | M | T | draft |
| REQ-COL-002 | Fail visibly under stale/uncertain data; warnings are advisory and non-certified. | M | T | draft |
| REQ-PWR-001 | Record all power states, average and peak current; battery-life target TBD after duty-cycle measurement. | M | T | draft |
| REQ-PWR-002 | Safely protect rechargeable cells; charge only via appropriate battery management circuitry. | M | I/T | draft |
| REQ-MEC-001 | Define mount, condensation, salt/fresh water exposure, EMC and vibration tests before enclosure sign-off. | S | T | draft |
| REQ-SEC-001 | Verify integrity and identity of received messages and reject replayed/invalid frames; cryptographic approach TBD. | M | T | draft |

**Unresolved engineering inputs:** vessel speed distribution, minimum warning distance, weather profile, vessel density, operator display, allowed RF configurations, battery mass/space, antenna exposure, fail-safe behaviour.
