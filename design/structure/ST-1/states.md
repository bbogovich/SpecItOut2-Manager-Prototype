---
id: ST-1
title: Work item (derived)
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-2]
source: [SRC-2#status-model]
applies_to: [SCR-DEF-01, SCR-TRC-01]
hash: 5f6ac9d270f3
pins: [definition@0.2.0]
---

S1: state Proposed: a feature or change request issue at triage, needs-clarification or ready on the definition
S2: state Defined: the definition change is applied
S3: state Designing: design issues for it are open
S4: state Specifying: specification issues for it are open
S5: state Implementing: implementation issues for it are open or in the queue
S6: state Verifying: its verification items are open
S7: state Accepted: every acceptance item passed or was waived and the PO accepted it
S8: state Delivered: it is in a release recorded as go
S9: state Withdrawn: its issue closed not_planned
T1: S1 → S2 — the definition change set is applied (sio change apply)
T2: S2 → S3 — sio handoff files design issues (only when it has a UI)
T3: S2 → S4, S3 → S4 — the design is applied, or it has none; requirements are pushed
T4: S4 → S5 — spec-ready; implementation issues are cut
T5: S5 → S6 — every implementation issue is verified
T6: S6 → S5 — a bug is filed against it
T7: S6 → S7 — the PO accepts the work item
T8: S7 → S8 — a release containing it is recorded go
T9: S1 → S9, S5 → S9 — withdrawn
V1: Overlays, not states: blocked, suspect, on hold, split by target, bug count; a card shows them as badges.
V2: The state is computed from issues and versions every time; no app stores it or lets a person set it.
