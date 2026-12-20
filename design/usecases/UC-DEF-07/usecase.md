---
id: UC-DEF-07
title: Approve or reject a change request
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
persona: [PER-PO]
serves: [F-DEF-2]
realizes: [F-DEF-2.UC-3]
satisfies: [F-DEF-2.AC2, F-DEF-2.AC5]
screens: [SCR-DEF-02, DLG-GATE-01]
source: [SRC-2#UC-DEF-07]
hash: df472f6b5e3c
pins: [definition@0.2.0]
---

G1: Approve or reject a change request; approval raises suspects on what cites the superseded criteria.
P1: The change request is at ready with the reviewer's pass and no unanswered marker.
T1: The person opens the change request's Inbox row or presses Approve… on its detail (⌘↩).
S1: The gate sheet lists the change as a diff of criteria (superseded struck through, new in place) and the checker's result (DLG-GATE-01).
S2: The sheet lists the suspects approval will raise: for each superseded criterion the designs, requirements and tests citing it, from `sio-docs suspects` for the draft's version (SCR-TRC-02).
S3: The person chooses Approve, Request changes or Reject (reason required for the last two); approval proceeds as in UC-DEF-04 S3 to S6.
X1: S2 — nothing cites the superseded criteria → "No items cite these criteria" and the decision is unaffected.
X2: S3 — the change request is additive → the sheet says nothing is superseded and no suspects are raised.
O1: The decision, its reason and the acting role are recorded; an approval leaves suspect flags on every citing item and one design or specification issue per changed item.
K1: Define gate; the owning Product Owner only; agents never approve.
W1: `sio-docs suspects`, `sio-docs lens F-12.AC2` before; `sio issues label N --set approved --actor human:ana`; `sio issues close N --reason not_planned` to reject.
