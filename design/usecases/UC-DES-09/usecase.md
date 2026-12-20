---
id: UC-DES-09
title: Approve a design
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DES
persona: [PER-PO]
serves: [F-ARC-1]
realizes: [F-ARC-1.UC-2]
satisfies: [F-ARC-1.AC3]
screens: [SCR-DES-03, DLG-GATE-01]
source: [SRC-2#UC-DES-09]
hash: 61e086f73d92
pins: [definition@0.2.0]
---

G1: Decide the design gate after the architect's verdict has marked the design ready.
P1: A design issue is at `ready` with a feasible architect verdict.
T1: A row "Approve design" in the Inbox, owned by SpecItOut (SCR-SHELL-06).
S1: The gate sheet opens with the design's comparison, the verdict, the reviewer's report and the checks (DLG-GATE-01).
S2: The Product Owner decides Approve or Send back with a reason (DLG-GATE-01).
X1: S1 — the verdict is missing → the sheet says "Waiting for the architect's verdict" and cannot approve.
O1: The issue is `approved` with the actor; applying the change raises the design version.
K1: Product Owner, after the architect's verdict; agents never approve.
W1: `sio issues label <id> --set approved` is made by a person from the gate; then `sio change apply <n> --bump minor --summary "…"`.
