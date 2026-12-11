<!--
id: ORB-NAV-005
title: "Bow heading estimation"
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

# Bow heading estimation

`ORB-NAV-005` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N2](https://img.shields.io/badge/Level-N2-blue) ![Criticality: Medium](https://img.shields.io/badge/Criticality-Medium-gray)

**Status:** Draft · **Level:** N2 · **Criticality:** Medium

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Navigation | Engineering | Pending |

---

BNO085 reports orientation in sensor body frame; establish vessel bow reference through installation-specific rotation, inclinations and magnetic declination. Calibrate in a magnetically quiet location; flag hard-iron/soft-iron distortion and high uncertainty. GNSS COG is NOT bow heading, particularly at low speed or in current.
