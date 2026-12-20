---
id: ST-2
title: Document-tier issue labels
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-5]
source: [SRC-2#label-lifecycles]
applies_to: [SCR-DEF-02, SCR-SPEC-03]
hash: 00d05f34c1a4
pins: [definition@0.2.0]
---

S1: state triage: filed, not yet reviewed
S2: state needs-clarification: a person must answer a question
S3: state feedback-provided: answered; the agent revises
S4: state ready: wording proposed, awaiting the gate
S5: state approved: a person approved it
S6: state applied: change records written, version released
S7: state blocked, deferred: waiting on something else, or put aside
T1: S1 → S4 — the reviewing agent proposes wording (an agent may file a complete issue straight at ready)
T2: S1 → S2, S4 → S2 — a question is parked
T3: S2 → S3 → S4 — answered, revised
T4: S4 → S5 — a person approves in the gate sheet (DLG-GATE-01); never an agent
T5: S5 → S6 — sio change apply; the issue closes completed
V1: Exactly one lifecycle label at a time (the client enforces it); approved is never set at creation.
