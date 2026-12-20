---
id: F-ARC-2
title: Architect review of flagged features
status: active
version: 0.2.0
rev: 0
page: FEAT.ARC
slot: features
order: 2
source: [SRC-2#UC-ARC-06, SRC-2#UC-ARC-07, SRC-2#UC-ARC-15]
requires: [F-ARC-1]
hash: 29576ea829d7
---

G1: An architect reviews a feature flagged for review, sees its impact on the architecture and the data model, and approves its requirements or sends corrections.
C1: A flagged feature's requirements wait for the architect's approval before they go on to specification.
C2: The review analyses the feature's impact on the architecture and the data model and runs integrity checks.
C3: The impact summary shows what changes, whether the architecture stays intact, and how each requirement maps onto the architecture.
C4: The architect sends feedback that agents process, or approves.
AC1: A flagged feature appears in the queue with whether its impact analysis has run (UC-1).
AC2: The summary lists the architecture and data-model items changed and the integrity checks' results (UC-2).
AC3: Every planned requirement is shown mapped to the architecture items it touches (UC-2).
AC4: Approval releases the requirements and the proposed architecture change as ready; feedback returns them for correction (UC-3).
N1: The plugins have no `architect-review` flag, label or `sdd-architect-review` skill yet (UXQ-1).
