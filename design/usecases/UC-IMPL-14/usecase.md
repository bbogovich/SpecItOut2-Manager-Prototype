---
id: UC-IMPL-14
title: Sign off a verified issue
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
persona: [PER-DEV]
serves: [F-IMPL-1]
screens: [SCR-IMPL-01, SCR-IMPL-02, DLG-CMN-03]
flow: FL-IMPL-01
source: [SRC-2#label-lifecycles]
hash: 13dd6ecd09f3
pins: [definition@0.2.0]
---

G1: Close an issue that the verifier has marked verified, so the work item's implementation is complete.
P1: The issue is labelled verified; its change is merged and its verification items passed.
T1: The developer selects a verified issue in the Queue view (SCR-IMPL-01) — the row's next action reads Close as completed — or opens it (SCR-IMPL-02).
S1: The inspector shows the evidence: the merge commit, the verification result, the ledger rows for its requirements and the cost.
S2: The developer clicks Close as completed, or Close verified as completed… on the work item to close all its verified issues; a confirmation names the issue and what closing it changes (DLG-CMN-03).
S3: The developer confirms; the issue closes as completed and the row leaves the queue.
X1: S1 — a ledger row for one of its requirements is missing → Close as completed is disabled with "R-CAL-006 has no ledger row" and a Show ledger link.
X2: S3 — the close fails → the problem sheet names the command (DLG-CMN-04).
O1: The issue is closed completed with `--actor human:<alias>`; when every issue of the work item is closed, the work item moves to Verifying on SpecItOut's board (ST-1).
K1: The developer's sign-off; agents never close a verified issue.
W1: `sio issues close <n> --reason completed --actor human:<alias>`.
