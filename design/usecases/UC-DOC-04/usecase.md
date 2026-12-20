---
id: UC-DOC-04
title: Ask an agent to draft the change and review the draft
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
persona: [PER-PO, PER-SM, PER-SOLO]
actors: [document-author agent]
serves: [F-DOC-3]
realizes: [F-DOC-3.UC-2]
satisfies: [F-DOC-3.AC4, F-DOC-3.AC5]
screens: [SCR-DOC-02, SCR-DOC-03, DLG-SESS-01, SCR-SESS-01]
flow: FL-DOC-01
source: [SRC-10#review-batches, SRC-9#spec-editor]
hash: 220cb11e2f10
pins: [definition@0.2.0]
---

G1: Have an agent draft the change my marks ask for, read the draft against the page, and decide.
P1: Marks of kind change request exist on pages of a project that can run an agent session.
T1: The person selects marks and chooses Ask agent to draft….
S1: The app writes a request file listing each mark's page, source lines, quote and comment, and the instruction to write full revised pages into a draft folder and a status file (outside the repository).
S2: The Start agent sheet opens with the request as its prompt (DLG-SESS-01); the person starts; the session reads the request file.
S3: The Draft review view opens beside the dock, with status "Agent is drafting" and the session's dot (SCR-DOC-03).
S4: The agent may ask a question in the terminal; the dot turns amber; the person answers in the terminal (UC-SESS-03).
S5: The agent writes the draft and sets the status to drafted; the view shows the draft against the current page: unified or side-by-side diff with each changed block (SCR-DOC-03).
S6: The person reads each change and clicks Accept, Revise… or Discard.
S7: Accept files the change as an issue of the project, with the diff attached, the marks' anchors, and `--link` to the marks' originals; the marks turn filed.
X1: S6 — Revise… → a field for more instructions; the app writes the next request round; the draft is redone (round 2).
X2: S6 — Discard → the draft is deleted; the marks return to draft; nothing is filed.
X3: S5 — the status says failed → the view shows the agent's message with Retry and Show transcript.
X4: S5 — the page changed while the agent drafted → the view warns "Page changed since the draft started" and shows a three-way comparison; Accept is offered only after the person confirms.
X5: S7 — the issue client fails → Accept stays enabled; the draft is kept (DLG-CMN-04).
O1: Accept creates an issue with the draft attached; no page is written. The request, draft and status are kept in the app's folder until discarded.
K1: Only a person accepts. The agent's draft is never applied to the page by the app; the change enters the project's own change process.
W1: `sio-delegate run document-author --prompt-file request.md --background`, then `sio-delegate status <id>`; read `result.md`; `sio issues create --type change-request --body-file draft-summary.md --anchor-json '{…}'`.
