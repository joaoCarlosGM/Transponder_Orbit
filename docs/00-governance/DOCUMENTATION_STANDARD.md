<!--
id: ORB-GOV-001
title: "Documentation standard"
version: 0.1.0
status: draft
level: N0
subsystem: governance
baseline: B00
criticality: high
author: engineering
reviewer: pending
-->

<sub>TRANSPONDER ORBIT / GOVERNANCE</sub>

# Documentation standard

`ORB-GOV-001` · `REV 0.1.0` · `B00`

![Status: Draft](https://img.shields.io/badge/Status-Draft-gray) ![Level: N0](https://img.shields.io/badge/Level-N0-blue) ![Criticality: High](https://img.shields.io/badge/Criticality-High-red)

**Status:** Draft · **Level:** N0 · **Criticality:** High

| Subsystem | Author | Reviewer |
| :--- | :--- | :--- |
| Governance | Engineering | Pending |

---

## Naming
Use `ORB-DOM-NNN` for documents, `REQ-DOM-NNN` for requirements, `TEST-DOM-NNN` for tests, `ADR-NNN` for decisions. Stable IDs never reused. The folder reflects discipline; cross-reference IDs rather than copy requirements.

## YAML metadata and visible header
`id` unique identity; `title` readable heading; `version` document revision; `status` draft/in_review/approved/superseded; `level` hierarchy N0-N4; `subsystem` owner; `baseline` engineering snapshot; `criticality` safety impact; `author`, `reviewer` accountability. A document's review status differs from requirement verification status.

Store YAML metadata in the opening HTML comment, not YAML Front Matter. Render the compact header using the [technical document template](templates/TECHNICAL_DOCUMENT.md). The comment is canonical; visible values must match it. Badges are optional decoration; essential values also appear as text. Future validators must parse the opening comment.

## Workflow
Changes go through PR review, ADR for architecture changes, requirement-to-test links, and signed-off review. Evidence must include date, setup, firmware/hash, instruments, raw logs, conclusions and limitations. Baseline B00 is intentionally **unapproved**.

## Structure
Document specs under `docs/`; schematics/PCB under `hardware/`; code in `firmware/`; reproducible tests in `tests/`; logs in `evidence/`. Keep a `.gitkeep` in empty directories. No binary vendor datasheets mirrored without license review.

## Definitions
N0 governance, N1 system requirements, N2 subsystem architecture, N3 detailed implementation, N4 verification. Semantic document versioning 0.x before review and 1.x after approved baseline.
