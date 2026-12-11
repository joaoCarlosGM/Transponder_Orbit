---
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
---

# CPA TCPA collision risk

**Draft model:** Given relative position \(r\) and relative velocity \(v\), \(TCPA=-r\cdot v/\|v\|^2\) when \(\|v\|>\varepsilon\); \(CPA=\|r+v\,TCPA\|\). Clamp to chosen forecast horizon, propagate GNSS uncertainty, reject stale tracks. Heading indicates vessel orientation; COG/SOG define ground velocity. Alert thresholds and validity conditions pending marine domain review.
