---
id: UC-ARC-10
title: Declare spec-ready
status: active
version: 0.1.0
rev: 0
maturity: draft
area: ARC
persona: [PER-ARC]
serves: [F-ARC-3]
realizes: [F-ARC-3.UC-3]
satisfies: [F-ARC-3.AC3]
screens: [SCR-ARC-01, DLG-ARC-04]
source: [SRC-2#UC-ARC-10]
hash: 2d91975d2a07
pins: [definition@0.2.0]
---

G1: Declare a work item ready per target once its pushed requirements are applied in every target specification.
P1: The work item's requirements are applied in at least one target specification.
T1: Declare spec-ready on the row in the queue (SCR-ARC-01).
S1: The sheet lists each target with whether the requirements are applied there (DLG-ARC-04).
S2: The architect ticks the targets and confirms (DLG-ARC-04).
X1: S2 — a target is unapplied → it cannot be ticked; the reason is shown.
O1: Spec-ready is recorded per target with the actor.
W1: `sio handoff --to <path>` then `sio issues label` by a person; per-target spec-ready needs a client command not yet in the plugins (UXQ-1).
