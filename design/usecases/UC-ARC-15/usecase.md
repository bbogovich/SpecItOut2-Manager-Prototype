---
id: UC-ARC-15
title: Approve the requirements after architect review
status: active
version: 0.1.0
rev: 0
maturity: draft
area: ARC
persona: [PER-ARC]
serves: [F-ARC-2]
realizes: [F-ARC-2.UC-3]
satisfies: [F-ARC-2.AC4]
screens: [SCR-ARC-04, DLG-GATE-01]
source: [SRC-2#UC-ARC-15]
hash: f0103507ef00
pins: [definition@0.2.0]
---

G1: Approve the feature's requirements and the proposed architecture change so they go on to the change set.
P1: The impact summary has been read and integrity checks pass or are accepted.
T1: Approve requirements… in the Review view (SCR-ARC-04).
S1: The gate sheet shows the summary, mapping and checks (DLG-GATE-01).
S2: The architect approves; the architect-review label is removed and the requirements and architecture change move to ready (DLG-GATE-01).
X1: S2 — checks fail → the sheet requires either feedback (UC-ARC-08) or a recorded override with a reason.
O1: Approval is recorded with the actor `human:<alias>`.
K1: Architect approval; agents never approve.
W1: `sio issues label <id> --set approved` by a person; the `architect-review` label is not in the plugins yet (UXQ-1).
