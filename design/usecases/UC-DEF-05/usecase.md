---
id: UC-DEF-05
title: File a change request
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
persona: [PER-PO]
actors: [definition-author agent; definition-reviewer agent; PER-ARC and PER-UX (told of suspects)]
serves: [F-DEF-1]
realizes: [F-DEF-1.UC-2]
satisfies: [F-DEF-1.AC2, F-DEF-1.AC3, F-DEF-1.AC5, F-DEF-1.AC4]
screens: [SCR-DEF-02, DLG-DEF-02, DLG-GATE-01]
flow: FL-DEF-05
source: [SRC-2#UC-DEF-05, SRC-2#UXD-19]
hash: 10009ecb5e5e
pins: [definition@0.2.0]
---

G1: Ask for a change to an approved feature: additive, or a revision that names what it supersedes.
P1: The feature's wording is approved and applied (it is defined or later). A feature still proposed is changed through its own review, not by a change request.
P2: The person acts as Product Owner and owns the feature. A contributing stakeholder may file; only the owner approves (UC-DEF-09).
P3: The definition project is in the workspace and its issues store is reachable.
T1: The person chooses Change request… in the feature detail's breadcrumb, the Item menu, or the feature card's context menu.
S1: The New change request sheet opens over the feature detail (DLG-DEF-02) with the feature's current acceptance criteria listed.
S2: The person chooses Kind: Additive, which adds criteria, or Revision, which replaces criteria.
S3: For a revision the person picks the criteria it supersedes from the current list; at least one.
S4: The person writes a Summary and Why; Acceptance is optional (the agent drafts it from the summary); the person sets a Priority.
S5: The person presses File change request. The app creates a definition issue of type change-request at triage, cites the feature and the superseded criteria, and closes the sheet.
S6: The board shows the new work item F-12.CR-2 in New with the pill drafting, and the feature detail lists it (SCR-DEF-01, SCR-DEF-02).
S7: The definition-author agent drafts the full wording as a change on a working branch; the definition-reviewer agent adds its findings. When both are done the issue is labelled ready and appears in the person's Inbox. A question to the person on the way is labelled needs-clarification; the answer is feedback-provided.
S8: The person reads the draft (UC-DEF-03) and decides it in the gate sheet (UC-DEF-07). The sheet lists what approval will make suspect: the designs and requirements that cite the superseded criterion (DLG-GATE-01).
S9: On approval the agent applies the change (`sio change start|record|validate|apply`), the definition version moves, the hand-off files a design issue for each changed user-interface item and a specification issue for each changed requirement, and the owners of suspect items are told.
X1: S2 — the person is unsure of the kind → the sheet explains both; Revision is required if any criterion is replaced.
X2: S3 — a revision names no criterion → File change request is disabled with "A revision must name what it supersedes" (the checker refuses it too).
X3: S3 — a superseded criterion is already superseded by an open change request → the sheet warns, naming that request; filing is allowed and the requests depend on each other.
X4: S5 — `sio` fails (store locked, forge offline) → the sheet stays open with the error and Retry; nothing is filed. With a forge offline the issue is filed locally and synced later.
X5: S5 — the feature has work in flight (specifying or later) → the sheet notes that the request is its own work item and its batches depend on the base's.
X6: S8 — the person requests changes with a reason → the issue returns to feedback-provided and the agent redrafts; rejecting closes the request as not planned.
X7: S8 — the person withdraws the request → UC-DEF-12.
O1: A definition issue F-12.CR-2 exists with kind, supersedes, summary, why and priority and the definition version it was filed against; on approval a change record exists in the feature's folder, the definition version has moved, and citing items (including requirements that implement a superseded criterion) are suspect. The decision records the acting role.
K1: Define gate, decided in UC-DEF-07 by the owning Product Owner; it needs the agent's draft and the reviewer's pass.
W1: `sdd-define` (the definition-author drafts from a description) or `sio issues create --type change-request …` in the definition project; the owner sets approved with `sio issues label N --set approved --actor human:ana`; the apply is `sio change apply N --bump minor --summary "…"`; `sio-docs suspects` lists what became suspect.
