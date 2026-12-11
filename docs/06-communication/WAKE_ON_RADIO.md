<!--
id: ORB-COM-004
title: "Wake on Radio"
version: 0.1.0
status: draft
level: N2
subsystem: communication
baseline: B00
criticality: high
author: engineering
reviewer: pending
-->

<sub>TRANSPONDER ORBIT / COMMUNICATION</sub>

# Wake on Radio

`ORB-COM-004` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N2](https://img.shields.io/badge/Level-N2-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N2 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Communication | Engineering | Pending |

---

**Design caution:** CAD + periodic receive windows can conserve energy but miss asynchronous packets; latency bounded only when wake interval, preamble length, time drift, packet airtime and medium access are jointly designed and tested. Investigate persistent Rx in critical proximity; safety analysis must not assume instant wake.
