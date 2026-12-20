---
id: UC-ARC-04
title: Give the design verdict and allocation
status: active
version: 0.1.0
rev: 0
maturity: draft
area: ARC
persona: [PER-ARC]
actors: [verdict-drafter agent]
serves: [F-ARC-1]
realizes: [F-ARC-1.UC-2]
satisfies: [F-ARC-1.AC2, F-ARC-1.AC3, F-ARC-1.AC4]
screens: [SCR-ARC-02, SCR-ARC-03, DLG-ARC-01]
source: [SRC-2#UC-ARC-04]
hash: 49165d0c4af0
pins: [definition@0.2.0]
---

G1: Judge a design feasible and record which components own it, so the design is ready for the Product Owner's approval.
P1: A design change is `ready` with the verdict-drafter agent's draft verdict.
T1: A row "Verdict" in the architect queue (SCR-ARC-01).
S1: The feasibility view shows the design, the feature's criteria, the agent's drafted verdict and the architecture it touches (SCR-ARC-02).
S2: The architect edits the verdict (feasible, feasible with conditions, not feasible) and its reason (DLG-ARC-01).
S3: The architect picks the components and specifications that own the design in the allocation pane (SCR-ARC-03).
S4: The architect clicks Record verdict; a feasible verdict marks the design ready for the Product Owner (DLG-ARC-01).
X1: S2 — not feasible → the design returns to the designer with the reason (DLG-ARC-02 for a feature).
O1: A verdict comment with the actor and the allocation is on the design issue.
K1: The architect's verdict, before the Product Owner's gate.
W1: The `sdd-design-triage` skill with the verdict-drafter agent; the verdict is commented with `sio issues comment <id>`; there is no `sio verdict` yet (UXQ-1).
