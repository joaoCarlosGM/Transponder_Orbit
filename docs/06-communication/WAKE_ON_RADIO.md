---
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
---

# Wake on Radio

**Design caution:** CAD + periodic receive windows can conserve energy but miss asynchronous packets; latency bounded only when wake interval, preamble length, time drift, packet airtime and medium access are jointly designed and tested. Investigate persistent Rx in critical proximity; safety analysis must not assume instant wake.
