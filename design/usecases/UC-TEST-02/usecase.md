---
id: UC-TEST-02
title: Pass or fail an item
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TEST
persona: [PER-QA]
serves: [F-TEST-1]
realizes: [F-TEST-1.UC-1]
satisfies: [F-TEST-1.AC1, F-TEST-1.AC2]
source: [SRC-2#UC-TEST-02]
screens: [SCR-TEST-02, SCR-TEST-01, DLG-TEST-01]
hash: 26e055d7ea88
pins: [definition@0.2.0]
---

G1: Record the result of an item, with the observed text and evidence, so that the work item's readiness is known.
P1: A verification item is open in the run view and the tester has typed an observed result (UC-TEST-01).
T1: The person clicks Pass or Fail in the run view (SCR-TEST-02).
S1: Pass is enabled when the observed text is not empty and at least one piece of evidence is attached; Fail is enabled when the observed text is not empty.
S2: The person clicks Pass; the app records the result.
S3: The item shows Passed with the build, the alias and the time; the work item's count of passed items updates (SCR-TEST-01).
S4: The person clicks Fail; the app asks whether to file a bug; the person clicks 'Fail and file bug…' (DLG-TEST-01, UC-TEST-03).
S5: The person may instead click Skip, which asks for a reason and marks the item blocked.
X1: S1 — the item has failed before and no evidence was added since → Pass is disabled and the hover says 'Add new evidence to pass a failed item' (UXR-TEST-001).
X2: S2 — the build under test is not the one the item was started on → the app shows both and asks which one the result belongs to.
X3: S2 — the command fails → PAT-5 banner; the draft is kept.
O1: `sio items result` records the outcome, the observed text and the actor; the item's history lists every result in order.
K1: A result is the tester's, not a gate. Waiving an item is a gate (UC-TEST-07, DLG-GATE-01).
W1: `sio items result <item> --outcome pass --observed 'text'`; for a failure add `--bug`.
