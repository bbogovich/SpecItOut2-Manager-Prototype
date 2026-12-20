---
id: UC-SPEC-06
title: Browse requirement history
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SPEC
persona: [PER-SM]
serves: [F-SPEC-4]
realizes: [F-SPEC-4.UC-2]
satisfies: [F-SPEC-4.AC4, F-SPEC-4.AC5]
screens: [SCR-SPEC-01, SCR-TRC-01]
source: [SRC-2#UC-SPEC-06]
hash: 53b186723b47
pins: [definition@0.2.0]
---

G1: See a requirement's versions, its change records and what cites it.
P1: The requirement has been applied at least once.
T1: The person selects a requirement ID chip in any view, or opens the requirement in the rendered specification (SCR-SPEC-01) and chooses History.
S1: The history pane lists the requirement's versions, newest first, each with its change record kind, summary, issue and date (SCR-SPEC-01).
S2: The person selects two versions; the pane shows the clauses compared.
S3: The Cited by tab lists the designs, other requirements, test cases and implementation ledger rows that cite the requirement, and marks each suspect one (SCR-TRC-01).
S4: The person selects a suspect row to open it, or confirms it unchanged in the confirmation sheet (DLG-TRC-01).
X1: S1 — the requirement is new in the current draft → the history shows its draft only.
X2: S3 — a citing item is in another repository that is not in the workspace → the row shows the ID and the project to add.
O1: Nothing is written except a confirmation of a suspect (S4), recorded by `human:<alias>`.
K1: None.
W1: `sio-docs show R-CAL-004 --history`, `sio-docs lens R-CAL-004`, `sio-docs changes 1.1.0 1.2.0 --each --why`, `sio-docs suspects`.
